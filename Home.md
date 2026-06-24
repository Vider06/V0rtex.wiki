# V0RTEX — Wiki

> **V0RTEX** is an open-source cross-platform cybersecurity analysis framework written in Python.  
> Single file. Automatic installer. Runs on Windows, Linux, and macOS.

`V = Vulnerability · O = Oriented · R = Recon · T = Threat · E = Exploitation · X = eXaminer`

**Author:** Vider_06 | **License:** [VORTEX SOFTWARE LICENSE](https://github.com/Vider06/V0rtex/blob/main/LICENSE) | **Python:** 3.12+

---

## Quick Start

```bash
python v0rtex_installer.py
```

The installer detects your OS, clones the correct branch, and launches V0RTEX automatically.  
See [Installation](Installation) for full details and manual setup instructions.

---

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| **Windows** | ✅ Released | Fully supported, stable production build |
| **Linux** | ⚠ Not Stable | Functional but may contain bugs or incomplete features |
| **macOS** | 🚧 Work in Progress | Not yet available, planned for future release |

---

## Repository Structure

| Branch | Purpose |
|--------|---------|
| `main` | Installer + documentation |
| `Windows_Release` | Stable Windows build |
| `Linux_Release` | Linux build (WIP) |
| `Macos_Release` | macOS build (WIP) |
| `TESTING-GENERAL` | Active development branch |

---

## Wiki Sections

---

### 👤 User Guide
For analysts and end users. Covers every tab and feature of V0RTEX.

| Page | Description |
|------|-------------|
| [Home Tab](Tab-HOME) | Dashboard, live counters, quick actions, threat level bar |
| [AI Tab](Tab-AI) | Local AI via Ollama, guardian pipeline, terminal, models |
| [Logs Tab](Tab-LOGS) | Live analysis log and raw debug output |
| [Charts Tab](Tab-CHRT) | Session charts, entropy graph, byte distribution heatmap |
| [Reports Tab](Tab-REP) | Report browser, diff viewer, export |
| [IOC Tab](Tab-IOC) | IOC extraction, MITRE, IMPHASH, RAT config extractor, GeoIP, threat score, correlate, export |
| [YARA Tab](Tab-YARA) | Scanner, rule library, rule editor, deobfuscator, Sigma |
| [Performance Tab](Tab-PERF) | Real-time CPU, RAM, disk I/O, network I/O monitor |
| [Timeline Tab](Tab-TL) | Scan history chart by hour/day/week |
| [Sandbox Tab](Tab-SB) | Auto-scan, process monitor, I/O recorder, Cuckoo/CAPE integration |
| [Setup Tab](Tab-SETUP) | In-app reinstall wizard — re-run at any time |
| [Watchdog Tab](Tab-WD) | Passive file system change monitor with auto-scan and auto-quarantine |
| [Configuration Tab](Tab-CFG) | API keys, whitelist, scan history, updater, update log, theme, plugins, bookmarks |
| [Lookup Tab](Tab-LOOK) | Hash, hex viewer, regex, strings, shellcode, PE header, fuzzy hash, binary patterns, and more |
| [Processes Tab](Tab-PROC) | Processes, services, startup persistence, registry browser, LOLBAS detection |
| [Network Tab](Tab-NET) | Live connections, DNS, WHOIS, SSL, port scan, PCAP, Fake C2, TOR, cert transparency, USN journal |
| [Notes Tab](Tab-NOTES) | Freeform notes, MITRE ATT&CK reference, TODO list, snippets |
| [Settings Tab](Tab-SET) | Global app settings: performance, privacy, advanced, notifications, network |
| [Protection Tab](Tab-PROT) | Integrity check, protected folders, system check, system fixer, backup, panic |
| [Malware Tab](Tab-MALWARE) | Dedicated malware analysis: startup scan, deep scan, network artifacts, unified results |
| [Crypt Tab](Tab-CRYPT) | AES-256-GCM encryption, multi-algo hashing, Vigenère |
| [Danger Zone Tab](Tab-DZ) | Destructive ops, database tools, secure wipe, diagnostics, AI/guardian tests, nuclear options |
| [Plugins Tab](Tab-PLUGINS) | Plugin classes, installation, security checks, violation levels |

---

### 🔧 Technical Reference
For advanced users, developers, and plugin authors.

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, automatic installer, manual setup, first run |
| [Folder Structure](Folder-Structure) | Full directory tree and key files explained |
| [Supported APIs](Supported-APIs) | All integrated external services |
| [AI System Internals](AI-Internals) | AI_SECTOR layout, guardian pipeline, autodestruct, global state |
| [Admin Manager](Admin-Manager) | Elevated process IPC, token system, hook modes *(planned)* |
| [V0RTEX Panic](V0RTEX-Panic) | Emergency response system and escalation steps *(planned)* |
| [Plugin System](Plugin-System) | Full plugin specification: classes, permissions, pre-launch checks |
| [Plugin Development Guide](Plugin-Dev-Guide) | Header format, lifecycle hooks, API surface, rules, submission |
| [Plugin Manager](Plugin-Manager) | Standalone plugin install/update tool *(planned)* |
| [Security Notes](Security-Notes) | Privilege model, trampoline, API key storage, AV false positives, privacy |
| [Crash Recovery](Crash-Recovery) | Recovery terminal, common crash causes, manual recovery steps |
| [Updating](Updating) | Built-in updater, emergency rollback, auto-update |
| [Version Scheme](Version-Scheme) | How V0RTEX version numbers work |
| [Contributing](Contributing) | Bug reports, feature requests, pull requests |

---

### 🛡 Staff Reference
For S.E.A. (Security & Enforcement Authority) members only.

| Page | Description |
|------|-------------|
| [SEA Overview](SEA-Overview) | What the S.E.A. is, responsibilities, structure |
| [Repositories](Repositories) | Plugin-Official and Banned-Plugins repos explained |
| [SEA Moderation Tool](SEA-Tool) | How to use the moderation tool |
| [SEA Admin Console](SEA-Admin) | Admin-only: account creation and token management |
| [Verification Workflow](Verification-Workflow) | Step-by-step plugin review process |
| [Violation Handling](Violation-Handling) | Ban levels, escalation path, full violation reference |
| [Elevation Tokens](Elevation-Tokens) | How Elevated permissions are granted |

---

## Repositories

| Repository | Purpose |
|-----------|---------|
| [V0rtex](https://github.com/Vider06/V0rtex) | Main application |
| [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Verified plugin hub and manifest |
| [V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin registry |
