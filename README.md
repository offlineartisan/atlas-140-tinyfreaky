# atlas-140-tinyfreaky

**Four engines** · Blend plucked, metallic, vowel and FM layers.

![Atlas 140 Four engines CLAP editor with String, Modal, Vowel and Index controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [MagicStino/TinyFreaky](https://github.com/MagicStino/TinyFreaky) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — MicroFreak-ish 8-voice synth packing 16 engines (Karplus-Strong, Modal, Formant, Speech, FM) + Akai Force port

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-140-tinyfreaky/releases) page:

- **Linux (`x86_64`)**: `atlas-140-tinyfreaky-linux-x86_64.clap.tar.gz` — extract `atlas-140-tinyfreaky.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-140-tinyfreaky-macos-arm64.clap.tar.gz` — extract `atlas-140-tinyfreaky.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=140 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_140_tinyfreaky.so` to `atlas-140-tinyfreaky.clap`.
On macOS, package `target/release/libatlas_140_tinyfreaky.dylib` into `atlas-140-tinyfreaky.clap/Contents/MacOS/atlas-140-tinyfreaky`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
