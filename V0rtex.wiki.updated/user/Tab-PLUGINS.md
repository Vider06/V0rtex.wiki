# Tab — Plugins

V0RTEX supports external plugins that extend its functionality. Plugins are managed from **CFG → PLUGINS**.

> **Status:** The plugin loader is currently under active development and not yet fully implemented.

---

## What is a Plugin?

A plugin is an external Python script that adds features, integrations, or custom analysis tools on top of V0RTEX — without modifying the main application in any way. Plugins are loaded through **CFG → PLUGINS** and run inside V0RTEX.

The official plugin repository: [V0RTEX Plugin Hub](https://github.com/Vider06/V0rtex-Plugin-Official)

---

## Plugin Classes

Classes are listed from highest to lowest trust level.

### 🔴 V0RTEX-Made
Written and signed exclusively by Vider_06. Used to ship beta features, alpha experiments, and optional capabilities not yet in the main release. Have complete, unrestricted access to V0RTEX internals — same permission level as V0RTEX itself. No community plugin can ever reach this class.

> ⛔ **Account Ban Warning** — Attempting to impersonate a V0RTEX-Made plugin by forging its signature, faking its class, or bypassing class verification in any way results in a **permanent account ban** from the V0RTEX plugin ecosystem, with no appeal.

### ⚡ Elevated
Verified plugins granted special permissions by Vider_06 on a case-by-case basis. Permissions are explicitly listed per-plugin in the official repository. V0RTEX displays the full permission list before loading — the user must explicitly confirm.

### ✅ Verified
Community plugins reviewed, approved, and digitally signed by the S.E.A. (Security & Enforcement Authority). Access to a controlled, read-only V0RTEX API surface.

### ⚠️ Unverified
Not reviewed, not signed. V0RTEX shows a warning before loading. No V0RTEX API access. Use at your own risk.

### 🚫 Banned
Permanently blocked. No override, no setting, no button. Checked at every startup against the banned list.

---

## Summary Table

| Class | Author | Reviewed | Signed | V0RTEX API | Special permissions | Loadable |
|-------|--------|----------|--------|------------|---------------------|----------|
| 🔴 V0RTEX-Made | Vider_06 only | ✅ | ✅ | Full, unrestricted | Full | ✅ |
| ⚡ Elevated | Community | ✅ | ✅ | Verified + extras | Explicit list | ✅ After confirmation |
| ✅ Verified | Community | ✅ | ✅ | Controlled read-only | None | ✅ |
| ⚠️ Unverified | Community | ❌ | ❌ | None | None | ⚠️ With warning |
| 🚫 Banned | — | — | — | — | — | 🚫 Never |

---

## Installing Plugins

Plugins must be placed in:

```
V0rtex_System\V0RTEX_v<version>\plugins\
```

Once in the folder, the plugin appears in **CFG → PLUGINS**. The easiest way to install is through the **V0RTEX Plugin Manager** — a standalone tool in the official repository that handles browsing, installing, updating, and uninstalling. See [Plugin Manager](Plugin-Manager) for details.

---

## CFG → PLUGINS Panel

| Feature | Description |
|---------|-------------|
| Plugin list | All installed plugins with class badge and current status |
| Enable / Disable | Toggle individual plugins on or off — does not delete them |
| Violation badge | Shown for plugins flagged by the S.E.A. |
| Elevated confirmation | Elevated plugins display their granted permissions and require explicit confirmation before enabling |
| Ban reason | Banned plugins are listed but cannot be enabled; the ban reason is shown |

---

## Pre-Launch Security Checks

Every V0RTEX startup, before any plugin loads, all plugins in `plugins/` are automatically checked:

| Check | Description |
|-------|-------------|
| **Malware scan** | V0RTEX's own engine: entropy, YARA, suspicious strings, signatures |
| **Hash verification** | SHA-256 vs official repository record — mismatch blocks Verified and above |
| **Repository status** | Current class and ban status fetched live |
| **Class consistency** | Header class vs official record — mismatch = tampered = blocked |
| **Signature check** | Digital signature verified for Verified, Elevated, V0RTEX-Made |
| **Banned list** | Any match = blocked, no override |
| **Dependency audit** | Declared imports vs actual imports — undeclared = warning (Unverified) or block (Verified+) |

Offline mode skips internet checks gracefully but never skips local scan, signature, or cached banned list.

---

## Verified V0RTEX API

Available to Verified plugins and above. All calls are read-only or additive:

| API | Description |
|-----|-------------|
| `vx.ui.add_tab(name, frame)` | Register a new tab in the main tab bar |
| `vx.ui.add_menu_entry(label, callback)` | Add an entry to the plugin menu section |
| `vx.ui.notify(message, level)` | Status bar notification (`info`, `warning`, `error`) |
| `vx.ui.get_theme()` | Read current UI theme colors and font sizes |
| `vx.scan.get_last_result()` | Read the most recent scan result — read only |
| `vx.scan.on_scan_complete(callback)` | Register a callback after each scan |
| `vx.scan.get_history(limit)` | Read the last N scan results — read only |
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
| `fs.write.zip` | Create `.zip` files in plugin's own subfolder |
| `fs.write.json` | Create `.json` files in plugin's own subfolder |
| `fs.write.xml` | Create `.xml` files in plugin's own subfolder |
| `fs.write.csv` | Create `.csv` files in plugin's own subfolder |
| `fs.write.html` | Create `.html` files in plugin's own subfolder |
| `fs.write.pdf` | Create `.pdf` files in plugin's own subfolder |
| `fs.read.v0rtex.logs` | Read `debug_log/` |
| `fs.read.v0rtex.reports` | Read `reports/` |
| `net.background` | Outbound network in a background thread (must be declared in header) |
| `net.listen` | Open a local network listener or socket |
| `proc.read` | Read list of running processes |
| `sys.read.registry` | Read Windows registry keys |
| `sys.read.env` | Read system environment variables |

---

## Plugin Rules

### ✅ You MAY

- Add new UI elements as separate Tkinter windows
- Read files provided by the user through your own interface
- Make outbound network requests when triggered by the user
- Use any Python standard library module
- Use declared third-party packages
- Write `.txt` or `.md` files in your own plugin subfolder (or extra formats if Elevated)
- Use the Verified V0RTEX API if Verified or above
- Communicate with other plugins passively through shared files

### ❌ You MAY NOT

- Import, read, modify, or interact with `v0rtex.py`
- Access V0RTEX internal files without Elevated permission
- Inject code or monkey-patches into V0RTEX
- Call V0RTEX API methods outside your permitted list
- Write files outside your subfolder
- Create forbidden file formats (`.py`, `.exe`, `.bat`, `.sh`, `.ps1`, `.vbs`, `.js`)
- Execute or import any file you created
- Activate, deactivate, or trigger another plugin directly
- Spawn persistent background threads without `net.background`
- Forge, spoof, or fake your plugin's class or signature
- Distribute a repackaged version of V0RTEX

---

## Violation Levels

| Level | Effect | Deadline |
|-------|--------|----------|
| 🟡 **Level 1 — Warning** | Plugin stays loadable, warning badge shown | Fix within 30 days or escalates |
| 🟠 **Level 2 — Suspension** | Plugin immediately blocked | Fix within 14 days, one appeal |
| 🔴 **Level 3 — Permanent Plugin Ban** | Permanently blocked everywhere | Appeal within 7 days only |
| ⛔ **Level 4 — Permanent Account Ban** | GitHub account banned from ecosystem | No appeal, ever |

### Full Violation Reference

| Violation | Level | Notes |
|-----------|-------|-------|
| Minor header inaccuracy | 1 | |
| Unused declared dependency | 1 | |
| `Min-V0RTEX-Version` missing/wrong | 1 | |
| `on_unload()` missing (first notice) | 1 | |
| Misleading description | 1 | → 3 if intentional |
| Undeclared dependency | 2 | |
| Forbidden file type (first) | 2 | → 3 if repeated |
| Undisclosed background network | 2 | → 3 if data transmitted |
| Incomplete `Background-Endpoints` | 2 | |
| Persistent thread without permission | 2 | |
| Unpermitted V0RTEX API call | 2 | → 3 if data extracted |
| Level 1 ignored after 30 days | 2 | |
| Level 2 deadline expired | 3 | |
| Confirmed malicious code | 3 | → 4 depending on severity |
| Confirmed data exfiltration | 3 | |
| Accessing V0RTEX internals | 3 | |
| Obfuscated code | 3 | |
| Plugin resubmitted after ban (different name) | 3 | → 4 if account evasion |
| Bad-faith fix submission | 3 | |
| Redistributing V0RTEX code | 3 | |
| Three Level 2s on same plugin | 3 | |
| Forging digital signature | **4 — Immediate** | |
| Impersonating Verified/Elevated/V0RTEX-Made | **4 — Immediate** | |
| Bypassing class verification | **4 — Immediate** | |
| Plugin designed to harm users | **4 — Immediate** | |
| Backdoor / RAT / ransomware | **4 — Immediate** | |
| Attacking repository infrastructure | **4 — Immediate** | |
| Ban evasion (new account after Level 4) | **4 — Immediate** | |
| Coordinated mass policy violation | **4 — Immediate** | |

---

## Automatic Updates *(Planned)*

- V0RTEX checks for plugin updates on startup
- Downloads, verifies hash and signature, backs up old version
- Elevated plugins require re-confirmation if permissions change between versions
- Unverified and locally modified plugins are never auto-updated

---

## Finding Plugins

Official verified plugins are listed in the [V0RTEX Plugin Hub](https://github.com/Vider06/V0rtex-Plugin-Official).

> ⚠️ Never install plugins from unofficial sources claiming to be Verified, Elevated, or V0RTEX-Made. Impersonating a plugin class is a permanent ban offense.

---

## For Plugin Developers

See [Plugin Development Guide](Plugin-Dev-Guide) for the full plugin specification: required header format, lifecycle hooks, API surface, file output rules, and submission process.
