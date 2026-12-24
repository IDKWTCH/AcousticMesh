# AcousticMesh Architecture

## 1. Offline Local TimeSync Engine (`core/src/timesync.rs`)

Because phones have independent quartz oscillators (typically drifting `±20–50 ppm`, i.e., `1.2–3 ms/minute` relative to each other!), **a single start command is never enough**. Within 2 minutes phones noticeably echo unless you continuously estimate both **offset** and **drift rate**.

### 1.1 NTP-Style 4-Timestamp Exchange (Over Local UDP)
Every `1000 ms` (or burst `20` probes during initial lock):
- Host sends `SyncPing { seq, t1_host_ns }`
- Client records `t2_client_ns` upon receive, sends `SyncPong { seq, t1, t2, t3_client_ns }`
- Host records `t4_host_ns` upon receive
- Compute:
  - `rtt = (t4 - t1) - (t3 - t2)`
  - `offset = ((t2 - t1) + (t3 - t4)) / 2`

### 1.2 Outlier Rejection & Drift Regression
Wi-Fi packets have asymmetric power-save spikes. Keep a rolling window of the last `32` probes:
1. Discard probes above the **25th–35th percentile RTT threshold** (keeps only clean, fast round trips!).
2. Fit a linear model `offset(t) = offset_0 + skew_ppm * (t - t_ref)` via **weighted least squares / Huber / trimmed regression**.
3. Map any target host timestamp `T_host` to local monotonic clock (`CLOCK_MONOTONIC` / `AAudioStream_getTimestamp`):
   ```text
   T_local = T_host + offset_0 + skew_ppm * (T_host - t_ref)
   ```
4. **Target accuracy:** `< 1.0–2.0 ms` RMS over local Wi-Fi Direct / AP hotspot (well below human perceptual echo fusion threshold!).

## 2. Acoustic Chirp Distance Calibration (`core/src/chirp.rs`)

Used in **SurroundMesh** to eliminate acoustic propagation delay (`~2.9 ms per meter` at speed of sound `v ≈ 343 m/s`) and optionally discover relative speaker layout:
1. Each phone plays a short `50 ms` Hann-windowed **linear FM chirp** (e.g., `2 kHz → 8 kHz` audible calibration chirp, or optional `15–19 kHz` near-ultrasonic test).
2. All other phones capture the mic stream and compute **GCC-PHAT (Generalized Cross-Correlation with Phase Transform)** to locate the direct-path arrival peak even in reverberant rooms!
3. Compare measured arrival time against `TimeSync`-predicted emit time:
   ```text
   distance_m = (t_arrival_synced - t_emit_synced) * 343.0
   ```
4. **Hardware Latency Compensation:** Measure each phone's internal `mic + speaker` loopback latency once (or allow a quick 1-second manual tap-calibration slider `±20 ms`!). Phones vary wildly across Android OEMs (`15 ms` to `80 ms` output latency!).

## 3. Real-Time Audio Threading Rules (Zero-Glitch!)

Real-time audio callbacks (`Oboe::onAudioReady` on Android, `AUGraph`/`AVAudioSourceNode` on iOS) must be strictly **wait-free**:
- **Forbidden inside audio callback:** heap allocations (`malloc`/`new`/`Vec::push`), mutex locks, logging, file I/O, network syscalls, JNI calls back into JVM.
- **Required pattern:**
  - Decode/stream PCM frames on a worker thread into a **lock-free SPSC ring buffer**.
  - Inside the audio callback, read exact sample count, apply dynamic drift compensation (**micro-resampling via linear/cubic interpolation** adjusting playback rate by `1.0 ± skew_ppm`), and output directly.
  - On Android, request `PerformanceMode::LowLatency` + `SharingMode::Exclusive` via **`Oboe` (`AAudio`)**; handle stream disconnects/restarts gracefully (headset plug/unplug).

## 4. Local Discovery & Media Distribution (`core/src/protocol.rs`)

Zero internet required:
- **Preferred:** Host creates an **Android Local-Only Hotspot** (or all phones join an existing LAN/Wi-Fi router). **QR Code** encodes SSID/passphrase + host IP + UDP control port + room secret.
- **Alternative:** `Wi-Fi Direct` / `NSD` (`mDNS`) discovery when routerless.
- **Important for SurroundMesh:** Never stream uncompressed PCM over flaky group Wi-Fi live if you don't have to — **pre-distribute** the compressed track (AAC/FLAC/Opus/MP3) over local TCP before hitting Play, then only transmit tiny clock-sync & control UDP packets during playback!

## 5. Android & iOS Caveats
- **Android OEM Latency Fragmentation:** Devices differ sharply in `AAudio` vs `OpenSL ES` buffer sizes and Bluetooth vs speaker latency. **Force speaker output** (warn users Bluetooth A2DP breaks millisecond sync due to codec buffers!).
- **Wi-Fi Power Saving:** Acquire `WifiLock(WIFI_MODE_FULL_LOW_LATENCY)` during active sync sessions so UDP jitter stays flat instead of spiking to `100+ ms`.
- **Target Hardware:** Runs with minimal CPU (< 5% of one core for DSP/sync). Test across different SoCs (e.g., Dimensity 8400-Ultra flagship/upper-mid vs. older Snapdragon budget phones) to confirm real OEM output-latency calibration.
