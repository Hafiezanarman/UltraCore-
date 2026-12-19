# Changelog

## 1.0.1

- Fixed WebUI bridge on hosts where one-argument `ksu.exec` returns only the last stdout line.
- Added bridge discovery across frames, retry, and JSON/array output normalization.
- Added managed auto-add list for engine-detected games.
- Added optional display refresh preference lock with restore ledger.
- Added RGB hero wordmark and the UltraCore banner.
- Added META-INF recovery installer files and `update.json` metadata.
- Hardened runtime files with `umask 077` (directories `0700`, files `0600`).

## 1.0.0

- Initial UltraCore release.
- Hardware detection for CPU, GPU, RAM, storage, EAS, UClamp, STune, thermal and battery.
- Smart daemon with single-instance supervisor, backoff recovery and adaptive profiles.
- Balanced, Performance, Gaming and Battery Saver profiles.
- Reversible foreground/background priority tuning and rate-limited cache trimming.
- Managed auto-add list for engine-detected games.
- Optional display refresh preference lock.
- AMOLED Liquid Glass WebUI with live monitor, FPS measurement, controls and logs.
- WebUI bridge handles hosts that return only the last command output line, and discovers bridges across frames.
- Magisk, KernelSU and KernelSU-Next support on ARM64, Android 12-17.
