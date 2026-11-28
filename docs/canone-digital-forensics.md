# CANONE — Local-First Digital Forensics Workbench

**Author:** Frederico Fernando Murino Nogueira  
**Live Staging Workbench (Fly.io `fra`):** [https://canone-workbench.fly.dev](https://canone-workbench.fly.dev)  
**Source Footprint:** `261` files · `45.473` LOC · `14` specialized monorepo packages (`packages/*`) + desktop workbench (`apps/workbench`)  
**Standards Alignment:** Italian Law `48/2008`, `ISO/IEC 27037`, Articles `359–360 c.p.p.`, Article `2712 c.c.`

---

## Core Forensic Subsystems

1. **Cryptographic Chain of Custody (`@canone/seal`, `@canone/seal-evm`):**
   - Local-first acquisition generating deterministic `SHA-256` evidence manifests and offline-verifiable custody bundles (`verifyStandalone.ts`, `leggimi.ts`) with zero third-party cloud transmission.
   - Optional immutable hash notarization on EVM ledgers (`@canone/seal-evm`).
2. **Multimedia & Sensor Forensics (`@canone/media-audit`):**
   - Verification of `C2PA` (*Content Credentials*) cryptographic provenance manifests (`c2pa.ts`).
   - Optical sensor noise analysis via `PRNU` (*Photo Response Non-Uniformity*) to detect image tampering (`prnu.ts`) alongside voice forensics (`voice.ts`).
3. **Structured Digital Evidence Extraction (`@canone/extract`):**
   - Forensically sound parsing of Italian **CAdES** digital signatures (`.p7m`), certified email **PEC / EML** envelopes (`.eml`) with full header and delivery-receipt verification, WhatsApp chat exports, `EXIF`/`HEIC` metadata, coordinate-bound `PDF`/`OCR` extraction, and disk image inspection compatible with *The Sleuth Kit*.
4. **Multi-Chain Tracing & Sanctions Screening (`@canone/chain`):**
   - Address normalization (`EIP-55`), cryptographic signature/Merkle verification (`ECDSA`), cross-chain transaction flow analysis (`Ethereum/EVM`, `Bitcoin`, `Solana`, `Tron`), heuristics for *drain*, *address poisoning*, and *dusting*, plus automated **OFAC** sanctions screening.
   - Deterministic generation of technical preservation requests (`art. 321 c.p.p.` / `18 U.S.C. § 2703(f)`) across `86` fail-closed US/IT/EU procedural workflows.

