# Tab — LOGS

Two live log panels covering everything happening inside V0RTEX.

---

## FILE OPERATIONS Panel

Every scan performed this session: file name, verdict, detection source, scan duration, timestamp.

## DEBUG LOG Panel

Internal application events: background thread activity, errors, API call status, timing for slow operations. Useful when troubleshooting unexpected behavior.

---

## Disk Mirroring

Both panels are mirrored to `debug_log/` on disk with timestamps. Past sessions can be reviewed after closing V0RTEX.

---

## Actions

| Button | Action |
|--------|--------|
| **Clear** | Clear the panel (does not delete the disk log) |
| **Export** | Save current panel contents to `.txt` |

---

## Tips

- Files in `debug_log/` are the first thing to check when filing a bug report.
- Keep the DEBUG LOG visible on a new system to follow exactly what the setup wizard is doing.
