# Installation

## Requirements

| Requirement | Details |
|-------------|---------|
| **Python** | 3.12 or higher → [python.org](https://www.python.org/downloads/) |
| **git** | Required for the automatic installer → [git-scm.com](https://git-scm.com/downloads) |
| **OS** | Windows 10/11 (stable) · Linux (not stable) · macOS (WIP) |
| **Internet** | Required for setup, API lookups, YARA library downloads |
| **Admin rights** | Recommended on Windows — required for PCAP, SFC/DISM, process monitoring |

---

## Automatic Installer (Recommended)

Download `v0rtex_installer.py` from the [main branch](https://github.com/Vider06/V0rtex/blob/main/v0rtex_installer.py) and run:

```bash
python v0rtex_installer.py
```

### What the installer does

```
1. Python check       — verifies 3.12+ is running, exits with a clear message if not
2. git check          — verifies git is in PATH, exits with install link if not
3. Bootstrap install  — installs `requests` (needed for manifest fetch)
4. Platform detect    — identifies Windows / Linux / macOS via platform.system()
5. Manifest fetch     — downloads Supported_os.json from GitHub, shows build status
                        and notes for your OS before proceeding
6. Branch select      — picks the correct branch automatically:
                          Windows  →  Windows_Release
                          Linux    →  Linux_Release
                          macOS    →  Macos_Release
7. Directory check    — if V0RTEX/ already exists, asks whether to overwrite
8. git clone          — shallow clone (--depth=1) of the selected branch into V0RTEX/
9. Launch             — hands off to v0rtex.py, which runs the setup wizard
```

> **Note:** The installer only installs `requests` as a bootstrap dependency. All other Python packages (pefile, psutil, YARA, matplotlib, cryptography, etc.) are installed by the V0RTEX setup wizard on first launch.

---

## Manual Installation

```bash
git clone --depth=1 -b Windows_Release https://github.com/Vider06/V0rtex.git V0RTEX
cd V0RTEX
python v0rtex.py
```

Replace `Windows_Release` with `Linux_Release` if on Linux.

First launch opens the **Setup Wizard** automatically.

---

## Setup Wizard (first launch)

When `v0rtex.py` runs for the first time, the setup wizard handles everything:

- **Python dependencies** — bulk pip install of all packages, per-package fallback, 3 retry strategies, trusted hosts
- **YARA engine** — install chain: `yara-python-wheel` → `yara-x` shim → VS Build Tools + source compile (last resort, requires confirmation)
- **Wireshark/tshark** — auto-detected via registry (Windows), PATH, known install paths
- **Folder structure** — full `v0rtex_utils/` tree created
- **Config files** — `config.json`, `whitelist.txt`, `notes.txt` with factory defaults
- **Database** — `scan_history.db` (SQLite) initialized
- **Defender exclusions** — added automatically on Windows

---

## Configure API Keys

**CFG → API KEYS**. Keys stored locally in `config.json`. None are required — they only unlock cloud lookup features.

---

## Download YARA Rules *(optional)*

**YARA → LIBRARY** → select rule repositories → **DOWNLOAD**.

---

## Running Without Admin Rights

V0RTEX works without elevation, but some features are restricted:

| Feature | Requires admin? |
|---------|----------------|
| Static analysis, YARA, IOC, hash lookup | No |
| API lookups (VT, AbuseIPDB, Shodan, etc.) | No |
| Report generation | No |
| Full process monitoring | Yes |
| PCAP capture (tshark) | Yes |
| System Check (SFC, DISM, Defender) | Yes |
| System Fixer | Yes |
| Writing Defender exclusions | Yes |
| Service start/stop | Yes |

The UI marks restricted actions based on current privilege level.

---

## Reinstalling

**SETUP** tab → accessible at any time from within the running app. Does not reset config, rules, or scan history.

---

## Platform Notes

### Windows
Fully supported. The setup wizard handles Defender exclusions, tshark detection via registry, and the trampoline mechanism for admin operations.

### Linux
Functional but not stable. ClamAV replaces Windows Defender for system checks. `systemctl` replaces Win32_Service. `smartctl` handles SMART disk checks. Some Windows-specific features (registry browser, VSS, USN journal, Prefetch) are unavailable.

### macOS
Work in progress — not yet publicly available.
