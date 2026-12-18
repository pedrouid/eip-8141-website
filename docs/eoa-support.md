# EOA Support

---

## TL;DR

EIP-8141 makes existing EOAs first-class AA users with no migration, no smart-account deployment, and no [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) delegation. The mechanism is a protocol-level **default code** that runs whenever a frame targets an account with no deployed code, handling signature verification and call dispatch on the EOA's behalf.

- **Replaces EIP-7702 delegation for common cases**. No `set_code` tx, no persistent delegate, no extra signing ceremony.
- **Per-transaction, not persistent**. Default code is protocol logic, not state on the account. Nothing is recorded on-chain.
- **Composable per-transaction**. The wallet picks the frame composition for each transaction.
- **EOA can act as a paymaster**. An ETH-funded EOA can sponsor via payment-only default code; each codeless signer proves its own secp256k1 claim in a leading `PROOF` frame.
- **One-transaction post-quantum migration**. A set-delegate operation in default code (Dec 10) moves an EOA to a wallet and permanently disables its ECDSA key through EIP-7851, SFI for Hegotá since ACDE #251 (Dec 17).
- **Custom account code remains available**. Accounts that need richer logic can still deploy code, which overrides default code.
- **DEFAULT frames serve positional roles**. First frame for account deployment, last frame for paymaster post-op refunds.

Default code does NOT handle contract deployment (that uses a separate `deploy` frame), and does not run for 7702-delegated EOAs (the delegated code takes over).

---

## What EOAs Get For Free

Every EOA gets the following behavior without opt-in, deployment, or signed authorization:

### VERIFY mode

1. Require `frame.target == tx.sender` unless the approval scope is payer-only (`0x1`). Payment-only approval can target a different EOA paymaster.
2. Read approval scope from the flags field: `scope = frame.flags & 3`. If `scope == 0` or `frame.data` is non-empty, revert.
3. Require that the transaction proves the claim `(SECP256K1_VERIFIER, leftpad32(resolved_target), compute_sig_hash(tx))`: a leading `PROOF` frame to the secp256k1 verifier (`0x81a1`, provisional) whose key is the EOA's address, whose `msg` is 32 zero bytes (standing for the signature hash), and whose proof is a 65-byte `v || r || s` with `v` in `{0, 1}`, canonical `r`, and low-`s`.
4. Call `APPROVE(scope)`.

Signature placement changed twice in 2026. PR #11481 (May 22) moved signatures out of `frame.data` into an outer `signatures` list, with index rules for sender and sponsor (#11814, #11954). PR #12714 (Dec 5) replaced the list with `PROOF` frames, so default code now looks a claim up by key instead of by position. The P-256 verifier that PR #12714 added was removed by PR #12912 (Dec 11); secp256k1 is the only scheme default code accepts, and passkey or post-quantum accounts deploy code (or delegate) and check their own claims with `HASCLAIM`. A `PROOF` frame that targets a codeless account reverts, because an account without code is not a verifier.

Default code has no execution gas of its own. Since PR #12211 (merged Aug 20), every frame pays its resolved target's warm/cold access at entry, so a default-code `self_verify` pays 100 gas for the pre-warmed sender and a separate codeless sponsor pays 2,600 on first touch, the same as a contract payer. A default-code `VERIFY` frame declared with zero execution budget is now invalid.

Two distinct codeless EOAs can share one transaction: the sender and a payment-only EOA sponsor each add a secp256k1 proof frame keyed to their own address, and each default-code VERIFY frame checks its own target's claim. Each proof frame costs 475 gas plus 100 for warm access plus 3,000 for secp256k1 verification, charged in full from its execution limit.

### SENDER mode

**Set-delegate** (PR #12853, merged Dec 10): a `SENDER` frame to `tx.sender` whose data is `0xca5eb5e1 || delegate` (24 bytes), in a transaction that proves the sender's secp256k1 claim, writes `0xef0101 || delegate` at the end of the frame. That is EIP-7851's marker: the account now runs `delegate`'s code and its ECDSA key is permanently disabled. Default code charges 9,000 execution gas and 35,190 state gas. The operation is irreversible and a bad delegate bricks the account, so wallets are advised to batch it with a first use of the new key.

Any other `SENDER` frame: top-level value transfer succeeds. PR #11621 (merged May 11) changed default code so that `SENDER` frames no longer revert. The frame's value (per [PR #11534](https://github.com/ethereum/EIPs/pull/11534), Apr 16) is transferred to `tx.sender` at the top-level call boundary using ordinary CALL value-transfer semantics, then the frame returns with empty data. The earlier RLP-encoded call-list payload was removed by PR #11577 (Apr 29); multi-call sequences now compose at the frame-list level via batching, not inside a single frame's payload. Atomic semantics come from the [atomic batch flag (bit 2 of `flags`)](https://eips.ethereum.org/EIPS/eip-8141#mode-flags), valid only on DEFAULT and SENDER frames after PRs #11955 and #11987.

**Native ETH transfer**: A simple ETH transfer is one SENDER frame with `target = destination`, `value = amount`, `data = empty`. The protocol transfers ETH at the top-level frame call boundary; the wallet does not construct any default-code payload. The frame declares independent execution and state budgets after PR #12062. A transfer that creates the destination account needs `120 * 1,530 = 183,600` state gas, and a non-sender value target adds the 6,000-gas EIP-2780 value charge.

### DEFAULT mode

Default code returns with empty data without performing any other action. PR #11621 also relaxed the previous unconditional revert on `DEFAULT` for default-code targets, which lets a default-code account receive a `DEFAULT`-mode call (e.g. as a value transfer terminator). DEFAULT frames are typically used to target deployed contracts (first-frame account deployment, last-frame paymaster post-op) but the default-code path no longer breaks if a frame lands on a codeless account in that mode.

---

## DEFAULT Frames in Practice

| Position | Use case | Why DEFAULT mode |
|---|---|---|
| **First frame** | Account deployment | Account doesn't exist yet, so EntryPoint is the only meaningful caller. |
| **Last frame** | Paymaster post-op | Paymaster gates refund logic on `caller == ENTRY_POINT`. |

**Account deployment**: targets a stateless factory (EIP-7997 is the canonical-but-non-mandatory predeploy after PR #11567 merged Apr 30; any factory whose execution satisfies the deploy-frame trace rules now qualifies). Creates the account before VERIFY frames run. The mempool recognizes two deploy-prefixed validation shapes (`deploy → self_verify` and `deploy → only_verify → pay`). Inside the first deploy frame, `CREATE` (0xF0), `CREATE2` (0xF5), and `SETDELEGATE` (0xF6, EIP-7819) may install code at `tx.sender` (including an EIP-7702 delegation indicator), and `SSTORE`s to `tx.sender`'s storage are permitted. EIP-7819 was declined for Hegotá on Sep 14, so the `SETDELEGATE` carve-out currently points at an opcode that will not ship.

**Paymaster post-op**: the paymaster charges upfront, the protocol refunds unused gas as ETH, then a DEFAULT frame calls the paymaster to refund the user's ERC-20 overpayment. The post-op frame is part of execution (after `payer` has been set) and not subject to validation rules.

---

## Why This Replaces EIP-7702 for Common Cases

| Property | EIP-7702 + delegate | EIP-8141 default code |
|---|---|---|
| Onchain footprint | Persistent delegation header | None |
| Authorization tx | Required `set_code` signing | None |
| Delegate deployment | Required (deploy + audit) | None (protocol logic) |
| Per-tx flexibility | Limited to delegate's features | Wallet composes per transaction |
| Signature schemes | Whatever delegate implements | secp256k1 baked in for codeless EOAs; other schemes (passkeys, leanSPHINCS) need account code checking proof-frame claims |
| Gas sponsorship | Delegate must implement | Canonical paymaster, or a codeless EOA sponsor whose own secp256k1 proof frame backs a payment-only default VERIFY |
| Reversal cost | Another `set_code` authorization | Nothing to reverse |

The cost of EIP-7702 in production: (1) wallet must develop and audit a smart account, (2) wallet must run relayer infrastructure on every chain, (3) user must sign a delegation, (4) delegation is persistent so revocation requires another authorization. Default code eliminates all four for the common case. See [Developer Tooling → Bull Case](/developer-tooling#bull-case-native-aa-with-powerful-defaults).

---

## Per-Transaction Composability

EIP-8141's EOA support is **per-transaction, not per-account**. The same EOA can, across consecutive transactions: send a simple transfer, do an atomic approve-and-swap, accept ETH-funded gas sponsorship from a canonical paymaster, or deploy a smart account in the same transaction that uses it.

Each composition is a distinct frame transaction. Nothing on the account changes between them. Feature rollout ships in the wallet's frame-construction logic, not in a smart account redeploy. New AA features become available the moment the wallet supports them, for every existing EOA, without any user action.

---

## EOA as Paymaster

An EOA can act as an ETH-funded payer. The default VERIFY logic supports `APPROVE(scope)` for payment scope (`0x1`) and combined scope (`0x3`). A distinct sponsor proves its own secp256k1 claim in a proof frame and targets a payment-only VERIFY frame at its address; the sender independently proves and approves execution. The sponsor's ETH balance escrows `max_cost`, including blob gas when present, and receives the explicit `payer_refund` after execution. PR #12007 clarifies that a codeless default-code sponsor is not a non-canonical paymaster: its pending exposure is bounded in aggregate by its balance, without the one-pending-paymaster cap.

This composes with the [restrictive mempool tier](/mempool-strategy#restrictive-mempool-what-ships-first) under per-payer reservation accounting. The separate `MAX_PENDING_TXS_USING_NON_CANONICAL_PAYMASTER = 1` rule applies when a `pay` frame targets non-canonical contract code. The canonical paymaster contract exists for high-throughput programmable sponsorship.

### ERC-20 repayment: two independent paymaster patterns

A related but distinct pattern is "user pays the sponsor back in ERC-20 tokens" (spec [Examples 2 and 5](/current-spec#practical-use-cases)). The current public-mempool shape is a **risk-accepting ERC-20 sponsor**: the sponsor's VERIFY frame checks sponsor authorization data and inspects the next SENDER frame to confirm it is an ERC-20 transfer of the right shape, but it does not read the user's token balance during validation. That propagates as a non-canonical paymaster subject to the one-pending-tx cap, while the sponsor accepts the frontrunning risk that the user can zero the ERC-20 balance before inclusion. A **trustless onchain balance-checking paymaster** remains consensus-valid, but because it reads external token storage during validation it routes through an expansive tier, private mempool, or direct-to-builder path. Both patterns are native to EIP-8141 and do not rely on ERC-4337. See [Mempool Strategy → ERC-20 gas repayment](/mempool-strategy#erc20-paymaster-patterns).

---

## When You Still Need Custom Account Code

Default code covers the common case but not everything:

- **Multisig authorization**: more than one signer
- **Social recovery**: trusted parties rotating the signing key
- **Session keys**: scoped, time-bounded keys with per-call rules
- **Custom signature schemes** beyond default-code secp256k1, including passkeys (a contract verifier calling `P256VERIFY`) and leanSPHINCS (the native `LEANSPHINCS_VERIFIER`), both checked with `HASCLAIM`
- **State-dependent validation**: rules reading more than `tx.sender`'s storage
- **Non-trivial paymaster logic**: rate limiting, allowlists, etc.

Default code is the floor, not the ceiling. Custom validation that exceeds the restrictive mempool's bounds routes through the [expansive tier](/mempool-strategy#two-tiers-in-one-mempool).

---

## What Default Code Doesn't Do

**Contract deployment**: uses a separate `deploy` frame targeting a stateless factory. EIP-7997 is canonical but non-mandatory after PR #11567; any factory satisfying the deploy-frame trace rules works, including custom CREATE2 deployers and EIP-7702 delegation installation. Default code's DEFAULT mode returns empty data; it does not deploy code by itself.

**DEFAULT-mode execution**: default code returns empty data in DEFAULT mode, so ERC-7902 (rewritten for frames Oct 20) requires codeless, non-delegated accounts to send calls as SENDER frames rather than DEFAULT frames.

**7702-delegated EOAs**: if an EOA has signed a `set_code` authorization, the delegate's code runs instead of default code. This is a real interoperability gap [identified by DanielVF](/current-spec#related-proposals): a wallet that 7702-delegates is on the hook for reimplementing what default code provided. EOAs that want default code behavior should not 7702-delegate.

---

## Adopting Code In Place

Post-quantum security means an EOA must stop trusting its ECDSA key without changing its address. The path changed in December. In October the plan was EIP-8298 `SETCODEFROM` plus EIP-8151; at PQ-EL Breakout #1 (Dec 8) core devs switched to EIP-7851 `SETSELFDELEGATE` because of SETCODEFROM's "unknown unknowns", and PR #12853 built the switch into default code as the set-delegate operation above. EIP-8151 complements it by making `ecRecover` ignore keys of accounts with code, with a transient-storage "vouch" escape hatch (#12862) for existing contracts that hardcode signers. ACDE #251 (Dec 17) made this the Hegotá execution-layer scope: EIP-7851 moved from declined straight to SFI and EIP-8151 to SFI, with Ansgar warning that `ecRecover`-only flows such as permit and multisig owners may break. The Eisblume interop (Dec 15-17) widened the default account's job from a one-way migration path to a simple account usable by everyone after the switch: accounts may delegate to default code so they can retire their ECDSA key and keep using it, it should accept any scheme a proof frame can express (writing the scheme to state), it tentatively verifies ERC-1271 signatures, and `SETSELFDELEGATE` becomes allowed in initcode (#12947). Related open PRs include a set-key default account (#12803, contested as an enshrined wallet) and default code for 7702-delegated accounts (#12938). The SETCODEFROM-based PRs (#12505, #12506) are being superseded.

---

## Summary

EIP-8141 makes EOAs first-class AA users through protocol-level default code, eliminating the authorization-transaction, smart-account-deployment, and relayer overhead that EIP-7702 + EIP-4337 requires. Default code is the floor: accounts that need multisig, recovery, or exotic validation still deploy custom code. DEFAULT frames serve two positional roles (deployment and post-op), both gated on `caller == ENTRY_POINT`.

Default code handles per-transaction validation. It does not handle cross-chain identity persistence, meaning the mapping from "which keys are authorized for this user" to "this user's assets across chains." That layer is addressed by keystore registries, which are complementary to frame transactions rather than a replacement. The EIP-8130 Keystore now names frame accounts as a consumer, EIP-8397 lets frames verify Keystore-style authenticators, and ERC-8403 proposes a shared authority lifecycle (see [Developer Tooling → Bull Case](/developer-tooling#bull-case-native-aa-with-powerful-defaults) for the asset-signer-separation framing).
