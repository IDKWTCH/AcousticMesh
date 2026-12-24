# AcousticMesh

> Offline millisecond-synced multi-phone audio engine powering **SurroundMesh** (spatial surround speaker array) and **ChoirMic** (time-aligned multi-track wireless recorder).

## خلاصه پروژه (فارسی)

**AcousticMesh** یک هسته‌ی مشترک برای هم‌زمان‌سازی ساعتِ چند گوشی در سطح میلی‌ثانیه (کاملاً آفلاین، بدون اینترنت و سرور) است که دو مودِ خفن و مکمل را روی هم سوار می‌کند:

1. **SurroundMesh (پخش هم‌زمان / اسپیکر ساراند واقعی):** چند گوشی کنار هم یک آهنگ را بدون اکو پخش می‌کنند! قبل از شروع، هر گوشی یک پالس صوتی کوتاه (`Chirp`) می‌فرستد تا **فاصله‌ی فیزیکی واقعی گوشی‌ها** از روی سرعت صوت محاسبه شود و تأخیر پخش دقیقاً جبران شود.
2. **ChoirMic (ضبط هم‌زمان / استودیوی پادکست و موزیک جیبی):** برعکس حالت قبل! گوشی‌های دور میز همه هم‌زمان ضبط می‌کنند؛ بعد از اتمام، `Clock Drift` تصحیح می‌شود و با **Smart Ducking** صدای گوشیِ نزدیک‌ترین گوینده/ساز تمیز و ایزوله شده و یک میکس استریو/چندکاناله (Multi-Track) تحویل می‌دهد.

> **مزیت مهندسی:** هم‌زمان‌سازیِ `TimeSync` در Rust فقط یک بار نوشته می‌شود و بعداً حتی می‌توان از آن برای پروژه‌ی دوربینِ چندزاویه‌ای (**BulletRig / Matrix Bullet-Time**) هم استفاده کرد!

---

## Chosen Tech Stack

| Layer | Technology | Why |
|---|---|---|
| **TimeSync & DSP Core** | **Rust** (shared via `UniFFI` / C ABI) | Zero-GC clock-offset estimation, linear-regression drift correction, `GCC-PHAT` chirp cross-correlation, lock-free SPSC ring buffers, and post-session multi-track mixing/ducking. |
| **Android Real-Time Audio** | **C++ (`Oboe` / `AAudio`)** + **Kotlin (`Jetpack Compose`)** | Sub-10ms exclusive/low-latency audio callbacks without JVM garbage-collection jitter. |
| **Local Transport** | **LAN UDP / Wi-Fi Direct / Local Hotspot** | Direct peer-to-peer sync & file transfer with zero internet dependency (`NSD`/`mDNS` discovery + QR fallback). |
| **iOS (Planned)** | **Swift** + **`CoreAudio` / `AVAudioEngine`** | Reuses the exact same Rust `timesync` + `dsp` core. |

## Architecture Overview

```mermaid
flowchart TB
    subgraph Core["Shared Rust Core (acousticmesh-core)"]
        TS["TimeSync Engine (UDP Offset + Drift Regression)"]
        CH["Acoustic Chirp Ranging (GCC-PHAT)"]
        RB["Lock-Free Ring Buffer / Scheduler"]
        MX["Multi-Track Aligner & Smart Ducking Mixer"]
    end

    subgraph Modes["Two Modes on One Engine"]
        SM["SurroundMesh\nSpatial Multi-Phone Playback"]
        CM["ChoirMic\nWireless Multi-Track Recording"]
    end

    subgraph Native["Native Real-Time Audio Layer"]
        OB["Android: C++ Oboe (AAudio) + Kotlin UI"]
        CA["iOS (Planned): CoreAudio + SwiftUI"]
    end

    TS --> SM
    TS --> CM
    CH --> SM
    RB --> SM
    RB --> CM
    MX --> CM
    SM --> OB
    CM --> OB
    SM -.-> CA
    CM -.-> CA
```

## Documentation Index

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — `TimeSync` UDP protocol, clock-drift regression, `GCC-PHAT` chirp calibration, real-time audio threading rules, Wi-Fi Direct / Hotspot discovery, and OS constraints.
- [`docs/MODES.md`](docs/MODES.md) — Deep dive into **SurroundMesh**, **ChoirMic**, and the future companion **BulletRig** hook.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — Phased implementation plan starting with a 2-phone UDP sync benchmark.
- [`AGENTS.md`](AGENTS.md) — Quick-start context file for continuing development in future chats.

## Planned Repository Structure

```text
AcousticMesh/
├── core/                  # Rust crate (acousticmesh-core): timesync, chirp DSP, mixer
│   ├── src/
│   │   ├── timesync.rs    # NTP-style UDP ping/pong + RANSAC/trimmed regression drift
│   │   ├── chirp.rs       # Linear FM chirp generator + GCC-PHAT correlator
│   │   ├── protocol.rs    # Discovery, control frames, chunked asset transfer
│   │   ├── ring_buf.rs    # Sample-accurate schedule helpers
│   │   └── mixer.rs       # ChoirMic drift resampling + smart ducking/gating
│   └── Cargo.toml
├── android/               # Kotlin UI + C++ Oboe JNI real-time audio engine
├── ios/                   # Future Swift + CoreAudio shell
└── docs/
    ├── ARCHITECTURE.md
    ├── MODES.md
    └── ROADMAP.md
```

## Quick Status

- **Current Stage:** Blueprint / Pre-code specification
- **Next Concrete Milestone:** Phase 1 — `timesync-rs` + 2-phone Android UDP clock-offset & drift bench verifying `< 2 ms` sync error.
