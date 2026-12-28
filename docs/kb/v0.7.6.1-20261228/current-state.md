# v0.7.6.1 State Snapshot — 2026-12-28

Patch release snapshot for **v0.7.6.1** (following v0.7.6, snapshot
`v0.7.6-20261228`) on the 120 Hz Metal V2 baseline. Fixes a `SIGPIPE
(141)` false failure in GitHub Actions `Build Artifacts` during
`libArmCpu.a` `ICC_SGI1R_EL1` disassembly verification. The live
overview is `docs/kb/current-state.md`.

## Highlights in v0.7.6.1

- **CI / Linux bootstrap `SIGPIPE (141)` fix** — Updated
  `tooling/linux/bootstrap-k27-linux.sh` to capture `llvm-objdump -d`
  output into a local shell variable before running
  `grep -qiE 'icc_sgi1r_el1|s3_0_c12_c11_5' <<<...`, eliminating
  `set -euo pipefail` `SIGPIPE (141)` false failures while accepting
  both symbolic and encoded forms of `ICC_SGI1R_EL1`.
- **Trilingual README release freshness** — Updated the upgrade example
  tag in `README.md`, `README.en.md`, and `README.zh-TW.md` to
  `v0.7.6 → v0.7.6.1` (support matrix unchanged: 27 aligned rows,
  23 ✅ / 3 🔧 / 1 ⏳).

## Carried forward (3 issues)

- **AUDIO-003** (`in_progress`) — Siri microphone: IOAudio2 DataSource
  controls missing on the published capture device; forensics complete,
  fix pending real-device verification.
- **GPU-005** (`in_progress`) — Electron/ANGLE partial rendering in QQ on
  Metal V2; isolation continues.
- **DISPLAY-004** (`in_progress`) — PR #7 DMA4 hardware cursor reverted
  at `97d05d6`; real-device stutter isolation still pending.
