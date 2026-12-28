# Buttersauce (`v0.1.0-alpha`) — Local-First Rust + Tauri Linux Desktop Agent

**Author:** Frederico Fernando Murino Nogueira  
**Public Open-Source Repository:** [https://github.com/delusion-labs/buttersauce](https://github.com/delusion-labs/buttersauce) (`MIT OR Apache-2.0`, latest public commit `a4f5b3d`, pushed `2026-12-28`)  
**Companion Credential Broker:** [**Buttersauce Vault (`bsv`)**](buttersauce-vault.md) *(live Settings + `doctor` integration)*  
**Previous Internal Codename:** `AIDEN & DESK-VOICE` *(see historical snapshot note in [`aiden-rust-systems.md`](aiden-rust-systems.md))*

---

## 1. Architecture Overview

**Buttersauce** is a local-first Linux desktop coding agent built in **Rust** (`10`-crate workspace) and **Tauri 2 / WebKitGTK** (`deck/`), designed to run on consumer GPUs (e.g., RTX 3060 12 GB) with strict process containment, fail-closed privacy locking, live screen sight, and zero-theater auditability.

- **Sole Process-Spawn Gate (`crates/buttersauce-sandbox`):** Every production subprocess routes through `buttersauce-sandbox` using **Bubblewrap (`bwrap`)** unprivileged user/network namespaces, a typed binary allowlist, zero `shell=True` / `sh -c` execution, and canonicalized workspace boundaries rejecting out-of-root `../` escapes with HTTP `400`. `buttersauce-ctl doctor` flags host `bwrap < 0.12.0` (`CVE-2026-87766`).
- **Fail-Closed Privacy Lock (`BUTTERSAUCE_LOCAL_ONLY=1`):** Returns HTTP `403` on cloud model discovery, remote MCP probes, external map tiles, and outbound research when enabled. Every turn, failed attempt (`ok=0`), latency, and tool call persists to SQLite (`Activity`).
- **Bounded Coder & Agent Loop (`crates/buttersauce-hive`):** 18-step capped tool loop (`glob_files`, `grep_content`, `list_dir`, `read_file_range`, `edit_file`, `write_file`, sandboxed `run_command`, `symbols_outline`, `inspect_diagnostics`), `@Folder` / `@Errors` composer pills, atomic git worktree `Code Diff` with `409` conflict rollback, BYOM Key Vault (Linux Secret Service + `0600` headless fallback), optional live [`buttersauce-vault`](buttersauce-vault.md) phantom-token broker integration, and MCP `2026-07-28` stateless `server/discover` support with legacy `initialize` fallback.
- **Live Screen Sight & Vision Firewall:** Continuous authenticated MJPEG screen capture (**X11 + native Wayland** `grim` / `xdg-desktop-portal`), anti-mirror non-self window targeting, sensitive-window auto-pause, and `frame_firewall.rs` as the sole outbound vision HTTP client.
- **Sandboxed `SKILL.md` Manifests:** Import fails closed without a declared `permissions` block (`network: none` runs under `--unshare-net`; `network: loopback` retains host netns and is documented plainly as not a loopback-only jail).
- **Lock-Free Snapshot State (`crates/buttersauce-worldstate`):** Zero-`unsafe` SeqLock snapshot primitive verified under Loom model checking (`--features loom`).
- **Authenticated Unix IPC & Semantic Memory:** Pub/sub event bus over Unix domain sockets (`tokio::net::UnixStream` in `buttersauce-blackboard`), SQLite `WAL` + `FTS5` + pinned **`sqlite-vec v0.1.9`** (`DELETE` chunk reclamation + `#274` regression tested; degrades cleanly to FTS5 if absent).
- **Modular Voice Add-On (`buttersauce-voice`, `crates/buttersauce-audio`):** Separate SHA-256-verified add-on bundle (`voice-doctor`): CUDA `ECAPA-TDNN` speaker ID, `Whisper`/`Parakeet` ASR, `Silero` VAD, `Piper` TTS, and ONNX **`aasist.onnx` anti-spoofing engine** (missing weight fails closed) + 2-word spoken destructive challenge.
- **1-Click Containment `burn-test` & Ubuntu 24.04 `.deb`:** Built-in 4-vector containment self-test (`buttersauce-ctl burn-test`) and verified slim Core `.deb` (`20.2 MB`).

### Public Repository Crates (`delusion-labs/buttersauce`, `367` blobs / `336` source files)

| Crate / App | Role |
| :--- | :--- |
| `buttersauce-hive` | Supervisor, bounded agent/coder loop, Mission DAG engine, Key Vault, MCP manager, HTTP/SSE gateway, `buttersauce-ctl` (`doctor`, `voice-doctor`, `burn-test`), `buttersauce-phone` |
| `buttersauce-deck` (`deck/`) | Native Tauri 2 + WebKitGTK desktop workbench (`Graphite`, `Light`, `High Contrast` themes) |
| `buttersauce-sandbox` | Allowlisted subprocess & Bubblewrap (`bwrap`) containment boundary (sole `Command::new` site) |
| `buttersauce-blackboard` | Authenticated Unix-socket pub/sub, leases, and rolling budgets |
| `buttersauce-events` | Versioned typed event and bus protocol schemas |
| `buttersauce-worldstate` | Lock-free zero-`unsafe` SeqLock snapshot state (Loom-checked) |
| `buttersauce-omniscience` | SQLite WAL + FTS5 + pinned `sqlite-vec v0.1.9` semantic graph and codebase twin |
| `buttersauce-gauntlet` | Automated integration & fault verification harness |
| `reliability-eval` | Hash-anchored manifest verifier & replay evaluation core |
| `buttersauce-audio` / `buttersauce-camera` | Optional voice add-on & V4L2 webcam daemons (excluded from slim Core voice bundle) |

*File breakdown on public commit `a4f5b3d`: `156` `.rs`, `36` `.ts`, `33` `.tsx`, `26` `.sh`, `18` `.toml`, `16` `.md`, `10` `.html`, `9` `.json`, `7` `.yml`, `5` `.service`, `3` `.css`.*

---

## 2. Measured Footprint, Proofs & Benchmarks (`2026-12-28`)

| Metric | Measured Value | Provenance / Notes |
| :--- | :--- | :--- |
| `buttersauce-hive` (`--release`) | `39.7 MB` (`39662560` bytes) | `target/release/buttersauce-hive` (`2026-12-28`) |
| `buttersauce-ctl` (`--release`) | `12.4 MB` (`12376520` bytes) | `target/release/buttersauce-ctl` (`2026-12-28`) |
| `buttersauce-deck` (`--release`, Tauri 2) | `10.1 MB` (`10132304` bytes) | Native Linux WebKitGTK shell (`2026-12-28`) |
| `buttersauce-phone` / `buttersauce-camera` | `8.4 MB` / `4.7 MB` | Optional LAN relay (`:7856`) & V4L2 webcam daemon |
| Slim Core `.deb` (`BUTTERSAUCE_INCLUDE_VOICE=0`) | **`20.2 MB`** (`27.1 MB` tarball) | Omits optional CUDA voice daemon (`129.1 MB`) & weights |
| Isolated idle `buttersauce-hive` RSS | **`57.3 MB`** (`58652` kB) | `/proc/<pid>/status` `VmRSS` in `LOCAL_ONLY=1` mode |
| Cold / warm boot (`--release`) | `22–52 ms` | Isolated temp smoke (`Slice 10` / `U-03`) |
| SeqLock 64-reader 60s stress test | `383,589,530` reads, **`0` torn reads** | `6,858,290` writes; Loom model checking clean (`0` data races) |
| `cargo clippy` & `cargo audit` | Clean (`-D warnings`), **`0` vulns** | Root: `1` allowed unused `git2` warning; `deck`: `3` upstream Tauri warnings (`glib@0.22.11`) |
| **100-task module eval (`2026-12-28`)** | **`100 / 100 PASS`** (`0 FAIL`) | `19/19` `LIVE_OLLAMA` (p50 `1175 ms` / p95 `5359 ms`); `26/26` `LIVE_GIT_FS` (p50 `23 ms`); `6/6` `LOOPBACK_MOCK_UPSTREAM`; `49/49` `UNIT_OR_API_BOUNDARY` |
| 8 GB-class Ollama recipe (RTX 3060, `q8_0` KV) | **`78.76 tok/s`** | `llama3.2:latest` + `nomic-embed-text` (`5751 / 12288 MiB` total VRAM with `OLLAMA_FLASH_ATTENTION=1`) |

*(Note: The prior `2026-12-26` `R-02.6` baseline `96 / 100` remains archived in the public repo's `docs/EVAL_V1_MODULES.md`. All 4 former `LIVE_OLLAMA` failures — `RES-07`, `RES-10`, `GEO-07`, and `LAB-06` — were closed deterministically on `2026-12-28`.)*

### Honest Known Limitations (`v0.1.0-alpha`)
- **Host Bubblewrap version:** Ubuntu 24.04 ships `bubblewrap 0.9.0` (22.04 ships `0.6.1`); `buttersauce-ctl doctor` warns when `< 0.12.0` (`CVE-2026-87766`).
- **OS targets:** Linux-first (`bwrap` + WebKitGTK); native macOS/Windows builds are not yet shipped.
- **`SKILL.md` `network: loopback`:** Accepted and stored, but retains host netns (not a loopback-only jail); `network: none` is the isolated default (`--unshare-net`).
- **Experimental OCR (`5/20`):** Local OCR on cluttered bills/screenshots remains experimental outside the Core v0.1 claim.
- **8 GB laptop hardware test:** The `q8_0` recipe was measured on a 12 GB RTX 3060; a real 8 GB laptop measurement remains open (Issue `#3`).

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
