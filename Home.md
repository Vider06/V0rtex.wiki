# V0RTEX — Wiki

> **V0RTEX** is a self-contained Windows malware analysis platform built in Python + Tkinter.  
> One file. No installer. Just `python v0rtex.py`.

`V = Vider · 0 = zero-day · R = Reverse · T = Threat · E = Engine · X = eXamine`

**Author:** Vider_06 | **Platform:** Windows 10/11 (64-bit) | **Python:** 3.10+

---

## Wiki Sections

This wiki is organized into three separate areas. Choose the one that matches your role.

---

### 👤 User Guide
For analysts and end users. Covers every tab and feature of V0RTEX.

| Page | Description |
|------|-------------|
| [Home Tab](Tab-HOME) | Dashboard, counters, quick actions |
| [Logs Tab](Tab-LOGS) | File operations and debug log |
| [Charts Tab](Tab-CHRT) | Charts, entropy, heatmap |
| [Reports Tab](Tab-REP) | Report browser and diff viewer |
| [IOC Tab](Tab-IOC) | IOC extraction, MITRE mapping, actor lookup, GeoIP, export |
| [YARA Tab](Tab-YARA) | Scanner, library, rule editor, deobfuscator, Sigma |
| [Performance Tab](Tab-PERF) | System performance monitor |
| [Timeline Tab](Tab-TL) | Scan history chart |
| [Sandbox Tab](Tab-SB) | Auto-scan, process monitor, Cuckoo/CAPE |
| [Setup Tab](Tab-SETUP) | In-app reinstall wizard |
| [Configuration Tab](Tab-CFG) | API keys, config, whitelist, history, updater, theme, bookmarks |
| [Lookup Tab](Tab-LOOK) | Hash, hex, regex, strings, shellcode, fuzzy hash, and more |
| [Processes Tab](Tab-PROC) | Processes, services, startup items, registry, LOLBAS |
| [Network Tab](Tab-NET) | Connections, DNS, WHOIS, SSL, PCAP, Fake C2, TOR, Noise Gen |
| [Notes Tab](Tab-NOTES) | Notepad, MITRE reference, TODO, snippets |
| [Settings Tab](Tab-SET) | Global application settings |
| [Protection Tab](Tab-PROT) | App protection, integrity, system check, system fixer |
| [Watchdog Tab](Tab-WD) | Passive file system change monitor |
| [AI Assistant Tab](Tab-AI) | Local AI integration, guardian, terminal |
| [Plugins Tab](Tab-PLUGINS) | Installing and using plugins — classes, rules, violations |

---

### 🔧 Technical Reference
For advanced users, developers, and plugin authors. Covers installation, APIs, internals, and the plugin system.

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, setup wizard, first run |
| [Folder Structure](Folder-Structure) | All directories and files explained |
| [Supported APIs](Supported-APIs) | All integrated external services |
| [AI System Internals](AI-Internals) | AI_SECTOR, guardian, autodestruct, file paths |
| [Admin Manager](Admin-Manager) | Elevated process IPC, token system, hook modes *(planned)* |
| [V0RTEX Panic](V0RTEX-Panic) | Emergency response system, escalation steps, self-destruction *(planned)* |
| [Plugin System](Plugin-System) | Full plugin specification, classes, permissions |
| [Plugin Development Guide](Plugin-Dev-Guide) | Header, lifecycle hooks, API surface, rules |
| [Plugin Manager](Plugin-Manager) | Standalone install/update tool *(planned)* |
| [Security Notes](Security-Notes) | Admin rights, AV false positives, key storage |
| [Crash Recovery](Crash-Recovery) | Recovery terminal, common causes, manual recovery |
| [Updating](Updating) | Built-in updater workflow |
| [Version Scheme](Version-Scheme) | How version numbers work |
| [Contributing](Contributing) | Bug reports and pull requests |

---

### 🛡 Staff Reference
For S.E.A. (Security & Enforcement Authority) members. Covers plugin verification, the moderation tool, and enforcement.

| Page | Description |
|------|-------------|
| [SEA Overview](SEA-Overview) | What the S.E.A. is and how it works |
| [Repositories](Repositories) | Plugin-Official and Banned-Plugins repos explained |
| [SEA Moderation Tool](SEA-Tool) | How to use the moderation tool |
| [SEA Admin Console](SEA-Admin) | Admin-only: account creation and token management |
| [Verification Workflow](Verification-Workflow) | Step-by-step plugin review process |
| [Violation Handling](Violation-Handling) | Ban levels, escalation, enforcement |
| [Elevation Tokens](Elevation-Tokens) | How Elevated permissions are granted |

---

## Repositories

| Repository | Purpose |
|-----------|---------|
| [V0rtex](https://github.com/Vider06/V0rtex) | Main application |
| [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Verified plugin hub and manifest |
| [V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin registry |
