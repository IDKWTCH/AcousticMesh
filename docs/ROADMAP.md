# AcousticMesh Roadmap

## Phase 0 — Core TimeSync Crate (`acousticmesh-core`)
- [ ] Initialize Rust crate `core/` with `timesync.rs` (4-timestamp UDP exchange, percentile RTT filter, Huber/trimmed linear drift regression).
- [ ] Add deterministic simulation tests verifying `< 0.5 ms` error under synthetic jitter + `±40 ppm` clock skew.
- [ ] Define `protocol.rs` framing (room control, sync ping/pong, asset transfer manifest).

## Phase 1 — 2-Phone Android Sync Benchmark
- [ ] Build minimal Android app (`Kotlin` + `Jetpack Compose`) with Local-Only Hotspot / LAN discovery & QR code join.
- [ ] Add `WifiLock(WIFI_MODE_FULL_LOW_LATENCY)`.
- [ ] Stream live `offset_ms`, `skew_ppm`, `rtt_p25_ms` telemetry between 2 physical phones; confirm stability over 10 minutes.

## Phase 2 — SurroundMesh MVP (Playback!)
- [ ] Integrate **C++ `Oboe` (`AAudio`)** low-latency output engine via JNI bridged to Rust ring buffer.
- [ ] Pre-distribute local audio file over TCP and decode to PCM queue.
- [ ] Add scheduled sample-accurate start + continuous drift micro-resampling.
- [ ] Add per-phone `±30 ms` manual latency nudge slider for OEM hardware compensation.
- [ ] Test **Unison Wall** and **Left/Right Stereo** modes on 2–4 phones.

## Phase 3 — Acoustic Chirp Auto-Calibration
- [ ] Implement `chirp.rs` (Hann-windowed linear FM chirp + `GCC-PHAT` matched filter).
- [ ] Auto-measure device speaker/mic delay offset and inter-phone distances (`d = 343 * Δt`).
- [ ] Add **Sweet-Spot** delay alignment option.

## Phase 4 — ChoirMic MVP (Multi-Track Recording!)
- [ ] Extend C++ `Oboe` layer for synchronized `48 kHz` local WAV/FLAC capture.
- [ ] Implement `mixer.rs` (drift-corrected resampling, envelope-based **Smart Ducking / Auto-Gating**, stereo panning).
- [ ] Export both **Ready-to-Share Stereo Mix** and **Aligned Multi-Track ZIP**.

## Phase 5 — Cross-Platform iOS Port
- [ ] Bind `acousticmesh-core` to Swift via `UniFFI`.
- [ ] Implement `CoreAudio` / `AVAudioEngine` backend and test Android ↔ iOS mixed rooms.
