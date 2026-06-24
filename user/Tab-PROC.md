# Tab — PROC (Processes)

System-level process inspection: running processes, Windows services, startup persistence, registry browser, and LOLBAS detection.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **PROCESSES** | Live process tree with CPU/memory, parent PID, command line, binary path |
| **SERVICES** | Windows/Linux service list with status, start type, binary path |
| **STARTUP** | Autostart entries from registry, startup folders, scheduled tasks |
| **REGISTRY** | Registry browser with search, export, and IOC extraction *(Windows only)* |
| **LOLBAS** | Living Off the Land Binaries and Scripts detection — highlight abused system tools |

---

## Sub-tab: PROCESSES

| Column | Description |
|--------|-------------|
| PID | Process ID |
| Name | Executable name |
| CPU% | Real-time CPU usage |
| MEM | Memory usage (MB) |
| PPID | Parent process ID |
| Path | Full path to the executable |
| User | Process owner |

**Right-click menu:**

- **Scan** — send the binary to V0RTEX full analysis
- **Kill** — terminate the process (admin may be required)
- **Open in Explorer** — reveal the executable on disk
- **WHOIS Path** — look up the executable's publisher via signature
- **Inspect** — full detail window: modules, threads, handles, network connections

---

## Sub-tab: SERVICES

Lists all installed services with current state (Running / Stopped / Disabled) and start type (Auto / Manual / Disabled).

Right-click → Start / Stop / Inspect binary.

On Linux, uses `systemctl` to list and control services.

---

## Sub-tab: STARTUP

Enumerates all persistence locations:

| Source | Location |
|--------|----------|
| Registry Run | `HKLM\...\Run`, `HKCU\...\Run` |
| Registry RunOnce | `HKLM\...\RunOnce`, `HKCU\...\RunOnce` |
| Startup folder | `shell:startup` |
| Scheduled tasks | `schtasks /query` |
| Services | Autostart services |

Each entry shows executable path, launch arguments, and a suspicion flag if the binary is unsigned, from a temp directory, or matches YARA rules.

---

## Sub-tab: REGISTRY *(Windows only)*

Full registry browser with tree navigation:

- Browse any hive: HKLM, HKCU, HKCR, HKU, HKCC
- **Search** — find keys or values by name or content
- **Export** — export a key subtree to a `.reg` file
- **IOC extract** — run the IOC extractor on any registry value

---

## Sub-tab: LOLBAS

Detects processes or startup entries that match known Living Off the Land patterns:

| Example | Why suspicious |
|---------|----------------|
| `powershell.exe -EncodedCommand ...` | Encoded command execution |
| `mshta.exe http://...` | Remote script via MSHTA |
| `regsvr32.exe /s /u /i:http://...` | Squiblydoo / AppLocker bypass |
| `certutil.exe -decode ...` | File download / decode |
| `wscript.exe *.js` | Script execution |

V0RTEX matches running processes and startup entries against the bundled LOLBAS reference and flags matches with technique IDs and MITRE references.

---

## Tips

- Sort processes by **CPU%** to spot injectors that are busy in the background.
- Use **STARTUP** immediately after running a suspicious file in the sandbox — any persistence it added will appear here.
- REGISTRY → IOC extract on `HKCU\SOFTWARE` often reveals malware that stores its config or next-stage URL in the registry.
- **LOLBAS** is one of the fastest ways to catch living-off-the-land attacks — attackers often abuse these tools to avoid detection.
