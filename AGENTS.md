# AGENTS.md — AcousticMesh Handoff Guide

## Purpose
Instant project context for picking up **AcousticMesh** in a new conversation without re-explaining decisions.

## Key Decisions (Already Locked)
- **Unified Repo:** Combines **SurroundMesh** (multi-phone spatial speaker playback) and **ChoirMic** (multi-phone time-aligned wireless recorder) because both share the exact same offline **`TimeSync` + `Chirp DSP` Rust core**.
- **100% Offline:** Uses Local-Only Hotspot / shared Wi-Fi LAN / Wi-Fi Direct. Zero servers, zero accounts, zero internet.
- **Tech Stack:**
  - Core math/sync/DSP/mixer: **`Rust`** (`acousticmesh-core`, bridged via `UniFFI` / C ABI).
  - Android real-time audio: **`C++` with `Oboe` (`AAudio`)** — strictly wait-free callbacks (no allocations, locks, logs, or JNI inside `onAudioReady`).
  - Android UI/networking: **`Kotlin` + `Jetpack Compose`** (with `WIFI_MODE_FULL_LOW_LATENCY`).
  - Future iOS port: **`Swift` + `CoreAudio`**.
- **Critical Architectural Rules:**
  - Always estimate **both clock offset AND drift rate (`skew_ppm`)** — without drift compensation phones echo after ~1–2 minutes.
  - Pre-distribute audio tracks over local TCP before playback (never live-stream raw PCM blindly over group Wi-Fi).
  - Warn users not to use Bluetooth A2DP speakers (unpredictable codec buffers ruin millisecond alignment).
  - Keep a manual `±30 ms` nudge slider per phone alongside acoustic chirp auto-calibration because Android OEM hardware latencies differ wildly.
  - For ChoirMic, always record locally to disk and transfer/mix post-session so Wi-Fi blips never cause dropped audio samples.

## Recommended First Task in a New Chat
Start **Phase 0** in [`docs/ROADMAP.md`](docs/ROADMAP.md):
1. Scaffold `core/` (`acousticmesh-core`) with `timesync.rs` + `protocol.rs`.
2. Write simulation tests modeling asymmetric Wi-Fi jitter and `±40 ppm` clock drift; verify `< 0.5 ms` recovered error.
3. Move to Phase 1 (2-phone Android UDP sync bench) before writing any complex UI.

## Full Docs
- [`README.md`](README.md)
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- [`docs/MODES.md`](docs/MODES.md)
- [`docs/ROADMAP.md`](docs/ROADMAP.md)
