# Plugin Manager

> **Status:** Planned — separate standalone tool, not part of `v0rtex.py`.

The V0RTEX Plugin Manager is a standalone application distributed through the [V0RTEX Plugin Hub](https://github.com/Vider06/V0rtex-Plugin-Official). It handles all physical plugin management on disk — installing, updating, and uninstalling plugin files.

---

## Separation of Responsibilities

The Plugin Manager and the in-app **CFG → PLUGINS** tab have completely separate roles and do not overlap:

| Responsibility | Plugin Manager | CFG → PLUGINS (in-app) |
|----------------|---------------|------------------------|
| Browse available plugins | ✅ | ❌ |
| Install plugin files to disk | ✅ | ❌ |
| Uninstall plugin files from disk | ✅ | ❌ |
| Download updates | ✅ | ❌ |
| Enable / Disable loaded plugins | ❌ | ✅ |
| Show class, status, violations | ❌ | ✅ |
| Run security checks | ❌ | ✅ (at startup) |

The Plugin Manager puts files in the right place. V0RTEX manages what to do with them.

---

## Features

### Browse
Browse all plugins in the official repository with class badges, descriptions, author, version, and S.E.A. review status. Filter by class, category, or search by name.

### Install
Select a plugin and install it directly to `V0rtex_System\V0RTEX_v<version>\plugins\`. The Plugin Manager verifies the hash and signature before writing anything to disk.

### Update
Checks installed plugins against the repository for newer versions. Downloads, verifies hash and signature, backs up the old version before replacing.

Rules for auto-update:
- Elevated plugins require re-confirmation if permissions changed between versions
- Unverified plugins are **never** auto-updated
- Locally modified plugins are **never** auto-updated

### Uninstall
Removes the plugin folder from `plugins/`. Does not affect V0RTEX configuration or scan history.

---

## Security

Every install and update goes through the same verification pipeline before writing to disk:

1. Hash verification (SHA-256 vs repository record)
2. Digital signature check
3. Banned list check

If any check fails, the installation is aborted and nothing is written to disk.

---

## Notes

- The Plugin Manager requires an internet connection to browse and install from the repository
- Local plugin files (placed manually in `plugins/`) are not managed by the Plugin Manager — V0RTEX will still detect and load them, subject to normal security checks
- The Plugin Manager does not require V0RTEX to be running
