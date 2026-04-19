# S.E.A. Moderation Tool

**File:** `sea_moderation_tool.py`  
**Who uses it:** All authorized S.E.A. staff — Trainee through Founder rank  
**Authentication:** Username + password (local PBKDF2) + online verification against `sea_accounts_public.json`

---

## First-Time Setup (New Device)

When launched with no local account, the tool shows the **Account Setup** screen instead of the main interface.

Fill in:

| Field | Notes |
|-------|-------|
| **Username** | Provided by the administrator — must match exactly |
| **Password** | Choose your own, minimum 8 characters — stored locally as PBKDF2 hash |
| **Rank** | Must match what the administrator assigned you |
| **Verification token** | Either type it manually or load your `.seakey` / `.reatokfile` |

**Key file types:**

| File | When used |
|------|-----------|
| `username.seakey` | First-time activation on first device |
| `username.reatokfile` | Setting up on a new/additional device |

Loading the key file auto-fills the token and username fields. **The key file is deleted immediately after use** — it is a one-time activation artifact.

After clicking **Create Account & Continue**, the tool verifies the token against GitHub. If the administrator has not yet pushed `sea_accounts_public.json`, you will see a pending warning — contact the administrator to push it, then re-launch.

> ⚠️ If a pending account is not activated within 24 hours of setup, the tool copy is automatically revoked.

---

## Login

On subsequent launches, a login dialog appears with your username (pre-selected if you are the only user) and a password field.

After password verification, the tool checks your account status online against `sea_accounts_public.json`. If it cannot reach GitHub, it falls back to the last known status stored locally.

A revoked account is rejected at login with no access granted.

---

## Work Directory

The tool creates and manages a **S.E.A. Work Directory** next to the script:

```
S.E.A. Work Directory/
├── users/              ← local profile files (hashed credentials, no plaintext tokens)
├── Verified/           ← staging folders for approved Verified plugins
├── Elevated/           ← staging folders for approved Elevated plugins
├── Banned/             ← ban instruction .txt files and Level 1 warning records
├── reports/            ← saved analysis report .txt files
└── tokens/             ← elevation token records
    └── sea_elevation_tokens.json
```

**Do not manually edit files in this directory.** All changes go through the tool.

---

## Main Interface

The main window has two panels:

- **Left panel (scrollable):** Plugin source input + action buttons
- **Right panel:** Analysis report log (color-coded output)

---

## Loading a Plugin for Review

Two methods:

| Method | How |
|--------|-----|
| **Fetch from GitHub** | Enter the plugin's GitHub repository URL and file path → click **Fetch & Analyze** |
| **Load Local** | Click **Load Local** → browse to a `.py` file on disk |

Both methods run automatic analysis immediately after loading.

---

## Automatic Analysis — What It Checks

After loading any plugin, the tool runs these checks in sequence and outputs results to the report panel:

| Step | What it checks |
|------|---------------|
| **Header validation** | Presence and correctness of all 10 required header fields; valid Class; Background-Network/Endpoints consistency; valid Elevated-Permissions |
| **AST / syntax check** | `ast.parse()` — no syntax errors |
| **Hash computation** | Three hashes: `hash_full` (SHA-256 of raw bytes), `hash_structural` (tokens, strips comments/docstrings), `hash_ast` (normalized AST) + AST token count |
| **Malware scan** | Suspicious patterns (`eval(`, `exec(`, `os.system`, `ctypes.windll`, `marshal.loads`, etc.) + high-entropy lines (possible encoded payloads) |
| **Dependency audit** | Declared imports vs actual imports; flags undeclared third-party packages and declared-but-unused packages |
| **Repository cross-check** | Compares plugin class and `hash_full` against live `manifest.json` from the Plugin-Official repo; detects class mismatch and unauthorized class claims |
| **Banned list check** | Checks author against `banned_accounts`, checks plugin name/hashes against `banned_plugins` — all three hash types checked |
| **Manual review checklist** | A printed list of items that require human judgment |

The **manual review checklist** always appears at the end. It is not automated:

- [ ] Plugin README is accurate and complete
- [ ] Plugin purpose is legitimate and useful
- [ ] No obfuscated or intentionally confusing code sections
- [ ] License is compatible with V0RTEX ecosystem
- [ ] Plugin has its own public GitHub repo with README
- [ ] Background endpoints are disclosed and legitimate *(if Background-Network: yes)*
- [ ] Elevated permissions are justified by use case *(if class is Elevated)*

---

## Action Buttons

### ✅ Verify (Re-run Analysis)

Re-runs the full automated analysis on the currently loaded plugin. Use after making notes or returning to a plugin after a break.

### ✅ Approve Plugin

Approves a plugin for listing in the official repository. The tool:

1. Asks you to select an output folder (point it at your local clone of the plugin repo)
2. Creates a subfolder named `PluginName[version][Author]/` under `Verified/`, `Elevated/`, or `V0rtex-made/` as appropriate
3. Writes the plugin file, `plugin.json` (with all metadata and all three hashes), `ABOUT.md` (template to be filled in), `CHANGELOG.md`, and `VERIFICATION.md`

The tool tells you the next steps: push the folder to the repository and update `manifest.json`.

> If the plugin header says `Unverified` but you are approving it, the tool sets its class to `Verified` in `plugin.json` automatically.

### ⚡ Grant Elevation

Grants Elevated permissions to an approved plugin. Requires a valid **elevation token** generated by the admin (`sea_admin.py`). The token is single-use and plugin-specific.

Process:
1. Enter the elevation token when prompted
2. The tool reads the permissions and justifications embedded in the token by the admin (these cannot be changed by the operator)
3. A confirmation dialog lists all permissions to be granted
4. Click **Confirm & Generate Elevation Folder** to create the `Elevated/` staging folder with a `VERIFICATION.md` documenting all granted permissions

### 🚫 Ban Plugin

Bans a plugin. Opens a dialog to select:
- **Reason category:** `malicious_code`, `signature_forgery`, `class_impersonation`, `permission_abuse`, `policy_violation`, `ban_evasion`, `redistribution`
- **Internal notes**

The tool generates a `BAN_PLUGIN_<id>_<date>.txt` file in `Banned/` with the exact JSON entry to add to `banned.json` and the row to add to `ENFORCEMENT_LOG.md`, plus step-by-step instructions.

### 🚫 Ban Account

Bans a GitHub account (the author of the currently loaded plugin). Same dialog as Ban Plugin but generates `BAN_ACCOUNT_<name>_<date>.txt`. The instructions note that all plugins by the account are automatically blocked once the entry is in `banned_accounts`.

### 🟡 Issue Level 1 Warning

Issues a Level 1 warning. The violations available are:

- `minor_header_inaccuracy`
- `unused_declared_dependency`
- `wrong_min_v0rtex_version`
- `missing_on_unload`
- `misleading_description`

Generates a `WARNING_L1_<name>_<date>.txt` in `Banned/` with the enforcement log row and a reminder to notify the developer on their Discussion thread.

### 📂 Open Work Dir

Opens the S.E.A. Work Directory in Explorer.

---

## Saving Reports

The report panel output can be saved to a `.txt` file via the **Save Report** button. Reports are saved to `S.E.A. Work Directory/reports/`.

---

## Rank Hierarchy

The tool is aware of the following ranks (lowest to highest):

```
Trainee → Reviewer → Operator → Moderator → Senior Moderator → Supervisor → Chief → Founder(Not rankable)
```

The rank is displayed in the window title bar after login. Rank changes are made from the admin console.

---

## After Any Moderation Action

For actions that update `banned.json` (ban, account ban):
1. Apply the generated instruction file to your local clone of `V0rtex-Banned-Plugins`
2. Commit and push to the `main` branch
3. V0RTEX picks up the change on next startup

For actions that update the manifest (approval, elevation):
1. Copy the generated folder to your local clone of `V0rtex-Plugin-Official`
2. Update `manifest.json` with the new plugin entry
3. Commit and push
