# Mempool Strategy

---

## TL;DR

EIP-8141 separates **consensus validity** (programmable, broad) from **public propagation** (constrained, opinionated). The strategy uses two tiers:

- **Restrictive mempool** ships first. Covers status-quo accounts, bounded custom validation, protocol-validated outer signatures, and gas sponsorship via canonical or low-volume non-canonical paymasters. This is the [specified public mempool policy](/current-spec#mempool-policy).
- **Expansive mempool** develops in parallel, opt-in per node. Draft [ERC-8421](https://github.com/ethereum/ERCs/pull/2028) now specifies it as a stake-and-reputation alternative mempool in the [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562) lineage. Handles privacy protocols, ERC-20 paymasters, and complex validation. FOCIL nodes default to the restrictive set.

For state, the proposal extends the [VOPS](/vops-compatibility#state-growth-at-scale) baseline to **nonce, balance, code, and the first 4 storage slots per account**. Extra reads pay for a **merkle branch** (4-8 kB today, 1-2 kB after binary tree migration) per item. See the [AA-VOPS thread](https://ethresear.ch/t/a-pragmatic-path-towards-validity-only-partial-statelessness-vops/22236).

The framing is borrowed from Bitcoin: **let consensus rules do a lot, but restrict at the mempool layer**. Policy can evolve without hardforks while consensus stays narrow.

A consequence: **the proposal claims frame transactions reduce the structural need for off-chain relayers**. Public ERC-20 sponsors check frame shape and accept frontrunning risk; trustless balance-checking variants route through the expansive tier or private submission. See [ERC-20 gas repayment](#erc20-paymaster-patterns).

---

## Two Tiers in One Mempool

A frame transaction that misses the mempool rules is still **consensus-valid on-chain**. It just cannot be gossiped through the public p2p network.

| Tier | What it carries | Validation cost | Status |
|---|---|---|---|
| **Restrictive** | Status-quo accounts, protocol-validated outer signatures, canonical paymaster, non-canonical (1 pending tx) | Bounded: 4 prefix shapes, 100k execution gas, 500k state gas, banned environmental opcodes, sender-only reads | **Specified in EIP-8141** |
| **Expansive** | Privacy protocols, ERC-20 paymasters, multi-paymaster, arbitrary VERIFY policies | Higher: staking/reputation, per-entity budgets, full simulation | **Draft ERC-8421**, opt-in per node |

---

## Restrictive Mempool: What Ships First

The restrictive tier covers a small surface:

- **Self relay**: account validates itself and pays its own gas
- **Canonical paymaster sponsorship (ETH-funded)**: a paymaster matching the canonical runtime code pays gas from its own ETH balance
- **Account deployment**: deploy frame first, targeting any factory whose execution satisfies the deploy-frame trace rules (EIP-7997 is canonical but optional after PR #11567)
- **Non-canonical paymaster**: bounded to 1 pending tx per paymaster

Validation constraints apply to the **validation prefix**, now a consensus term: the frames up to and including the first frame after whose execution `payer` is set (PR #12471). The prefix must match one of four shapes, keep execution budgets plus signature-validation cost within 100k and state budgets within 500k, avoid banned environmental opcodes (including `SLOTNUM`, PR #12066), read storage only on `tx.sender`, avoid calls to non-existent contracts, and match approval-scope flags. PR #12167 permits deterministic `ORIGIN`, `TLOAD`, `TSTORE`, and `BLOBHASH`. Consensus forbids VERIFY or approval scope inside an atomic batch (PRs #11955, #11987, #12109).

**Expiry-verifier frames** carry an 8-byte unix-seconds deadline to `EXPIRY_VERIFIER`, now an ordinary Nick's-method deployment at `0x81413f0c...FfFf` rather than an activation install (PR #12387). They may appear only first, `TIMESTAMP` is permitted only for the canonical runtime, expired transactions MUST be dropped, and shape matching treats them as transparent. EIP-8272's canonical `recent_root_verify` frame follows the same pattern and also counts toward `MAX_VERIFY_GAS` (#12302).

Nodes may directly evaluate a prefix when every frame uses default code, the expiry verifier, or the canonical paymaster (PR #12001), provided the shortcut produces the same dependencies, gas, and cap results as EVM simulation.

**Producer re-execution bound** (PR #12213, merged Sep 29): a transaction pays nothing until a frame approves payment, so block producers SHOULD bound unpaid re-execution of a prefix that never approves and MAY evict it after repeated failed build attempts. This is local policy, not consensus.

What this enables: default-code secp256k1 EOAs, smart accounts with bounded validation, protocol-validated outer signatures, 100-gas `ARBITRARY` witnesses, a single EIP-8397 `AUTHENTICATOR` entry (two exceed the cap), ETH-funded canonical sponsorship, and non-canonical sponsors within the one-pending-tx cap.

### ERC-20 gas repayment {#erc20-paymaster-patterns}

"Pay gas in ERC-20" is not covered by the canonical paymaster; it only covers ETH-funded sponsorship. EIP-8141 still supports ERC-20 repayment through non-canonical paymasters, with a clear public/private split.

<div class="balanced-columns">

| Dimension | Public ERC-20 sponsor | Trustless balance-checking sponsor |
|---|---|---|
| VERIFY logic | Checks sponsor authorization or signature metadata, then inspects the next SENDER frame for the ERC-20 transfer shape | Introspects frames and reads ERC-20 contract storage to confirm the user can pay |
| Offchain service | Optional; the sponsor can pre-authorize terms offchain | None |
| Mempool tier | **Restrictive** (public), as a non-canonical paymaster subject to `MAX_PENDING_TXS_USING_NON_CANONICAL_PAYMASTER = 1` per paymaster | **Expansive** (ERC-8421), private mempool, or direct-to-builder submission |
| VOPS-compatible | Yes, if it avoids external token storage reads during validation | No (reads state outside the VOPS+4 slice) |
| Trust model | Sponsor absorbs frontrunning risk: the user can zero the ERC-20 balance before inclusion | Trustless with respect to token balance, but not publicly propagatable under the restrictive tier |
| Unique to EIP-8141 | No (any signature-checking paymaster works this way) | Yes (enabled by frame introspection) |

</div>

Example 5 in the spec ([EOA Paying Gas in ERC-20s](/current-spec#5-eoa-paying-gas-in-erc-20s)) is the public sponsor shape. karlb (post #178) asked whether it needs a check that the ERC-20 transfer succeeded before user execution runs; matt agreed the omission "wasn't intentionally" made (#181), but a balance check would not propagate publicly, and no spec PR has followed.

A newer risk: under EIP-7906, a sender's own `ASSERT` frame can roll back the execution body, including the ERC-20 repayment, while the sponsor's prefix payment stands. Open PR #12304 proposes an exempt flag; forshtat prefers ERC-8421's `pre_verify` frames. The ban on external storage reads is deliberate, so the public workaround stays economic.

---

## Expansive Mempool: What Develops in Parallel

For use cases exceeding restrictive policy: **privacy protocols** that read nullifier state outside `tx.sender`, and **trustless ERC-20 paymasters** that read token storage.

ERC-8421 (Yoav Weiss, Dror Tirosh, Alex Forshtat, Shahaf Nacson, and co-authors; opened Sep 22) is the first concrete specification. It defines a framework for alternative mempools with their own validation rulesets, plus a standard permissionless ruleset that is mostly backward compatible with ERC-7562: staking registry, reputation, per-entity verification budgets (`MAX_VERIFY_GAS_PER_ENTITY`), and a `pre_verify` frame subclass. Review aligned its nonce rules with EIP-8250 and exempted staked senders from the same-sender cap; a skeptic (post #4) asked why it would succeed where ERC-4337 alternative mempools did not. It is not a precondition for shipping EIP-8141.

Transactions outside both tiers remain consensus-valid and reach builders through private channels.

---

## The State Side: VOPS + 4 Slots

| State item | Per account | Notes |
|---|---|---|
| Nonce | Already in VOPS | Standard EOA validation |
| Balance | Already in VOPS | Standard EOA validation |
| Code | Already in VOPS | Needed to detect smart accounts |
| **First 4 storage slots** | New | Covers most common AA validation reads |

A small constant-factor increase over VOPS, covering common AA validation reads such as signer sets and replay counters.

---

## The Merkle Branch Escape Hatch

For use cases reading state outside VOPS+4, the transaction includes a merkle branch proving the state items it reads.

| Property | Today (MPT) | After binary tree |
|---|---|---|
| Branch size per item | 4-8 kB | 1-2 kB |
| Items typically proved | 1-2 | 1-2 |

Status-quo and AA-VOPS-friendly transactions pay nothing extra.

---

## Resolving the Trilemma

The ["choose 2 of 3" trilemma](/vops-compatibility#the-frames-focil-vops-trilemma) (Frames + FOCIL + VOPS) resolves under this strategy:

| Transaction class | Restrictive? | FOCIL? | VOPS+4? | Extra cost |
|---|---|---|---|---|
| Status-quo accounts | Yes | Yes | Yes | None |
| AA wallets reading 4 own slots | Yes | Yes | Yes | None |
| AA wallets reading > 4 own slots | Yes | Yes | Yes (witness) | 1-2 branches |
| Canonical paymaster (ETH-funded) | Yes | Yes | Yes | None |
| Non-canonical, low volume | Yes (1 pending) | Yes | Yes | None |
| Non-canonical, high volume | No (expansive) | Opt-in | N/A | Expansive tier |
| Public ERC-20 sponsor | Yes (1 pending) | Yes | Yes | Sponsor accepts frontrunning risk |
| Trustless ERC-20 balance-checking sponsor | No (expansive/private) | Opt-in | Yes | Expansive tier or private mempool |
| Privacy protocol | No (expansive) | Opt-in | Yes (witness) | Branches + expansive |

Frames + FOCIL + VOPS coexist for the majority of traffic. Edge cases pay per-tx cost or move to the expansive tier.

---

<span id="why-frame-transactions-dont-need-relayers"></span>

## Why Frame Transactions Don't Need Relayers

Anything a relayer does for EIP-4337 can be expressed as an onchain contract under EIP-8141: **privacy rebroadcasters** repackage canonical-mempool transactions with witness branches, and **ERC-20 gas fronting** uses public or expansive-tier sponsors. EIP-4337 + EIP-7702 need relayers because validation does not run in-protocol. Whether onchain substitutes match bundlers' operational properties is open.

The [Svalbard interop AA breakout](https://hackmd.io/@nixorokish/svalbard-aa-breakout) (Apr 27) made "no relayers for core functionality" a primary goal ([details](/feedback-evolution#svalbard-interop-aa-breakout)). This underpins the [Developer Tooling bull case](/developer-tooling#bull-case-native-aa-with-powerful-defaults): wallet adoption reduces to "implement a new transaction type."

---

## Open Questions

### Mempool Health and Censorship Resistance

Nodes that cannot validate frame transactions cannot propagate them or enforce FOCIL inclusion lists covering them. The restrictive tier is validatable by minimal nodes, and FOCIL nodes default to it; whether that suffices depends on FOCIL adoption, itself contested for Hegotá.

### Verification Budget

Research argues 100k is too low for privacy: mmjahanara [measured](https://ethresear.ch/t/eip-8141-and-minimum-required-validation-budget-for-privacy-applications/25889) 211,828-351,828 gas for pool spends, and Nethermind's [privacy pool on frames](https://ethresear.ch/t/a-privacy-pool-on-frame-transactions-what-works-and-the-case-that-does-not-yet/26223) needs 679,322 gas per withdrawal. Nethermind's [DoS benchmark](https://ethresear.ch/t/how-large-can-eip-8141s-validation-budget-be-a-mempool-dos-benchmark/26224) found 300k viable, and open PR #12644 would raise the cap to that, with Besu's support and nerolation's conditional agreement; nerolation's #12617 would stop counting calldata so PQ signature size alone cannot exceed it. Toni prefers keeping 100k because validation also sits on the builder and FOCIL path. Devnets run 500k. PR #12301 (a floor rather than a cap) stalled over the need for a peer-capability signal.

### Per-Sender Concurrency

The spec keeps one pending transaction per sender. soispoke's [MATCHA](https://ethresear.ch/t/mempool-account-transaction-capacity-from-historical-activity-matcha/25949) proposes mempool width earned from finalized gas, which Nethermind has partially implemented; EIP-8250's keyed-nonce concurrency (#12039) is idle.

### Canonical Paymaster Adoption

The restrictive tier relies on a canonical paymaster recognized by runtime code match. Open PR #12041 would pin an assembled runtime and code hash but has had no author review since July; attempts to admit paymasters by an egress property (#12328) or reorg-depth delay (#12330) closed because neither is node-decidable.

### Replacement and Payer Exposure

PR #12007 merged Jul 28. Pending alternatives share `(sender, nonce)` identity and replacements independently pass admission. Since PR #12414 (Oct 22) reservations, aggregate payer exposure, and replacement bumps are all measured in `max_fee`, the upper bound of `max_cost` at any base fee. Eviction prioritizes invalid transactions, then nearest expiry, then lowest priority fee. Open PR #12321 would reorder admission so cheap checks precede simulation.

### Untracked Validation Dependencies

Code adoption creates new dependencies. EIP-8298 `SETCODEFROM` received 8141 mempool rules treating code that can call it as mutable (#12427). nezu511 (post #179) showed EIP-8151 makes `ecrecover` read the recovered address's code, which affects the canonical paymaster; Nethermind implemented tracking, and EIP-8151 PR #12653 (merged Nov 16) makes recovered signers tracked dependencies with a consent-split pending cap. Open PR #12670 points EIP-8141's rules at it, though ACDE #249 flagged EIP-8151 itself as high-risk.

### FOCIL Validity Profiles

EIP-8369 merged Sep 1 and is PFI for Hegotá. Profile 1 checks ordinary validity at end of payload; Profile 2 replays a bounded validation prefix at a builder-claimed position with its own storage rules, and claimed-index transport remains an activation prerequisite. Marchhill's open #12394 and #12396 would move binding Profile 2 budgets, omission claims, and replay into EIP-7805. EIP-8361 (PR #12075) separately proposes mempool-layer STARK proofs of validation-prefix validity.

### Encrypted Mempool Compatibility

Encrypted mempools (like [LUCID/EIP-8184](https://eips.ethereum.org/EIPS/eip-8184)) hide contents before inclusion, so nodes cannot run DoS checks; the proposed answer routes them through the expansive tier and [onchain rebroadcasters](#why-frame-transactions-dont-need-relayers). See also [PQ Roadmap → Stage 4](/pq-roadmap#4-encrypted-mempools).

### Transaction Propagation Fragility

The restrictive tier's guarantee rests on every client implementing the same policy; if clients drift, propagation shrinks to the intersection. Mitigations are reference implementations and conformance tests, and Breakout #8 planned mempool-validation reference tests after devnets showed receipt and RPC inconsistencies.

### Privacy Pools and the Three Gates {#privacy-pools-three-gates}

Nero_eth's [Three Gates to Privacy](https://ethresear.ch/t/frame-transactions-and-the-three-gates-to-privacy/24666) (Apr 16) argues shielded-pool withdrawals fail three gates by default:

| Gate | What it checks | Why privacy withdrawals fail |
|---|---|---|
| **Public mempool** | VERIFY ≤ 100k gas, reads bounded to `tx.sender` storage, banned opcodes | Groth16 pairing check ~250k gas exceeds cap; nullifier slots live in the pool contract, not `tx.sender` |
| **FOCIL enforcement** | Per-tx 100k cap and per-IL 250k budget | Cumulative budget fits ~2 frame transactions; append-loop builder compliance imposes quadratic overhead |
| **VOPS / AA-VOPS node validation** | Nodes carry only balance/nonce (VOPS) or a few slots per account (AA-VOPS) | Nullifier lookups are hash-keyed slots in an external contract; no fixed N suffices |

Frames already remove relayer trust: invalid proofs revert in `VERIFY` before gas is charged. The gates block inclusion, not payment. The post proposes a canonical-pool exemption, a ~400k VERIFY cap, validation-index FOCIL enforcement, a 1M per-list budget, and relaxed nullifier reads; EIP-8369's Profile 2 and PR #12644 move the middle three forward.

EIP-8272 covers a narrower part: transactions declare recent application roots in a canonical `recent_root_verify` frame (PR #12281, merged Sep 4), so validation reads verified roots instead of mutable pool storage. This helps recent-root availability and bounded eviction; it does not solve nullifier reads, proof cost, or the FOCIL budget. See [VOPS Compatibility → Status](/vops-compatibility#status).

---

## Summary

- **Two-tier mempool**: Restrictive (in spec, common case) and Expansive (draft ERC-8421, opt-in, privacy and complex validation).
- **VOPS extension** (proposed): nonce, balance, code, first 4 slots per account.
- **Merkle branch escape hatch** (proposed): 4-8 kB today, 1-2 kB after binary tree.
- **Trilemma**: Frames + FOCIL + VOPS coexist for most traffic. Edge cases pay per-tx cost or use the expansive tier.
- **Relayer reduction** (proposed claim): privacy rebroadcasters and trustless ERC-20 sponsors are onchain contracts on the expansive tier; public ERC-20 sponsors propagate in the restrictive tier but carry frontrunning and `ASSERT`-rollback risk.
- **Open questions**: verification budget (100k cap vs the proposed 300k), per-sender concurrency (MATCHA), canonical paymaster adoption, untracked code dependencies (EIP-8151/EIP-8298), FOCIL profiles, encrypted mempool routing, propagation fragility, and the [three gates](#privacy-pools-three-gates).

---

## Read Next

- [VOPS Compatibility](/vops-compatibility) — the state-side view of the same trilemma, with plain-English definitions of VOPS, FOCIL, and validation state.
- [Current Spec → Mempool Policy](/current-spec#mempool-policy) — the restrictive tier as it appears in the spec itself.
- [PQ Roadmap](/pq-roadmap) — how the mempool strategy interacts with encrypted mempools and the longer PQ arc.
