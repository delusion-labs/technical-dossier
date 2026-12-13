# Technical Architecture Portfolio & Security Audit Dossier

**Author:** Frederico Fernando Murino Nogueira (`Fred Nogueira`)  
**GitHub Profile:** [github.com/delusion-labs](https://github.com/delusion-labs) · **Location:** San Leucio del Sannio (BN), Italy  
**Core Domains:** Systems Engineering (Rust, TypeScript, Python, SQL), Applied Cryptography, Digital Forensics (`Legge 48/2008` / `ISO/IEC 27037`), Full-Stack Commercial Platforms, and Smart Contract Security Auditing (`Cat. IX — Sub-cat. 59`).

> **Note on Proprietary Repositories:** Production client repositories and private R&D workspaces (including client deployments in Italy) are maintained private to protect client confidentiality and intellectual property. This public dossier provides verified architecture specifications, live production/staging endpoints, on-chain smart contract references, non-proprietary source excerpts, and security audit findings, with full source repositories inspectable upon formal institutional request.

---

## Verified Systems & Codebase Metrics

| System / Ecosystem | Languages | Source Files | Lines of Code (LOC) | Technical Domain & Documentation |
| :--- | :--- | :---: | :---: | :--- |
| **CANONE** *(Digital Forensics Suite)* | TypeScript, JS, Python, Solidity | `261` | `45.473` | Local-first chain of custody (`SHA-256`), `C2PA` / `PRNU`, `.p7m` / PEC `.eml` / WhatsApp extraction, multi-chain forensics → [Architecture Spec](docs/canone-digital-forensics.md) |
| **GIOIELLERIA CHEOPE** *(Benevento, Italy)* | TypeScript, React Next.js, SQL, CSS | `155` | `21.559` | Live commercial POS, 4C gemology, workshop CRM, Android PDA barcode, `AES-256-GCM`, `scrypt` → [Architecture & Code](docs/cheope-architecture.md) |
| **ARMAGEDOOM × AETHOS** *(TON Mainnet)* | TypeScript, React, SQL, FunC, Tact, Tolk | `2.016` | `456.983` | Distributed backend, 92 SQL migrations, `HMAC-SHA256`, `3.058` LOC on-chain Tolk/Acton smart contracts → [Live & On-Chain Links](#live-deployments--public-verification) |
| **AIDEN & DESK-VOICE** *(Linux / Rust)* | Rust, Python, Tauri | `160` | `52.763` | Low-level Linux IPC (`UnixStream`, `D-Bus`), sandboxing, real-time audio DSP (`cpal`, `ndarray`, VAD), `SQLite WAL` → [Rust Source Excerpts](docs/aiden-rust-systems.md) |
| **EQUIVALENCE SYSTEM** *(Rust, 2025)* | Rust (`81` crates), Python, Protobuf, SQL | `794` | `170.061` | Exact-rational symbolic algebra (`CAS`, `CAD`, Buchberger, Risch, Galois), `mmap`/`O_DIRECT` Layer-0, gRPC/QUIC, ZK/PQ crypto & Lean 4 → [Equivalence Spec](docs/equivalence-system.md) |
| **TOTAL PORTFOLIO** | **Multi-Language** | **`3.386`** | **`746.839`** | **Full-Stack Systems, Symbolic Computation, Applied Cryptography & Forensics** |

### Additional Corporate, Product & Audit Ecosystems

| Ecosystem / Organization | Languages & Stack | Verified Scale | Technical Scope & Documentation |
| :--- | :--- | :---: | :--- |
| **Harmony Box Studio** *(`Dec 2026 — Active Product`)* | Rust (`Tauri v2`), TypeScript `6`, React `19` | `93` files · `14.017` LOC (`142` tests, 3-OS CI) | Native cross-platform DAW harmony instrument (`AppKit` / `Win32 COM` drag FFI, binary SMF validator, `16/34` score-parity rules ported). **Creator/Composer:** Pedro Murino Almeida (`@pedromurinoalmeida`) · **Lead Systems & Product Engineer:** Frederico F. Murino Nogueira → [Architecture Spec](docs/harmony-box-studio.md) |
| **Epix Industries Inc.** *(`2021–2023`)* | Cadence, C# (Unity AR/WebGL), Vue, Three.js, Node.js | `24` repos (`3` public · `21` private) | Gamified digital collectibles platform, Unity iOS/Android/AR apps (`epix-app`, `blury-app`, `enemymetal-game`) & Flow contracts → [Epix Ecosystem](docs/epix-industries-ecosystem.md) |
| **Security Research Workbench** *(`2026`)* | Solidity, Rust (`proptest`), Foundry | `113` tracked files | Private responsible-disclosure fuzzing harnesses, invariant verification suites & audit methodology (`delusion-labs/vuln-research`) → [Security Audits](docs/security-audits-ens-gmx.md) |

---

## Live Deployments & Public Verification

- **Gioielleria Cheope (Commercial Staging EU — Benevento Client Deployment):**  
  [https://cheope-stage1.fly.dev](https://cheope-stage1.fly.dev) *(V1 operational deployment · Private client repo `github.com/delusion-labs/cheope`, commit `6b8b33b5407f`)*
- **CANONE (Digital Forensics Staging Workbench — EU Fly.io):**  
  [https://canone-workbench.fly.dev](https://canone-workbench.fly.dev)
- **Armagedoom × Aethos (Live Web / Telegram Mini App Platform):**  
  [https://armagedoom.com](https://armagedoom.com)
- **TON Mainnet Smart Contracts (Publicly Inspectable via Tonviewer):**
  - **Acton SK5000 Collection:** [`EQC5Gp8Bdit3l_wfe95QifWz85CILWJwh8_dLaZQ8m5Cvlm3`](https://tonviewer.com/EQC5Gp8Bdit3l_wfe95QifWz85CILWJwh8_dLaZQ8m5Cvlm3)
  - **Jetton Master `$WOOD`:** [`EQDOgcZr6jJVB8SZ8iZ2vlAa97Qhb6z6OCDJFmk-lgF5o18B`](https://tonviewer.com/EQDOgcZr6jJVB8SZ8iZ2vlAa97Qhb6z6OCDJFmk-lgF5o18B)
  - **Legacy Tact Contract:** [`EQCxvFoxEfHypCd1kfyqGBtrnQQBhxkSdFAyg9p7lL7WBBTh`](https://tonviewer.com/EQCxvFoxEfHypCd1kfyqGBtrnQQBhxkSdFAyg9p7lL7WBBTh)
- **Open-Source Multi-Asset Standard (`dGoods` — Co-Founding Consortium Member via pixEOS):**  
  [https://github.com/MythicalGames/dgoods](https://github.com/MythicalGames/dgoods)
- **Epix Industries Inc. GitHub Organization (`3` Public Flow/Cadence Repos + `21` Private Web/Unity/AR Repos):**  
  [https://github.com/Epix-Industries-Inc](https://github.com/Epix-Industries-Inc) ([`flow-transactions`](https://github.com/Epix-Industries-Inc/flow-transactions), [`epix-contracts`](https://github.com/Epix-Industries-Inc/epix-contracts), [`enemymetal-contracts`](https://github.com/Epix-Industries-Inc/enemymetal-contracts))
- **Public Technical Briefings & Founder Interviews (`2018–2023`):**  
  [https://www.youtube.com/@pixEOS](https://www.youtube.com/@pixEOS) · *Blockleaders Podcast #28*, *SVK Crypto London*, *Flow × Epix Official AMA*
- **Security Research & Fuzzing Workbench:**  
  `github.com/delusion-labs/vuln-research` *(maintained private for responsible disclosure; methodology, Foundry/Rust invariant harnesses, and public audit findings documented in [security-audits-ens-gmx.md](docs/security-audits-ens-gmx.md))*

---

## Corporate Leadership & Continuity (`2018–2023`)

- **Epix Industries Inc.** *(formerly **Pixeos Inc.**, Delaware C-Corp, File Number `3207409`, 1961 Hague Apostille No. `203247134`, US Federal EIN `37-1977830` — classified `Technology Company`)*: Founder, President, Director & CEO leading international software, AR, and Web3 platform engineering (including the executed cross-border *Metalenemy Limited* Joint Venture Agreement dated October 29, 2021).
- **pixEOS** *(EOS Network, `2018–2020`)*: Co-Founder & CEO, Co-Author of the open-source `dGoods` multi-asset standard, and architect of the first DPOS digital art gallery & NFC physical provenance ecosystem.

---

## Documentation Index

1. [**Gioielleria Cheope — Monorepo Architecture & AES-256-GCM Security (`cheope-architecture.md`)**](docs/cheope-architecture.md)
2. [**AIDEN & DESK-VOICE — Rust Systems Workspace & Unix Socket IPC (`aiden-rust-systems.md`)**](docs/aiden-rust-systems.md)
3. [**CANONE — Local-First Digital Forensics Workbench (`canone-digital-forensics.md`)**](docs/canone-digital-forensics.md)
4. [**Security Auditing, Research Workbench & Formal Methods Summary (`security-audits-ens-gmx.md`)**](docs/security-audits-ens-gmx.md)
5. [**Full Report — ENS v2 Standalone HCA & Scoped Session Audit (`ens-v2-security-audit.md`)**](docs/ens-v2-security-audit.md)
6. [**Full Notes — GMTrade (`gmx-solana`) Security Audit & Invariants (`gmx-solana-finding.md`)**](docs/gmx-solana-finding.md)
7. [**Equivalence System — Exact-Arithmetic Rust Engine & 81-Crate Workspace (`equivalence-system.md`)**](docs/equivalence-system.md)
8. [**Epix Industries Inc. — Unity C# AR/VR, 3D WebGL & Flow Blockchain Ecosystem (`epix-industries-ecosystem.md`)**](docs/epix-industries-ecosystem.md)
9. [**Harmony Box Studio — Rust/Tauri v2 Native DAW Instrument & Deterministic Harmony Engine (`harmony-box-studio.md`)**](docs/harmony-box-studio.md)

