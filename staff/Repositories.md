# Repositories

The V0RTEX plugin ecosystem uses two separate GitHub repositories managed by Vider_06.

---

## V0rtex-Plugin-Official

**URL:** [github.com/Vider06/V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official)

The primary plugin hub. Contains:

| File | Description |
|------|-------------|
| `manifest.json` | Registry of all Verified, Elevated, and V0RTEX-Made plugins. Read by V0RTEX at startup for class verification and hash checks |
| `sea_accounts_public.json` | Public-facing account registry. Contains only opaque hashes — no usernames or sensitive data. Used by the S.E.A. moderation tool to verify moderator identity |

### manifest.json Structure

The manifest lists every officially recognized plugin. For each plugin:

```json
{
  "name": "Plugin Name",
  "plugin_id": "plugin_name",
  "class": "Verified",
  "version": "1.2.0",
  "author": "AuthorName",
  "sha256": "<hash of the plugin .py file>",
  "signature": "<digital signature>",
  "elevated_permissions": [],
  "status": "active",
  "min_v0rtex_version": "1.0.0"
}
```

V0RTEX fetches this manifest on startup (with offline fallback) to:
- Verify the current class of every installed plugin
- Check SHA-256 against the local plugin file
- Verify the digital signature
- Detect newly banned plugins

### sea_accounts_public.json Structure

```json
{
  "_info": { "last_updated": "...", "version": "1.0" },
  "accounts": [
    {
      "vh": "<verification_hash>",
      "status": "active",
      "role": "moderator"
    }
  ]
}
```

Only `vh` (an opaque PBKDF2 hash of the verification token) is public. No usernames, no passwords, no account IDs are exposed.

---

## V0rtex-Banned-Plugins

**URL:** [github.com/Vider06/V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins)

Contains only one file: `banned.json`. This is the authoritative banned plugin list.

### banned.json Structure

```json
{
  "_info": { "last_updated": "...", "version": "1.0" },
  "banned_plugins": [
    {
      "plugin_id": "bad_plugin",
      "name": "Bad Plugin",
      "sha256": "<hash>",
      "ban_level": 3,
      "reason": "confirmed_malicious_code",
      "date": "2025-01-01",
      "account_ban": false
    }
  ],
  "banned_accounts": [
    {
      "vh": "<verification_hash_of_banned_account>",
      "reason": "signature_forgery",
      "date": "2025-01-01"
    }
  ]
}
```

V0RTEX fetches this file on startup. Any plugin matching a `banned_plugins` entry is blocked permanently. Any plugin from an account matching `banned_accounts` is also blocked.

---

## Update Workflow

After any moderation action that requires updating a repository (manifest update, ban, unban):

1. Make the change in the S.E.A. Moderation Tool
2. Export the updated JSON
3. Push to the appropriate GitHub repository
4. V0RTEX instances pick up the change on their next startup

> Always push `sea_accounts_public.json` **before** a new moderator tries to activate their account — the tool checks the public JSON for their verification hash during first login.
