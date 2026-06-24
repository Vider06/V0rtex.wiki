# Plugin System

Full specification for the V0RTEX plugin system. Covers plugin classes, the real API surface, ban detection internals, pre-launch security checks, and the violation system.

> **Status:** The plugin loader is under active development and not yet fully implemented. This document defines the final intended behaviour.

---

## Plugin Classes

### 🔴 V0RTEX-Made

Written exclusively by Vider_06. Full unrestricted access to all V0RTEX internals — same permission level as `v0rtex.py` itself. Not a community mechanism.

> ⛔ Forging a V0RTEX-Made signature, injecting code to fake the class, or distributing a plugin that falsely claims this class = **permanent account ban (Level 4)**. No exceptions, no appeal.

---

### ⚡ Elevated

Verified plugins granted specific additional permissions by Vider_06 on a case-by-case basis. Cannot self-declare Elevated — must be Verified first. V0RTEX displays the full permission list before loading.

**Elevated Permission Catalogue:**

| Permission | API method | Description |
|-----------|-----------|-------------|
| `fs.read.external` | `vx.fs.read_external(path)` | Read any file outside `V0rtex_System/` — **high risk, user warned** |
| `fs.write.zip` | `vx.fs.write_file(name, data, "zip")` | Write `.zip` to plugin subfolder |
| `fs.write.json` | `vx.fs.write_file(name, data, "json")` | Write `.json` to plugin subfolder |
| `fs.write.xml` | `vx.fs.write_file(name, data, "xml")` | Write `.xml` to plugin subfolder |
| `fs.write.csv` | `vx.fs.write_file(name, data, "csv")` | Write `.csv` to plugin subfolder |
| `fs.write.html` | `vx.fs.write_file(name, data, "html")` | Write `.html` to plugin subfolder |
| `fs.write.pdf` | `vx.fs.write_file(name, data, "pdf")` | Write `.pdf` to plugin subfolder |
| `fs.read.v0rtex.logs` | `vx.fs.read_logs()` | Read all files in `debug_log/` |
| `fs.read.v0rtex.reports` | `vx.fs.read_reports()` | Read all report files in `reports/` |
| `net.background` | `vx.net.background_request(method, url, ...)` | Outbound HTTP in background thread (non-blocking, returns result box) |
| `net.listen` | `vx.net.listen(host, port, handler)` | Open a local TCP listener |
| `proc.read` | `vx.proc.list_processes()` | Read running process list via `tasklist`/`ps` |
| `sys.read.registry` | `vx.sys.read_registry(key_path, value_name?)` | Read Windows registry key or value — Windows only |
| `sys.read.env` | `vx.sys.read_env()` | Read `os.environ` as dict |

All Elevated API calls raise `PluginPermissionError` if the permission was not granted.

---

### ✅ Verified

Community plugins reviewed and signed by the S.E.A. Access to the Verified API surface (read-only or additive calls only).

**Verified API Surface:**

| API call | What it does |
|----------|-------------|
| `vx.ui.add_tab(name, frame)` | Register a new tab in the main tab bar |
| `vx.ui.add_menu_entry(label, callback)` | Add an entry to the plugin menu section |
| `vx.ui.notify(message, level)` | Status bar notification (`info` / `warning` / `error`) |
| `vx.ui.get_theme()` | Returns color dict `C` + `font`, `font_bold`, `font_small` keys |
| `vx.scan.get_last_result()` | Most recent row from `scan_history.db` as dict |
| `vx.scan.on_scan_complete(callback)` | Register post-scan callback |
| `vx.scan.get_history(limit)` | Last N rows from `scan_history.db` as list of dicts |
| `vx.ioc.get_last_extracted()` | Returns `_vx_last_iocs` dict: ips, urls, domains, emails, registry, susp_apis, file |
| `vx.notes.append(text)` | Append a line to `notes.txt` |
| `vx.version.get()` | Current V0RTEX version string |

Any call outside this list raises `PluginPermissionError`. Unverified plugins calling any of these also raise `PluginPermissionError`.

---

### ⚠ Unverified

Not reviewed or signed. No `vx.*` API access. V0RTEX shows a warning before loading. Use only plugins you have personally reviewed.

---

### 🚫 Banned

Permanently blocked. Checked on every startup. No override, no button, no setting changes this.

---

## Summary Table

| Class | Author | Reviewed | Signed | API access | Elevated perms | Loadable |
|-------|--------|---------|--------|-----------|---------------|---------|
| 🔴 V0RTEX-Made | Vider_06 only | ✅ | ✅ | Full, unrestricted | All | ✅ |
| ⚡ Elevated | Community | ✅ | ✅ | Verified + Elevated | Explicit list | ✅ After confirmation |
| ✅ Verified | Community | ✅ | ✅ | Verified only | None | ✅ |
| ⚠ Unverified | Community | ❌ | ❌ | None | None | ⚠ With warning |
| 🚫 Banned | — | — | — | — | — | 🚫 Never |

---

## Pre-Launch Security Checks

Runs on every startup before any plugin loads. Cannot be skipped or disabled.

### 1. Header parse (`_pl_parse_header`)

Reads the first 15 lines of the file. Validates:
- First line must be exactly `# V0RTEX Plugin`
- All 10 required fields present (`Name`, `Version`, `Author`, `Description`, `Dependencies`, `Class`, `Elevated-Permissions`, `Background-Network`, `Background-Endpoints`, `Min-V0RTEX-Version`)
- `Class` must be one of: `Unverified`, `Verified`, `Elevated`, `V0RTEX-Made`
- `Background-Network` must be `yes` or `no`
- If `Background-Network: yes` → `Background-Endpoints` must not be `none`
- `Elevated-Permissions` entries must all be in the valid permission catalogue
- `Min-V0RTEX-Version` must be valid semver and ≤ running version

### 2. Malware scan (`_pl_malware_scan`)

Static analysis of plugin source:

| Check | Details |
|-------|---------|
| Suspicious strings | `subprocess.call` `os.system` `eval(` `exec(` `compile(` `__import__` `ctypes` `socket.connect` `urllib.request.urlopen` `requests.post` `requests.get` `base64.b64decode` `marshal.loads` `pickle.loads` `shutil.rmtree` `os.remove` `winreg` `DeleteFile` `FormatDisk` |
| High entropy lines | Any line >80 chars with Shannon entropy >5.5 — flagged as possible encoded payload |

### 3. Three-hash ban check (`_pl_check_banned`)

Three independent hash representations computed for similarity detection:

| Hash | How computed | Detects |
|------|-------------|---------|
| `hash_full` | SHA-256 of normalised source (CRLF→LF) | Exact copies |
| `hash_structural` | SHA-256 of source with comments, docstrings, blank lines stripped (via `tokenize`) | Copies with comment/whitespace changes |
| `hash_ast` | SHA-256 of AST dump with all variable/function/class names normalised to `VAR_N` / `FUNC_N` / `CLS_N` | Copies with renamed symbols (refactoring detection) |

Similarity scoring combines Hamming distance on structural hashes (60%) and AST token count ratio (40%):

| Score | Outcome |
|-------|---------|
| ≥ 80% | `local_ban` — blocked locally, entry saved to `local_ban_cache.json` |
| ≥ 60% | `warn_sim` — warning shown, plugin still loadable |

Also checks: author GitHub username against `banned_accounts` list.

### 4. Manifest check (`_pl_check_manifest`)

Fetches `manifest.json` from `V0rtex-Plugin-Official`. Validates:
- If plugin ID or author found in manifest: declared class must match official class (mismatch = `block`)
- SHA-256 must match official `hash_full` (mismatch = `block` — possible tampering)
- Violation flag in manifest entry → shown as badge, stored in `_pl_violations`
- If class is `Verified`/`Elevated`/`V0RTEX-Made` but no manifest entry found → `block` (possible impersonation)

### 5. Dependency audit (`_pl_check_deps`)

AST walk of the plugin source extracts all imports. Compares against declared `Dependencies` header:
- Undeclared third-party imports → warning (Unverified) or block (Verified+)
- Declared but unused dependencies → warning
- Standard library modules excluded from the check (large stdlib set)

### Offline mode

If GitHub is unreachable: ban check falls back to `banned_cache.json`, manifest check falls back to `manifest_cache.json`. Local malware scan, header parse, and hash checks always run regardless.

---

## Violation Levels

| Level | Effect | Fix window |
|-------|--------|-----------|
| 🟡 Level 1 | Warning badge — plugin stays loadable | 30 days |
| 🟠 Level 2 | Plugin suspended and blocked immediately | 14 days |
| 🔴 Level 3 | Permanent plugin ban — blocked on all machines forever | 7-day appeal only |
| ⛔ Level 4 | Permanent account ban — all associated plugins banned | No appeal |

```
🟡 L1 → fixed ✅ / ignored 30d → 🟠 L2
🟠 L2 → fixed ✅ / expired 14d → 🔴 L3
🔴 L3 → severe / evasion    → ⛔ L4
⛔ L4 → no path back
```

See [Violation Handling](Violation-Handling) for the complete violation reference table.

---

## Installation

Place the plugin `.py` file in:
```
V0rtex_System/V0RTEX_v<version>/plugins/
```

It appears in **CFG → PLUGINS** on next startup. The easiest method is the **V0RTEX Plugin Manager** (standalone tool from `V0rtex-Plugin-Official`).

---

## File and Output Rules

| Rule | Detail |
|------|--------|
| Default writable formats | `.txt` `.md` |
| Elevated writable formats | As per granted `fs.write.*` permissions |
| Write location | Plugin's own subfolder inside `plugins/` only |
| Always forbidden | `.py` `.exe` `.bat` `.sh` `.ps1` `.vbs` `.js` and all executables |
| Execution rule | Output files must never be executed, imported, or spawned |

`vx.fs.write_file()` enforces the location restriction in code — paths are `os.path.basename`'d and forced into the plugin's subfolder. Any attempt to write outside raises `PluginPermissionError`.

---

## Inter-Plugin Communication

Passive, file-based only. A plugin may read `.txt`/`.md` files written by another plugin in its subfolder. Direct module imports, function calls, triggering another plugin's `run()`, or sharing in-memory state are all strictly forbidden.

---

## Repositories

| Repository | Purpose |
|-----------|---------|
| [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Verified plugin hub, signed manifest, submission and update process |
| [V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin registry (`banned.json`) |
