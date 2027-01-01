# v1.0.0-rc State Snapshot — 2026-12-30

Release candidate snapshot for **v1.0.0-rc** (*Spinning Earth*, tag
`b936197`, following `v0.7.6.1`, snapshot `v0.7.6.1-20261228`).
Introduces the pure-Linux one-click graphical installer and the 144 Hz
Adreno 830 rendering pipeline for Xiaomi Pad 8 Pro (SM8750). The live
overview is `docs/kb/current-state.md`.

## Highlights in v1.0.0-rc

- **One-click installer & Silk2 dual-boot** — Temporary fastboot boot
  via `fastboot boot piano-installer.img` with Wi-Fi setup, interactive
  partition sizing, Ed25519 signature verification (`PREBUILT-SHA256SUMS`
  + `.sig` + `release.pub`), and 60 FPS Silk2 UEFI menu with BootGuard
  auto-rollback.
- **Full hardware SKU & ecosystem baseline** — Supports 8 / 12 / 16 /
  24 GB RAM and 256 / 512 / 1024 GB storage with 144 Hz Adreno 830
  rendering pipeline, dual 1080p30 cameras, Touch ID, 67W MiPPS fast
  charging, deep sleep, Wi-Fi 7, Bluetooth, quad speakers, pogo keyboard
  and trackpad, `PianoStatus`, and optional GPL-3.0 `RecognizeMe-piano`
  Face ID.

## Carried forward (3 issues)

- **AUDIO-003** (`in_progress`) — Siri microphone: IOAudio2 DataSource
  controls missing on the published capture device.
- **GPU-005** (`in_progress`) — Electron/ANGLE partial rendering in QQ.
- **DISPLAY-004** (`in_progress`) — PR #7 DMA4 hardware cursor reverted
  at `97d05d6`; real-device stutter isolation pending.
