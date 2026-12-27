# Buttersauce (`v0.1.0-alpha`) — Local-First Rust + Tauri Linux Desktop Agent

**Author:** Frederico Fernando Murino Nogueira  
**Public Open-Source Repository:** [https://github.com/delusion-labs/buttersauce](https://github.com/delusion-labs/buttersauce) (`MIT OR Apache-2.0`, clean-room public export commit `77d1487`, pushed `2026-12-27`)  
**Previous Internal Codename:** `AIDEN & DESK-VOICE` *(see historical snapshot note in [`aiden-rust-systems.md`](aiden-rust-systems.md))*

---

## 1. Architecture Overview

**Buttersauce** is a local-first Linux desktop agent built in **Rust** (`10`-crate workspace) and **Tauri 2 / WebKitGTK** (`deck/`), designed to run on consumer GPUs (e.g., RTX 3060 12 GB) with strict process containment, fail-closed privacy locking, and zero-theater auditability.

- **Sole Process-Spawn Gate (`crates/buttersauce-sandbox`):** Every production subprocess routes through `buttersauce-sandbox` using **Bubblewrap (`bwrap`)** unprivileged user/network namespaces, a typed binary allowlist, zero `shell=True` / `sh -c` execution, and canonicalized workspace boundaries rejecting out-of-root `../` escapes with HTTP `400`.
- **Fail-Closed Privacy Lock (`BUTTERSAUCE_LOCAL_ONLY=1`):** Returns HTTP `403` on cloud model discovery, remote MCP probes, external map tiles, and outbound research when enabled.
- **Bounded Coder & Agent Loop (`crates/buttersauce-hive`):** 18-step capped tool loop (`glob_files`, `grep_content`, `list_dir`, `read_file_range`, `edit_file`, `write_file`, sandboxed `run_command`, `symbols_outline`, `inspect_diagnostics`), atomic git worktree `Code Diff` with `409` conflict rollback, BYOM Key Vault (Linux Secret Service + `0600` headless fallback), and MCP `2026-07-28` stateless `server/discover` support with legacy `initialize` fallback.
- **Lock-Free Snapshot State (`crates/buttersauce-worldstate`):** Zero-`unsafe` SeqLock snapshot primitive verified under Loom model checking (`--features loom`).
- **Authenticated Unix IPC & Local Persistence:** Pub/sub event bus over Unix domain sockets (`tokio::net::UnixStream` in `buttersauce-blackboard`), SQLite `WAL` + `FTS5` + optional `vec0` semantic graph (`buttersauce-omniscience`).
- **Optional Local Voice Lane (`crates/buttersauce-audio`):** CUDA `ECAPA-TDNN` speaker ID, `Whisper`/`Parakeet` ASR, `Silero` VAD, and `Piper` TTS (omitted from slim Core `.deb` packages).

### Public Repository Crates (`delusion-labs/buttersauce`, `345` blobs / `318` source files)

| Crate / App | Role |
| :--- | :--- |
| `buttersauce-hive` | Supervisor, bounded agent/coder loop, Mission DAG engine, Key Vault, MCP manager, HTTP/SSE gateway |
| `buttersauce-deck` (`deck/`) | Native Tauri 2 + WebKitGTK desktop workbench (`Graphite`, `Light`, `High Contrast` themes) |
| `buttersauce-sandbox` | Allowlisted subprocess & Bubblewrap (`bwrap`) containment boundary (sole `Command::new` site) |
| `buttersauce-blackboard` | Authenticated Unix-socket pub/sub, leases, and rolling budgets |
| `buttersauce-events` | Versioned typed event and bus protocol schemas |
| `buttersauce-worldstate` | Lock-free zero-`unsafe` SeqLock snapshot state (Loom-checked) |
| `buttersauce-omniscience` | SQLite WAL + FTS5 + optional `vec0` semantic graph and codebase twin |
| `buttersauce-gauntlet` | Automated integration & fault verification harness |
| `reliability-eval` | Hash-anchored manifest verifier & replay evaluation core |
| `buttersauce-audio` / `buttersauce-camera` | Optional voice & webcam daemons (excluded from slim Core v0.1 packages) |

*File breakdown on public commit `77d1487`: `153` `.rs`, `36` `.ts`, `33` `.tsx`, `21` `.sh`, `16` `.toml`, `15` `.md`, `10` `.html`, `8` `.json`, `5` `.service`, `4` `.yml`, `3` `.css`.*

---

## 2. Measured Footprint, Proofs & Benchmarks (`2026-12-26` / `2026-12-27`)

| Metric | Measured Value | Notes |
| :--- | :--- | :--- |
| `buttersauce-hive` (`--release`) | `38.6 MB` | `target/release/buttersauce-hive` |
| `buttersauce-deck` (`--release`, Tauri 2) | `10.0 MB` | Native Linux WebKitGTK shell |
| Slim Core `.deb` (`BUTTERSAUCE_INCLUDE_VOICE=0`) | `19.9 MB` | Omits optional CUDA voice daemon (`129.1 MB`) & weights |
| Isolated idle `buttersauce-hive` RSS | `58.0 MB` | `/proc/<pid>/status` `VmRSS` in `LOCAL_ONLY=1` mode |
| Cold / warm boot (`--release`) | `22–52 ms` | Isolated temp smoke |
| SeqLock 64-reader 60s stress test | `383,589,530` reads, **`0` torn reads** | Plus Loom model checking (`0` data races) |
| `cargo clippy` & `cargo audit` | Clean (`-D warnings`), **`0` vulns** | `0` `#[allow(dead_code)]`; `cargo deny check` clean |
| 100-task module eval (`R-02.6`, `2026-12-26`) | **`96 / 100 PASS`** | `81/81` deterministic/git/API/boundary (p50 `22 ms`); `15/19` live local 3B/8B Ollama on RTX 3060 (p50 `1122 ms`) |

### Honest Known Limitations (`v0.1.0-alpha`)
- **Voice anti-spoofing:** `ECAPA-TDNN` speaker match is shipped in the optional voice bundle; replay/clone anti-spoofing (`aasist.onnx`) is still open.
- **Wayland native capture:** X11 screen capture works today; `xdg-desktop-portal` / PipeWire backend is pending.
- **OS targets:** Linux-first (`bwrap` + WebKitGTK); native macOS/Windows builds are not yet shipped.
- **Local small-model eval failures (`4/19` in `R-02.6`):** Documented verbatim in the public repo's `docs/BENCHMARKS_V01.md` (`RES-07`, `RES-10`, `GEO-07`, `LAB-06`).

---

## 3. Verbatim Excerpts from `delusion-labs/buttersauce`

### Workspace Policy & Dual License (`Cargo.toml`)

```toml
[workspace]
resolver = "2"
members = [
    "crates/buttersauce-events",
    "crates/buttersauce-blackboard",
    "crates/buttersauce-worldstate",
    "crates/reliability-eval",
    "crates/buttersauce-sandbox",
    "crates/buttersauce-hive",
    "crates/buttersauce-audio",
    "crates/buttersauce-gauntlet",
    "crates/buttersauce-omniscience",
    "crates/buttersauce-camera",
]
exclude = ["deck/src-tauri"]
default-members = ["crates/buttersauce-hive"]

[workspace.package]
version = "0.1.0"
edition = "2021"
license = "MIT OR Apache-2.0"
authors = ["Frederico Fernando Murino Nogueira"]
publish = false

[workspace.lints.rust]
dead_code = "deny"
unused_imports = "deny"
unused_must_use = "deny"

[workspace.lints.clippy]
todo = "deny"
unimplemented = "deny"
disallowed_methods = "deny"
```

### Async Unix Domain Socket IPC (`crates/buttersauce-blackboard/src/client.rs`)

```rust
impl BlackboardClient {
    pub async fn connect(sock: impl Into<PathBuf>) -> Result<Self, BlackboardError> {
        let sock = sock.into();
        let stream = timeout(Duration::from_secs(2), UnixStream::connect(&sock))
            .await
            .map_err(|_| {
                BlackboardError::Io(std::io::Error::new(
                    std::io::ErrorKind::TimedOut,
                    "connect timeout",
                ))
            })??;
        let (reader, writer) = stream.into_split();
        let mut reader = BufReader::new(reader);
        let mut line = String::new();
        timeout(Duration::from_secs(2), reader.read_line(&mut line))
            .await
            .map_err(|_| {
                BlackboardError::Io(std::io::Error::new(
                    std::io::ErrorKind::TimedOut,
                    "hello timeout",
                ))
            })??;
        let hello: BusOp = serde_json::from_str(line.trim())?;
        let peer_id = match &hello {
            BusOp::Hello { peer_id, v, .. } => {
                if *v != SCHEMA_VERSION {
                    return Err(BlackboardError::Protocol(format!(
                        "schema mismatch: got {v}, want {SCHEMA_VERSION}"
                    )));
                }
                peer_id.clone().unwrap_or_else(|| "unknown".into())
            }
            other => {
                return Err(BlackboardError::Protocol(format!(
                    "expected hello, got {other:?}"
                )));
            }
        };
        Ok(Self {
            sock,
            reader,
            writer,
            peer_id,
            hello,
        })
    }
}
```
