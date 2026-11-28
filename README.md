# Technical Portfolio & Digital Forensics Dossier

**Author:** Frederico Fernando Murino Nogueira  
**Location:** San Leucio del Sannio (BN), Italy  
**PEC:** `fredmurino@pec.it` · **Email:** `frednogueira@icloud.com`  
**Scope:** Systems Architecture, Applied Cryptography, Digital Forensics (*Legge 48/2008*, *ISO/IEC 27037*), and Smart Contract Security Auditing.

> **Repository Note:** Production source codebases for client and proprietary platforms are maintained in private repositories and are available for supervised inspection upon request by institutional evaluators (CCIAA / Tribunal Committees). This public dossier provides live deployment endpoints, architectural maps, non-proprietary technical excerpts, and public security audit reports.

---

## 1. CANONE — Local-First Digital Forensics & Evidentiary Workbench

* **Live Staging Workbench (Fly.io `fra`):** [https://canone-workbench.fly.dev](https://canone-workbench.fly.dev)
* **Architecture:** 14-package TypeScript/Node.js + Python + Solidity monorepo designed around **Legge 48/2008** and **ISO/IEC 27037** chain-of-custody principles.
* **Core Modules:**
  * `@canone/seal` & `@canone/seal-evm`: SHA-256 streaming evidentiary sealing, offline standalone verification, Merkle root certificates (*hashes-only*), and Base L2 attestations.
  * `@canone/extract`: Forensic parsing for Italian **CAdES (`.p7m`)** signed envelopes, **PEC/EML** headers & receipts, **WhatsApp** exports, **EXIF/HEIC** metadata, disk images (*Sleuth Kit* compatible), and coordinate-bound **PDF/OCR**.
  * `@canone/media-audit`: **C2PA** (*Content Credentials*) provenance verification, **PRNU** optical sensor noise analysis, and voice/audio forensic flags.
  * `@canone/chain` & `@canone/pay`: Multi-chain flow tracing (EVM, Bitcoin, Solana, Tron), **ECDSA `secp256k1`** signature verification, **EIP-55 / EIP-712 / EIP-1193**, **OFAC** screening, and 86 deterministic procedural paths.

---

## 2. Gioielleria Cheope (Benevento) — Retail & Inventory Platform

* **Live Staging (Fly.io `fra`):** [https://cheope-stage1.fly.dev](https://cheope-stage1.fly.dev)
* **Architecture:** Modular monorepo (`packages/config`, `db`, `domain`, `integrations`, `jobs`, `ui`) built for high-integrity retail, inventory, and fiscal operations.
* **Security Specification:** Zero-config cryptographic key initialization, **AES-256-GCM** (`secret-box`) encryption for sensitive tokens/PII, **scrypt** password hashing, **HMAC** webhook verification, and encrypted PostgreSQL backup snapshots (`.cheope-backup.enc`).

---

## 3. Armagedoom × Aethos — Distributed Web3 & TON Mainnet Stack

* **Live Web Platform:** [https://armagedoom.com](https://armagedoom.com)
* **Architecture:** Full-stack TypeScript/React Mini App, Node.js settlement backend, PostgreSQL (92 SQL schema/migration files), and **TON Mainnet** smart contracts in **FunC** and **Tact**.
* **Security Controls:** Server-side **HMAC-SHA256** verification of Telegram `initData`, webhook signature validation, and idempotent settlement workers.

---

## 4. AIDEN — Linux Systems Infrastructure & Real-Time Audio DSP (Rust)

* **Architecture:** 7-crate **Rust** workspace (`aiden-events`, `aiden-blackboard`, `aiden-sandbox`, `aiden-hive`, `aiden-audio`, `aiden-gauntlet`, `aiden-omniscience`) + **Tauri** desktop shell + **Python** Voice Activity Detection (`VAD`).
* **Non-Proprietary Engineering Excerpts:**
  * **Strict Compiler Policy (`Cargo.toml`):** `dead_code = "deny"`, `unused_imports = "deny"`, `unused_must_use = "deny"`, `clippy::todo = "deny"`, `clippy::unimplemented = "deny"`.
  * **Linux IPC & Sandboxing:** Unix domain socket handshake (`nix` / `libc`), D-Bus (`zbus`), SQLite **WAL** persistence (`rusqlite`), and real-time audio DSP (`cpal`, `hound`, `ndarray`).

---

## 5. Public Security Audits & Open Standards

* **[ENS v2 Security Audit Report](./docs/ens-v2-security-audit.md)** — Invariant & source-code security assessment of `ensdomains/contracts-v2` (ERC-7579 / ERC-4337 Hybrid Smart Accounts), documenting 5 findings (1 Critical, 1 High, 3 Medium).
* **[GMTrade (`gmx-solana`) Security Audit Notes](./docs/gmx-solana-finding.md)** — Post-audit diff & invariant verification on Solana mainnet programs (`gmsol-store`, `gmsol-liquidity-provider`, `gmsol-treasury`).
* **dGoods Standard (EOS):** Founding cohort contributor with Mythical Games, Scatter, and TokenPocket — [github.com/MythicalGames/dgoods](https://github.com/MythicalGames/dgoods) (launched **pixEOS Grand Gallery**, 2019).
