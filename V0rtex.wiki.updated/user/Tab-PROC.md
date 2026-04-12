# Tab — PROC (Processes)

Deep visibility into the Windows system state.

> **Admin rights recommended** — some sub-tabs return limited data without elevation.

---

| Sub-tab | What it shows |
|---------|--------------|
| **Processes** | Live list: PID, name, CPU%, RAM, path. Right-click to scan, kill, or inspect |
| **Services** | All Windows services with status and start type. Start/Stop controls (admin) |
| **Startup Items** | All `Win32_StartupCommand` entries — critical for persistence detection |
| **Env Variables** | Full environment variable dump, searchable |
| **Handles** | Open file and registry handles per process (admin for system processes) |
| **Proc Tree** | Visual process hierarchy — spots suspicious parent-child relationships |
| **Registry** | Read-only registry browser with key/value/data search |

---

## Tips

- **Proc Tree** is the fastest way to spot process injection — look for shells spawned from unexpected parents (e.g., `cmd.exe` child of `winword.exe`).
- Check **Startup Items** immediately after a positive detection to find persistence.
- Use **Handles** to find which process has locked a file that V0RTEX is trying to quarantine.

---

## Additional Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **LOLBAS** | Living Off The Land Binaries and Scripts browser — searchable database of legitimate Windows binaries that can be abused by malware, with live cross-reference against currently running processes |

The LOLBAS sub-tab has two views:
- **Database** — browse and search the full LOLBAS database offline
- **Live Cross-Ref** — automatically flags any running process that matches a known LOLBAS binary
