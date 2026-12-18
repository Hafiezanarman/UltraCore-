# UltraCore

**Advanced Android performance and optimization engine** with hardware detection, a battery-aware smart daemon, adaptive profiles and a premium AMOLED Liquid Glass WebUI.

- **Module ID:** `ultracore`
- **Version:** 1.0.0
- **Author:** CJ7xGAMING
- **Architecture:** ARM64 (`aarch64`)
- **Android:** 12–17 (SDK 31+)
- **Root:** Magisk, KernelSU, KernelSU-Next

UltraCore is built around one rule: **only act on capabilities the device actually exposes**. Every sysfs read is guarded. A missing node becomes an explicit `Unsupported`/unknown value, never a made-up number.

---

## What it does

### Detection

- CPU model, core count, governor (read-only), frequency range (read-only)
- GPU model/vendor, busy percentage and clock when the kernel exposes them
- RAM, swap, storage and I/O scheduler
- EAS, UClamp and STune availability
- Thermal zones (read-only), battery level/temperature/status
- Display resolution, refresh rate and screen state
- Foreground application and gaming workload detection (engine libraries, explicit list, managed auto list)

### Engine

- Four profiles: **Balanced**, **Performance**, **Gaming**, **Battery Saver**
- Adaptive profile selection from battery, gaming and load signals, with hysteresis
- Reversible foreground process priority tuning (`renice`)
- Conservative background priority management (never kills)
- Rate-limited Android cache trimming under real memory pressure
- Touch event activity sampling in Gaming profile
- Optional display refresh preference lock (120 Hz in the WebUI), applied only when the reported panel maximum supports it
- Per-cycle CPU, memory pressure, GPU, thermal and battery monitoring

### Daemon

- Single-instance supervisor + worker with an atomic lock
- Automatic worker restart with exponential backoff (bootloop-safe)
- Boot wait with timeout, adaptive polling, screen-off backoff
- Own log with rotation, clean stop/restart, restore of priority changes

### WebUI

- AMOLED black, Liquid Glass panels, purple/cyan accents, animated RGB hero wordmark, responsive layout
- Real system overview, engine status, live monitor, FPS measurement on demand
- Working controls for engine, daemon lifecycle, profiles, logs and reset
- Works through the KernelSU/KernelSU-Next WebUI bridge, or through the bundled localhost HTTP server on Magisk

---

## What it deliberately does **not** do

UltraCore never writes to:

- CPU governor or CPU frequency limits
- GPU frequency limits
- Voltage regulators
- Thermal throttling or thermal protection nodes

It does not flash kernels, modify the system partition, or claim FPS gains it has not measured. The only system-facing actions are scheduling priority (`renice`), Android's own `pm trim-caches`, the optional refresh-rate preference settings, and read-only telemetry.

**Measurement honesty:** FPS, frame time and slow-frame percentage come from SurfaceFlinger's presented-frame timestamps and are only shown when that API returns data. Touch activity is an event count, not a latency claim. The refresh lock is a display preference, not a guarantee that an app will render at that rate. Priority and refresh changes are tracked in restore ledgers and reverted when the engine stops.

---

## Requirements

| Requirement | Details |
|---|---|
| Architecture | ARM64 only |
| Android | 12–17 (SDK 31+) |
| Root manager | Magisk, KernelSU or KernelSU-Next |
| Shell | Android `sh` (mksh) |
| WebUI (Magisk) | `busybox httpd` applet, normally provided by Magisk's busybox |

---

## Installation

1. Download `UltraCore-v1.0.0.zip`.
2. Open Magisk / KernelSU / KernelSU-Next.
3. Go to **Modules → Install from storage** and select the ZIP.
4. Reboot.

The installer verifies ARM64 and Android SDK, sets executable permissions and prepares `/data/adb/ultracore`. Existing configuration is kept on upgrade. In recovery, where `/data` may not be available, runtime files are recreated on first boot by `post-fs-data.sh`.

The ZIP includes `META-INF/com/google/android/update-binary` and `updater-script`, so Magisk-compatible recovery installers can flash it as well as the Magisk app.

### First boot

`post-fs-data.sh` prepares directories and configuration. `service.sh` starts the daemon supervisor in the background. The module never blocks boot.

---

## Update notifications

`module.prop` points the root manager at:

```text
updateJson=https://raw.githubusercontent.com/Hafiezanarman/UltraCore-/main/update.json
```

Managers that support Magisk's `updateJson` metadata show an update when the remote `versionCode` is greater than the installed one. Support depends on the root manager and its version.

The GitHub repository must contain `update.json` on `main`, and `zipUrl` must point at a released, installable module ZIP:

```json
{
  "version": "1.0.0",
  "versionCode": 1,
  "zipUrl": "https://github.com/Hafiezanarman/UltraCore-/releases/download/v1.0.0/UltraCore-v1.0.0.zip",
  "changelog": "https://raw.githubusercontent.com/Hafiezanarman/UltraCore-/main/CHANGELOG.md"
}
```

Release checklist:

1. Bump `version` and `versionCode` in `module.prop`.
2. Rebuild `UltraCore-vX.Y.Z.zip`.
3. Create a GitHub release tagged `vX.Y.Z` and upload the ZIP as an asset.
4. Update `update.json` on `main` with the new version, versionCode, asset URL and changelog.
5. Push. Root managers refresh metadata and notify users.

No notification appears while the remote `versionCode` matches the installed build. The GitHub side must be populated before updates can be delivered.

---

## WebUI

### KernelSU / KernelSU-Next

Open the module in the WebUI app. The page talks to the backend through `ksu.exec`. No server is needed.

### Magisk (or any root manager) via the bundled server

```sh
su
sh /data/adb/modules/ultracore/common/webui-server.sh start
```

The command prints a URL like:

```text
http://127.0.0.1:8337/?token=4f3c...
```

Open it in a browser on the device. The server:

- binds to `127.0.0.1` only
- requires a random access token for every API call
- stores the token in `/data/adb/ultracore/run/webui.token` (mode 0600)

Stop it with:

```sh
sh /data/adb/modules/ultracore/common/webui-server.sh stop
```

Other commands: `restart`, `status`, `url`.

Set `webui_autostart=1` in the configuration if you want `service.sh` to start it at boot.

If the page shows **Backend not connected**, open it from the KernelSU WebUI or start the server above.

---

## Profiles

| Profile | Behaviour |
|---|---|
| **Balanced** | Default polling, mild foreground priority, no background scan or cache trim |
| **Performance** | Faster polling, stronger foreground priority, background management and cache trim allowed |
| **Gaming** | Fastest polling, strongest foreground priority, background management, cache trim and touch sampling |
| **Battery Saver** | Slow polling, no priority changes, minimal actions |

**Adaptive mode** (default) chooses a profile from:

- battery level below `battery_saver_threshold` while discharging → Battery Saver
- detected game → Gaming
- screen on and CPU load ≥ 75% for several cycles → Performance
- otherwise → Balanced

Switching uses hysteresis to avoid flapping. Selecting a profile in the WebUI switches to manual mode. The Adaptive switch returns control to the engine.

---

## CLI

```sh
su
sh /data/adb/modules/ultracore/common/ucli.sh <command>
```

| Command | Purpose |
|---|---|
| `info` | Hardware and platform overview |
| `status` | Daemon, profile and live metrics |
| `start` / `stop` / `restart` | Daemon lifecycle |
| `profile balanced\|performance\|gaming\|battery\|auto` | Select profile or adaptive mode |
| `adaptive on\|off` | Toggle adaptive selection |
| `engine on\|off` | Enable or pause optimizations (monitoring continues) |
| `refresh [off\|60\|90\|120\|144\|status]` | Display refresh preference lock (not an FPS guarantee) |
| `auto-games [on\|off\|list\|clear]` | Managed list of automatically detected games |
| `fps` | Measure foreground frame pacing from SurfaceFlinger, if available |
| `logs` | Show the last 200 daemon log lines |
| `clear-logs` | Truncate logs |
| `reset` | Restore default configuration (backs up first) |
| `compat` | Capability and compatibility report |
| `diag` | Write a diagnostics report to `/data/adb/ultracore/logs` |
| `version` | Print the version |

---

## Configuration

Runtime configuration: `/data/adb/ultracore/config/ultracore.conf`

Defaults: `config/default.conf`. The file is parsed as data and never sourced, so it cannot execute code. Every value is validated; invalid values fall back to safe defaults.

| Key | Default | Meaning |
|---|---|---|
| `engine_enabled` | `1` | Apply optimizations |
| `profile_mode` | `auto` | `auto` or `manual` |
| `manual_profile` | `balanced` | Profile used in manual mode |
| `poll_balanced` | `15` | Poll seconds, Balanced |
| `poll_performance` | `10` | Poll seconds, Performance |
| `poll_gaming` | `5` | Poll seconds, Gaming |
| `poll_battery` | `30` | Poll seconds, Battery Saver |
| `renice_enabled` | `1` | Foreground priority tuning |
| `background_management` | `1` | Lower priority of background CPU consumers |
| `bg_scan_interval` | `60` | Seconds between background scans |
| `cache_trim_enabled` | `1` | Allow `pm trim-caches` under pressure |
| `cache_trim_threshold` | `20` | Available RAM percent that triggers a trim |
| `cache_trim_cooldown` | `600` | Minimum seconds between trims |
| `touch_monitor` | `1` | Sample touch activity in Gaming |
| `touch_sample_interval` | `30` | Seconds between samples |
| `refresh_lock` | `off` | Display refresh preference: `off`, `60`, `90`, `120`, `144` |
| `auto_add_games` | `1` | Save engine-detected games to the managed list |
| `battery_saver_threshold` | `15` | Battery percent for automatic Battery Saver |
| `log_level` | `info` | `debug`, `info`, `warn`, `error` |
| `log_max_kb` | `1024` | Rotation threshold |
| `webui_port` | `8337` | Localhost WebUI port |
| `webui_autostart` | `0` | Start the WebUI server at boot |

Game hints: `/data/adb/ultracore/config/gaming_apps.conf` (`package` or `~regex`).
Managed auto list: `/data/adb/ultracore/config/gaming_auto.conf` (clear with `ucli.sh auto-games clear`).
Auto-add uses engine-library evidence for the foreground app. It does not scan every installed APK.
Protected processes: `/data/adb/ultracore/config/protected_apps.conf`.

Changes are picked up by the daemon on its next cycle. Invalid values are ignored in favour of defaults.

---

## Project structure

```text
UltraCore/
├── META-INF/
│   └── com/google/android/
│       ├── update-binary
│       └── updater-script
├── module.prop
├── update.json
├── customize.sh
├── service.sh
├── post-fs-data.sh
├── uninstall.sh
├── common/
│   ├── constants.sh
│   ├── utils.sh
│   ├── config.sh
│   ├── device.sh
│   ├── metrics.sh
│   ├── actions.sh
│   ├── ucli.sh
│   └── webui-server.sh
├── daemon/
│   └── ultracored.sh
├── config/
│   ├── default.conf
│   ├── gaming_apps.conf
│   └── protected_apps.conf
├── logs/
├── webroot/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   ├── assets/
│   │   ├── logo.svg
│   │   ├── banner.png
│   │   └── noise.svg
│   └── cgi-bin/
│       └── uc
├── README.md
├── CHANGELOG.md
└── LICENSE
```

There is intentionally no `system/` overlay: UltraCore modifies nothing on the system partition. All work happens under `/data/adb`.

---

## Runtime layout

```text
/data/adb/ultracore/
├── config/        validated configuration, gaming_apps.conf, gaming_auto.conf, protected_apps.conf
├── logs/          daemon.log, webui.log, diagnostics
├── run/           lock, pid files, status, token, state
└── backup/        recent configuration backup sets
```

---

## Safety and recovery

- No system partition writes, no kernel flashing, no voltage or thermal writes.
- Priority and refresh-rate preference changes are restored when the engine is disabled or the daemon stops.
- Configuration is backed up before reset or manual restore.
- The supervisor uses a lock, so duplicate daemons cannot run.
- Worker failures restart with backoff, capped at five minutes.
- `post-fs-data.sh` does no heavy work and always exits 0.
- Uninstall stops the daemon and WebUI server, then removes `/data/adb/ultracore`.

If a module ever prevents boot, use Magisk safe mode or remove the module through your root manager's interface. UltraCore's early-boot hook cannot block boot by design.

---

## Troubleshooting

**WebUI says “Backend not connected”**
Open the page from the KernelSU WebUI, or start the local server with `webui-server.sh start` and use the printed URL. In HTTP mode a token is mandatory.

**“Invalid WebUI token”**
Restart the server; it creates a new token:

```sh
sh /data/adb/modules/ultracore/common/webui-server.sh restart
```

If the token was lost but the server is still running, print the current URL:

```sh
sh /data/adb/modules/ultracore/common/webui-server.sh url
```

**Daemon stopped**
```sh
sh /data/adb/modules/ultracore/common/ucli.sh start
tail -n 50 /data/adb/ultracore/logs/daemon.log
```

**Some values show Unsupported**
That is expected. The kernel or vendor did not expose the node. UltraCore does not invent values.

**Priority tuning does not apply**
The kernel may lack `renice`, or SELinux may restrict it. UltraCore logs this once and continues with monitoring only. Check:

```sh
sh /data/adb/modules/ultracore/common/ucli.sh compat
```

**WebUI server does not start**
The `busybox httpd` applet is required. Magisk's busybox normally provides it. Check `webui.log`.

**120 Hz lock does not change anything**
The panel or OEM display stack may not support Android's `min_refresh_rate` / `peak_refresh_rate` settings. Check the capability report:

```sh
sh /data/adb/modules/ultracore/common/ucli.sh compat
sh /data/adb/modules/ultracore/common/ucli.sh refresh status
```

The lock is a display preference, not an FPS guarantee. The app must still render fast enough to reach 120 FPS.

**Diagnostics**
```sh
sh /data/adb/modules/ultracore/common/ucli.sh diag
```

---

## Building the ZIP

```sh
cd UltraCore
zip -r ../UltraCore-v1.0.0.zip . -x '.git/*' '*.DS_Store'
```

The ZIP root must contain `module.prop`; do not wrap the module in an extra folder.

---

## Verification

- Every shell script is checked with `sh -n`.
- The WebUI JavaScript is checked with `node --check`.
- Detection functions are exercised in a non-Android environment where Android nodes are absent, and must degrade to `Unsupported` without errors.
- No performance improvement is claimed without measurement. Use the FPS panel or `ucli.sh fps` to measure on your own device.

---

## License

MIT © 2026 CJ7xGAMING. See [LICENSE](LICENSE).
