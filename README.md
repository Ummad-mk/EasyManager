<div align="center">

<img src="assests/EasyManager.png" width="128" height="128" alt="EasyManager logo">

# EasyManager

**A fast, modern, native Windows task manager built with Rust and GPUI Kit**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64%20%C2%B7%20ARM64)-0078D4)
![Language](https://img.shields.io/badge/Built%20with-Rust%20%2B%20GPUI%20Kit-DEA584)
![License](https://img.shields.io/badge/License-AGPL--3.0--or--later-A42E2B)

</div>

---

EasyManager is a native Windows task manager and system monitor engineered for smoothness, low overhead, and rich hardware telemetry. It reads system data directly through Windows NT native APIs (without WMI) and renders live curves and tables with GPU-accelerated GPUI Kit components.

## Features

- **Real-time Process Management** — View, group, filter, suspend, resume, prioritize, set CPU affinity, inspect signatures, create memory dumps, and end processes or process trees.
- **Smooth Performance Monitoring** — Live GPU-accelerated charts for CPU, memory, disk, network, and GPU that animate cleanly at your display's refresh rate.
- **Hardware & Sensor Telemetry** — Detailed hardware inspection with optional privileged service and PawnIO kernel sensor integration for temperatures, power, clocks, and memory timings.
- **Network Connections & Ports** — Inspect active TCP/UDP connections, listening ports, and owning processes with fast search and filtering.
- **Services & Startup Manager** — Browse, filter, start/stop/restart Windows services, and manage startup items.
- **File Lock Finder** — Identify which process holds a lock on a file or folder via drag-and-drop or file picker.
- **Resource History & Watching** — Local historical recording and watchlists to diagnose CPU, memory, disk, or network spikes after they happen.
- **Taskbar & Desktop Monitors** — Compact, customizable live resource monitors on your taskbar or desktop, plus a quick tray panel.
- **Task Manager Replacement** — Optionally replace Windows Task Manager (`Ctrl+Shift+Esc` and taskbar menu) with safe recovery helpers.
- **15 Languages** — Built-in localization across Arabic, Chinese (Simplified & Traditional), English, French, German, Hebrew, Italian, Japanese, Korean, Portuguese (Brazil), Russian, Spanish, Turkish, and Ukrainian.

## Privacy

EasyManager processes all system metrics, processes, network connections, and history locally on your PC. It contains no usage telemetry, advertising trackers, or automatic crash reporting. See [PRIVACY.md](PRIVACY.md) for full details.

## Requirements

- **OS:** Windows 10 or Windows 11 (x64 or ARM64)
- **Installer:** Inno Setup 6 (for building `setup.exe`)
- **Build Toolchain:** Rust MSVC toolchain (`stable-x86_64-pc-windows-msvc`), Node.js 24+

## Building from Source

### 1. Build the release executable

```powershell
node scripts/build.mjs
```

This builds the helper binaries (`argus-taskmgr-launcher.exe`, `argus-taskmgr-recover.exe`) and the release executable at:

```text
target\release\argus.exe
```

### 2. Build the Inno Setup installer (`setup.exe`)

With [Inno Setup 6](https://jrsoftware.org/isinfo.php) installed:

```powershell
& "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe" packaging\windows\EasyManager.iss
```

The installer is generated at:

```text
target\release\installer\EasyManager-0.10.1-x64-Setup.exe
```

### 3. Run checks

```powershell
node scripts/i18n.mjs
cargo check -p argus -p argus-service -p argus-core --lib --bins
```

## Project Structure

```text
EasyManager/
├── assests/                # EasyManager branding icons & artwork
├── crates/
│   ├── argus-core/         # NT native data collection & process control
│   ├── argus-service/      # Optional privileged Windows service & IPC
│   ├── argus-app/          # Shared application services
│   ├── argus-view-logic/   # UI-independent view logic & preferences
│   ├── argus-gpui/         # GPUI Kit Windows adapters
│   ├── argus-plugin/       # Language plugin loader & validator
│   ├── argus-update-signature/ # Update signature verification
│   └── argus-fuzz/         # Parser fuzzing utilities
├── src-gpui/               # Native desktop host, windowing, tray & UI
├── resources/              # App manifest, icons, themes, motion config
├── locales/                # 15 language translation catalogs
├── packaging/windows/      # Inno Setup (.iss) & NSIS packaging scripts
├── scripts/                # Build, verification, and i18n tooling
└── docs/                   # Architecture and development guides
```

## License

Licensed under the [AGPL-3.0-or-later](LICENSE). Third-party attributions are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
