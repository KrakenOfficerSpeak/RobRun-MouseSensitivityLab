# 🖱️ RobRun-MouseSensitivityLab

<div align="center">

### A C++20 1:1 raw mouse curve enforcer, live USB polling rate analyzer (125Hz–8000Hz), and hip-fire/ADS cm-360° sensitivity calculator.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-MouseSensitivityLab" src="https://i.postimg.cc/rp5Sh7hV/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-MouseLab.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-MouseLab" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-MouseLab.zip"><b>Direct Download: RobRun-MouseLab.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Eliminate hidden Windows pointer acceleration and verify your mouse actually hits 1000Hz–8000Hz polling stability.** Matches your exact physical `cm/360°` distance across shooters.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Plug 4000Hz/8000Hz wireless dongles directly into rear motherboard USB 3.x ports.** Front-panel case hubs introduce USB packet jitter at high polling rates.

## Quick start

1. **Grab** the newest `RobRun-MouseLab.zip` from [Releases](../../releases/latest/download/RobRun-MouseLab.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-MouseLab`. Avoid spaces and special characters.
3. **Verify Windows 10/11 x64 runtime** — keep your GPU and OS drivers current.
4. **Launch** `RobRun-MouseLab.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-MouseLab.exe`.

```text
RobRun-MouseSensitivityLab/
├── RobRun-MouseLab.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── mouse.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/mouse.toml`:

```toml
[mouse]
enforce_6_11      = true
disable_epp_accel = true
apply_1to1_curve  = true
dpi_scaling_pct   = 100

[calculator]
hardware_dpi      = 800
target_cm_360     = 42.0

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle overlay / status | `F1` | Tray Menu -> Status |
| Export diagnostic snapshot | `F12` | Save JSON/LOG Report |
| Refresh active telemetry | `F5` | Re-scan System State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-MouseLab.zip`) before running `RobRun-MouseLab.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when applying system-wide registry, network adapter, or process affinity rules.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset display, power, or network policies back to defaults.
- Re-launch `RobRun-MouseLab.exe` and apply your `config/profiles/mouse.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-MouseLab.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    RAW[WM_INPUT Raw Mouse Stream] --> HZ[Polling Interval & Jitter Meter]
    REG[HKCU Control Panel Mouse] --> CUR[1:1 Linear Curve Enforcer]
    CALC[eDPI & Yaw Multiplier] --> ADS[Hip-Fire / Scope Sensitivity]
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | Win32 telemetry, hardware & registry inspection |
| `render/` | Low-overhead status UI & layered overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 runtime core and CI builds
- [x] RobRun `config/profiles/mouse.toml` preset profile
- [x] Automatic backup snapshot before applying system changes
- [x] 1-click rollback to stock Windows defaults
- [ ] Expanded multi-monitor & handheld PC profile presets
- [ ] Automated post-Windows-Update verification check

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-mouse-v1.3`),
- CPU, GPU, and Windows 10/11 build version,
- your `config/profiles/mouse.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 & DirectX Documentation](https://learn.microsoft.com/en-us/windows/win32/)** — Windows system, graphics, and networking APIs
- **[Khronos Vulkan & ImGui](https://www.vulkan.org/)** — Hardware-accelerated overlay and telemetry rendering

---

**If this project helps you, consider giving it a ⭐**
