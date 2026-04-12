# Installation

## Requirements

| Requirement | Details |
|-------------|---------|
| **OS** | Windows 10 or 11 (64-bit) |
| **Python** | 3.10 or higher (3.12, 3.13, 3.14 supported) → [python.org](https://www.python.org/downloads/) |
| **Internet** | Required for setup, API lookups, YARA library downloads |
| **Admin rights** | Recommended — required for process monitoring, PCAP, SFC/DISM |

---

## Step 1 — Clone or Download

```bash
git clone https://github.com/Vider06/V0rtex.git
cd V0rtex
```

Or download `v0rtex.py` directly from [Releases](https://github.com/Vider06/V0rtex/releases).

---

## Step 2 — Run

```bash
python v0rtex.py
```

First launch opens the **Setup Wizard** automatically.

---

## Step 3 — Setup Wizard

The wizard handles:

- **Python dependencies** — bulk pip install, per-package fallback, 3 retry strategies, trusted hosts
- **YARA engine** — chain: `yara-python-wheel` → `yara-x` → VS Build Tools + source (last resort, requires confirmation)
- **Wireshark/tshark** — auto-detected via registry, known paths, `shutil.which`
- **Folder structure** — full `V0rtex_System/` tree
- **Config files** — `config.json`, `whitelist.txt`, `notes.txt` with factory defaults
- **Database** — `scan_history.db` (SQLite)
- **Defender exclusions** — added automatically for the install folder

---

## Step 4 — Configure API Keys

**CFG → API KEYS**. Keys stored locally in `config.json`. None required.

---

## Step 5 — Download YARA Rules *(optional)*

**YARA → LIBRARY** → select repos → **DOWNLOAD**.

---

## Running Without Admin Rights

V0RTEX works without admin, but the following are restricted or disabled:

- System Check (SFC, DISM, Defender scan)
- System Fixer
- PCAP capture
- Full process monitoring
- Writing Defender exclusions

The UI marks restricted actions based on current privilege level.

---

## Reinstalling

**SETUP** tab → accessible at any time from within the app. Does not reset config, rules, or scan history.
