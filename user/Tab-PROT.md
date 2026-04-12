# Tab — PROT (App Protection)

Self-defense, integrity verification, file system monitoring, and Windows health checks.

---

| Sub-tab | What it does |
|---------|-------------|
| **Build/Destroy** | Initialize or tear down the protection layer |
| **Protected Folders** | Monitor folders for unauthorized changes; optionally auto-quarantine new files |
| **Integrity** | Hash-based verification of all V0RTEX files against a stored baseline |
| **Defense** | Real-time defense: auto-quarantine on detection, alert threshold, quarantine log |
| **Self-Defense** | Process-level protection against termination |
| **Backup** | Create and restore full lab ZIP backups |
| **System Check** | 6-step Windows health scan (see below) |
| **Watchdog** | File system watcher — logs changes but does not act (unlike Protected Folders) |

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

## Tips

- Run **System Check** before each analysis session on a new machine.
- Use **Integrity** verification after an unexpected crash or if you suspect tampering.
- Create a **Backup** before any major change (new rule set, Python upgrade, config overhaul).
