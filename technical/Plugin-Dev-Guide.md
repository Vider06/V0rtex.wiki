# Plugin Development Guide

This guide is for developers building V0RTEX plugins. Read [Plugin System](Plugin-System) first for the full architecture overview.

---

## Required Header

Every plugin file must start with this header block:

```python
# V0RTEX Plugin
# Name: My Plugin Name
# Version: 1.0.0
# Author: YourName
# Description: One-line description of what this plugin does
# Dependencies: requests, beautifulsoup4   (or "none")
# Class: Unverified
# Elevated-Permissions: none
# Background-Network: no
# Background-Endpoints: none
# Min-V0RTEX-Version: 1.0.0
```

All fields are required. Missing or inaccurate fields are a Level 1 violation.

---

## Required Entry Point

```python
def run():
    pass
```

`run()` is the main entry point. It is required. It must not block the main thread indefinitely.

---

## Optional Lifecycle Hooks

```python
def on_load():
    # Called once when the plugin is loaded
    # Use for: initialization, registering callbacks, UI setup
    pass

def on_unload():
    # Called when the plugin is disabled or V0RTEX closes
    # MUST: clean up all threads, close all files, remove UI elements
    pass

def on_update(old_version, new_version):
    # Called after an automatic update is applied
    pass
```

> `on_unload()` is not optional in practice. Any plugin that opens files or spawns threads will receive a Level 1 violation warning if `on_unload()` is missing.

---

## Plugin Folder Layout

```
plugins/
└── my_plugin_name/
    ├── my_plugin_name.py     ← main plugin file
    ├── data.txt              ← any output files (txt/md by default)
    └── config.json           ← if fs.write.json is granted
```

Each plugin gets its own subfolder. Files outside the subfolder are forbidden.

---

## Using the Verified API

Available only to Verified plugins and above. Import the API surface from the host:

```python
import vx  # injected by V0RTEX at load time

# Add a new tab
my_frame = tk.Frame()
vx.ui.add_tab("My Plugin", my_frame)

# Show a notification
vx.ui.notify("Analysis complete", "info")

# Get the last scan result
result = vx.scan.get_last_result()

# Register a post-scan callback
def on_scan(result):
    pass
vx.scan.on_scan_complete(on_scan)

# Get current theme
theme = vx.ui.get_theme()

# Append to notes
vx.notes.append("Found C2: 1.2.3.4")
```

Any call outside the permitted list raises `PluginPermissionError`.

---

## Declaring Dependencies

List all third-party packages in the header:

```python
# Dependencies: requests, pillow
```

V0RTEX audits actual imports against this list at every startup. Undeclared imports are a Level 2 violation for Verified plugins.

---

## Background Network Requests

Requires Elevated status with `net.background` granted. Declare all contacted domains:

```python
# Background-Network: yes
# Background-Endpoints: api.example.com, data.example.org
```

Threads must terminate in `on_unload()`. No user or system data may be sent without an explicit user action.

---

## What You May Do

- Add new UI elements as separate Tkinter windows — may remain open while V0RTEX runs
- Read files provided by the user through your own interface
- Make outbound network requests when triggered by the user
- Use any Python standard library module
- Use declared third-party packages
- Write `.txt` or `.md` files in your own plugin subfolder
- Use the Verified V0RTEX API if Verified or above
- Communicate with other plugins passively through shared files in their subfolders

---

## What You May Not Do

- Import, read, modify, or interact with `v0rtex.py`
- Access V0RTEX internal files without explicit Elevated permission
- Inject code or monkey-patches into V0RTEX
- Call V0RTEX API methods outside your permitted list
- Monitor or interact with V0RTEX internal threads
- Write files outside your subfolder
- Create forbidden file formats (`.py`, `.exe`, `.bat`, `.sh`, `.ps1`, `.vbs`, `.js`, etc.)
- Execute or import any file you created
- Activate, deactivate, or trigger another plugin
- Import another plugin's module directly
- Spawn persistent background threads without `net.background`
- Attempt privilege escalation
- Forge, spoof, or fake your plugin's class or signature
- Claim to be Verified, Elevated, or V0RTEX-Made without official status
- Distribute a repackaged version of V0RTEX

---

## Submitting for Verification

1. Ensure your plugin follows all rules in this guide
2. Ensure your plugin is Unverified class in the header
3. Open a submission issue in the [V0RTEX Plugin Hub](https://github.com/Vider06/V0rtex-Plugin-Official)
4. The S.E.A. will review, sign, and update the manifest if approved

See [Verification Workflow](Verification-Workflow) for the full S.E.A. process.

---

## Requesting Elevated Permissions

Elevated status is granted case-by-case by Vider_06. A plugin must be Verified first.

After a plugin is Verified, contact the S.E.A. via the Plugin Hub with:
- Which specific permissions you need
- Why they are necessary for the plugin's function
- How the user will be informed of the usage

Self-declaring `Elevated` in the header without approval is a Level 4 violation (immediate permanent account ban).

---

## Violation Reference

| Violation | Level |
|-----------|-------|
| Minor header inaccuracy | 1 |
| Unused declared dependency | 1 |
| `on_unload()` missing (first notice) | 1 |
| Wrong `Min-V0RTEX-Version` | 1 |
| Misleading description | 1 → 3 if intentional |
| Undeclared dependency | 2 |
| Forbidden file type (first) | 2 |
| Undisclosed background network | 2 |
| Incomplete `Background-Endpoints` | 2 |
| Persistent thread without permission | 2 |
| Unpermitted V0RTEX API call | 2 |
| Confirmed malicious code | 3 |
| Forging digital signature | **4 — Immediate** |
| Impersonating Verified/Elevated/V0RTEX-Made | **4 — Immediate** |
| Bypassing class verification | **4 — Immediate** |

Full violation table: see [Violation Handling](Violation-Handling).
