# v0.7.6 State Snapshot — 2026-12-28

Release snapshot for **v0.7.6** (following v0.7.5, snapshot
`v0.7.5-20261226`) on the 120 Hz Metal V2 baseline. Consolidates
SM8750 hardware deep sleep (PR #20), HyperOS 4 67W MiPPS / PPS fast
charging and sleep-cancel hardening (PR #16), `PianoStatus.app` menu
bar telemetry integrated into default pure-Linux parity staging
(PR #31), and synced trilingual READMEs crediting OnePlus Pad 2 Pro
(`yzddmr6/onepluspad-2pro-macos`). The live overview is
`docs/kb/current-state.md`.

## Highlights in v0.7.6

- **SM8750 hardware deep sleep & wake safety (PR #20)** — Integrated
  RPMh DRV-2 active/sleep/wake batch control, PDC v3.2+ wake IRQs,
  `DpuCold` panel cold wake, and `CXSD` / `DDR` self-refresh support
  (`k27/0083` with direct GICD MMIO writes removed and SDAM2 `0xa8` wake
  breadcrumbs), plus `k27/0091` reset-cause forensics and reserved-RAM
  panic record capture. Restores `PianoDwc3` cleanly on CXSD wake and
  gates `NativeUfs` GCC sleep clocks with full unclocked MMIO guards
  (`RootPower.h` / `RootCommands.h`), reap-before-timeout handling, and
  `thread_call_cancel` deadlock prevention.
- **HyperOS 4 67W MiPPS / PPS fast charging & wake hardening (PR #16)** —
  Integrated OS4 charging protocol/safety/thermal contract updates and
  `k273/0032` instant sleep-cancel / DarkWake timestamp handling, plus
  relinked MiPPS partial-scan gating, blank touchpad swipe suppression,
  stale cancel-timestamp clearing, and immediate QRTR polling on ADSP
  wake.
- **`PianoStatus.app` menu bar telemetry & default staging (PR #31)** —
  Restored `PianoStatus.app` (`0.7.5`) with charging protocol tiers,
  power/thermal telemetry fallbacks, HTTPS GitHub release URL checks,
  `_screenAsleep` / `_systemAsleep` DarkWake separation, `hasVbus`
  unplug cleanup guard, missing `panel.expand.more/less` localization
  keys, idempotent read-only tree builds, and default integration into
  `stage.py`, `stage-full-parity-linux.sh`, and `build-all-linux.sh`
  (with `--skip-status` / `PIANO_STATUS=0` opt-out and symlink-safe
  path validation).
- **Trilingual README sync & upstream attribution** — Updated
  `README.md`, `README.en.md`, and `README.zh-TW.md` (27 aligned rows:
  23 ✅ / 3 🔧 / 1 ⏳) to reflect sleep/wake verification, OS4 67W
  charging, and `PianoStatus.app`, explicitly crediting
  `yzddmr6/onepluspad-2pro-macos` (OnePlus Pad 2 Pro) as the core
  SM8750 / Adreno 830 reference.

## Carried forward (3 issues)

- **AUDIO-003** (`in_progress`) — Siri microphone: IOAudio2 DataSource
  controls missing on the published capture device; forensics complete,
  fix pending real-device verification.
- **GPU-005** (`in_progress`) — Electron/ANGLE partial rendering in QQ on
  Metal V2; isolation continues.
- **DISPLAY-004** (`in_progress`) — PR #7 DMA4 hardware cursor reverted
  at `97d05d6`; real-device stutter isolation still pending.
