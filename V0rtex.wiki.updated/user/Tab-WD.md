# Tab — WD (Watchdog)

File system watcher that passively monitors folders and logs every change — without taking any automatic action.

> Unlike **Protected Folders** (PROT tab), the Watchdog only observes and logs. It never quarantines, blocks, or alerts. Use it for passive monitoring during analysis sessions.

---

## What It Monitors

The Watchdog tracks all file system events in the configured folders:

| Event | Description |
|-------|-------------|
| **Created** | A new file or folder appeared |
| **Modified** | An existing file was written to |
| **Deleted** | A file or folder was removed |
| **Renamed** | A file or folder changed name or was moved |

---

## Controls

| Control | Description |
|---------|-------------|
| **Add Folder** | Add a folder to the watch list |
| **Remove Folder** | Remove a folder from the watch list |
| **Start / Stop** | Toggle the watcher on or off |
| **Clear Log** | Clear the event log panel |
| **Export** | Save the current event log to `.txt` |

---

## Event Log

Every detected event is shown in the log panel with:
- Timestamp
- Event type (Created / Modified / Deleted / Renamed)
- Full file path

The log is not written to disk automatically — use **Export** to save it.

---

## Difference from Protected Folders

| Feature | Watchdog (WD) | Protected Folders (PROT) |
|---------|--------------|--------------------------|
| Logs changes | ✅ | ✅ |
| Auto-quarantine | ❌ | Optional ✅ |
| Alerts | ❌ | ✅ |
| Passive only | ✅ | ❌ |

---

## Tips

- Start the Watchdog on `C:\Users\<user>\AppData\` and `C:\Windows\Temp\` before running a suspicious file in the sandbox — any files dropped by the sample appear immediately in the log.
- Combine with the **SB → Process** sub-tab to correlate file drops with process spawning in real time.
