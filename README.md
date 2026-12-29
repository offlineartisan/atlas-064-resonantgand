# atlas-064-resonantgand

**Soundboard** · Couple three detuned strings to a soundboard.

![Atlas 064 Soundboard CLAP editor with Hammer, Bridge, Decay and Duplex controls](docs/screenshot.png)

[More in Keys and strings](https://github.com/offlineartisan/gedk-atlas#keys-and-strings) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [cyrcule/ResonantGand](https://github.com/cyrcule/ResonantGand) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Sample-free physical-modeling virtual grand piano

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-064-resonantgand/releases) page:

- **Linux (`x86_64`)**: `atlas-064-resonantgand-linux-x86_64.clap.tar.gz` — extract `atlas-064-resonantgand.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-064-resonantgand-macos-arm64.clap.tar.gz` — extract `atlas-064-resonantgand.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=64 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_064_resonantgand.so` to `atlas-064-resonantgand.clap`.
On macOS, package `target/release/libatlas_064_resonantgand.dylib` into `atlas-064-resonantgand.clap/Contents/MacOS/atlas-064-resonantgand`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
