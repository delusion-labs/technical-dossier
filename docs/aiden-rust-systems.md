# Buttersauce (formerly `AIDEN & DESK-VOICE`) — Public Release Notice

> **Renamed & Published Open Source (`2026-12-27`):** This project is now publicly released under **`MIT OR Apache-2.0`** as **Buttersauce** at **[https://github.com/delusion-labs/buttersauce](https://github.com/delusion-labs/buttersauce)**.  
> **Current Architecture Spec & Verbatim Excerpts:** See **[`docs/buttersauce.md`](buttersauce.md)** for the up-to-date `10`-crate architecture, `bwrap` sandbox gate, measured benchmarks, and source excerpts.

---

*Historical snapshot below preserved for reference continuity (`2026-11-28` private pre-release workspace — `160` files · `52.763` LOC):*

## 1. Systems Architecture (Historical Pre-Release Snapshot)

- **Multi-Crate Rust Core:** Built across dedicated crates (`aiden-events`, `aiden-blackboard`, `aiden-sandbox`, `aiden-hive`, `aiden-audio`, `aiden-gauntlet`, `aiden-omniscience`, `aiden-camera`) enforcing strict compiler guarantees (`dead_code = "deny"`, `unused_must_use = "deny"`, `todo = "deny"`, `unimplemented = "deny"`).
- **Linux Low-Level IPC & Isolation:** Asynchronous pub/sub event bus over Unix domain sockets (`tokio::net::UnixStream`), `D-Bus` system integration (`zbus`), and process sandboxing via `nix` and `libc`.
- **Real-Time Audio DSP & Local Persistence:** Low-latency audio acquisition and processing in Rust (`cpal`, `ndarray`, `hound`), Voice Activity Detection (`VAD`) pipelines in Python, and crash-safe local persistence via `SQLite` in `WAL` (*Write-Ahead Logging*) mode.

---

## 2. Verbatim Excerpt — Workspace Policy (`Cargo.toml`)

```toml
[workspace]
resolver = "2"
members = [
    "crates/aiden-events", "crates/aiden-blackboard", "crates/aiden-sandbox",
    "crates/aiden-hive",   "crates/aiden-audio",      "crates/aiden-gauntlet",
    "crates/aiden-omniscience", "crates/aiden-camera",
]

[workspace.lints.rust]
dead_code = "deny"
unused_imports = "deny"
unused_must_use = "deny"

[workspace.lints.clippy]
todo = "deny"
unimplemented = "deny"
disallowed_methods = "deny"

[workspace.dependencies]
tokio    = { version = "1", features = ["rt-multi-thread", "macros", "net", "sync", "time"] }
rusqlite = { version = "0.41", features = ["bundled", "load_extension"] }
nix      = { version = "0.29", features = ["socket", "uio"] }
zbus     = { version = "4", default-features = false, features = ["tokio"] }
cpal     = "0.15"
```

---

## 3. Verbatim Excerpt — Async Unix Domain Socket IPC (`crates/aiden-blackboard/src/client.rs`)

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
        Ok(Self { sock, reader, writer, peer_id, hello })
    }
}
```

