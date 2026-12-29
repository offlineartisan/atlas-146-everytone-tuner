# atlas-146-everytone-tuner

**Bend expander** · Map tunings to independent pitch bends.

![Atlas 146 Bend expander CLAP editor with Tuning, Stretch, Bend and Velocity controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [vsicurella/everytone-tuner](https://github.com/vsicurella/everytone-tuner) (Unlicense) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Public-domain MIDI microtuning & MPE upscaler retuning polyphonic notes via per-channel pitchbend

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-146-everytone-tuner/releases) page:

- **Linux (`x86_64`)**: `atlas-146-everytone-tuner-linux-x86_64.clap.tar.gz` — extract `atlas-146-everytone-tuner.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-146-everytone-tuner-macos-arm64.clap.tar.gz` — extract `atlas-146-everytone-tuner.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=146 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_146_everytone_tuner.so` to `atlas-146-everytone-tuner.clap`.
On macOS, package `target/release/libatlas_146_everytone_tuner.dylib` into `atlas-146-everytone-tuner.clap/Contents/MacOS/atlas-146-everytone-tuner`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
