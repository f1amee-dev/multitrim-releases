# MultiTrim Releases

Official public release repository for **[MultiTrim](https://multitrim.app)**, a desktop lossless batch audio trimmer and silence remover for macOS, Windows, and Linux.

MultiTrim removes leading and trailing silence from whole folders of audio files without avoidable re-encoding. Supported formats:

- **MP3** (direct MPEG frame copy, bit-reservoir step-back, Xing/Info VBR rebuild, ID3v1/v2 preserved, WAV-embedded MP3, lossless `global_gain`) - [MP3 trimming details](https://multitrim.app/trim/mp3)
- **FLAC** (whole-frame copy, STREAMINFO / SEEKTABLE / CUESHEET updates) - [FLAC trimming details](https://multitrim.app/trim/flac)
- **WAV & RF64** (block-aligned sample cuts, RIFF/fact/ds64 updates) - [WAV trimming details](https://multitrim.app/trim/wav)
- **AIFF & AIFC** (block-aligned sample cuts, COMM/SSND updates) - [AIFF trimming details](https://multitrim.app/trim/aiff)
- **M4A (AAC & ALAC) and raw ADTS AAC** (sample copy with rebuilt MP4 sample tables and edit lists) - [M4A trimming details](https://multitrim.app/trim/m4a)
- **Ogg Vorbis** (whole-page copy with rewritten sequence numbers, granule positions, and CRCs) - [Ogg trimming details](https://multitrim.app/trim/ogg)

## Downloads & Links

- Website: https://multitrim.app
- Mac App Store: https://apps.apple.com/app/id6751948268
- Windows x64 installer: https://multitrim.app/download/windows
- Linux x64 AppImage: https://multitrim.app/download/linux
- Account & licenses: https://dashboard.multitrim.app
- Batch silence removal guide: https://multitrim.app/batch-remove-silence
- Comparisons: [mpTrim (MP3Trim) alternative](https://multitrim.app/mptrim-alternative) | [mp3DirectCut alternative](https://multitrim.app/mp3directcut-alternative)

## About This Repository

App source code is maintained privately. This repository hosts public desktop release archives (`.dmg`, `.exe`, `.AppImage`, `.deb`, and updater metadata) referenced by the MultiTrim release pipeline.

When verifying a downloaded installer, compare its SHA256 checksum against the value published in the release metadata before installing.
