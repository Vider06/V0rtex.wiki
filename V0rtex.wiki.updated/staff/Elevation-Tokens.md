# Elevation Tokens

Elevation tokens are the mechanism by which the admin grants Elevated permissions to a specific plugin. They are cryptographically bound to one plugin name and one set of permissions, and are single-use.

---

## How Elevated Status Works

No plugin can self-declare `Elevated` class. The process always follows this order:

1. A plugin is first reviewed and approved as **Verified**
2. The developer requests Elevated permissions through the Plugin Hub (explaining the use case)
3. Vider_06 reviews the request and decides which permissions (if any) are justified
4. Vider_06 generates an elevation token embedding the approved permissions
5. The token is delivered to the designated S.E.A. member who will process the elevation
6. That member uses the token in the Moderation Tool → the `Elevated/` staging folder is generated
7. The member pushes the result and updates the manifest

---

## Generating an Elevation Token (Admin Side)

Done in `sea_admin.py` → **Generate Elevation Token**.

Steps:

1. Enter the plugin name — **must match the `Name:` field in the plugin header exactly**, including capitalisation and spacing
2. Enter the username of the S.E.A. member who will receive and use the token
3. The permission selection dialog opens — check each permission to grant and add a justification for each
4. Click **Embed Permissions in Token**

The tool:
- Generates a cryptographically random token (`secrets.token_urlsafe(48)`)
- Stores a record in `sea_elevation_tokens.json` with the token hash, plugin ID, granted permissions, and justifications
- Shows the raw token **once** in a dialog — it is not stored in plaintext anywhere

Send the raw token to the designated S.E.A. member via a secure channel.

---

## Using an Elevation Token (Operator Side)

Done in `sea_moderation_tool.py` → **Grant Elevation**.

Steps:

1. The plugin must already be loaded and analyzed
2. Click **Grant Elevation**
3. Enter the elevation token provided by the admin
4. The tool reads the granted permissions and justifications embedded in the token
5. An **Elevation Dialog** displays every permission with its justification — review carefully
6. These permissions were decided by the admin. They cannot be changed by the operator
7. Click **Confirm & Generate Elevation Folder**
8. Select your local clone of `V0rtex-Plugin-Official` as the output directory
9. The tool creates `Elevated/PluginName[version][Author]/VERIFICATION.md` with the full permission grant record

After this:
- Complete the `ABOUT.md` if not already done
- Update `plugin.json` to set `"class": "Elevated"` and include `"elevated_permissions"` and `"elevated_date"`
- Update `manifest.json` in the repo root
- Commit and push

---

## Token Properties

| Property | Value |
|----------|-------|
| Entropy | `secrets.token_urlsafe(48)` — 384 bits |
| Scope | Bound to one specific plugin name |
| Uses | Single-use — marked as used immediately after first consumption |
| Storage | Hash stored in `sea_elevation_tokens.json`; raw token never persisted |
| Permissions | Embedded by admin at generation time; cannot be changed by the operator |

---

## Token Record Structure

```json
{
  "plugin_id": "my_plugin",
  "plugin_name": "My Plugin",
  "moderator": "operator_username",
  "token_hash": "<SHA-256 of the raw token>",
  "granted_perms": ["fs.read.external", "net.background"],
  "justifications": {
    "fs.read.external": "Needs to scan user-specified directories",
    "net.background": "Reports to threat intel feed endpoint"
  },
  "issued": "2025-01-01T12:00:00",
  "used": false
}
```

After use, `"used"` becomes `true` and `"used_date"` is added. The token can never be reused.

---

## Granting Elevated Permissions — What's Available

| Permission | API call | What it grants |
|------------|----------|---------------|
| `fs.read.external` | `vx.fs.read_external(path)` | Read files/folders outside `V0rtex_System/` — high risk, user is warned |
| `fs.write.zip` | `vx.fs.write_file(name, data, "zip")` | Write `.zip` files in plugin's subfolder |
| `fs.write.json` | `vx.fs.write_file(name, data, "json")` | Write `.json` files in plugin's subfolder |
| `fs.write.xml` | `vx.fs.write_file(name, data, "xml")` | Write `.xml` files in plugin's subfolder |
| `fs.write.csv` | `vx.fs.write_file(name, data, "csv")` | Write `.csv` files in plugin's subfolder |
| `fs.write.html` | `vx.fs.write_file(name, data, "html")` | Write `.html` files in plugin's subfolder |
| `fs.write.pdf` | `vx.fs.write_file(name, data, "pdf")` | Write `.pdf` files in plugin's subfolder |
| `fs.read.v0rtex.logs` | `vx.fs.read_logs()` | Read `debug_log/` |
| `fs.read.v0rtex.reports` | `vx.fs.read_reports()` | Read `reports/` |
| `net.background` | `vx.net.background_request(method, url, **kwargs)` | Outbound network in a background thread (must be declared in header) |
| `net.listen` | `vx.net.listen(host, port, handler)` | Open a local network listener or socket |
| `proc.read` | `vx.proc.list_processes()` | Read list of running processes |
| `sys.read.registry` | `vx.sys.read_registry(key_path, value_name=None)` | Read Windows registry keys |
| `sys.read.env` | `vx.sys.read_env()` | Read system environment variables |

---

## Justification Standards

Every permission in a token must have a justification. These are shown to the operator during elevation and included in `VERIFICATION.md`. They are also shown to the end user before loading the plugin.

Good justification: specific, verifiable, tied directly to the plugin's stated purpose.  
Acceptable: `"Reads user-specified scan targets outside install dir"` for `fs.read.external`  
Not acceptable: `"Needed"`, `"Various purposes"`, `""` (blank)

If a requested permission cannot be justified clearly, do not grant it.

---

## Elevated Permissions and the User

When a user enables an Elevated plugin in `CFG → PLUGINS`:

1. V0RTEX displays the **complete list** of granted permissions with their justifications
2. The user must explicitly confirm before the plugin is loaded
3. If the permission list changes in an update, re-confirmation is required

This means the justifications you write end up in front of users. Write them accordingly.
