# QO-100 Dual CAT Sync

** Windows and Mac Full-duplex dual-radio CAT synchronization utility for QO-100 and linear satellite transponder operations.**  
Developed by **IK1APW** — [github.com/ik1apw](https://github.com/ik1apw)

---

## Features

- **Dual Tracking Modes**
  - **RX First (`F1`)**: Keeps TX steady while you tune RX; updates TX automatically after a configurable release delay once tuning stops.
  - **Twins (`F2`)**: Bidirectional tracking between RX and TX VFOs with echo-guard protection.
- **Inverting & Non-Inverting Transponders**: Toggle **Invert (OSCAR)** for inverting linear transponders without manually recalculating frequencies.
- **Fine LNB / LO Drift Trim**: Nudge the locked anchor in `±20 Hz` or `±100 Hz` steps (or with the `Up` / `Down` arrow keys) without dropping `LOCK`.
- **Multiple CAT Backends**
  - **OmniRig (Windows)**: Uses `pywin32` COM (`Rig1` / `Rig2`) with automatic `GetRxFrequency()` → `FreqA` → `Freq` → `FreqB` fallback.
  - **Direct Serial**: Native Icom CI-V (decimal or `0x` hex addresses) and Yaesu ASCII (`FA;`) with **RTS/DTR forced OFF** before port open.
  - **Hamlib TCP (`rigctld`)**: Connects to two independent `rigctld` instances (default ports `4532` / `4533`).
  - **Mock Simulator**: Built-in dual-VFO simulator for offline testing.
- **RX / TX Frequency Offsets**: Display real RF downlink/uplink frequencies (e.g., 10 GHz QO-100) while sending IF frequencies over CAT.
- **Persistent Profiles**: Atomic JSON saves stored in the user configuration directory (no write-permission issues inside `Program Files` or `C:\Users\Public`):
  - **Windows**: `%LOCALAPPDATA%\QO100_Dual_CAT_Sync\qo100_profiles.json`
  - **macOS**: `~/Library/Application Support/QO100_Dual_CAT_Sync/qo100_profiles.json`
  - **Linux**: `~/.config/QO100_Dual_CAT_Sync/qo100_profiles.json`
- **Dark Telemetry UI**: High-contrast dark theme designed for low-light shack operation.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Toggle `LOCK` / `UNLOCK` |
| `F1` | Switch to **RX First** mode |
| `F2` | Switch to **Twins** mode |
| `Up` | Drift trim `+20 Hz` |
| `Down` | Drift trim `-20 Hz` |

---

## Quick Start

### Option A — Prebuilt Executable (Windows)
1. Download the latest release archive from GitHub.
2. Extract and run `QO100_CAT_Sync.exe`.
3. Open **CAT Setup...**, select your backend (`omnirig`, `serial`, `hamlib`, or `mock`), and click **Apply & Connect**.
4. Open **Offsets...** to set your RX/TX offsets, release delay, and CW/SSB deadbands.
5. Click **Save Profile** to persist your settings.
