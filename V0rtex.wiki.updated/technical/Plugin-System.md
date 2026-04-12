# Plugin System

Full technical specification for the V0RTEX plugin system.

> **Status:** The plugin loader is under active development and not yet fully released. This document defines the architecture and rules that will govern it on release.

---

## Plugin Classes

Listed from highest to lowest trust.

### 🔴 V0RTEX-Made
Written and signed exclusively by Vider_06. Full, unrestricted access to V0RTEX internals — same permission level as V0RTEX itself. Used for beta features, alpha experiments, and optional capabilities not yet in the main release. Community plugins can never reach this class.

### ⚡ Elevated
Verified plugins granted additional permissions by Vider_06 on a case-by-case basis. Permissions are explicitly listed per-plugin in the official repository. V0RTEX displays the full permission list before loading an Elevated plugin; the user must explicitly confirm.

### ✅ Verified
Community plugins reviewed, approved, and digitally signed by the S.E.A. (Dipartimento di Verifica V0RTEX). Access to a controlled, read-only V0RTEX API surface.

### ⚠️ Unverified
Not reviewed, not signed. V0RTEX shows a warning before loading. No V0RTEX API access.

### 🚫 Banned
Permanently blocked. No override, no setting, no button. Checked at every startup.

---

## Summary Table

| Class | Author | Reviewed | Signed | V0RTEX API | Special permissions | Loadable |
|-------|--------|----------|--------|-----------|---------------------|---------|
| 🔴 V0RTEX-Made | Vider_06 only | ✅ | ✅ | Full, unrestricted | Full | ✅ |
| ⚡ Elevated | Community | ✅ | ✅ | Verified + extras | Explicit list | ✅ After confirmation |
| ✅ Verified | Community | ✅ | ✅ | Controlled read-only | None | ✅ |
| ⚠️ Unverified | Community | ❌ | ❌ | None | None | ⚠️ With warning |
| 🚫 Banned | — | — | — | — | — | 🚫 Never |

---

## Verified API Surface

Available to Verified plugins and above. All calls are read-only or additive:

| API | Description |
|-----|-------------|
| `vx.ui.add_tab(name, frame)` | Register a new tab in the main tab bar |
| `vx.ui.add_menu_entry(label, callback)` | Add an entry to the plugin menu section |
| `vx.ui.notify(message, level)` | Status bar notification (`info`, `warning`, `error`) |
| `vx.ui.get_theme()` | Read current UI theme colors and font sizes |
| `vx.scan.get_last_result()` | Read the most recent scan result |
| `vx.scan.on_scan_complete(callback)` | Register callback after each scan |
| `vx.scan.get_history(limit)` | Read the last N scan results |
| `vx.ioc.get_last_extracted()` | IOC list from the most recently analyzed file |
| `vx.notes.append(text)` | Append a line to the notes scratchpad |
| `vx.version.get()` | Read the current V0RTEX version string |

Any call outside this list raises `PluginPermissionError`.

---

## Elevated Permission Catalogue

Granted individually by Vider_06. Each must be declared in the plugin header and is displayed to the user before loading.

| Permission | Description |
|------------|-------------|
| `fs.read.external` | Read files/folders outside `V0rtex_System/` — **High risk, explicit warning shown** |
| `fs.write.zip` | Create `.zip` files in plugin's subfolder |
| `fs.write.json` | Create `.json` files in plugin's subfolder |
| `fs.write.xml` | Create `.xml` files in plugin's subfolder |
| `fs.write.csv` | Create `.csv` files in plugin's subfolder |
| `fs.write.html` | Create `.html` files in plugin's subfolder |
| `fs.write.pdf` | Create `.pdf` files in plugin's subfolder |
| `fs.read.v0rtex.logs` | Read `debug_log/` |
| `fs.read.v0rtex.reports` | Read `reports/` |
| `net.background` | Outbound network in background thread (must be declared in header) |
| `net.listen` | Open a local network listener or socket |
| `proc.read` | Read list of running processes |
| `sys.read.registry` | Read Windows registry keys |
| `sys.read.env` | Read system environment variables |

---

## Pre-Launch Security Checks

Every V0RTEX startup, before loading any plugin:

| Check | Description |
|-------|-------------|
| Malware scan | V0RTEX's own engine: entropy, YARA, suspicious strings, signatures |
| Hash verification | SHA-256 vs official repository record. Mismatch blocks Verified and above |
| Repository status | Current class and ban status fetched live |
| Class consistency | Header class vs official record — mismatch = tampered = blocked |
| Signature check | Digital signature verified for Verified, Elevated, V0RTEX-Made |
| Banned list | Any match = blocked, no override |
| Dependency audit | Declared imports vs actual imports. Undeclared = warning (Unverified) or block (Verified+) |

Offline mode skips internet checks gracefully but never skips local scan, signature, or cached banned list.

---

## Plugin Lifecycle

```python
def on_load():    pass   # called once on load — init, register callbacks
def run():        pass   # main entry point — required
def on_unload():  pass   # called on disable/close — MUST clean up threads and files
def on_update(old_version, new_version): pass  # called after auto-update
```

`on_unload()` is strongly recommended for any plugin that opens files or spawns threads.

---

## Internal Functions (v0rtex.py)

```python
_plugin_scan_folder()       # scan plugins/ and build list
_plugin_security_check(p)   # run all pre-load checks on one plugin
_plugin_load(p)             # load + on_load() + register API hooks
_plugin_unload(p)           # on_unload() + remove API hooks
_plugin_api_surface()       # expose vx.* to authorized plugins
_tab_plugins()              # CFG→PLUGINS tab
PluginPermissionError       # raised for API calls outside permitted list
```

---

## File Output Rules

| Rule | Detail |
|------|--------|
| Default allowed formats | `.txt`, `.md` |
| Elevated extra formats | As per granted permissions |
| Write location | Plugin's own subfolder only |
| Always forbidden | `.py`, `.exe`, `.bat`, `.sh`, `.ps1`, `.vbs`, `.js`, and all executables |
| Execution | Output files must never be executed or imported |

---

## Inter-Plugin Communication

Passive, file-based only. Plugins may read `.txt`/`.md` files written by other plugins from their subfolders. Direct module imports, function calls, or triggering another plugin's `run()` are strictly forbidden.

---

## Background Network Activity

Requires `net.background` (Elevated only).

Rules:
- Header must list all contacted domains in `Background-Endpoints`
- User must be informed when background activity starts and stops
- Threads must terminate cleanly on `on_unload()`
- No user or system data may be transmitted without explicit user action

Undeclared background network activity is a Level 2 violation minimum.

---

## Automatic Updates *(Planned)*

When implemented:
- V0RTEX checks for updates on startup
- Downloads, verifies hash and signature, backs up old version
- Elevated plugins require re-confirmation if permissions change
- Unverified and locally modified plugins are never auto-updated
- Update requests submitted through the Plugin Hub; S.E.A. re-reviews from scratch

---

## Repositories

| Repository | Purpose |
|-----------|---------|
| [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Verified plugin hub, manifest, account registry |
| [V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin registry |
