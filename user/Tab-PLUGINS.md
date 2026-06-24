# Tab — PLUGINS

V0RTEX supports external Python plugins that extend functionality without modifying the main application. Plugin management lives in **CFG → PLUGINS**.

> **Status:** The plugin loader is under active development and not yet fully implemented.

For the complete technical specification see [Plugin System](Plugin-System). For writing your own plugin see [Plugin Development Guide](Plugin-Dev-Guide).

---

## Plugin Classes

| Class | Badge | Who writes it | Reviewed | API access |
|-------|-------|--------------|---------|-----------|
| V0RTEX-Made | 🔴 | Vider_06 only | ✅ | Full, unrestricted |
| Elevated | ⚡ | Community | ✅ | Verified + explicit extras |
| Verified | ✅ | Community | ✅ | Controlled read-only |
| Unverified | ⚠ | Community | ❌ | None |
| Banned | 🚫 | — | — | None — blocked forever |

---

## What Plugins Can Do

### Verified plugins can:
- Add new tabs to the V0RTEX tab bar
- Show notifications in the status bar
- Read the last scan result and scan history
- Read the most recently extracted IOC list
- Append text to the NOTES scratchpad
- Read the current theme colors and fonts

### Elevated plugins can additionally:
- Read files anywhere on disk (`fs.read.external`)
- Write structured files (JSON, CSV, HTML, ZIP, XML, PDF) to their subfolder
- Make background network requests
- Open a local network listener
- Read the running process list
- Read Windows registry keys
- Read environment variables

### No plugin can ever:
- Modify `v0rtex.py` or V0RTEX internals
- Write executable files (`.py` `.exe` `.bat` `.ps1` etc.)
- Access other plugins' data directly
- Run without the pre-launch security checks

---

## Pre-Launch Security Checks

Every startup, before any plugin loads, V0RTEX runs:

| Check | What it does |
|-------|-------------|
| **Header parse** | Verifies all 10 required fields, valid class, valid permissions, version compatibility |
| **Malware scan** | Static analysis: 18 suspicious string patterns + high entropy line detection |
| **Hash check (×3)** | SHA-256 full · structural (comments stripped) · AST (symbols normalised) — detects exact copies and refactored rewrites |
| **Similarity score** | ≥80% match with a banned plugin = locally blocked; ≥60% = warning |
| **Banned account check** | Author GitHub username vs `banned_accounts` list |
| **Manifest check** | Class and hash vs official repository record — mismatch = blocked |
| **Impersonation check** | Claims Verified/Elevated/V0RTEX-Made but not in manifest = blocked |
| **Dependency audit** | All imports vs declared `Dependencies` header — undeclared = flag |

Offline: falls back to cached banned list and cached manifest. Malware scan and hash checks always run.

---

## CFG → PLUGINS Panel

The left panel lists all plugins found in the `plugins/` folder:

| UI element | Description |
|-----------|-------------|
| Plugin name + class badge | Colour-coded by class |
| 🟡 / 🟠 violation badge | S.E.A. violation level, if any |
| Enable / Disable toggle | Loads or unloads the plugin without deleting it |
| Elevated confirmation | Before enabling an Elevated plugin: full permission list shown, must confirm |
| 🚫 BLOCKED | Banned plugins are listed but cannot be enabled — reason shown in detail panel |

The right panel shows the full security scan report for the selected plugin: header fields, hash results, malware scan findings, manifest status, and any violations.

---

## Installing Plugins

Place the plugin `.py` file in:

```
V0rtex_System/V0RTEX_v<version>/plugins/
```

It appears automatically in CFG → PLUGINS on next startup after passing security checks.

The easiest method is the **V0RTEX Plugin Manager** — a standalone tool from [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) that browses, installs, updates, and removes plugins.

---

## Violation Levels

Violations are issued by the **S.E.A. (Security & Enforcement Authority)** and appear as badges in the plugin list.

| Level | Badge | Effect |
|-------|-------|--------|
| Level 1 | 🟡 | Warning — plugin stays enabled. Fix within 30 days |
| Level 2 | 🟠 | Suspended — plugin blocked. Fix within 14 days |
| Level 3 | 🔴 | Permanent plugin ban — blocked on all machines forever |
| Level 4 | ⛔ | Permanent account ban — all plugins from this author banned |

See [Violation Handling](Violation-Handling) for the full violation reference.

---

## Tips

- Only load Unverified plugins you have personally reviewed — they have no API access but can still run arbitrary Python code.
- Read the permission list carefully before enabling an Elevated plugin — `fs.read.external` in particular grants broad file system access.
- A banned plugin cannot be enabled under any circumstances. If you believe it was wrongly banned, contact the S.E.A. through the plugin's Discussion thread.
- Disabling a plugin calls its `on_unload()` hook cleanly — it is safe to disable and re-enable at any time.
