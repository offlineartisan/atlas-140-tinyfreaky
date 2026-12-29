# atlas-140-tinyfreaky

**Four engines** · Blend plucked, metallic, vowel and FM layers.

![Atlas 140 Four engines West Coast Modular CLAP editor with String, Modal, Vowel and Index controls](docs/screenshot.png)

[More in Wavetables and textures](https://github.com/offlineartisan/gedk-atlas#wavetables-and-textures) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [MagicStino/TinyFreaky](https://github.com/MagicStino/TinyFreaky) (MIT) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered West Coast Modular UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — MicroFreak-ish 8-voice synth packing 16 engines (Karplus-Strong, Modal, Formant, Speech, FM) + Akai Force port

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-140-tinyfreaky/releases) page:

- **Linux (`x86_64`)**: `atlas-140-tinyfreaky-linux-x86_64.clap.tar.gz` — extract `atlas-140-tinyfreaky.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-140-tinyfreaky-macos-arm64.clap.tar.gz` — extract `atlas-140-tinyfreaky.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **West Coast Modular** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
