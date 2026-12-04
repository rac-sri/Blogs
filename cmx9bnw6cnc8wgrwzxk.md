---
title: "Post-Quantum Migration for Custodians and Exchanges: What to Do in 2027, and What Not to Do Yet"
datePublished: Fri Dec 04 2026 10:00:00 GMT+0000 (Coordinated Universal Time)
cuid: cmx9bnw6cnc8wgrwzxk
slug: post-quantum-migration-for-custodians-and-exchanges
tags: post-quantum, cryptography, custody, blockchain

---

If you run a custodian, an exchange or a wallet infrastructure business, the post-quantum question is no longer whether to act; it is what to do first, and what to leave alone. My short answer: start the inventory now, fix the things that are exposed to "harvest now, decrypt later" today, design for crypto-agility, and be very careful about deploying immature post-quantum signature schemes into production signing paths before the chains you settle on support them.

This piece is written for CTOs, CISOs and heads of custody. It sets out precisely what a cryptographically relevant quantum computer (CRQC) would break, where that cryptography sits inside a typical digital-asset business, what the standards bodies and the major chains have actually committed to, and a phased plan that holds up whether Q-day arrives in 2032 or 2040.

The right posture is prepared urgency, not alarm.

## 1. The threat, precisely

A CRQC threatens public-key cryptography, not cryptography in general. Getting this distinction right is the difference between a focused migration and an expensive panic.

**What breaks.** Shor's algorithm solves integer factorisation and discrete logarithms in polynomial time. That takes out RSA, finite-field Diffie–Hellman, and every elliptic-curve scheme in common use: ECDSA and Schnorr over secp256k1 (Bitcoin, Ethereum and most EVM chains), EdDSA over Curve25519 (Solana, Aptos, Sui and many custody systems), ECDH key agreement in TLS, and BLS signatures over pairing-friendly curves used in proof-of-stake consensus. Given a public key, a CRQC recovers the private key.

**What mostly survives.** Grover's algorithm gives at best a quadratic speedup against symmetric ciphers and hash functions, and that speedup parallelises badly and carries enormous error-correction overhead. AES-256, SHA-256, SHA-3 and Keccak-256 remain sound in practice. Proof-of-work mining, Merkle trees and hash-based commitments are not the problem.

**How close is it?** The resource estimates have fallen sharply. In March 2026, a Google Quantum AI team with Justin Drake (Ethereum Foundation) and Dan Boneh (Stanford) compiled Shor circuits for 256-bit ECDLP needing fewer than 1,200 logical qubits and about 90 million Toffoli gates, or about 1,450 logical qubits and 70 million Toffoli gates. On a superconducting machine with 10⁻³ physical error rates, they estimate those circuits run in minutes on fewer than 500,000 physical qubits — roughly a 20-fold reduction on earlier estimates. Today's largest machines are still orders of magnitude short of that, and nobody can give you a reliable Q-day date. But the trend line only goes one way.

**Two threat models, two timelines.** It helps to separate them:

* **Confidentiality ("harvest now, decrypt later").** An adversary records encrypted traffic or backups today and decrypts them once a CRQC exists. This affects TLS sessions, encrypted key backups, client data and internal messaging. The risk is already live, because the recording is happening now.
* **Authenticity (signature forgery).** A CRQC lets an attacker derive a private key from a public key and sign as you. This only matters once the machine exists, but on a blockchain the public key is often already public. Bitcoin outputs that are P2PK, Taproot or reused addresses expose the public key on-chain; Ethereum externally owned accounts expose it with their first transaction. Those keys can be harvested now and attacked later.

The Google paper adds a sharper point: a fast-clock CRQC could enable "on-spend" attacks, recovering the key from a transaction sitting in the public mempool and racing it with a forged spend. Once that is plausible, even hiding public keys until spend time stops being enough.

## 2. Where a custodian's cryptography actually lives

Most teams think of quantum risk as an on-chain problem. In practice, a custodian or exchange depends on public-key cryptography at every layer, and some of it is exposed today.

![Every layer of a custody stack carries quantum-vulnerable cryptography. Client and API layer: key exchange exposed to harvest-now-decrypt-later today, signatures forgeable at Q-day. Internal services: key exchange HNDL now, certificates forgeable at Q-day. Policy and approvals: signatures forgeable at Q-day, hash-chained audit logs not affected. Key management: backups HNDL now, MPC signing forgeable at Q-day. On-chain: exposed public keys harvestable now, signatures forgeable at Q-day.](https://raw.githubusercontent.com/rac-sri/Blogs/main/images/post-quantum-custody-stack.png)

Two things stand out. First, the layers you fully control — TLS, internal PKI, key backups — carry the risk that is live now, and they are also the easiest to fix. Second, the on-chain layer is the one you cannot fix alone: you can stop creating new exposure, but the signature scheme changes only when the chain changes.

## 3. What the standards say now

The algorithms are no longer the open question; deployment is. Here is where the standards actually stand at the end of 2026.

| Standard | Scheme | Use | Status |
| --- | --- | --- | --- |
| FIPS 203 | ML-KEM (Kyber) | Key encapsulation | Final, August 2024 |
| FIPS 204 | ML-DSA (Dilithium) | Signatures, the general-purpose default | Final, August 2024 |
| FIPS 205 | SLH-DSA (SPHINCS+) | Stateless hash-based signatures, conservative assumptions | Final, August 2024 |
| FIPS 206 (draft) | FN-DSA (Falcon) | Compact lattice signatures | Draft submitted for approval August 2025; final expected late 2026 or early 2027 |
| SP 800-208 | LMS, XMSS | Stateful hash-based signatures, firmware signing | Final; state management makes them unsuitable for general transaction signing |
| — | HQC | Backup KEM on different maths (codes) | Selected March 2025; standard in progress |

**Deprecation timelines.** NIST IR 8547 (finalized in October 2026) deprecates all quantum-vulnerable public-key algorithms (including RSA, ECDSA, and EdDSA across all key sizes) after 2030 and disallows them entirely after 2035. The NSA's CNSA 2.0 is more aggressive for national security systems: new acquisitions must be CNSA 2.0-compliant from 1 January 2027, software and firmware signing must use it exclusively by 2030, equipment that cannot support it must be phased out by the end of 2030, and its use becomes mandatory by the end of 2031. CNSA 2.0 picks the high-security parameter sets, ML-KEM-1024 and ML-DSA-87.

**Hybrid first.** The near-universal guidance for the transition is hybrid: run a classical and a post-quantum algorithm together, so a break in either alone does not compromise you. This is already mainstream for key exchange — hybrid X25519 + ML-KEM-768 is widely deployed in TLS 1.3 by major browsers and CDNs. Hybrid signatures are less mature but are where certificate and PKI work is heading.

**One important gap.** Blockchains avoid using NIST curves, and they do not take instructions from NIST. secp256k1 and Ed25519 sit outside the FIPS world, and each chain will choose its own post-quantum scheme, encoding and migration rules. Your on-chain timeline is set by the chains' governance, not by NIST.

## 4. Where the chains stand

No major chain has completed a post-quantum migration, and none will before 2028 at the earliest. Some now offer opt-in protection. A custodian's on-chain plan has to follow each chain's actual roadmap, so here is where they are.

| Chain | Current signatures | Post-quantum path | Status (December 2026) |
| --- | --- | --- | --- |
| Ethereum | ECDSA secp256k1 (accounts), BLS12-381 (consensus) | EF post-quantum team formed January 2026; staged forks starting with Hegotá; account abstraction lets wallets adopt PQ schemes; hash-based and zk-friendly consensus signatures | Planning target of a quantum-safe L1 by around December 2029; targets may shift |
| Bitcoin | ECDSA and Schnorr secp256k1 | BIP-360 (P2MR): new output type with no key-path spend; BIP-361: phased sunset of legacy signatures | Both drafts; nothing activated. BIP-361 cites over 34% of bitcoin with an exposed public key as of March 2026 |
| Aptos | Ed25519 | AIP-137: optional SLH-DSA-SHA2-128s account keys, hybrid via MultiKey, no address change | Accepted around April 2026 |
| Solana | Ed25519 | Opt-in Winternitz Vault (hash-based one-time signatures); PQ-signature testnet with Project Eleven | Opt-in only; no protocol-wide migration |
| New chains (e.g. Circle's Arc) | Varies | Marketed as designed for quantum resilience from launch | Verify claims scheme by scheme |

**What this means for a custodian.** Bitcoin's BIP-361, if adopted in anything like its current form, would freeze funds that are not migrated in time: about three years after activation, sends to legacy outputs stop, and about two years later legacy ECDSA and Schnorr spends are restricted. If you hold client BTC, you will need to move it to new output types within a fixed window, and you will need to explain to clients and auditors how you did it.

Ethereum's path is more forgiving for wallets because of account abstraction: a smart-contract account can switch its verification logic without changing its address. That is good news for custodians running smart-contract wallets, and a reason to understand how your Ethereum custody is structured today.

Opt-in schemes such as Aptos's SLH-DSA accounts and Solana's Winternitz Vault are real, but they are opt-in. Before adopting them for client assets, check that your signing infrastructure, HSMs and policy engine can produce and manage those keys, and that downstream counterparties and tooling can handle them.

## 5. The hard parts

The post-quantum transition is mostly an engineering problem, and four parts of it are genuinely hard for digital-asset businesses.

### 1. Size

Post-quantum signatures and keys are one to two orders of magnitude larger than what chains and custody systems were designed around.

| Scheme | Public key (bytes) | Signature (bytes) | Notes |
| --- | --- | --- | --- |
| Ed25519 | 32 | 64 | Today's baseline on Solana, Aptos |
| ECDSA secp256k1 | 33 (compressed) | about 71 (DER) | Today's baseline on Bitcoin, Ethereum |
| FN-DSA-512 | 897 | about 666 | Smallest lattice option; standard not yet final |
| ML-DSA-44 | 1,312 | 2,420 | Default general-purpose choice |
| ML-DSA-65 | 1,952 | 3,309 | |
| ML-DSA-87 | 2,592 | 4,627 | CNSA 2.0 parameter set |
| SLH-DSA-128s | 32 | 7,856 | Small key, large and slow-to-produce signature |

On chain, every byte is paid for. A move from ECDSA to ML-DSA-44 makes the signature roughly 35 times larger, which flows straight into fees, block space and node bandwidth. This is why chains are investing in signature aggregation and zero-knowledge proofs that compress many PQ signatures into one, and why the final on-chain schemes may not be the ones you would pick for a TLS certificate.

### 2. MPC and threshold signing

Most institutional custody runs on threshold ECDSA or EdDSA, where no single machine ever holds the full key. There is no drop-in post-quantum replacement yet. Hash-based schemes like SLH-DSA resist efficient threshold signing. Threshold ML-DSA is an active research area: J.P. Morgan's Quorus work (USENIX Security 2026) and the Mithril protocol produce signatures that verify under standard ML-DSA, and NIST is running a call for multi-party threshold schemes, but none of this is yet battle-tested production code with years of audits behind it. An alternative design moves the threshold into the authorization layer rather than the signature, so that changing schemes becomes a key rotation rather than a protocol redesign. Either way, ask your MPC vendor for a written roadmap.

### 3. HSM and FIPS support

HSM vendors moved fast. Entrust, Thales and Utimaco all ship ML-KEM and ML-DSA in current firmware with NIST CAVP algorithm validations, and in mid-2026 Thales TCT's Luna T-Series and Crypto4A obtained FIPS 140-3 Level 3 validations with PQC inside the module boundary. But algorithm validation is not module validation, SLH-DSA support is still uneven, and none of these HSMs speaks a given chain's post-quantum encoding out of the box. Check what your specific models and firmware versions actually support.

### 4. Implementation maturity

Lattice schemes are harder to implement safely than elliptic curves. Rejection sampling, Gaussian sampling in Falcon/FN-DSA and floating-point arithmetic create new side-channel and fault-attack surfaces. The NIST algorithms are sound; many implementations are young. The risk of a bug in a new library is, for the next few years, higher than the risk of a quantum computer.

## 6. A phased playbook

The plan below separates what you control (your own systems) from what you don't (the chains). Start the first two phases now; they pay off whatever the quantum timeline turns out to be.

### Phase 1 — Know what you have (now, 1–3 months)

* Build a cryptographic inventory: every algorithm, key, certificate, library and vendor, and where each one lives. Include on-chain addresses, MPC key shares, HSM keys, backup encryption, TLS endpoints, internal PKI, API authentication and client-facing signing.
* For each item, record three things: is it quantum-vulnerable, how long must the data or key stay secure, and how hard is it to change?
* Map exposed on-chain public keys: reused addresses, Taproot and P2PK outputs, Ethereum accounts that have already transacted. This is your on-chain exposure register.

### Phase 2 — Fix "harvest now, decrypt later" and build agility (2027)

* Move TLS, VPNs and service-to-service links to hybrid key exchange (X25519 + ML-KEM-768). This is mature, widely supported and protects confidentiality today.
* Re-encrypt long-lived secrets — key backups, seed-phrase escrow, archived client data — under quantum-resistant schemes. Symmetric AES-256 is fine; it is the key-wrapping layer that needs attention.
* Stop creating new exposure: no address reuse, minimise how long public keys sit on-chain, prefer output types that keep keys hidden until spend.
* Make your signing stack crypto-agile: abstract the signature scheme behind an interface so that adding a new scheme is a configuration and key-ceremony change, not a rewrite.
* Get written PQ roadmaps from your HSM, MPC, wallet and cloud KMS vendors, and make PQ support a condition in renewals.

### Phase 3 — Prepare for on-chain migration (2027–2029)

* Track each chain's proposals (BIP-360/361, Ethereum's PQ forks, Aptos AIP-137, Solana's vault) and set internal triggers for when to act on each.
* Pilot PQ accounts where a chain already supports them, on test or low-value wallets, with your real HSM and policy-engine setup.
* Design the migration runbook: key generation ceremonies for PQ keys, sweeping funds from legacy to PQ addresses, reconciliation, client notification, and how you prove completion to auditors.
* Decide your policy for client assets in addresses clients control themselves, and for assets that cannot be migrated in time.

### Phase 4 — Migrate as chains ship (2028 onwards)

* Move assets chain by chain as each chain's PQ path activates, in hybrid mode first where possible.
* Retire legacy keys and update attestations, SOC reports and client disclosures.
* Keep the inventory live: new algorithms (FN-DSA, HQC) and new threshold schemes will mature during this period, and agility lets you adopt them without another programme.

## 7. What not to do yet

A lot of people will tell you that you can make your coins quantum-secure today. On Bitcoin and Ethereum mainnet, for assets you hold at scale, you mostly can't — and trying can cause more harm than good.

* **Don't adopt on-chain post-quantum (PQ) protection without evaluating it first.** Some blockchains are advancing toward native precompiles, and Ethereum is actively researching and testing them on devnets. Practical PQ signature verification in smart-contract wallets is still an emerging area, alongside "bunker mode" designs that add a layered PQ safeguard on top of existing keys. These approaches can offer sensible protection, so judge each one on its merits: check how thoroughly the contracts or underlying primitives have been audited, whether the setup will carry over smoothly into the network's eventual PQ migration, and how well it integrates with your existing signing, HSM, and policy stack.
* **Don't roll your own threshold PQ signing.** Threshold lattice signatures are research-grade. Wait for reviewed protocols, audited implementations and vendor support.
* **Don't deploy FN-DSA in production before FIPS 206 is final.** Plan and test for it; its compact signatures may make it attractive on-chain later.
* **Don't go PQ-only where hybrid is available.** For the next several years, a classical-plus-PQ combination is the safer default.
* **Don't buy "quantum-safe" products without asking what exactly is quantum-safe.** Which algorithm, which parameter set, which standard, which validation, and does it work with the chains you settle on?
* **Don't wait for a date.** Nobody can tell you when Q-day is. The inventory, the HNDL fixes and crypto-agility are worth doing whether it arrives in 2032 or 2040.

## 8. A readiness checklist

If you can tick most of these by the end of 2027, you are ahead of most of the industry.

* ☐ We have a current inventory of every cryptographic algorithm, key and library we use, with an owner for each.
* ☐ We know which on-chain addresses we control have exposed public keys, and the value held in them.
* ☐ TLS and service-to-service traffic uses hybrid post-quantum key exchange.
* ☐ Long-lived secrets and key backups are wrapped with quantum-resistant schemes.
* ☐ We do not reuse addresses, and our wallet software minimises on-chain public-key exposure.
* ☐ Our signing stack can add a new signature scheme without a rewrite.
* ☐ We have written PQ roadmaps from our HSM, MPC, wallet and KMS vendors.
* ☐ We track BIP-360/361, Ethereum's PQ forks and the PQ plans of every other chain we custody.
* ☐ We have a draft runbook for moving client assets to PQ addresses on each chain.
* ☐ Our board and our key clients have been briefed on our plan, in writing.

## Closing

The quantum threat to digital assets is real, specific and bounded. It hits public-key signatures and key exchange, not hashing or symmetric encryption. The algorithms to defend against it exist; the chains are still building the paths to use them on-chain.

That leaves custodians and exchanges with two jobs. Do the work you control now — inventory, hybrid key exchange, protected backups, crypto-agility, vendor pressure. And prepare carefully for the on-chain migration, chain by chain, without rushing into immature cryptography. Prepared urgency, not alarm.

## Sources

* Babbush et al., [Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities](https://arxiv.org/abs/2603.28846) (arXiv 2603.28846, March 2026)
* Google Research blog: Safeguarding cryptocurrency by disclosing quantum vulnerabilities responsibly
* NIST FIPS 206 status update (Perlner, 2025)
* Encryption Consulting: FN-DSA FIPS 206 status
* PostQuantum.com: NSA CNSA 2.0 FAQ v2.1 timeline
* FBK PQC knowledge base: NIST/NSA timeline incl. NIST IR 8547
* ethereum.org: Future-proofing Ethereum
* The Block: Ethereum aims for quantum-safe L1 by 2029 (September 2026)
* BIP-361: Post Quantum Migration and Legacy Signature Sunset
* Cointelegraph: What BIP-360 changes and what it does not
* Crypto Briefing: Aptos accepts AIP-137
* Decrypt: Solana, Aptos move to harden blockchains against quantum attacks
* Bienstock et al., Quorus: Threshold ML-DSA from MPC (USENIX Security 2026)
* del Pino et al., Efficient Threshold ML-DSA / Mithril (USENIX Security 2026 slides)
* Porechna, [Threshold Authorization Without Threshold Signatures](https://arxiv.org/abs/2607.08226) (arXiv 2607.08226)
* Entrust: nShield HSMs achieve NIST CAVP validation for PQC
* Thales TCT: Luna T-Series FIPS 140-3 Level 3 with PQC
* Encryption Consulting: PQC in HSMs, CAVP vs CMVP
