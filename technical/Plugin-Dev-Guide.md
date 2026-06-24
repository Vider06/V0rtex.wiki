# Plugin Development Guide

How to write a V0RTEX plugin from scratch, pass all pre-launch checks, and submit for verification.

---

## Required Header

The first 15 lines of the file are parsed. The very first line must be exactly:

```python
# V0RTEX Plugin
```

All 10 fields below are mandatory. Missing any one = plugin blocked entirely.

```python
# V0RTEX Plugin
# Name: My Plugin Name
# Version: 1.0.0
# Author: YourGitHubUsername
# Description: One-line description of what this plugin does
# Dependencies: requests, beautifulsoup4
# Class: Unverified
# Elevated-Permissions: none
# Background-Network: no
# Background-Endpoints: none
# Min-V0RTEX-Version: 1.0.1
```

**Field rules:**

| Field | Valid values / format |
|-------|-----------------------|
| `Class` | `Unverified` `Verified` `Elevated` `V0RTEX-Made` |
| `Elevated-Permissions` | `none` or comma-separated permission IDs from the catalogue |
| `Background-Network` | `yes` or `no` |
| `Background-Endpoints` | `none` if `Background-Network: no`; domain list if `yes` |
| `Min-V0RTEX-Version` | Valid semver e.g. `1.0.1` — must be ≤ running version |
| `Dependencies` | `none` or comma-separated PyPI package names |

---

## Required Entry Point

```python
def run():
    pass
```

`run()` is called when the user enables the plugin. Must not block — spawn a daemon thread for any work that takes time.

---

## Optional Lifecycle Hooks

```python
def on_load():
    pass

def on_unload():
    pass

def on_update(old_version, new_version):
    pass
```

| Hook | When called | Notes |
|------|------------|-------|
| `on_load()` | Once, after import | Init state, register callbacks, start threads |
| `on_unload()` | On disable or app close | **Must** stop all threads and close all file handles. Missing = Level 1 violation |
| `on_update(old, new)` | After auto-update applies | Migration logic if data format changed |

---

## Using the `vx` API

`vx` is injected automatically — do not import it. Call methods directly:

```python
def run():
    result = vx.scan.get_last_result()
    if result and result.get("malicious", 0) > 0:
        vx.ui.notify(f"Last scan was malicious: {result['file']}", level="warning")
        vx.notes.append(f"[PLUGIN] Flagged: {result['file']}")
```

Calling an API method your class does not have access to raises `PluginPermissionError`. Catch it if needed:

```python
try:
    processes = vx.proc.list_processes()
except PluginPermissionError as e:
    vx.ui.notify(f"Permission denied: {e}", level="error")
```

### Elevated API example

```python
def run():
    data = vx.fs.read_external("C:/Windows/System32/drivers/etc/hosts")
    vx.fs.write_file("hosts_copy.txt", data.decode("utf-8", errors="replace"), "txt")
```

`fs.write_file()` always writes to the plugin's own subfolder — the path is enforced in code, you cannot write elsewhere.

---

## Writing Files

Default: `.txt` and `.md` only, in your plugin subfolder. Files are written via:

```python
vx.fs.write_file("output.json", json.dumps(data), "json")
```

Requires `fs.write.json` permission. Without it → `PluginPermissionError`.

**Forbidden file types (no permission can unlock these):** `.py` `.exe` `.bat` `.sh` `.ps1` `.vbs` `.js` and any other executable format.

---

## Background Network Requests

Requires `net.background` (Elevated). Returns a result box (list with one element):

```python
def run():
    result_box = vx.net.background_request("GET", "https://api.example.com/data",
                                            headers={"Authorization": "Bearer token"},
                                            timeout=10)
    import threading
    def _poll():
        import time
        for _ in range(50):
            time.sleep(0.2)
            if result_box[0] is not None:
                vx.ui.notify(f"Got response: {result_box[0].get('status')}")
                return
    threading.Thread(target=_poll, daemon=True).start()
```

All contacted domains **must** be listed in `Background-Endpoints` in the header. Undeclared endpoints = Level 2 violation.

---

## Dependency Audit

The pre-launch check does an AST walk of your source and compares all imports against your declared `Dependencies` header. Standard library is excluded automatically (large set including `os`, `sys`, `re`, `json`, `threading`, `tkinter`, `sqlite3`, etc.).

**Undeclared third-party import = block (Verified+) or warning (Unverified).**

```python
# Good — declared in header:   Dependencies: requests, numpy
import requests
import numpy as np

# Bad — not declared, will be flagged:
import pandas  # not in header
```

---

## Avoiding the Malware Scanner

The static scanner flags these patterns — if your plugin legitimately uses them, expect a warning:

`subprocess.call` `os.system` `eval(` `exec(` `compile(` `__import__` `ctypes` `socket.connect` `urllib.request.urlopen` `requests.post` `requests.get` `base64.b64decode` `marshal.loads` `pickle.loads` `shutil.rmtree` `os.remove` `winreg` `DeleteFile` `FormatDisk`

Also: any line >80 characters with Shannon entropy >5.5 is flagged as a possible encoded payload.

If your plugin legitimately uses flagged patterns, explain the use case clearly in your submission. The S.E.A. reviewer will verify it.

---

## What You May Do

- Add UI as separate Tkinter windows — may stay open while V0RTEX runs
- Read files provided by the user through your own file dialog
- Make network requests triggered by user action
- Use any Python standard library module
- Use third-party packages declared in the header
- Write `.txt` / `.md` to your own subfolder (or more formats if Elevated)
- Use the Verified or Elevated API
- Read files written by other plugins from their subfolders

## What You May NOT Do

- Import, read, modify, or interact with `v0rtex.py`
- Access V0RTEX internal files without Elevated permission
- Inject code or monkey-patches into V0RTEX
- Call API methods outside your permitted list
- Monitor V0RTEX's internal threads
- Write files outside your plugin subfolder
- Create forbidden file types (`.py` `.exe` `.bat` `.sh` `.ps1` `.vbs` `.js`)
- Execute or import any file you created
- Trigger or communicate with another plugin directly
- Spawn persistent background threads without `net.background`
- Attempt privilege escalation
- Forge, spoof, or fake your class or signature
- Distribute a plugin claiming false class status

---

## Submitting for Verification

1. Publish your plugin in [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) following that repo's submission guide
2. The S.E.A. reviews the plugin from scratch — malware scan, code review, dependency audit, test run
3. If approved: plugin signed and manifest updated to `class: Verified`
4. If Elevated permissions needed: after Verified, submit a separate Elevation Request to Vider_06

---

## Common Mistakes

| Mistake | Consequence |
|---------|------------|
| `on_unload()` missing | Level 1 (first notice) |
| Undeclared dependency | Level 2 (Verified+) / Warning (Unverified) |
| Background network without `net.background` | Level 2, Level 3 if data was transmitted |
| `Background-Network: yes` but `Background-Endpoints: none` | Header parse failure — blocked entirely |
| Wrong `Min-V0RTEX-Version` | Level 1 |
| Forbidden file type written | Level 2 (Level 3 if repeated) |
| `Class: Verified` in header without manifest entry | Blocked as possible impersonation |
| High entropy string in source | Malware scanner flag — review by S.E.A. required |
| `run()` blocks the main thread | UI freezes — will be caught in review |
