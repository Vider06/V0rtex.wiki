# S.E.A. Admin Console

**File:** `sea_admin.py`  
**Who uses it:** Vider_06 (Founder) only — and any other admin-level members  
**Authentication:** Username + password + master admin key (three-factor)

This tool manages the entire S.E.A. account ecosystem: creating and revoking member accounts, managing ranks, generating tokens for new devices and plugin elevation, and publishing the account registry to GitHub.

---

## Authentication

Login requires three things:
1. **Username** — admin account name
2. **Password** — personal password (PBKDF2-hashed locally)
3. **Admin key** — a master key (minimum 12 characters) known only to the administrator(s)

All three must be correct. Any failure locks the UI immediately.

---

## First-Time Setup

On first launch (no admin account on disk), the tool shows a setup screen instead of the main interface.

Fill in:
- **Username** — your admin username
- **Password** — min 8 characters
- **Admin key** — min 12 characters, set once and remembered
- **Verification token** — either typed or loaded from a `.seakey` file

The token is verified online against `sea_accounts_public.json`. The `.seakey` is deleted after use.

---

## Work Directory

The admin console creates a work directory next to the script:

```
sea_admin_work/         (or ADMIN_DIR)
├── sea_accounts.json           ← full local account registry (PRIVATE — contains verif_hash records)
├── sea_accounts_public.json    ← public-safe version (opaque hashes only — push this to GitHub)
├── sea_elevation_tokens.json   ← elevation token records
├── .sea_admin_key              ← hashed admin master key
├── users/                      ← admin profile files
│   └── <username>/profile.json
├── keys/                       ← generated .seakey and .reatokfile files
├── notes/                      ← per-member admin notes (.txt files)
└── logs/                       ← daily admin session logs
```

> `sea_accounts.json` is private — it contains the full account data. Never push it to GitHub.  
> `sea_accounts_public.json` is the file you push — it contains only opaque `vh` hashes.

---

## Account Management

### ➕ Create Account

Creates a new S.E.A. member account.

Steps in the tool:
1. Enter the new member's username (min 3 characters)
2. Select their rank from the rank hierarchy
3. Select tool access: `mod` (Moderation Tool only), `admin` (Admin Console only), or `both`
4. The tool generates a cryptographically random verification token
5. Saves to `sea_accounts.json` (local, private)
6. Adds the opaque `verif_hash` to `sea_accounts_public.json` (to push to GitHub)
7. Writes a `username.seakey` file in `keys/`
8. Shows the raw token once in a dialog — **this is the only time it is shown in plaintext**

**After creating an account:**
1. Export and push `sea_accounts_public.json` to GitHub **before** the member activates
2. Send them the `.seakey` file (via a secure channel)
3. Give them the setup instructions (launch `sea_moderation_tool.py`, fill in credentials, load `.seakey`)

### 🔒 Revoke Account

Marks an account as `revoked` in both local and public JSON. The member is denied login on their next attempt (the tool checks status online at each login). Push `sea_accounts_public.json` to enforce immediately.

### 🔓 Restore Account

Reverses a revocation — sets status back to `active`. Push `sea_accounts_public.json` to enforce.

### 🔑 Regenerate Account Key

Invalidates the member's current verification key and generates a new one. Use when:
- A member loses access to their credentials
- A `.seakey` or `.reatokfile` was compromised
- A member needs to set up on a new machine but lost their old key

Generates a new `username.seakey` in `keys/`. The old key is immediately invalid. Push `sea_accounts_public.json` and send the new `.seakey` to the member.

---

## Rank Management

### ⬆ Elevate Rank / ⬇ Degrade Rank

Moves a member one step up or down in the rank hierarchy:

```
Trainee → Reviewer → Operator → Moderator → Senior Moderator → Supervisor → Chief → Founder(Not Rankable)
```

Changes are written to both `sea_accounts.json` and `sea_accounts_public.json`. Push `sea_accounts_public.json` after to apply online.

---

## Re-Auth Token (New Device)

### 🔁 Generate Re-Auth Token

Allows an existing member to log in on a new or additional device without invalidating their original credentials.

The token is:
- **Single-use** — consumed and permanently marked as used after the first login
- **Single-device** — creates a new local profile on that device tied to the member's existing account

After generating:
1. The `reauth_hashes` list in `sea_accounts_public.json` is updated — push to GitHub immediately
2. A `username.reatokfile` is saved in `keys/` — send it to the member
3. The member loads it on the new device during setup (same as `.seakey` process)

> Re-auth tokens are shown once in a dialog. Not stored in plaintext.

---

## Plugin Elevation Tokens

### ⚡ Generate Elevation Token

Creates an elevation token that authorizes a S.E.A. member to grant Elevated permissions to a specific plugin. The permissions are embedded in the token at generation time by the admin — the operator cannot change them.

Steps:
1. Enter the exact plugin name (must match the `Name:` field in the plugin header)
2. Enter the username of the member who will use the token
3. Select which permissions to grant from the Elevated permission catalogue
4. Add a justification for each permission (stored in the token, shown during operator review)
5. The tool generates the token and saves it to `sea_elevation_tokens.json`
6. The raw token is shown once — send it to the designated member

The member enters this token in `sea_moderation_tool.py` → **Grant Elevation** to unlock and apply the elevation for that plugin. The token is marked as used immediately after.

---

## GitHub JSON Management

### ⬇ Fetch from GitHub

Pulls the current `sea_accounts_public.json` from GitHub and merges it with the local copy. Always do this before making changes that will be pushed, to avoid overwriting edits made on another machine.

### 💾 Export JSON to push

Saves `sea_accounts_public.json` to a chosen location. This is the file you commit and push to `V0rtex-Plugin-Official/main/sea_accounts_public.json`.

**Push reminder:** Every operation that modifies accounts prints `⚠ Push sea_accounts_public.json BEFORE they try to activate.` in the log. Do not skip this step.

---

## Account Notes

### 📝 Edit Notes

Opens a text editor for per-member admin notes stored in `notes/username.txt`. Useful for tracking context: why an account was created, who referred them, any incidents, rank history notes.

---

## Session Logging

Every admin action is appended to a daily log in `logs/admin_YYYY-MM-DD.log` with timestamp and admin username. These logs are local only.

---

## Security Notes

- `sea_accounts.json` contains `verif_hash` values (PBKDF2 hashes of verification tokens). It is **private** — never push it to GitHub, never share it.
- `sea_accounts_public.json` contains only opaque `vh` hashes. Even if the file is public, no account can be identified or impersonated from it alone.
- The admin key is stored as a SHA-256 hash in `.sea_admin_key`. It is never stored in plaintext.
- All token comparisons use `hmac.compare_digest` to prevent timing attacks.
- Verification tokens are `secrets.token_urlsafe(64)` — 512 bits of entropy. Re-auth tokens are `secrets.token_urlsafe(64)`. Elevation tokens are `secrets.token_urlsafe(48)`.
