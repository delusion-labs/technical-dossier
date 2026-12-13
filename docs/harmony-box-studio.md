# Harmony Box Studio — Technical Architecture & Commercial Specification

**Repository:** `github.com/delusion-labs/harmony-box-studio` *(Private Commercial Product Repository)*
**Snapshot Reference:** Commit `44cd72b` (December 13, 2026)

## Authorship & Role Attribution

* **Pedro Murino Almeida (`@pedromurinoalmeida`) — Creator, Composer & Harmonic Rulebook Author:**
  Conceived the musical vision, designed the complete 34-rule computational harmony system and candidate scoring semantics, and authored the original browser-based prototype (`HarmonyBox Studio`, `90` text/source files · `66.262` LOC + `1.351`-line User Manual).
* **Frederico Fernando Murino Nogueira (`Delusion Labs`) — Lead Systems & Product Engineer:**
  Led the clean-room software re-architecture into a native cross-platform desktop instrument (**Tauri v2 / Rust 2024 + TypeScript 6 + React 19 + Vite 8**), decoupling the pure harmony pipeline from UI state, verifying mathematical score parity rule-by-rule against the original specification, implementing binary Standard MIDI File (`SMF`) validation and OS-native DAW drag-and-drop FFI, and establishing 3-OS continuous integration.

---

## 1. Product & Commercial Positioning

**Harmony Box Studio** is a cross-platform desktop harmony instrument engineered for music producers, composers, and audio studios working inside professional DAWs (**Ableton Live, Logic Pro, FL Studio, Cubase, Reaper**).

Given an input melody, key signature, and locked harmonic constraints, the engine evaluates multi-bar harmonic candidates deterministically and exports a **three-track Standard MIDI File** (melody, chords, bass) that drags directly from the desktop window onto a DAW timeline track via native OS drag-and-drop bindings.

---

## 2. Verified Production Architecture & Metrics

| Component / Scope | Tracked Source Files | Lines of Code (LOC) | Stack & Technical Highlights |
| :--- | :---: | :---: | :--- |
| **TypeScript / React Core (`src/`)** | `64` | `13.224` | `12.840` LOC `.ts` · `239` LOC `.tsx` · `185` LOC `.css` (`@tonaljs/tonal`, Vite 8, React 19, TypeScript 6) |
| **Rust Desktop & Native FFI Shell (`src-tauri/`)** | `12` | `569` | `471` LOC `.rs` (Edition 2024, Tauri 2.13, `objc2` AppKit, `windows` Win32 COM/OLE, `gtk` Linux) |
| **CI, Tooling & Parity Fixtures** | `17` | `224` | Cross-platform GitHub Actions workflow, Biome/Vitest/TS configs, MIDI & score-parity JSON fixtures |
| **TOTAL (Production Desktop Repository)** | **`93`** | **`14.017`** | Git-tracked source & configuration (`120` total tracked files including binary app icons and MIDI fixtures) |
| *Authoring Reference Prototype (`HarmonyBox Studio`)* | *`90`* | *`66.262`* | *Original composer rulebook & browser prototype (`62` `.js`, `20` `.css`, `2` `.html`, `6` `.json` + manual)* |

### Cross-Platform Continuous Integration & Automated Verification (`.github/workflows/test.yml`)
Every push and pull request executes two parallel verification matrices across **`ubuntu-latest`**, **`macos-latest`**, and **`windows-latest`**:
1. **`engine` matrix:** `npm run lint` (`Biome`) → `npm run test` (**19 test files · 142 passing Vitest tests in ~1.28s**) → `npm run build` (`tsc && vite build`).
2. **`shell` matrix:** `cargo test --lib` → `cargo clippy --all-targets -- -D warnings` (enforcing zero compiler/Clippy warnings across Linux GTK, macOS AppKit, and Windows Win32 targets).

---

## 3. Deterministic Music-Theory Pipeline (`src/engine/`)

The TypeScript engine isolates domain logic into a deterministic, DOM-free pipeline (`src/engine/pipeline.ts`) so harmonic evaluation runs identically in headless automated tests, browser previews, and desktop builds:

* **Phrase-Level Contextual Harmonization (`harmonizeBars`):**
  Uses a seeded `mulberry32` PRNG (`barSeed` derived deterministically from base seed and bar index) across full multi-bar phrases. Each bar inspects prior chord choices, locked bass pitch classes, locked chord tones, and timeline slots (`THEORY_BAR_TICKS` and `MIDI_BAR_TICKS` cleanly separated in `src/engine/theory/timespan.ts`).
* **Four-Stage Rule Evaluation per Bar (`harmonize`):**
  1. **`filterPool(context)`:** Narrows candidate chord symbols using key-signature spelling (`src/engine/theory/signatures.ts` 15-key signature map) and flat/sharp enharmonic rules (`pitch.ts`).
  2. **`scorePool(context)`:** Accumulates deterministic scores and explainable reason strings across active rules.
  3. **Deterministic Tie-Breaking:** Selects among top-scoring candidates via seeded `mulberry32` sampling.
  4. **`adaptChord(chord, context)`:** Applies post-selection voicings, slash-bass substitutions, and rule adaptations.

### Rule Porting & Parity Status (`src/engine/catalog.ts`)
* **16 / 34 Harmonic Engines Ported & Score-Parity Verified:**
  Core Harmonization (`core`), Diatonic Triads (`diatonic-triads`), Controlled Dissonance (`dissonance`), Functional Harmony (`functional`), Secondary Dominants (`dominants`), Chord Substitutions (`subs`), Modal Harmony (`modal`), Modal Modulation (`modal-mod`), Pedal Notes (`pedal`), Modal Interchange (`interchange`), Chord Transformations (`neo` — Neo-Riemannian), Mediants (`mediants`), Polymodal Chromaticism (`polymodal`), Parallel Harmony (`parallel`), Circle of Fifths (`fifths`), and Free Harmonization Colors (`colors`).
* **18 Remaining Prototype Rules Formally Cataloged:**
  Free Pitch Sets, Modulation Types, Voice-Leading, Chord Cycles, Chromatic Approach Chords, Chromatic Bass Line, Triads, Seventh Chords, Sus Chords, Sus 7 Chords, Inversions, Extended Inversions, Chords by Seconds, Fourths and Fifths, Tonal Polychords, Polytonal Polychords, Split Chords, and Live Color Injections.

---

## 4. Native Rust Shell & OS-Native DAW Drag-and-Drop FFI (`src-tauri/src/`)

Standard web runtimes cannot drag dynamically generated files natively onto external DAW windows. Harmony Box Studio solves this in **Rust (Edition 2024)** using Tauri v2 and platform-specific native OS FFI:

* **Binary Standard MIDI File Validator & Atomic Clip Stager (`src-tauri/src/midi.rs`):**
  * Validates every outgoing `.mid` buffer prior to disk staging (`validate_smf`): enforces `MThd` 6-byte header, SMF Format `0` / `1`, non-zero track counts, exact `MTrk` chunk boundaries, truncation rejection, and a `5 MB` maximum payload limit.
  * Writes clips atomically (`OpenOptions::create_new(true)`) with nanosecond timestamps and an `AtomicU64` sequence counter inside the OS application cache (`write_unique_clip`), automatically pruning clips older than one hour.
* **macOS AppKit Objective-C FFI (`src-tauri/src/os_drag/macos.rs`):**
  * Defines a custom `HarmonyBoxDragSource` Objective-C class via `objc2::define_class!` implementing `NSObjectProtocol` and `NSDraggingSource` (`MainThreadOnly`).
  * Extracts `RawWindowHandle::AppKit`, wraps the staged `.mid` path in an `NSURL` `NSPasteboardWriting` item with a 32×32 drag preview icon, synthesizes a `LeftMouseDragged` `NSEvent`, and initiates `beginDraggingSessionWithItems_event_source` directly on the `NSView`.
* **Windows Win32 COM/OLE Shell Drag (`src-tauri/src/os_drag/windows.rs`):**
  * Canonicalizes staged paths via `dunce`, initializes OLE safely via `OnceLock`, resolves a Win32 Shell `IDataObject` (`ILCreateFromPathW` → `SHCreateShellItemArrayFromIDLists` → `BindToHandler(BHID_DataObject)`), implements `IDropSource_Impl`, and executes native `DoDragDrop(..., DROPEFFECT_COPY)`.
* **Linux (`gtk` 0.19):**
  * Native GTK desktop shell target compiled and verified cleanly under CI (`cargo test --lib` & `cargo clippy`).
