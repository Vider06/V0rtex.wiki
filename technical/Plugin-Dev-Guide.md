# Plugin Development Guide

How to write a V0RTEX plugin from scratch.

---

## Required Header

Every plugin file must start with this header block. All fields are mandatory.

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
# Min-V0RTEX-Version: 1.0.1
```

---

## Required Entry Point

```python
def run():
    pass
```

`run()` is called when the user enables the plugin. Must not block — spawn a thread for any long-running work.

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

`on_load()` — called once on load. Use for init, registering callbacks, starting threads.

`on_unload()` — called on disable or app close. **Must** clean up all threads, file handles, and network connections. Strongly recommended for any plugin that opens files or spawns threads.

`on_update()` — called after an auto-update with the old and new version strings.

---

## What You May Do

- Add new UI elements as separate Tkinter windows
- Read files provided by the user through your own interface
- Make outbound network requests triggered by the user
- Make background network requests if granted `net.background` and declared in header
- Use any Python standard library module
- Use third-party packages declared in the header
- Write `.txt` or `.md` files in your own plugin subfolder
- Use the Verified V0RTEX API if Verified or above
- Communicate with other plugins passively through shared files in their subfolders

---

## What You May NOT Do

- Import, read, modify, or interact with `v0rtex.py` in any way
- Access V0RTEX internal files without explicit Elevated permission
- Inject code or monkey-patches into V0RTEX
- Call V0RTEX API methods outside your permitted list
- Monitor or interact with V0RTEX's internal threads
- Write files outside your subfolder
- Create forbidden file formats (`.py`, `.exe`, `.bat`, `.sh`, `.ps1`, `.vbs`, `.js`)
- Execute or import any file you created
- Activate, deactivate, or trigger another plugin
- Import another plugin's module directly
- Spawn persistent background threads without `net.background`
- Attempt privilege escalation
- Forge, spoof, or fake your plugin's class or signature

---

## Background Network Activity

Requires `net.background` (Elevated permission). Undeclared background network activity is a Level 2 violation minimum.

When granted:

- List all contacted domains in `Background-Endpoints` in the header
- Inform the user when background activity starts and stops
- Threads must terminate cleanly in `on_unload()`
- No user or system data may be transmitted without explicit user action

---

## Submitting for Verification

1. Publish the plugin in the [V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) repository following its submission guidelines
2. The S.E.A. reviews the plugin from scratch
3. If approved: plugin is signed and class is set to Verified in the manifest
4. If Elevated permissions are needed: submit a separate Elevation Request after Verified status is granted

---

## Common Mistakes

| Mistake | Consequence |
|---------|------------|
| `on_unload()` missing | Level 1 violation on first notice |
| Undeclared dependency in header | Level 2 violation |
| Background network without permission | Level 2 violation |
| Wrong `Min-V0RTEX-Version` | Level 1 violation |
| Any forbidden file type created | Level 2 violation (Level 3 if repeated) |
| Accessing V0RTEX internals | Level 3 violation |
