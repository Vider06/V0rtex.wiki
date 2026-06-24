# Tab — LOGS

File analysis log and debug log viewer for the current session.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **LOG** | Live file operation log — every scan event, verdict, YARA hit, API call |
| **DEBUG** | Low-level debug output — boot sequence, background threads, errors |

---

## Sub-tab: LOG

The main analysis log. Every action V0RTEX takes is written here in real time:

| Entry type | Example |
|-----------|---------|
| Scan start | `[SCAN] malware.exe — queued` |
| Hash computed | `[HASH] SHA256: 4a9f...` |
| API result | `[VT] malware.exe — 43/72 detections` |
| YARA hit | `[YARA] AsyncRAT_Loader — 3 strings matched` |
| IOC extracted | `[IOC] 3 IPs, 1 domain, 12 registry keys` |
| Verdict | `[VERDICT] MALICIOUS — confidence HIGH` |
| Error | `[ERROR] tshark not found` |

Use the **Filter** bar to show only specific log levels (`SCAN`, `YARA`, `IOC`, `ERROR`, etc.) or search by keyword. Export the full log with the **Save** button.

---

## Sub-tab: DEBUG

The raw debug output stream. Written by the `_sl()` function throughout the codebase. Useful for diagnosing startup issues, thread crashes, or unexpected behavior.

The debug log is also written to disk at `v0rtex_utils/debug_log/session_log/` — useful for sharing with the maintainer when reporting bugs.

---

## Tips

- Keep the LOG tab open during analysis sessions — YARA hits and IOC extractions appear here instantly.
- If V0RTEX crashes during a scan, check the DEBUG tab first — the last few lines usually identify the cause.
- Use **DZ → Open Log Folder** to browse all historical log files.
