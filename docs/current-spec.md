# What EIP-8141 Can Do Today and How It Works

---

## About this page

This is the primary reference for what EIP-8141 does today and how a frame transaction actually flows through the protocol. It's for readers who want the mechanism in detail: what a transaction looks like on the wire, what the EVM does with it, and what the mempool will and won't propagate.

Background assumed: comfortable reading an EIP, know what ECDSA and EOAs are. No prior exposure to ERC-4337, EIP-7702, or FOCIL needed; those are introduced where they come up.

## Transaction Lifecycle

A frame transaction arrives at a node and goes through four conceptual stages:

1. **Admission**. The node checks whether the transaction matches a shape the public mempool will propagate. The mempool only admits transactions whose *validation prefix* (the opening frames up to the point a payer is approved) fits one of four recognized patterns, stays under a gas cap, and reads only predictable state. If it doesn't fit, the transaction is still consensus-valid on-chain but has to reach a block builder through a private channel.
2. **Validation**. The protocol first runs any leading `PROOF` frames, which establish cryptographic claims such as "this secp256k1 or leanSPHINCS key signed this transaction." Then the validation frames prove "this transaction is authorized and someone is paying for it" by checking those claims and calling the `APPROVE` opcode; expiry-verifier frames are the special timestamp-check exception. This is where policy checks and paymaster logic live.
3. **Execution**. Once a sender has been approved and a payer has been approved, the protocol runs the remaining frames as normal EVM calls. These are the frames that actually do what the user wanted: a token transfer, a swap, a contract deployment. Multiple execution frames can be grouped into an atomic batch so they all-or-none revert together.
4. **Settlement**. After the last frame runs, the protocol computes gas used, refunds the payer, and writes per-frame receipt entries. The transaction receipt records which address paid, which frames succeeded, and the logs each frame produced.

The rest of this page is the mechanical detail behind these four stages.

## Core Concept

EIP-8141 introduces **Frame Transactions**, a new transaction type (`0x06`) where a transaction consists of multiple **frames**, each with a purpose (verify identity, execute calls, deploy contracts). The protocol uses frame modes to reason about what each frame does, enabling safe mempool relay and flexible user-defined validation.

EIP-8141 is **Scheduled for Inclusion (SFI)** in the Hegotá upgrade (PR #12251, merged Aug 27 after ACDE #244). After a December post-quantum rescope, ACDE #251 (Dec 17) locked Hegotá as a minimal PQ fork: frames plus EIP-7851 and EIP-8151 (both moved to SFI that day) on the execution layer, with FOCIL and twenty other candidates declined. The Eisblume interop (Dec 15-17) set the hegota-devnet-1 shape (Dec 21), and a spec freeze is targeted for the Dec 29 ACDE; its pending spec changes are tracked in [Merged Changes](/merged-changes#active-open-prs).

A key insight for understanding the current spec: **EIP-8141 is two specs in one**.

- The **execution model** says "validation and payment are programmable": any account code can verify any signature scheme and approve any payer, with arbitrary logic.
- The **mempool model** says "that programmability is only publicly relayable when it fits a small set of validation-prefix shapes and state-dependency rules."

The execution model defines what is *possible*; the mempool model defines what is *propagatable*. A frame transaction that doesn't match the mempool rules is still valid on-chain; it just can't be gossiped through the public p2p network and must reach a block builder through private channels.

## Transaction Structure

```
[chain_id, nonce_keys, nonce, sender, frames, fees, blob_versioned_hashes]

frames = [[mode, flags, target, limits, value, data], ...]
limits = [execution, state]
fees = [max_fee, max_priority_fee_per_gas]
```

- `sender`: the 20-byte address of the account originating the transaction
- `nonce_keys` is reserved and must be empty (PR #12852, merged Dec 7), so the encoding and signature hash stay stable if EIP-8250 keyed nonces activate later; `tx.chain_id` must equal the chain's ID before anything else runs
- Each frame has a `mode`, a `flags` field (approval scope + atomic batch), a `target` address (or null for sender), independent execution and state-gas limits, a `value` field (ETH to transfer in the top-level frame call, non-zero only in `SENDER` frames), and arbitrary data
- There is no outer `signatures` list any more: signatures and other proofs travel in leading `PROOF` frames (PR #12714, merged Dec 5)
- Up to 64 frames per transaction
- `fees` is `[max_fee, max_priority_fee_per_gas]` (PR #12414, merged Oct 22): `max_fee` is one wei budget covering all execution, state, and blob gas, adapted from EIP-7999, and replaces the former `max_fee_per_gas` and `max_fee_per_blob_gas`. `max_fee` must fit in 256 bits. Blob hashes must be 32-byte KZG versioned hashes.
- `tx.nonce` must be below `2**64 - 1`, matching EIP-2681 (PR #12603, merged Nov 1).

### Proof Frames

A `PROOF` frame (mode `3`) proves a **claim** with the verifier at its `target`. Proof frames must form a contiguous prefix of the frame list, with `flags = 0`, `value = 0`, and `limits.state = 0`; the frame is charged its full `limits.execution`. Its data is:

```
data  = claim || proof
claim = k (1 byte) || m (1 byte) || key (k bytes) || msg (m bytes)   # 32 <= k, m <= 64
```

The `key` cannot be all zero. A `msg` of exactly 32 or 40 zero bytes stands for the 32- or 40-byte signature hash, so a signer can sign the transaction it is in. The `proof` (a signature, a STARK, or empty) is never readable by other frames. Any failing claim makes the transaction invalid, and every proof frame runs before any other frame, so every claim in a valid transaction holds.

Verifiers come in two kinds:

| Verifier | Address | Gas | Key | Proof |
|---|---|---|---|---|
| `SECP256K1_VERIFIER` | `0x81a1` (provisional) | 3,000 | 20-byte address, left-padded to 32 | 65-byte `v \|\| r \|\| s`, low-`s`, `v` in `{0, 1}` |
| `LEANSPHINCS_VERIFIER` | `0x81a3` (provisional) | 21,200 | 36-byte public key | 5,646-byte hash-based signature |
| Any contract | its address | its own execution | verifier-defined | verifier-defined, run in a **pure context** |

Protocol verifiers are claim-only reserved addresses evaluated natively, not precompiles. A contract verifier runs in a pure context: no state, environment, or transaction reads, no calls except to stateless precompiles, and its own access sets (always cold). The claim holds if the call succeeds.

The redesign (PR #12714, merged Dec 5, by lightclient) back-ported EIP-8288's claim-mode idea into EIP-8141: the `ARBITRARY` scheme became "any contract verifier", the old `SECP256K1` scheme became `SECP256K1_VERIFIER`, and leanSPHINCS was added so frames "ship with a good PQ signature scheme from day 1". PR #12912 (Dec 11) removed the short-lived P-256 verifier and moved leanSPHINCS to the ethereum/lean-sphincs parameters; passkeys now need a contract verifier calling the `P256VERIFY` precompile. PR #12931 (Dec 17) made claims variable-length and the signing hash 40 bytes. Open drafts propose ML-DSA-44 (#12902) and SLH-DSA (#12945) protocol verifiers, and #12932 would move leanSPHINCS to 40-byte keys and messages.

### Introspection

`SIGPARAM` and `SIGDATACOPY` were removed. Validation code now asks whether a claim was proven: `HASCLAIM (0xb4)` takes `(verifier, offset, length)`, compares a 66 to 130-byte memory slice holding `k || m || key || msg` against the transaction's resolved claims, and pushes 1 if one matches. The answer depends only on the set of claims, not their order or proofs. To check a signature over the transaction, code writes `TXPARAM(0x08)` (the 32-byte signature hash) and, for 40-byte messages, `TXPARAM(0x10)` (its last 32 bytes) into the claim.

PR #12469 (merged Oct 9) named every introspection parameter. PR #12414 removed `TXPARAM` `0x05` and `0x06`; PR #12714 removed `0x0B` (signature count) and moved `TXPARAM_STATE_GAS_LEFT` from `0x0C` to `0x0B`. Undefined parameters halt.

Frame-data access has explicit stack order: `FRAMEDATALOAD` pops `offset` from the top and `frameIndex` next; `FRAMEDATACOPY` pops `memOffset`, `dataOffset`, `length`, then `frameIndex`. PR #11938 (merged Jul 17) pinned these previously implicit operand orders for client interoperability.

## Frame Modes

| Mode | Name | Behavior |
|---|---|---|
| 0 | `DEFAULT` | Called from `ENTRY_POINT`. Used for deployment or post-op tasks. |
| 1 | `VERIFY` | Read-only (STATICCALL semantics). Approval-bearing validation shapes must call `APPROVE`; expiry-verifier frames are the timestamp-check exception. Used for authentication & payment authorization. |
| 2 | `SENDER` | Called from `tx.sender`. Requires prior `sender_approved`. Executes user's intended operations. |
| 3 | `PROOF` | Called from `ENTRY_POINT`. Proves a claim with the verifier at `target`; contract verifiers run in a pure context. Must precede every other frame. |

These are the only valid modes in EIP-8141 itself. PR #12453 (merged Oct 7) replaced the numeric bound with set membership; an EIP that extends frame transactions adds its own value to the set. When `PROOF` took mode 3, sibling assignments shifted: `ASSERT = 4` (EIP-7906 outcome assertions) and `DEP_VERIFY = 5` (EIP-8288). EIP-8209's `COMMIT = 5` / `REVEAL = 6` now collide with EIP-8288; open PR #12869 would move them to 6 and 7. There is no central registry.

**Flags (separate field, introduced by PR #11521):**
- Bits 0-1: Approval scope constraint (limits which `APPROVE` scope can be used), valid on `DEFAULT`, `VERIFY`, and `SENDER`; proof frames carry no flags
- Bit 2: Atomic batch flag, valid only on `DEFAULT` and `SENDER`. A flagged frame must be followed by another non-`VERIFY` frame, so no `VERIFY` frame can be inside or terminate a batch. Every frame belonging to a batch, including its unflagged terminating frame, must have approval-scope bits set to zero.

## The APPROVE Mechanism

`APPROVE (0xaa)` is the central innovation. It's an opcode that:
1. Terminates the current frame successfully (like `RETURN`)
2. Updates transaction-scoped approval variables

**Stack**: `[offset, length, scope]` (with double-approval prevention: once a scope bit is set, it cannot be set again)

**Scopes**:
- `0x1`: Approve payment — increments the sender nonce, collects the transaction's maximum cost, and sets `payer` to the resolved target
- `0x2`: Approve execution — sets `sender_approved = true` (only valid when `frame.target == tx.sender`)
- `0x3`: Approve both execution and payment

**Security**: Only the resolved frame target can call `APPROVE` (`ADDRESS == resolved_target` check). `APPROVE` exceptional-halts outside frame-transaction execution. The requested scope must be non-zero and must fit the frame's allowed scope bits. `sender_approved` must be true before payment-only approval can set the payer. A failed precondition reverts only the current EVM call frame, not the whole 8141 frame (PR #12212, merged Aug 20).

**Journaling**: `payer` and `sender_approved` are journaled like state. If a call that executed `APPROVE` later reverts, the approval context rolls back with the nonce increment and `max_cost` collection (PR #12458, merged Oct 8). Before this fix a reverted nested approval could leave `payer` set, refunding ETH that was never collected.

**Gas**: `APPROVE` has no execution-gas base cost beyond memory expansion for its return-data region, matching `RETURN`. Its once-per-transaction nonce, payer, and maximum-cost effects are covered by the transaction intrinsic cost (PR #12003, merged Jul 23). If incrementing the nonce creates `tx.sender`, the approving frame must also cover `120 * 1,530 = 183,600` state gas.

## Execution Flow

For each frame transaction:

1. Check `tx.chain_id == CHAINID`, `tx.nonce == state[tx.sender].nonce`, and `max_fee >= required_max_fee` (the fee budget below)
2. Initialize `sender_approved = false`, `payer = None`
3. For each frame, compute `resolved_target`: if `frame.target` is null, use `tx.sender`; otherwise use `frame.target`
4. Charge the resolved target's EIP-2929 warm/cold account access from the frame's execution budget at frame entry, before the value balance check and dispatch (PR #12211, merged Aug 20). If the budget cannot cover it, the frame halts exceptionally. An active precompile target is then called as an ordinary call would call it (PR #12157); a codeless target runs default code
5. Execute each frame sequentially with independent `limits.execution` and `limits.state` pools and `CALLVALUE = frame.value` at the top-level call (which is `0` except in `SENDER` frames):
   - **DEFAULT mode**: caller = `ENTRY_POINT`, execute as regular call to `resolved_target`
   - **VERIFY mode**: caller = `ENTRY_POINT`, execute as STATICCALL to `resolved_target`; approval-bearing validation frames must call `APPROVE`
   - **SENDER mode**: requires `sender_approved == true`, caller = `tx.sender`, target = `resolved_target`. If caller lacks balance for `frame.value`, the frame reverts (ordinary CALL value-transfer semantics).
   - **PROOF mode**: caller = `ENTRY_POINT`; a protocol verifier is evaluated natively, any other contract runs in the pure context with calldata `resolved_claim || proof`; failure makes the transaction invalid
6. After all frames: verify `payer != None`, apply the transaction-level storage refund and calldata floor to the execution dimension, add net state gas, charge the payer for final `gas_used` plus any blob base fee, and return `payer_refund`

**Validation prefix and execution body** (PR #12471, merged Oct 9): the validation prefix is the frames up to and including the first frame after whose execution `payer` is set; the remaining frames are the execution body. A frame that sets `payer` and then reverts does not end the prefix, the prefix never ends inside an atomic batch, and a transaction in which no frame sets `payer` is invalid. The boundary changes no processing; it exists so the mempool rules and sibling EIPs such as EIP-7906 can refer to it.

Execution approval is transaction-wide. Once `sender_approved` is set, every later `SENDER` frame is authorized, not only the frame the validator inspected. Custom validation must therefore commit to the complete later frame list or constrain every later `SENDER` frame before calling `APPROVE` (PR #11939, merged Jul 17).

## EOA Default Code

When `frame.target` has no code, the protocol applies built-in "default code" behavior:

**VERIFY mode:**
1. Resolve the frame target (`null` means `tx.sender`). Execution approval is only valid for the sender.
2. Read the approval scope from the flags: `allowed_scope = frame.flags & 3`. If `allowed_scope == 0` or `frame.data` is non-empty, revert.
3. Require that the transaction proves the claim `(SECP256K1_VERIFIER, leftpad32(resolved_target), compute_sig_hash(tx))`, meaning a leading proof frame to `0x81a1` whose key is the EOA's address and whose `msg` is 32 zero bytes.
4. Call `APPROVE(allowed_scope)`.

A codeless sender and a distinct codeless EOA sponsor each add their own secp256k1 proof frame; the old signature-index rule (index `0` for execution, `1` for payment-only) is gone because claims are matched by key, not position.

Default code has no execution gas of its own; its only execution charge is the frame-entry access charge (100 gas for the pre-warmed sender, 2,600 for a cold sponsor on first touch). A default-code `VERIFY` frame whose execution budget cannot cover that charge invalidates the transaction (PR #12211).

Signature placement moved twice: PR #11481 (May 22) pulled signatures out of `frame.data` into an outer `signatures` list, and PR #12714 (Dec 5) replaced that list with proof frames. Codeless EOAs still authenticate only with secp256k1; accounts that need passkeys, leanSPHINCS, or other schemes use deployed code that checks `HASCLAIM`. A `PROOF` frame that targets a codeless account reverts, since an account without code is not a verifier.

**Set-delegate (PR #12853, merged Dec 10):** a `SENDER` frame to `tx.sender` whose data is `0xca5eb5e1 || delegate` (24 bytes) runs the set-delegate operation, provided the transaction proves the sender's secp256k1 claim. Default code charges 9,000 execution gas and 35,190 state gas and, at the end of the frame, writes `0xef0101 || delegate`, the EIP-7851 marker that delegates the account to `delegate` and permanently disables its ECDSA key. This is how an EOA migrates to a post-quantum wallet in a single frame transaction, and it is why EIP-8141 now requires EIP-7851.

**Other SENDER and DEFAULT frames:** PR #11621 (merged May 11) changed default code so that `SENDER` and `DEFAULT` frames no longer revert. The previous behavior (revert unconditionally on both modes, plus an RLP-call-batch decoder removed by PR #11577 on Apr 29) blocked simple native ETH transfers to a fresh EOA via a frame transaction. After the merge, a `SENDER` or `DEFAULT` frame whose `resolved_target` has no code completes the value transfer and returns with empty data.

This means **any EOA can use frame transactions today**, no smart contract deployment needed.

## Atomic Batching

Consecutive frames with bit 2 of `flags` set form an atomic batch. The batch is the maximal contiguous run of flagged frames terminated by a frame without the flag:

```
Frame 0: (atomic flag set)   ─┐
Frame 1: (flag not set)      ─┘ Batch 1
Frame 2: (atomic flag set)   ─┐
Frame 3: (atomic flag set)   ─│ Batch 2
Frame 4: (flag not set)      ─┘
```

Only `DEFAULT` and `SENDER` frames may participate. PR #11652 (merged May 12) originally opened batching to every mode; PRs #11955 and #11987 (merged Jul 21) moved the VERIFY exclusion into consensus-validity rules. PR #12109 (merged Aug 14) then statically prohibited approval-scope flags on every batch member, including the terminating frame, so a batch cannot call `APPROVE` or roll back payer, nonce, or execution-approval context. If any frame in a batch reverts, state and logs are restored to before the batch started, state-gas receipt mutations are reversed, and remaining frames in the batch are skipped. Skipped frames record receipt status `0x2`; PR #11953 (merged Jul 17) corrected the earlier draft value `0x3`.

## Gas Accounting

PR #12062 (merged Aug 13) replaced each frame's single gas limit with explicit `[execution, state]` budgets. Execution gas meters computation, data, and access; state gas meters durable state growth under EIP-8037. The pools cannot borrow from each other or from another frame. `GAS` reports only execution gas; `TXPARAM(0x0B)` reports current-frame state gas left, while `FRAMEPARAM(0x09-0x0b)` exposes declared state gas and completed-frame execution/state usage.

```python
frame_tx_intrinsic_gas = (
    12_000
    + 475 * len(tx.frames)
    + frame_data_cost          # claim bytes weighted; proof bytes priced by length
    + value_transfer_cost
)

standard_gas_limit = (
    frame_tx_intrinsic_gas
    + sum(frame.limits.execution for frame in tx.frames)
    + sum(frame.limits.state for frame in tx.frames)
)

max_gas = max(
    standard_gas_limit,
    calldata_floor_gas + sum(frame.limits.state for frame in tx.frames),
)
```

The intrinsic cost fell from 15,000 to 12,000. A non-zero value transfer to a non-sender target adds the 6,000-gas EIP-2780 value cost. The intrinsic cost plus all declared execution budgets, and the calldata floor independently, must fit EIP-7825's `TX_MAX_GAS_LIMIT = 16,777,216`; state budgets are bounded by block state-gas capacity instead. Signature verification is no longer an intrinsic charge: each proof frame pays its verifier from its own `limits.execution` (475 per frame plus 100 warm access plus 3,000 for secp256k1 or 21,200 for leanSPHINCS; a contract verifier is charged cold). Proof bytes are priced uniformly by length because only their length is signed.

The calldata floor follows EIP-7976 and, since PR #12559 (merged Dec 10), covers the whole encoded frame: `calldata_floor_gas = 12,000 + 64 * sum(len(rlp(frame)))`. Per-frame and value costs moved off the floor side. The change closed a frame-stuffing path in which empty frames reached about 12 gas per byte, roughly five times the intended bytes per block; blob hashes were left to EIP-8131.

State-gas charges are attributed to the frame that created the state. If a later frame clears a slot created earlier in the transaction, the refill reduces the owning earlier frame's receipt and refunds the payer without becoming spendable by the later frame. Reverts journal both state and these receipt mutations.

Storage refunds follow EIP-3529 at transaction scope. The EIP-7976 calldata floor applies to the execution component, and net state gas is then added:

```python
gas_used_before_refund = standard_gas_limit - tx_unused_gas
applied_refund = min(refund_counter, gas_used_before_refund // 5)
gas_used_after_refund = gas_used_before_refund - applied_refund

tx_state_gas = sum(receipt.gas_used.state for receipt in frame_receipts)
tx_execution_gas = max(gas_used_after_refund - tx_state_gas, calldata_floor_gas)
gas_used = tx_execution_gas + tx_state_gas
```

The payer funds a single `max_fee` budget (PR #12414, merged Oct 22, after no objection at ACDE #248):

```python
blob_gas = len(blob_versioned_hashes) * GAS_PER_BLOB
required_max_fee = max_gas * base_fee_per_gas + blob_gas * blob_base_fee
assert max_fee >= required_max_fee  # checked before any frame runs
max_priority_fee = min(max_priority_fee_per_gas * max_gas, max_fee - required_max_fee)
max_cost = required_max_fee + max_priority_fee  # collected on payment approval

base_fee_paid = gas_used * base_fee_per_gas + blob_gas * blob_base_fee  # burned
priority_fee_paid = min(max_priority_fee_per_gas * gas_used, max_cost - base_fee_paid)
payer_refund = max_cost - base_fee_paid - priority_fee_paid
```

Payment approval collects `max_cost` from the payer before execution; settlement burns the base fee, pays the tip to the coinbase, and returns `payer_refund`. Unused budget can back the tip, which is capped per gas used. `GASPRICE` returns `base_fee_per_gas + max_priority_fee // max_gas`, the same in every frame and a lower bound on what the payer pays per gas (PR #12569, merged Oct 22). Blocks reserve execution and state capacity separately. Per-frame receipts exclude intrinsic execution gas and transaction-level refund/floor adjustments, so their sum generally differs from transaction-level `gas_used`.

Block accounting follows EIP-7778 (PR #12226, merged Aug 24): the block's execution dimension counts gas before the storage refund, `block_execution_gas = max(gas_used_before_refund - tx_state_gas, calldata_floor_gas)`, while the payer still pays the post-refund `gas_used`. If EIP-3298 activates alongside, its PR #12455 removes the refund cap from frame settlement as well.

## Blob Support

Frame transactions may carry blobs. Each hash must be a KZG versioned hash; blob-carrying transactions follow EIP-4844 inclusion, blob-gas, and `BLOBHASH` rules, while using the EIP-7594 pooled-transaction sidecar wrapper.

The payer covers `blob_gas * blob_base_fee` from the same `max_fee` budget; there is no separate per-blob-gas cap after PR #12414, the blob charge is burned, and blob fees are not refunded based on frame outcomes. Because blobs are optional, the same transaction type supports ordinary calls and gas-sponsored data posting (PR #11985, merged Jul 23).

## Receipt and Network Encoding

The consensus receipt payload is `[cumulative_gas_used, payer, [frame_receipt, ...]]`, with each frame receipt encoded as `[status, [execution_gas_used, state_gas_used], logs]`. The fork's `Receipts` message mirrors this nested data. A later state-gas refill may reduce an earlier frame's final state usage. PR #12008 (merged Jul 28) defines transaction logs as the concatenation of frame-receipt logs in frame order; logs from an unrolled atomic batch are empty. PR #12061 (merged Aug 14) clarifies that the receipt carries no transaction-level status, so interfaces derive one from the frame statuses.

Blob-carrying frame transactions use the EIP-7594 sidecar wrapper in `PooledTransactions`; block-body responses contain the plain transaction payload. Blobless frame transactions use the plain payload everywhere.

## Canonical Signature Hash

```python
def compute_sig_hash_40(tx):
    elided = deepcopy(tx)
    for frame in elided.frames:
        if frame.mode == PROOF:
            claim, proof = split_claim(frame.data)
            frame.data = [claim, len(proof)]   # commit to the claim and proof length only
    return keccak40(bytes([FRAME_TX_TYPE]) + rlp(elided))   # first 40 bytes of the Keccak-256 sponge

compute_sig_hash = lambda tx: compute_sig_hash_40(tx)[:32]   # equals keccak256 of the same preimage
```

The transaction-type prefix aligns EIP-8141 with the EIP-2718 typed-transaction convention and prevents cross-type signature replay (PR #11544, merged Apr 22). Frame metadata and data, every proof frame's claim, `nonce_keys`, a SENDER frame's `value`, and an expiry-verifier deadline are all covered.

Proof bytes are never signed. A signature cannot commit to its own bytes, and since a claim is signed while its verifier is pure and fully charged, swapping one valid proof for another changes nothing observable. PR #12714 briefly offered a `PROOF_COMMIT_FLAG` to sign proof digests; PR #12848 (Dec 7) removed it two days later because a contract verifier can pin its own proof when it matters. Committing to each proof's length keeps the payer's charge fixed by the hash, the padding-grief fix first adopted for the signatures list in PR #12502.

PR #12931 (merged Dec 17) widened the hash to 40 bytes for the new leanSPHINCS parameters, targeting 160-bit classical collision resistance; the 32-byte hash is its prefix, `TXPARAM(0x08)` returns it, and `TXPARAM(0x10)` returns bytes 8 to 40. Open PR #12954 would switch to SHAKE256 with a 320-bit output, as reviewers and the interop decision log asked for.

**Transaction hash**: since PR #12714 the identifying hash used by RPC, receipts, and gossip is `keccak(0x06 || rlp([sig_hash, witness_hash]))`, where `witness_hash` hashes the proofs in frame order. Replacing a proof changes it, so open PR #12882 proposes a proof-free transaction hash; full segregated witnesses were deferred to a follow-up EIP and an aggregation devnet.

## Expiry Verifier Frame

A `VERIFY` frame whose `frame.target` equals `EXPIRY_VERIFIER` (`0x81413f0cF12e9b6a49B1D0439E081c577D57FfFf`) is an **expiry verifier frame**. It calls the canonical runtime code at that address; the calldata is interpreted as an 8-byte big-endian unix-seconds deadline, and the call reverts unless `block.timestamp <= expiry_timestamp`.

PR #12387 (merged Oct 6) changed how the verifier exists: instead of being installed at fork activation at `address(0x8141)`, it is an ordinary contract deployed by a keyless (Nick's-method) pre-EIP-155 transaction, so the address is identical on every chain and the fork changes no state. The PR body says it "is not special in any way beyond the public mempool recognizing it." EIP-8250's `NONCE_MANAGER` and EIP-8272's recent-root contract adopted the same deployment pattern on Oct 8.

Constraints:
- `frame.flags == 0`
- `frame.value == 0`
- `frame.limits.state == 0`
- `len(frame.data) == EXPIRY_DATA_LENGTH` (`8`)
- At most one expiry-verifier frame per transaction
- The frame succeeds without calling `APPROVE`; public-mempool validation shapes (`self_verify`, `only_verify`, and `pay`) are the approval-bearing frames. PR #11662 relaxed the previously-uniform "every VERIFY frame must call APPROVE" rule to "if the frame reverts, the transaction is invalid".

Mempool admission: if present, an expiry-verifier frame may only be the first frame in the frame list for public propagation. Nodes MUST drop a transaction from the public mempool whose expiry is less than the node's current view of `block.timestamp` at any point. The `TIMESTAMP` opcode is permitted only in an expiry-verifier frame executing the canonical runtime code. Clients may omit explicit EVM execution and perform the deadline check natively when the externally observable result is identical, but its validation work still counts against `MAX_VERIFY_GAS`.

Validation-prefix shape matching treats expiry-verifier frames as transparent: `[expiry_verify, self_verify]` is recognized as `[self_verify]` for admission-rule purposes.

## Mempool Policy

The policy below is the **restrictive tier** of a [two-tier mempool architecture](/mempool-strategy). It is what clients ship first and what FOCIL nodes default to. An expansive tier (ERC-7562 / paymaster-extended) is intended to develop in parallel for use cases that exceed the restrictive policy (privacy protocols, multi-account paymasters).

The public mempool recognizes four validation prefixes:

**Self Relay:**
```
[self_verify]                    # basic
[deploy] → [self_verify]        # with account deployment
```

**Canonical Paymaster:**
```
[only_verify] → [pay]                    # basic
[deploy] → [only_verify] → [pay]        # with account deployment
```

The validation prefix is the consensus term defined under Execution Flow (PR #12471). Rules enforced during the validation prefix:
- Must match one of the four prefixes above
- Any number of `proof` frames may precede the recognized prefix, and protocol-verifier claims are checked statelessly before any state read
- Sum of execution budgets of the validation prefix, including its proof frames, <= `MAX_VERIFY_GAS` (100,000), and sum of validation-prefix state budgets <= `MAX_VERIFY_STATE_GAS` (500,000). Raising the cap to 300,000 (#12644) is on hold while Hegotá is downscoped
- A proof frame's verifier must be a protocol verifier or an existing, non-delegated contract
- `self_verify`, `only_verify`, and `pay` frame flags must match the scope of the `APPROVE` call; no frame in the validation prefix may set the atomic-batch flag
- No `VERIFY` frame may appear after the validation prefix
- Banned environmental opcodes include `TIMESTAMP`, `BLOCKHASH`, fee fields, and `SLOTNUM`. PR #12066 (merged Aug 11) banned `SLOTNUM` because it changes between simulation and inclusion. `ORIGIN`, `TLOAD`, `TSTORE`, and `BLOBHASH` are permitted because their results are frame- or transaction-determined (PR #12167, merged Aug 18). `CREATE`, `CREATE2`, and `SETDELEGATE` remain limited to the first `deploy` frame, and EIP-7851's `SETSELFDELEGATE` is banned in the prefix (PR #12853). The spec still names EIP-7819's `SETDELEGATE` even though that EIP was Declined for Inclusion in Hegotá on Sep 14
- No state writes, except inside the first `deploy` frame for `CREATE`/`CREATE2`/`SETDELEGATE` operations that install code at `tx.sender`, or `SSTORE`s to `tx.sender`'s storage
- No storage reads outside `tx.sender`
- No calls to non-existent contracts or EIP-7702 delegations (except deploy-frame default-code behavior at `tx.sender`)
- Deploy-frame target may be any contract, provided its execution satisfies the trace rules above. EIP-7997 is the canonical-but-non-mandatory factory; cross-chain-stable factory addresses are typically acquired through it (PR #11567)

When every validation-prefix frame has protocol-defined semantics (default code, the canonical expiry verifier, or the canonical paymaster), nodes may evaluate those semantics directly instead of executing EVM code. Direct evaluation must enforce the same execution/state-gas and paymaster rules and track the sender, payer, expiry-code/deadline, and timestamp dependencies for revalidation (PR #12001, merged Jul 23).

**Canonical paymaster**: recognized against normative runtime templates (PR #12931) and authorizes sponsorship with `HASCLAIM(SECP256K1_VERIFIER, …)` over the signature hash instead of `ecrecover`; uses reserved balance accounting. The canonical paymaster handles ETH-funded sponsorship only (the paymaster covers gas from its own ETH balance, with no token-level repayment flow). ERC-20 gas repayment is a separate non-canonical paymaster design space: a public-mempool sponsor can inspect signature metadata and the next SENDER frame while accepting sponsee frontrunning risk; a fully trustless onchain balance-checking variant exceeds the restrictive tier and routes privately or through an expansive tier. See [Mempool Strategy → ERC-20 gas repayment](/mempool-strategy#erc20-paymaster-patterns).
```python
available = balance(paymaster) - reserved_pending_cost - pending_withdrawal_amount
# a transaction is admitted if available >= max_fee, then reserved_pending_cost += max_fee
```

**Non-canonical paymaster**: limited to 1 pending tx per paymaster in the mempool.

**Replacement and exposure**: PR #12007 (merged Jul 28) identifies pending transactions by `(sender, nonce)`. A replacement must independently pass admission and raise both `max_fee` and `max_priority_fee_per_gas` by the node's configured increment, conventionally 10%; blob replacements may face the blob pool's larger increment on `max_fee`. Since PR #12414, the canonical paymaster's reservation, non-canonical balance checks, and per-payer exposure are all measured in `max_fee`, the upper bound of `max_cost` at any base fee. Payer reservations move atomically if the payer changes. Every payer, including a codeless EOA sponsor, has aggregate maximum-cost exposure bounded by its balance. Nodes evict invalid transactions first, then the nearest expiry, then the lowest effective priority fee.

**Producer re-execution bound**: a transaction pays nothing until a frame approves payment, so a block producer SHOULD bound unpaid re-execution of a validation prefix that never approves, and MAY evict it after a bounded number of consecutive failed build attempts (PR #12213, merged Sep 29). This is local policy; the bound should tolerate transient failures such as a payer funded earlier in the same block.

**Transaction origination**: EIP-3607's restriction (which forbids transactions whose `tx.sender` has non-empty, non-delegation code) does not apply to frame transactions. `SENDER` frames intentionally originate calls where `tx.sender` is a contract account, so the carve-out is required for native AA. Validation logic for non-frame transaction types is unchanged: a regular transaction is only valid if the sender account's code is empty or a valid delegation indicator (PR #11272, merged May 5).

## Practical Use Cases

### 1. Simple EOA Transaction (gas self-paid)

| Frame | Mode | Target | Data |
|---|---|---|---|
| 0 | PROOF | `SECP256K1_VERIFIER` | Claim (sender address, zero `msg` = signature hash) + 65-byte signature |
| 1 | VERIFY | sender | Empty |
| 2 | SENDER | target | call data |

Frame 0 proves the sender's secp256k1 signature; default code in frame 1 checks that claim and calls `APPROVE(0x3)`. Frame 2 executes.

**1b. EOA to post-quantum wallet**: add a `SENDER` frame to the sender with `0xca5eb5e1 || delegate` after the proof and VERIFY frames. Default code writes the EIP-7851 delegation marker, and later frames, and every later transaction, run the wallet code, which can check a leanSPHINCS proof frame instead of secp256k1.

### 2. Gas Sponsorship (ETH-funded, canonical paymaster)

| Frame | Mode | Target | Data |
|---|---|---|---|
| 0-1 | PROOF | verifiers | Sender's and paymaster owner's signature claims |
| 2 | VERIFY | sender | Approve execution |
| 3 | VERIFY | canonical paymaster | Approve payment |
| 4 | SENDER | target | User's call |
| 5 | DEFAULT | canonical paymaster | Post-op (settle gas refund) |

The canonical paymaster pays gas in ETH; the user pays nothing.

### 3. Atomic Approve + Swap

| Frame | Mode | Atomic | Target | Data |
|---|---|---|---|---|
| 0 | PROOF | - | verifier | Sender's signature claim |
| 1 | VERIFY | - | sender | Approve |
| 2 | SENDER | set | ERC-20 | approve(DEX, amount) |
| 3 | SENDER | not set | DEX | swap(...) |

If the swap reverts, the ERC-20 approval is also reverted.

### 4. Account Deployment + First Transaction

| Frame | Mode | Target | Data |
|---|---|---|---|
| 0 | PROOF | verifier | Owner key's signature claim |
| 1 | DEFAULT | deployer | initcode + salt |
| 2 | VERIFY | sender | Check the claim, approve |
| 3 | SENDER | target | User's call |

Proof frames always come first; frame 1 deploys the account and frames 2-3 validate and execute.

<span id="5-eoa-paying-gas-in-erc-20s"></span>

### 5. EOA Paying Gas in ERC-20s

| Frame | Mode | Target | Data |
|---|---|---|---|
| 0 | PROOF | `SECP256K1_VERIFIER` | Sender's signature claim |
| 1 | VERIFY | sender | Empty; default code checks the claim |
| 2 | VERIFY | sponsor | Sponsor data; checks claims and the next ERC-20 transfer |
| 3 | SENDER | ERC-20 | transfer(sponsor, fees) |
| 4 | SENDER | target | User's call |
| 5 | DEFAULT | sponsor | Optional post-op refund/conversion |

The sponsor pays ETH gas; frame 3 repays the sponsor in ERC-20 tokens.

> **Mempool note**: in the current public-mempool shape, the sponsor does not check the user's ERC-20 balance onchain during validation. It checks the frame structure and any sponsor authorization data, then accepts the risk that the sponsee may zero the ERC-20 balance before inclusion. A fully trustless onchain balance-checking paymaster remains consensus-valid, but it exceeds the restrictive tier because it reads external token storage.

## Key Design Properties

- **No authorization list**: Unlike EIP-7702, doesn't rely on ECDSA for delegation. Compatible with PQ crypto, with a hash-based leanSPHINCS verifier available from day one.
- **No access list**: Future optimizations covered by block-level access lists (EIP-7928).
- **Per-frame `value` field**: SENDER frames may transfer ETH natively via `frame.value` (added by PR #11534, Apr 16). `VERIFY` and `DEFAULT` frames must set `value = 0`, preserving `STATICCALL`-like behavior in `VERIFY` and keeping `ENTRY_POINT` free from funding transfers.
- **ORIGIN returns frame caller**: Changed from traditional tx.origin behavior (precedent set by EIP-7702).
- **Transient storage cleared between frames**: TSTORE/TLOAD state doesn't persist across frames.
- **Warm/cold state shared across frames**: Gas accounting for storage access is shared. PR #12113 pins the initial warm addresses to `tx.sender`, coinbase, and active precompiles, and storage keys start cold. Each frame pays its resolved target's access at entry (PR #12211), which is also how the payer becomes warm.
- **Requires**: EIP-1559, EIP-2718, EIP-2780, EIP-3529, EIP-3607, EIP-4844, EIP-7594, EIP-7702, EIP-7708, EIP-7778, EIP-7825, EIP-7851, EIP-7976, and EIP-8037. The August two-dimensional-gas merge added the state-gas, value-pricing, transfer-log, and execution-cap dependencies; EIP-7778 arrived Aug 24, EIP-7976 replaced EIP-7623 on Sep 29, and EIP-7851 joined Dec 10 for the default-code set-delegate operation, even though the Hegotá meta-EIP still lists EIP-7851 as declined. EIP-7997 remains optional.

## Related Proposals

| Proposal | Relationship |
|---|---|
| ERC-4337 | 8141 is the native protocol successor, removing the bundler intermediary |
| EIP-7702 | Complementary; 7702 accounts can also use frame transactions, but a 7702-delegated account cannot run default code (gap identified by DanielVF); open #12938 proposes a flag to let it. EIP-7851's `0xef0101` marker is a separate, ECDSA-disabling delegation |
| ERC-7562 | 8141's mempool rules are inspired by but simpler than 7562 (no staking/reputation) |
| EIP-8175 | Competing alternative: flat capabilities + programmable fee_auth, 4 new opcodes |
| EIP-8130 + EIP-8430 | Coinbase/Base's alternative, split on Oct 8 into sibling standards: EIP-8430 (merged Nov 23) is a fixed-cost secp256k1 transaction type (`0x79`) with call phases, sponsorship, and 2D nonces, and EIP-8130 "Keystore Accounts" is an actor and authenticator registry that plugs into it. The Keystore also names EIP-8141 frame accounts as a consumer. Base lists EIP-8430 for its Everest upgrade. See [EIP-8130 + EIP-8430](/eip-8130) |
| EIP-7997 | Canonical deterministic factory predeploy; recommended for cross-chain-stable factory addresses but no longer a hard dependency after PR #11567 (merged Apr 30) |
| EIP-7392 | Signature registry; interoperability PR #11455 was closed without merge on Apr 23 |
| EIP-8250 | Keyed-nonces sibling EIP, Declined for Inclusion in Hegotá at ACDE #251 (Dec 17). EIP-8141 now reserves an empty `nonce_keys` field (PR #12852) so the envelope and signature hash stay stable if keyed nonces activate later; open #12855 rebuilds EIP-8250 on that field. Earlier changes priced first use as state gas (#12279), added block-access-list entries (#12457), single-use keys (#12511), and a Nick's-method `NONCE_MANAGER` (#12440) |
| EIP-8266 | Expiring-nonces sibling EIP (PR #11692 merged May 22, co-authored by nerolation and lightclient); second EIP in the compose-by-requires AA stack, with `requires` including both EIP-8141 and EIP-8250. Sentinel-mode (`tx.nonce == 2**64 - 1`) plus a `NONCE_RING` system contract; complements PR #11662's per-tx `EXPIRY_VERIFIER` frame by scoping nonces themselves to time windows |
| EIP-8272 | Recent-roots sibling EIP, Declined for Inclusion in Hegotá at ACDE #251. Since PR #12281 a canonical `recent_root_verify` VERIFY frame checks declared roots; open #12822 would place it after the proof frames |
| EIP-8288 | In-mempool signature and proof aggregation (merged Sep 9). Its dependency mode moved to `DEP_VERIFY = 5` when `PROOF` took 3, and #12549 (merged Nov 24) moved the aggregate proof into the execution payload. EIP-8141 back-ported its claim idea as proof frames, but 8288's scheme id is not a verifier address and its 32-byte key cannot hold a 36-byte leanSPHINCS key; open #12787 would aggregate leanSPHINCS proof frames directly. Not in Hegotá; a quick follow-up fork is planned |
| EIP-8397 | Frame Authenticator Signatures (leekt, merged Oct 14): added an `AUTHENTICATOR (0x3)` scheme to the signatures list. The list's replacement by proof frames, where any contract can be a verifier, has overtaken its mechanism |
| EIP-7906 | Transaction Assertions (Declined for Hegotá at ACDE #251): an `ASSERT` frame mode, now `4` after `PROOF` took 3, plus `TXTRACE (0xb6)` and `EVENTDATACOPY (0xb7)` for onchain outcome checks; a failed assertion rolls the execution body back to the end of the validation prefix |
| EIP-8369 | VOPS Profiles for FOCIL Eligibility (merged Sep 1, still PFI): its premise weakened when FOCIL was declined for Hegotá on Dec 11 |
| EIP-8209 | Commit-Reveal Transaction Frames (forshtat, shahafn): `COMMIT = 5` and `REVEAL = 6` now collide with EIP-8288's mode 5; open #12869 would move them to 6 and 7. Not proposed for Hegotá |
| EIP-7851 | Code-Controlled EOA Delegation (`SETSELFDELEGATE`, opcode `0xA7`): the account-migration primitive chosen for the PQ fork over EIP-8298 `SETCODEFROM`. EIP-8141 requires it since PR #12853 for the default-code set-delegate operation. ACDE #251 moved it from declined straight to SFI, and open #12947 allows it in initcode |
| EIP-8151 | Account Code Restricted `ecRecover` (SFI since ACDE #251): stops `ecRecover` from honoring keys of accounts that adopted code, with its mempool rules in PR #12653 and gas lowered in #12854. Ansgar flagged app-layer breakage for `ecRecover`-only flows; open #12960 adds a wallet migration note and #12965 proposes a `VOUCH` instruction for its vouch slot |
| EIP-8298 | `SETCODEFROM`: the October migration path, superseded by EIP-7851 and Declined for Hegotá at ACDE #251; open #12905 drops its conditionals from EIP-8141 |
| Extra protocol verifiers (PFI) | ML-DSA-44 (#12902, Marchhill), EIP-8562 SLH-DSA (#12945, lightclient and Ansgar Dietrichs), and P-384/P-521 (#12955, lightclient) add NIST verifiers for HSM-held keys. ACDE #251 put them at PFI, default out, with a final decision due before the Dec 29 freeze |
| EIP-8563 | `KECCAKF1600 (0x21)` (kevaundray, #12961): exposes the Keccak permutation so SHAKE-based schemes such as SLH-DSA can be verified in EVM code without enshrining parameter sets. Vitalik's alternative to native verifiers at ACDE #251, default-in for Hegotá but not yet SFI |
| ERC-8286 | First application-layer standard built on EIP-8141, merged as ERC PR #1794 on Jul 28. It defines how ERC-7579 modular accounts apply a validator module's returned approval mode through `APPROVE` during a VERIFY frame; ERC PR #2008 (Sep 13) adds declared protocol or contract execution routes |
| ERC-7902 | Wallet capabilities rewritten for EIP-8141 (ERC PR #2091, merged Oct 20): EIP-5792 capabilities for paymaster frames, keyed nonces, expiry, recent roots, atomic frame batches, and `ASSERT` frames |
| ERC-8403 / ERC-8421 (pending) | Account Authority Lifecycle (AnkushinDaniil) standardizes key add/rotate/revoke with a normative EIP-8141 binding; Frame Transaction Alternative Mempools (Yoav Weiss and the ERC-4337 team) defines a stake-and-reputation alternative mempool for frame transactions |
| ERC-8339 (pending) | Receiver-Attested Transfers (muhammadaus): a DEFAULT guard frame in an atomic batch reverts unless the following SENDER frame is exactly the transfer the receiver consented to |
| EIP-8455 / EIP-8504 | `RESERVOIR (0x4d)` reads a frame's `state_gas_left` (merged Nov 23). Draft EIP-8504, now "Proof frames for leanSPHINCS signatures", was an alternative to PR #12714 and has not been updated since it merged |

## Key Takeaway

A frame transaction is a sequence of purpose-labeled sub-calls. The protocol runs validation frames first, refuses to proceed unless approval-bearing validation frames call `APPROVE`, then runs execution frames. Default code makes EOAs first-class users without deployment. The mempool only propagates transactions whose validation prefix fits a constrained shape, which is what lets a stateless node safely accept them.

## Read Next

- [EOA Support](/eoa-support) — what existing codeless accounts get for free, and how default code replaces EIP-7702 delegation for common cases.
- [Feedback Evolution](/feedback-evolution) — how the spec got to its current shape through thirty-one phases of community review.
- [Mempool Strategy](/mempool-strategy) — why the validation prefix is the way it is, and how the two-tier mempool handles everything that doesn't fit.
- [Competing Standards](/competing-standards) — how EIP-8141 compares to EIP-8130, EIP-8175, EIP-8202, and the sibling proposals.
