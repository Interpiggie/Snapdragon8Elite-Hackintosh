# v1.0.1-rc State Snapshot — 2026-12-31

Release candidate snapshot for **v1.0.1-rc** (public tag `4e6fbb4`,
following `v1.0.0-rc`, snapshot `v1.0.0-rc-20261230`) on the 144 Hz
Adreno 830 rendering pipeline. The live overview is
`docs/kb/current-state.md`.

## Highlights in v1.0.1-rc

- **Dual-boot self-heal & one-click restore** — Repairs `pack-selector`
  dual-boot entries during upgrade and adds the 5-button **Back to
  Android** restore action (restoring stock `boot`, clearing macOS/ESP
  partitions, and expanding `userdata` without formatting FBE data).
- **Universal dynamic RAM adoption** — Enables the 22 GiB dynamic
  memory ceiling with `+530 MiB` region0 reclaim across 8 / 12 / 16 /
  24 GB SKUs.
- **Full HyperOS 4 hardware video decode** — Adds multi-version
  `PianoVideo` firmware fingerprints, TrustZone `PAS(9)` fallback, and
  OTA firmware self-heal for missing `vpu35_4v.mbn` / `fs19xx.fsm`
  assets.
- **Read-only `PianoProject` OTA & desktop polish** — Introduces
  read-only `project-image.img` overlays with dual `DBRDISK1` joining,
  7-tier HiDPI with ColorSync, `PianoStatus` performance profile
  switching, third-party PD/QC fast charging, splash animation refresh,
  and installer download / resume / `PIANOESP` cleanup fixes.

## Carried forward (3 issues)

- **AUDIO-003** (`in_progress`) — Siri microphone: IOAudio2 DataSource
  controls missing on the published capture device.
- **GPU-005** (`in_progress`) — Electron/ANGLE partial rendering in QQ.
- **DISPLAY-004** (`in_progress`) — PR #7 DMA4 hardware cursor reverted
  at `97d05d6`; real-device stutter isolation pending.
