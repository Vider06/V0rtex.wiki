# Plugin System

Full specification for the V0RTEX plugin system. Covers plugin classes, permissions, security model, installation, and the automated pre-launch checks.

> **Status:** The plugin loader is under active development and not yet fully implemented.

---

## Plugin Classes

Listed from highest to lowest trust.

### 🔴 V0RTEX-Made

Written exclusively by Vider_06. Used to ship beta features, alpha experiments, and optional capabilities outside the main release.

- Only Vider_06 can create V0RTEX-Made plugins — no exceptions
- Full, unrestricted access to all V0RTEX internals
- Same permission level as V0RTEX itself
- Distributed exclusively through the official plugin repository

> ⛔ Attempting to impersonate a V0RTEX-Made plugin — by forging its signature, injecting code to fake its class, or distributing a plugin that falsely claims this class — results in a **permanent account ban (Level 4)**. No exceptions. No appeal.

---

### ⚡ Elevated

Verified plugins granted additional permissions by Vider_06 on a case-by-case basis. Cannot self-declare Elevated status — must go through Verified first. V0RTEX displays all granted permissions to the user before loading.

**Elevated Permission Catalogue:**

| Permission | Description |
|-----------|-------------|
| `fs.read.external` | Read files outside `V0rtex_System/` — **High risk** |
| `fs.write.zip` | Create `.zip` files in plugin subfolder |
| `fs.write.json` | Create `.json` files in plugin subfolder |
| `fs.write.xml` | Create `.xml` files in plugin subfolder |
| `fs.write.csv` | Create `.csv` files in plugin subfolder |
| `fs.write.html` | Create `.html` files in plugin subfolder |
| `fs.write.pdf` | Create `.pdf` files in plugin subfolder |
| `fs.read.v0rtex.logs` | Read V0RTEX debug logs |
| `fs.read.v0rtex.reports` | Read V0RTEX scan reports |
| `net.background` | Background outbound network requests (must declare endpoints) |
| `net.listen` | Open a local socket or listener |
| `proc.read` | Read the running process list |
| `sys.read.registry` | Read Windows registry keys |
| `sys.read.env` | Read system environment variables |

---

### ✅ Verified

Community plugins reviewed and digitally signed by the S.E.A. (Security & Enforcement Authority). Access to the controlled Verified V0RTEX API.

**Verified API Surface:**

| API | Description |
|-----|-------------|
| `vx.ui.add_tab(name, frame)` | Add a new tab to the V0RTEX tab bar |
| `vx.ui.add_menu_entry(label, callback)` | Add a menu entry to the plugin section |
| `vx.ui.notify(message, level)` | Display a notification in the status bar |
| `vx.ui.get_theme()` | Read current theme colors and font sizes |
| `vx.scan.get_last_result()` | Read the most recent scan result (read-only) |
| `vx.scan.on_scan_complete(callback)` | Register a post-scan callback |
| `vx.scan.get_history(limit)` | Read the last N scan results (read-only) |
| `vx.ioc.get_last_extracted()` | Read IOCs from the most recent analysis |
| `vx.notes.append(text)` | Append a line to the NOTES scratchpad |
| `vx.version.get()` | Read the current V0RTEX version string |

All Verified API calls are read-only or additive. Calls outside this list raise `PluginPermissionError`.

---

### ⚠ Unverified

Not reviewed or signed. V0RTEX displays a warning before loading. No V0RTEX API access. Use at your own risk.

---

### 🚫 Banned

Permanently blocked. Checked against the banned list on every startup. Cannot be loaded under any circumstances — no override, no button, no setting changes this.

---

## Pre-Launch Security Checks

Every startup, before any plugin loads:

| Check | Description |
|-------|-------------|
| Malware scan | Entropy, YARA, suspicious strings, known signatures |
| Hash verification | SHA-256 vs official repository record |
| Repository status | Fetches current class and ban status |
| Class consistency | Header class vs official record — mismatch = blocked |
| Signature check | Digital signature verified for Verified and above |
| Banned list | Match = immediately blocked |
| Dependency audit | Declared vs actual imports |

Offline mode skips internet-dependent checks but never skips local scan, signature verification, or the cached banned list.

---

## Violation Levels

| Level | Consequence | Fix window |
|-------|------------|-----------|
| 🟡 Level 1 | Warning — plugin stays loadable | 30 days |
| 🟠 Level 2 | Plugin suspended | 14 days |
| 🔴 Level 3 | Permanent plugin ban | 7-day appeal only |
| ⛔ Level 4 | Permanent account ban | No appeal |

See [Violation Handling](Violation-Handling) for the full violation reference table.

---

## Installation

Place the plugin file in:
```
V0rtex_System\V0RTEX_v<version>\plugins\
```

It appears in CFG → PLUGINS on next startup. The easiest installation method is the **V0RTEX Plugin Manager** (standalone tool from the official plugin repository).

---

## File Output Rules

| Rule | Detail |
|------|--------|
| Default allowed formats | `.txt`, `.md` |
| Elevated formats | As per granted permissions |
| Allowed location | Plugin's own subfolder only |
| Always forbidden | `.py`, `.exe`, `.bat`, `.sh`, `.ps1`, `.vbs`, `.js` and all executables |
| Execution rule | Output files must never be executed or imported |

---

## Inter-Plugin Communication

Passive, file-based only. Plugins may read `.txt` / `.md` files written by other plugins from their own subfolders. Direct module imports, function calls, or triggering another plugin's `run()` are strictly forbidden.

---

## Repositories

| Repository | Purpose |
|-----------|---------|
| [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Verified plugin hub and manifest |
| [V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin registry |
