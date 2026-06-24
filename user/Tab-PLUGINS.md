# Tab — PLUGINS

V0RTEX supports external Python plugins that extend functionality without modifying the main application. Plugin management lives in **CFG → PLUGINS**.

> **Status:** The plugin loader is under active development and not yet fully implemented.

For the complete plugin specification see [Plugin System](Plugin-System) and [Plugin Development Guide](Plugin-Dev-Guide).

---

## Plugin Classes

From highest to lowest trust:

| Class | Badge | Who writes it | Reviewed | API access | Special permissions |
|-------|-------|--------------|----------|-----------|-------------------|
| V0RTEX-Made | 🔴 | Vider_06 only | ✅ | Full, unrestricted | Full |
| Elevated | ⚡ | Community | ✅ | Verified API + extras | Explicit list |
| Verified | ✅ | Community | ✅ | Controlled read-only | None |
| Unverified | ⚠ | Community | ❌ | None | None |
| Banned | 🚫 | — | — | None | Blocked forever |

---

## Installing Plugins

Place the plugin file in:

```
V0rtex_System\V0RTEX_v<version>\plugins\
```

It will appear automatically in CFG → PLUGINS on next startup.

The easiest method is the **V0RTEX Plugin Manager** — a standalone tool from the official plugin repository that browses, installs, updates, and removes plugins.

---

## Security Checks on Every Startup

Before any plugin loads, V0RTEX runs automatic checks on every file in the `plugins/` folder:

| Check | Description |
|-------|-------------|
| Malware scan | Entropy, YARA, suspicious strings, known signatures |
| Hash verification | SHA-256 vs official repository record |
| Repository status | Fetches current class and ban status |
| Class consistency | Header class vs official record — mismatch = blocked |
| Signature check | Digital signature verified for Verified and above |
| Banned list | Match = blocked, no override |
| Dependency audit | Declared vs actual imports |

Offline mode skips internet checks but never skips local scan, signature, or cached banned list.

---

## Violation Levels

| Level | Consequence |
|-------|------------|
| 🟡 Level 1 | Warning — plugin stays loadable, fix required within 30 days |
| 🟠 Level 2 | Plugin suspended — 14 days to fix and re-submit |
| 🔴 Level 3 | Permanent plugin ban — blocked on all machines |
| ⛔ Level 4 | Permanent account ban — all associated plugins banned |

Violations are managed by the **S.E.A. (Security & Enforcement Authority)**.

---

## Tips

- Only load Unverified plugins you have personally reviewed.
- Elevated plugins show their full permission list before you enable them — read it.
- A banned plugin cannot be enabled under any circumstances — there is no override.
