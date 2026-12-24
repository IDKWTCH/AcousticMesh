# AcousticMesh Modes

## Mode A — SurroundMesh (Spatial Multi-Phone Playback)

Turns 2–10 nearby phones into a unified, echo-free wireless speaker array — zero internet, zero Bluetooth pairing.

### User Flow
1. Host picks a local audio file (MP3/FLAC/AAC/OGG/WAV).
2. Friends join via QR code (Local-Only Hotspot or shared Wi-Fi).
3. Compressed track transfers once over local TCP (`~1–2 seconds` over Wi-Fi!).
4. Optional **Auto-Calibrate (2s chirp):** phones beep sequentially and auto-measure relative distances + output delay offsets.
5. Host presses **Play**:
   - Host schedules `start_at_host_ns = now + 800ms` so every phone pre-fills its ring buffer.
   - Everyone starts at the exact same millisecond, with continuous micro-resampling keeping drift locked to `< 2 ms`.

### Spatial Modes
- **Unison Wall (Loud Sync):** Every phone plays identical mono/stereo mix for pure loudness at a camp/park.
- **True Stereo / Surround Pan:** Assign roles (`Left`, `Right`, `Center/Vocal`, `Rear L`, `Rear R`) — or auto-assign from chirp geometry!
- **Delay Alignment ("Sweet Spot"):** Optionally delay closer phones so sound arrives simultaneously at the listener seat.

### Manual Fine-Tune Control
- Per-phone `±30 ms` nudge slider (essential fallback for phones with odd hardware speaker latency or noisy wind outdoors).

---

## Mode B — ChoirMic (Wireless Multi-Track Studio Recorder)

The exact reverse of SurroundMesh: turns 2–6 phones on a table into a synchronized wireless podcast / band jam / hangout studio.

### User Flow
1. Friends place their phone near themselves (speaker/instrument/vocalist).
2. Host presses **Record** — `TimeSync` aligns the exact `start_at_host_ns` frame and inserts a subtle optional clapper/chirp sync marker at `t = 0`.
3. Each phone records **locally** to lossless `48 kHz / 16-bit WAV` (or FLAC) on internal storage — zero dropped Wi-Fi audio packets!
4. When Host hits **Stop**, raw stems (or compressed preview stems) transfer to Host over local Wi-Fi.

### Post-Session Mixer (`core/src/mixer.rs`)
1. **Exact Alignment & Drift Removal:** Cross-correlate against `TimeSync` timestamps (+ start chirp if enabled) and resample each track to eliminate quartz clock drift over 30–60 minute sessions!
2. **Smart Ducking / Auto-Gating:**
   - Compute short-frame RMS envelope across all tracks.
   - Boost the phone closest to the active speaker/instrument while smoothly ducking bleed/echo from farther phones (`-12 dB` to `-20 dB`, gentle attack/release so laughs and crosstalk still sound natural!).
3. **Export Options:**
   - **Mixed Stereo Podcast/Jam WAV/AAC** (with subtle left-to-right panning per phone!).
   - **Aligned Multi-Track ZIP** (perfect for dropping straight into Audacity / DaVinci / Reaper / FL Studio).

---

## Future Companion Hook — BulletRig (Matrix Bullet-Time Camera)
The exact same `acousticmesh-core::timesync` crate can power a future **multi-phone synchronized camera shutter / 60fps timestamped frame grabber** (`BulletRig`), aligning frames from 5–8 phones in a semicircle to render a 3D Matrix-style Bullet-Time video!
