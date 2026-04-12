# Crash Recovery

If V0RTEX crashes on startup or mid-session, a **Recovery Terminal** launches automatically.

---

## Recovery Terminal Options

| Option | Description |
|--------|-------------|
| View crash report | Full Python traceback + session log |
| View session log | Most recent debug log file |
| Clean TEMP files | Removes temp files that may block startup |
| Reinstall dependencies | Re-runs full pip install pipeline |
| Roll back to backup | Lists available backup ZIPs, restores selected |
| Full reinstall | Setup wizard from scratch, preserves data |

---

## Crash Reports

Every crash generates a timestamped report in `debug_log/` including: Python version, OS, V0RTEX version, full stack trace, last 100 lines of session log, active threads.

---

## Common Causes and Fixes

| Cause | Fix |
|-------|-----|
| Missing dependency after Python upgrade | Reinstall dependencies from Recovery Terminal |
| Corrupted `config.json` | Restore checkpoint/backup, or delete file (fresh default created on next launch) |
| Corrupted `scan_history.db` | Delete file — V0RTEX creates a new empty database |
| YARA engine missing after OS update | Reinstall YARA from SETUP tab |
| Permission error on startup | Run as administrator at least once |

---

## Manual Recovery

If the Recovery Terminal fails:

1. Open a terminal in the install directory
2. `python installation_media/v0rtex_reinstall.py`
3. Or manually restore a backup ZIP from `V0rtex_backups/`
