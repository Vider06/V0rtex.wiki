# Tab — WD (Watchdog)

Passive file system monitor. Watches one or more folders for any changes — new files, modifications, deletions — and logs them in real time.

---

## Features

| Feature | Description |
|---------|-------------|
| **Watch a folder** | Select any folder on disk to monitor |
| **Event log** | All events shown in real time: Created, Modified, Deleted, Renamed |
| **Auto-quarantine** | Optionally move new files to quarantine immediately |
| **Auto-scan** | Optionally queue new files for V0RTEX analysis automatically |
| **Filter by extension** | Only log events for specific file types |
| **Recursive mode** | Watch all subfolders, not just the root |

---

## Use Cases

- Monitor `Downloads/` during a phishing simulation
- Watch `C:\Users\<name>\AppData\Roaming\` during sandbox analysis to catch dropped files
- Watch `startup/` folders during a malware run to catch persistence mechanisms

---

## Tips

- Combine **WD → Auto-scan** with **SB → Auto-Scan** for fully automated detection: WD catches the dropped file, SB scans it, results appear in HOME.
- Use **DZ → Stop Watcher** to force-stop the Watchdog if it becomes unresponsive.
- Watchdog uses the `watchdog` Python library — installed by the setup wizard.
