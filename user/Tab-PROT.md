# Tab — PROT (App Protection)

Self-defense, integrity verification, file system monitoring, Windows health checks, and emergency response.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **BUILD/DESTROY** | Initialize or tear down the protection layer |
| **PROTECTED FOLDERS** | Monitor folders for unauthorized changes; optionally auto-quarantine new files |
| **INTEGRITY** | Hash-based verification of all V0RTEX files against a stored baseline |
| **DEFENSE** | Real-time defense: auto-quarantine on detection, alert threshold, quarantine log |
| **SELF-DEFENSE** | Process-level protection against termination |
| **BACKUP** | Create and restore full lab ZIP backups, Emergency Rollback |
| **SYSTEM CHECK** | 6-step Windows health scan |
| **PANIC** | Emergency response system — manual trigger for V0RTEX Panic |

---

## System Check — 6 Steps

| Step | Check | Tool |
|------|-------|------|
| 1 | Windows Defender / AV status | `Get-MpComputerStatus` |
| 2 | Quick malware scan + active threats | `Start-MpScan` + `Get-MpThreat` |
| 3 | System file integrity | `sfc /verifyonly` |
| 4 | Windows image health | `dism /CheckHealth` (admin only) |
| 5 | Disk SMART status | `Get-PhysicalDisk` |
| 6 | Startup persistence | `Win32_StartupCommand` + keyword detection |

Split-pane UI: human-readable log on the left, raw terminal output on the right with `[ADMIN]`/`[no admin]` tags. Auto-prompts **System Fixer** if issues are found.

---

## System Fixer

| Action | Description |
|--------|-------------|
| **Full Repair** | Threat removal → `sfc /scannow` → `dism /RestoreHealth` in sequence |
| **SFC Only** | Windows System File Checker |
| **DISM Only** | DISM image repair |

Requires admin rights.

---

## BACKUP — Emergency Rollback

The BACKUP sub-tab includes an **Emergency Rollback** button that instantly reverts `v0rtex.py` to the most recently backed-up version (`.update_bak`, `.bak`, or `.pre_rollback`). Use this if an update breaks something.

---

## PANIC

Triggers the [V0RTEX Panic](V0RTEX-Panic) emergency response system. This is a last resort for situations where V0RTEX itself may be compromised or in an unrecoverable state. See the linked page for the full step-by-step escalation process.

---

## Tips

- Run **System Check** before each analysis session on a new machine.
- Use **Integrity** verification after an unexpected crash or if you suspect tampering.
- Create a **Backup** before any major change (new rule set, Python upgrade, config overhaul).
- **Emergency Rollback** is also accessible via the UPDATER tab if a bad update breaks startup.
