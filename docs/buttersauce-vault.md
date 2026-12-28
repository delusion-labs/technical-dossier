# Buttersauce Vault (`bsv` / `buttersauce-vaultd`) — Privilege-Separated Credential-Injection Broker

**Author:** Frederico Fernando Murino Nogueira (`Delusion Labs`)  
**Repository:** `github.com/delusion-labs/buttersauce-vault` *(Private — Commercial & Systems Architecture)*  
**Snapshot Reference:** Commit `e0cd752` (`2026-12-28`, `v1.0.0` workspace)  
**Ecosystem Integration:** Live companion broker integrated with [**Buttersauce (`v0.1.0-alpha`)**](buttersauce.md)

---

## 1. Purpose & Threat Model

**Buttersauce Vault** is a zero-account, zero-hosted-server **local credential-injection broker** designed so AI agents, MCP servers, package scripts, and developer CLIs can use GitHub, LLM, or SSH authority **without ever holding the real keys**.

- **Privilege Separation (`_bsvault` daemon):** `buttersauce-vaultd` runs as the isolated `_bsvault` system user (packaged `.deb`) over a `0660` Unix control socket verified by `SO_PEERCRED`. The developer-facing `bsv` CLI never opens `vault.sqlite` on the packaged path.
- **Format-Preserving Phantom Tokens & Tripwire Cutoff:** `bsv run` launches child processes inside **Bubblewrap (`bwrap >= 0.12.0`, `CVE-2026-87766` floor)** with `--unshare-net`, `prlimit`, and `systemd-run` cgroup v2 memory caps (`MemoryMax`, `MemorySwapMax=0`). The child receives only phantom tokens. Real secrets live solely in daemon RAM (TTL-bound and zeroized on lock via `zeroize`), swapped onto the outbound TLS wire (`rustls` / `tokio-rustls` / `rcgen`) by the daemon proxy and scrubbed from responses. If a phantom hits an unapproved host, the **tripwire** drops the request, unlinks the session proxy socket, logs a SHA-256 hash-chained audit row, and kills the PID tree.
- **Paired-Device Ed25519 Approval Verifier:** High-impact operations bind to a persistent 128-bit `vault_id`, a single-use RAM-stored `challenge_nonce` (`<= 60s` TTL), and canonical sorted-key JSON (`"bsv-approval-v1\n"` domain prefix) signed by an enrolled Ed25519 display-backed approver device.
- **Mitigates real-world agent/CLI leak chains** such as Nx Console `v18.95.0` (`CVE-2026-48027`, CISA KEV) and `gh` CLI credential leakage (`CVE-2026-45321`).

---

## 2. Verified Codebase & Architecture (`e0cd752` — `2026-12-28`)

| Crate / App | Rust LOC (`.rs`) | Key Responsibilities |
| :--- | :---: | :--- |
| `crates/bsv-core` | `8.855` | Encrypted SQLite vault (`argon2`, `chacha20poly1305`, `zeroize`), TLS MITM phantom-token proxy, response scrubber, SHA-256 hash-chained audit ledger, SSH agent/tunnel proxy, signed Ed25519 org policies (`policy_seq` anti-downgrade), SIEM sink, offline Ed25519 licenses, paired-device approval verifier |
| `crates/bsv` | `6.570` | Operator CLI (`init`, `unlock`, `lock`, `import gh\|env\|key\|ssh`, `run`, `drill`, `audit`, `policy`, `enroll`, `vault export\|restore`, `license`, `status --json`) |
| `crates/bsv-sandbox` | `1.502` | Bubblewrap (`bwrap >= 0.12.0`) `--unshare-net` containment, `prlimit`, cgroup v2 caps, AppArmor/userns fail-closed guard |
| `crates/buttersauce-vaultd` | `40` | Privilege-separated `_bsvault` system daemon entrypoint |
| `apps/bsv-desktop` | — | Tauri 2 desktop companion UI (status, audit log, approvals) |
| **Total Tracked Text/Source** | **`21.068` LOC** | **`86` tracked text/source files** (`112` raw `git ls-files`): `46` `.rs` (`17.896` LOC), `15` `.md`, `2` `.js`, `5` `.sh`, `9` `.toml`, `2` `.css`, `3` `.yml`, `1` `.html`, `3` `.json` · **`70` Rust `#[test]` / `#[tokio::test]` tests** |

---

## 3. Delivered Milestones (`2026-12-28`)

| Milestone | Scope Shipped | Commit |
| :--- | :--- | :--- |
| **M1 — Daemon Boundary** | `_bsvault` daemon IPC (`SO_PEERCRED`), phantom-token swap, response scrubber, tripwire socket cutoff, offline `bsv drill` (`drill.bsv.test` / `evil.bsv.test`), offline Ed25519 licenses | `ac692c6` |
| **M2 — Debian Packaging** | `.deb` packaging, `_bsvault:bsv-users` Unix isolation, `systemd` unit, `bubblewrap >= 0.12.0` (`CVE-2026-87766`) enforcement floor | `ee85e74` |
| **M3 — SSH Capability Proxy** | Scoped `ssh-agent.sock` (OpenSSH agent, mutating ops rejected) & host-allowlisted `ssh-tunnel.sock` with restricted-IP blocking | `d8617d6` |
| **M4 — Enterprise Policy & SIEM** | Ed25519-signed org policies (`bsv policy keygen/sign/verify/show`) with monotonic `policy_seq` anti-downgrade, `bsv enroll`, SIEM alert sink, Pro/Team signed audit export bundles | `b7b7f88` |
| **Desktop & Paired Approval** | `apps/bsv-desktop` Tauri 2 companion, security hardening, and single-use Ed25519 paired-device approval challenge verifier | `e0cd752` |

---

## 4. Licensing Model & Explicit Security Non-Goals

- **Core / Commercial Boundary:** Source dual-licensed **`MIT OR Apache-2.0`** (Core: `_bsvault` daemon, encrypted vault, phantom-token proxy, scrubber, tripwire kill, `bsv drill`, SHA-chained audit). Optional offline Ed25519-signed license keys unlock Pro/Team signed audit export, org policy packs, and compliance reporting — verified locally with zero phone-home and zero SaaS custody. Missing or expired keys never lock or delete user vaults.
- **Explicit Non-Goals (Documented in `README.md` & `docs/AUTHZ_MODEL.md`):** Does not protect plaintext files left outside the vault, compromised `root` or `_bsvault` memory, passwordless `sudo` / `docker`-group escalation, or certificate-pinned CLIs ignoring `SSL_CERT_FILE` (which fail closed). Shared multi-user `bsv-users` hosts share one vault instance today.
