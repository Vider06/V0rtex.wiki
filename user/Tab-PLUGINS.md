# Tab — Plugins

V0RTEX supports external plugins that extend its functionality. Plugins are managed from **CFG → PLUGINS**.

> **Status:** The plugin loader is currently under active development and not yet fully implemented.

---

## Plugin Classes

Every plugin has a class that determines what it can do and how much it has been reviewed.

| Class | Trust level | Reviewed? | What it means |
|-------|-------------|-----------|---------------|
| 🔴 **V0RTEX-Made** | Highest | By author | Written by Vider_06 only — same permissions as V0RTEX itself |
| ⚡ **Elevated** | High | By S.E.A. | Verified plugin granted extra permissions by the author |
| ✅ **Verified** | Standard | By S.E.A. | Community plugin reviewed and signed — controlled API access |
| ⚠️ **Unverified** | Low | No | Not reviewed — runs with a warning, no V0RTEX API access |
| 🚫 **Banned** | None | — | Permanently blocked — cannot be loaded under any circumstances |

---

## Installing Plugins

Plugins must be placed in:

```
V0rtex_System\V0RTEX_v<version>\plugins\
```

Once placed in the correct folder, the plugin appears in **CFG → PLUGINS**.

The easiest installation method is the **V0RTEX Plugin Manager** — a standalone tool available in the [official plugin repository](https://github.com/Vider06/V0rtex-Plugin-Official) that handles browsing, installing, updating, and uninstalling plugins.

---

## CFG → PLUGINS Panel

| Feature | Description |
|---------|-------------|
| Plugin list | All installed plugins with class badge and current status |
| Enable/Disable | Toggle individual plugins on or off (does not delete them) |
| Violation badge | Shown for plugins flagged by the S.E.A. |
| Elevated confirmation | Elevated plugins display their granted permissions and require your confirmation before enabling |
| Ban reason | Banned plugins are listed but cannot be enabled; the ban reason is displayed |

---

## Pre-Launch Security Checks

Every startup, before any plugin loads, V0RTEX runs automatic checks on every plugin in the folder:

- Malware scan (entropy, YARA, suspicious strings)
- SHA-256 hash vs official repository record
- Current class and ban status from repository
- Digital signature verification (Verified and above)
- Declared vs actual imports

This cannot be skipped or disabled. In offline mode, internet-dependent checks are skipped gracefully but local scan, signature, and cached ban list checks still run.

---

## Finding Plugins

Official verified plugins are listed in the [V0RTEX Plugin Hub](https://github.com/Vider06/V0rtex-Plugin-Official).

> ⚠️ Never install plugins from unofficial sources claiming to be Verified, Elevated, or V0RTEX-Made. Impersonating a plugin class is a permanent ban offense.

---

## For Plugin Developers

See [Plugin Development Guide](Plugin-Dev-Guide) in the Technical Reference for the full plugin specification, header format, API surface, and rules.
