# Post-Quantum Roadmap

---

## TL;DR

EIP-8141 does not solve post-quantum security for Ethereum. It is the **first step** in a long roadmap requiring multiple coordinated protocol upgrades before Ethereum accounts are truly quantum-safe. The roadmap spans seven stages: decoupling accounts from ECDSA, PQ precompiles, ephemeral key rotation, encrypted mempools, complete secp256k1 revocability, native PQ transactions, and private L1 settlement.

The [Ethereum L1 Strawmap](https://strawmap.org/) identifies post-quantum L1 as one of five "north stars," targeting "centuries-long cryptographic security via hash-based schemes" through seven forks by end of 2029. The urgency is real: [Google's Q-Day research](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) estimates elliptic curve cryptography could be broken with fewer than 500,000 physical qubits in minutes, with 2029 as the projected timeline. Each stage builds on the previous one; skipping stages creates gaps a quantum adversary could exploit.

EIP-8141 is the foundational primitive that makes the rest possible. Without account decoupling from ECDSA, none of the subsequent stages have a protocol surface to build on.

---

## 1. Foundation: Decoupling Accounts from ECDSA

**Status**: EIP-8141 (Draft), **Scheduled for Inclusion** in the [Hegotá fork](https://strawmap.org/) via [PR #12251](https://github.com/ethereum/EIPs/pull/12251) (merged Aug 27, 2026, after ACDE #244) and confirmed as its headliner at ACDE #245. Vitalik's case at ACDE #244 was explicitly PQ: frames support hash-based signatures without new precompiles and leave room for STARK mempool aggregation. After Devcon, core devs agreed PQ urgency is high, and an option to drop frames and enshrine PQ directly drew no support at ACDE #249 (Nov 19). A Dec 2 post-quantum advisory and a reported classical attack on elliptic curves (ACDE #250, Dec 3) then cut Hegotá to a minimal PQ fork, and ACDE #251 (Dec 17) locked it: frames plus EIP-7851 and EIP-8151 (both SFI) on the execution layer, with FOCIL and twenty other EIPs declined. A spec freeze is targeted for Dec 29, and fork timing discussed ranges from an April to a mid-2027 mainnet.

Today every Ethereum account is bound to a secp256k1 key pair. Shor's algorithm can recover the private key from an exposed public key in polynomial time. EIP-8141 breaks this coupling: [VERIFY frames](/current-spec#frame-modes) let any account code define its own authorization, and leading [`PROOF` frames](/current-spec#proof-frames) prove signature claims with native verifiers (secp256k1 and, from day one, hash-based leanSPHINCS) or any contract verifier. [EOA default code](/eoa-support) gives existing codeless EOAs secp256k1 frame authentication without deploying a smart contract, and its set-delegate operation lets them move to a post-quantum wallet in one transaction.

The frame architecture is deliberately generic, providing foundational primitives (VERIFY frames, APPROVE, per-frame gas) without prescribing which PQ scheme to use. This gives the ecosystem time to research PQ curves before committing.

**Delivers**: the protocol surface for PQ migration, a native post-quantum signature verifier, and a one-transaction migration path. **Does not deliver**: quantum safety for accounts that never migrate. Default code still signs with secp256k1, and the ECDSA key remains the master key until the account runs set-delegate (EIP-7851) or another revocation.

---

> **⎯ Where EIP-8141 ends, the roadmap begins ⎯**
>
> Stage 1 above is what EIP-8141 itself delivers and is what the rest of this site documents. Stages 2 through 7 below are **future research**: separate EIPs, separate forks, separate open questions. EIP-8141 is a prerequisite for each of them but does not implement any of them. If you are reading this page for what ships in Hegotá, stop at Stage 1; the rest is the direction of travel.

---

## 2. PQ-Ready Precompiles and Opcodes

**Status**: native leanSPHINCS verifier in EIP-8141 (Dec 5); EIP-8288 aggregation merged but deferred to a follow-up fork (Izar); ML-DSA-44, SLH-DSA (EIP-8562), and P-384/P-521 verifiers PFI, default out; EIP-8563 `KECCAKF1600` default-in; EIP-8355 ML-DSA precompiles declined

PQ signature schemes are expensive. Falcon-512 costs over 1M gas in the EVM; Dilithium and SPHINCS+ are similarly costly. Dedicated precompiles are needed, following the path P256 took via [RIP-7212](https://github.com/ethereum/RIPs/blob/master/RIPS/rip-7212.md) (~3,450 gas).

- [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051): gas reductions for Dilithium
- [EIP-8052](https://eips.ethereum.org/EIPS/eip-8052): gas reductions for Falcon

EIP-8141 decouples PQ scheme selection from the transaction format. Since PR #12714 (merged Dec 5), signatures travel in `PROOF` frames that prove claims with a verifier: protocol verifiers are evaluated natively, and any contract can be a verifier in a pure, state-free context. Proof bytes are never readable by other frames or signed, which keeps them aggregatable, a property the May signatures list (#11481) was designed for and proof frames inherit. Validation code checks claims with `HASCLAIM`. The native `LEANSPHINCS_VERIFIER` (PR #12912) takes a 36-byte key and a 5,646-byte signature for 21,200 gas; after the security target rose to 160 bits at ACDT #107 (Dec 14), PR #12931 widened the signing hash to 40 bytes and open #12932 would move to 40-byte keys and 6,772-byte signatures at 23,500 gas. Keccak-256 was adopted for all hash-based PQ cryptography (ACDC #192).

EIP-8288 (PR [#11772](https://github.com/ethereum/EIPs/pull/11772), vbuterin and Thomas Coratger) merged Sep 9 and was renamed "In-mempool signature and proof aggregation". It adds a non-executed `DEP_VERIFY_FRAME_MODE` (now mode `4`) declaring `(scheme, data_hash, verification_key_hash)` dependencies and a block-header `recursive_stark` that aggregates every dependency in the block into one recursive STARK. `LEANSPHINCS_SCHEME = 0x10` costs 3,000 gas; `LEANSTARK_SCHEME = 0x11` is reserved until its digest is defined (#12417), so only hash-based leanSPHINCS dependencies are usable today. b-wagn's recursive-soundness concern was deferred to the STARK data type and listed as a trust assumption; a mode-1 wrapper binding gap found by chugarchugarr was closed by #12436. Since #12549 (merged Nov 24) the aggregate proof travels in the execution payload with hashes in the header, and EIP-8512 adds the eth/74 messages to fetch it. EIP-8141's proof frames back-port its claim idea, and open #12787 would aggregate leanSPHINCS proof frames directly. Aggregation is not in Hegotá; Vitalik's tentative plan is a quick follow-up fork, so a leanSPHINCS transaction costs roughly 200,000-300,000 gas until then.

ACDE #247 (Oct 8) declined EIP-8355's ML-DSA precompiles over lattice concerns, and Ansgar said in December that ML-DSA acceleration will intentionally not ship on L1; open drafts nevertheless propose ML-DSA-44 (#12902), SLH-DSA (EIP-8562, #12945), and P-384/P-521 (#12955) protocol verifiers for HSM-held keys. At ACDE #251 Circle asked for ML-DSA-65 and SLH-DSA-192, since HSMs cannot run leanSPHINCS. Vitalik called native verifiers band-aids before EIP-8288 and backed a `KECCAKF1600` opcode (EIP-8563) so SHAKE-based schemes verify in EVM code at any parameter set; the verifiers went to PFI, default out, and the opcode default-in. hegota-devnet-0 measurements showed SLH-DSA and stateful hash-based contract verifiers cannot fit the 100,000-gas public-mempool cap, so only native verifiers propagate publicly today. The PQTS breakout's Daisugi testnet added native frame transactions in v0.2 and targets EIP-8288 aggregation next, and AnkushinDaniil's [ERC-8403 post](https://ethresear.ch/t/erc-8403-an-account-as-one-hash-and-post-quantum-keys/26147) sketches leanSPHINCS keys as account-authority leaves whose signatures go to the block proof.

November's four competing leanSPHINCS designs (a signature-list scheme, an `ARBITRARY` witness, EIP-8504 dependency frames, and EIP-8288 aggregation) resolved at ACDT #105 (Nov 30) in favor of the PROOF frame.

**Delivers**: practical gas costs for PQ verification, and (via EIP-8288 once scheduled) the recursive-STARK block-level aggregator that makes per-tx PQ signatures economically viable at scale. **Does not deliver**: mempool-level key protection or legacy key revocation.

**Address derivation gap**: [EIP-8215 Hash-Committed Account](https://github.com/ethereum/EIPs/pull/11480) is a complementary open proposal for new accounts whose addresses derive from a Merkle root of spending conditions rather than a public key. Its own framing is that EIP-8141 upgrades validation for existing accounts, while HCA lets new accounts be born without a public-key-derived address. It does not replace EIP-8141's transaction model; it fills a different PQ gap.

---

## 3. Ephemeral Key Pairs

**Status**: Research ([ethresear.ch](https://ethresear.ch/t/achieving-quantum-safety-through-ephemeral-key-pairs-and-account-abstraction/24273), March 2026)

Even with PQ precompiles, the public key is exposed in the mempool between broadcast and inclusion. A quantum adversary could recover the private key and frontrun.

Ephemeral key pairs (proposed by mvicari) make every signing key single-use: each transaction rotates the authorized signer to a fresh address, permanently retiring the previous key. An EOA that has never transacted is quantum-safe because its public key is hidden behind a hash. Ephemeral keys ensure each key is used exactly once.

Under EIP-8141, this is expressible natively: VERIFY frames check the current signer, SENDER frames rotate to the next one, key derivation follows BIP-44 paths. Gas overhead is ~136k per ERC-20 transfer in the PoC (~100k above baseline), reducible by stage 2 precompiles.

**Delivers**: quantum safety against mempool-level key extraction. **Does not deliver**: protection against builders/proposers who see plaintext transactions.

---

<span id="4-encrypted-mempools"></span>

## 4. Encrypted Mempools

**Status**: EIP-8184 (Draft, March 2026)

Ephemeral keys shrink the exposure window but do not eliminate it. EIP-8184 (LUCID) closes this gap with **sealed transactions** that propagate encrypted, revealed only after ordering is finalized:

1. User broadcasts a sealed transaction: signed ticket (for charging) + ciphertext envelope
2. Includers propagate via FOCIL inclusion lists
3. Builders commit to bundles via hashes before seeing plaintext
4. Key publishers release decryption keys after block commitment
5. Decrypted transactions execute against the prior block state

EIP-8184 is PQ-forward-compatible: its `signature_id` field is extensible beyond the current `EC_DSA_TYPE`, and it describes an explicit EIP-8141 integration path where sealed transactions appear inside frame transactions. It requires [EIP-7805 (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805). See also [Mempool Strategy → Encrypted Mempool Compatibility](/mempool-strategy#encrypted-mempool-compatibility).

**Delivers**: complete concealment of signatures and public keys until after ordering. **Does not deliver**: revocation of the legacy secp256k1 key.

---

## 5. Complete secp256k1 Revocability

**Status**: [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) chosen as the migration path (PQ-EL Breakout #1, Dec 8), required by EIP-8141, and SFI since ACDE #251 (Dec 17); [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) SFI the same day; [EIP-8298](https://eips.ethereum.org/EIPS/eip-8298) declined for Hegotá; [EIP-8164](https://github.com/prestwich/EIPs/blob/48a93b9a83d8cb3d78a983e4f9f60460651574ab/EIPS/eip-8164.md) Draft.

As long as the original secp256k1 key retains authority, the account has a quantum-vulnerable surface. Complete revocability means permanently removing the ECDSA key as an authorized signer: legacy transaction types must be rejected for the account, deployed `ecRecover`-based contracts (such as ERC-2612 `permit`) must stop honoring the key, and recovery for lost PQ keys must exist.

The Hegotá path pairs two EIPs with frames:

- [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851) (`SETSELFDELEGATE`, opcode `0xA7`) writes the `0xef0101` marker that delegates an account to wallet code and permanently disables its ECDSA key. EIP-8141's default code exposes it as a set-delegate operation (PR #12853, merged Dec 10): one frame transaction signed with the old key installs a post-quantum wallet and retires the key.
- [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151) (Account Code Restricted `ecRecover`) returns empty output when the recovered address has code other than a 7702 delegation, so `permit`-style contracts stop honoring retired keys. Its December "vouch" escape hatch (#12862) lets a contract re-approve its own signatures through transient storage, after an analysis found about 1,000 non-upgradeable multisigs that could otherwise lock; open #12949 (a `VOUCH` precompile) and #12965 (a `VOUCH` instruction) would replace it because transient storage clears between frames. ACDE #251 flagged `ecRecover`-only flows (permit, multisig owners, stealth-address sweeps) as the likeliest app breakage, and #12960 adds a wallet migration note.

PQ-EL Breakout #1 (Dec 8) chose EIP-7851 over EIP-8298 `SETCODEFROM` because of SETCODEFROM's "unknown unknowns"; open #12905 drops the 8298 conditionals from EIP-8141, and the SETCODEFROM-based PRs #12505 and #12506 are being superseded. [EIP-8425](https://eips.ethereum.org/EIPS/eip-8425), retitled "secp256k1 Retirement and Account Recovery", now uses EIP-7851 for migration and recovery and was aligned with proof frames (#12847). A wallet working group (EF, Ethlabs, MetaMask, Offchain Labs) is building a canonical leanSPHINCS verifier and post-quantum account, and ERC-8543 lets accounts pre-commit to a post-quantum recovery key.

[EIP-8164](https://github.com/prestwich/EIPs/blob/48a93b9a83d8cb3d78a983e4f9f60460651574ab/EIPS/eip-8164.md) (Native Key Delegation) remains a parallel track: its Ed25519 accounts run no code, so they cannot originate frame transactions.

**Delivers**: a scheduled-fork path to retire ECDSA authority for any EOA in one frame transaction. **Does not deliver**: recovery for lost PQ keys, protocol-wide ECDSA removal, or a composable EIP-8164 path.

---

## 6. Native Post-Quantum Transactions

**Status**: [Strawmap](https://strawmap.org/) target (end of 2029)

With all building blocks in place, Ethereum ships native PQ transactions as a protocol feature. The strawmap envisions **leanXMSS** for signatures and **STARK-based compression** via **leanVM**:

- **Fork I** (~H1 2027): Validator PQ key registration
- **Fork J** (~H2 2027): Gas efficiency for PQ signatures
- **Fork L** (~H2 2028): State compression via ZK proofs
- **Later forks**: Full PQ consensus

In practice: frame transactions with PQ precompile VERIFY frames, restrictive-tier mempool validation, ephemeral key rotation, encrypted propagation, and revoked ECDSA keys. EIP-8141 provides the transaction format this composes into, without requiring a new tx type for each capability.

---

## 7. Long-Term: Private L1 Settlement

**Status**: Research direction

The PQ roadmap converges with **native privacy via shielded transfers**, another strawmap north star. A fully private L1 combines PQ authentication, encrypted propagation, shielded transfers (concealed amounts/parties), and ZK state proofs.

Proposals pointing in this direction: [EIP-8224](/eip-8224) (fflonk ZK proofs for shielded gas funding), the [expansive mempool tier](/mempool-strategy#expansive-mempool-what-develops-in-parallel) for privacy protocols, and the [merkle branch escape hatch](/mempool-strategy#the-merkle-branch-escape-hatch) for witness data. EIP-8141's frame architecture provides the protocol surface that PQ verification, encrypted propagation, and shielded transfers all build on.

The [three-gates analysis](/mempool-strategy#privacy-pools-three-gates) identifies what must change for shielded-pool withdrawals to reach a block through public infrastructure rather than a private relayer: canonical-pool code-hash exemption, raised VERIFY caps (~400k per tx, 1M per inclusion list), and validation-index FOCIL enforcement.

---

## Roadmap Summary

| Stage | Component | Status | Depends on |
|---|---|---|---|
| 1 | Account decoupling from ECDSA | EIP-8141 (Draft, SFI; core of Hegotá's minimal PQ fork) | - |
| 2 | PQ verifiers and aggregation | Native leanSPHINCS verifier in EIP-8141; EIP-8288 aggregation deferred to Izar; extra verifiers PFI; `KECCAKF1600` default-in | Stage 1 |
| 3 | Ephemeral key rotation | Research ([ethresear.ch](https://ethresear.ch/t/achieving-quantum-safety-through-ephemeral-key-pairs-and-account-abstraction/24273)) | Stages 1, 2 |
| 4 | Encrypted mempools | EIP-8184 (Draft) | Stage 1 |
| 5 | Complete secp256k1 revocability | EIP-7851 set-delegate + EIP-8151 (both SFI for Hegotá); EIP-8164 Draft and parallel | Stages 1-4 |
| 6 | Native PQ transactions | [Strawmap](https://strawmap.org/) target (end of 2029) | Stages 1-5 |
| 7 | Private L1 settlement | Research direction | Stages 1-6 |

**EIP-8141 is necessary but not sufficient.** It builds the foundational first step by decoupling account authentication from ECDSA and providing the generic transaction primitives that all subsequent PQ work builds on. A long sequence of protocol upgrades, precompiles, and eventually full ECDSA deprecation must follow before Ethereum is truly post-quantum safe. This roadmap is measured in years, not months.

---

## Read Next

- [Current Spec → EOA Default Code](/current-spec#eoa-default-code) — where Stage 1 actually lives, in spec terms.
- [Mempool Strategy](/mempool-strategy) — how encrypted mempools (Stage 4) interact with the two-tier design.
- [Competing Standards](/competing-standards) — which alternatives are also PQ-ready, and which are not.

---

*Sources: [EIP-8141 Spec](https://eips.ethereum.org/EIPS/eip-8141), [EIP-8184 (LUCID)](https://eips.ethereum.org/EIPS/eip-8184), [Ephemeral Key Pairs (ethresear.ch)](https://ethresear.ch/t/achieving-quantum-safety-through-ephemeral-key-pairs-and-account-abstraction/24273), [Ethereum L1 Strawmap](https://strawmap.org/), [Post-Quantum Ethereum](https://pq.ethereum.org/), [Google Q-Day Timeline](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/), [EIP-8051](https://eips.ethereum.org/EIPS/eip-8051), [EIP-8052](https://eips.ethereum.org/EIPS/eip-8052), [EIP-7851](https://eips.ethereum.org/EIPS/eip-7851), [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151), [EIP-8164](https://github.com/prestwich/EIPs/blob/48a93b9a83d8cb3d78a983e4f9f60460651574ab/EIPS/eip-8164.md)*
