# Violation Handling

This page documents the S.E.A. enforcement system: ban levels, escalation paths, violation triggers, and the manual steps required to apply each enforcement action.

---

## Ban Levels

### 🟡 Level 1 — Warning

Plugin remains loadable. A warning badge appears in `CFG → PLUGINS` for users. The developer is notified on the plugin's Discussion thread. Fix required within **30 days** or the violation escalates automatically to Level 2.

**Use for:** minor, first-time, correctable issues that don't immediately harm users.

**Tool action:** click **Issue Level 1 Warning** in the Moderation Tool. Generates a `WARNING_L1_<n>_<date>.txt` file in `Banned/` with the enforcement log row. Update `ENFORCEMENT_LOG.md` in the Plugin-Official repo. Notify the developer.

---

### 🟠 Level 2 — Plugin Suspension

Plugin is immediately suspended and blocked in V0RTEX. Developer has **14 days** to fix and resubmit. One appeal allowed. If the deadline expires without a fix, it escalates automatically to Level 3.

**Use for:** significant policy violations that affect functionality or trust, but are potentially correctable.

**Tool action:** click **Ban Plugin** and select the appropriate reason. The tool generates `BAN_PLUGIN_<id>_<date>.txt`. Apply the JSON entry to `banned.json` in the `V0rtex-Banned-Plugins` repo, update `ENFORCEMENT_LOG.md`, push. Update `manifest.json` in `Plugin-Official` to reflect the suspended status. Notify the developer with deadline.

---

### 🔴 Level 3 — Permanent Plugin Ban

Plugin permanently added to the banned list. Blocked on every V0RTEX instance forever. The developer may still submit other plugins but faces heightened scrutiny. Appeal allowed within **7 days only**.

**Use for:** confirmed policy violations too severe or repeated to permit recovery for that specific plugin.

**Tool action:** same as Level 2. The entry in `banned.json` is permanent. Remove the plugin from `manifest.json` in `Plugin-Official`. Push both repos.

---

### ⛔ Level 4 — Permanent Account Ban

The GitHub account is permanently banned from the entire V0RTEX plugin ecosystem. All plugins associated with the account are added to the banned list. The account is listed publicly in the `banned_accounts` section of `banned.json`. **No appeal. Ever.**

**Use for:** the most severe violations — forgery, impersonation, malware, ban evasion. These are immediate and non-negotiable.

**Tool action:** click **Ban Account**. Generates `BAN_ACCOUNT_<n>_<date>.txt`. Apply to `banned.json → banned_accounts` in `V0rtex-Banned-Plugins`, also add individual plugin entries to `banned_plugins` for all known plugins by the account. Update `ENFORCEMENT_LOG.md`. Push.

---

## Escalation Path

```
🟡 Level 1  →  fixed within 30d  →  ✅ resolved
            →  ignored after 30d  →  🟠 Level 2

🟠 Level 2  →  fixed within 14d  →  ✅ resolved (1 appeal allowed)
            →  expired or bad-faith fix  →  🔴 Level 3

🔴 Level 3  →  severe violation or ban evasion  →  ⛔ Level 4

⛔ Level 4  →  no path back
```

---

## Full Violation Reference

| Violation | Default Level | Notes |
|-----------|--------------|-------|
| Minor header inaccuracy | 1 | |
| Unused declared dependency | 1 | |
| `Min-V0RTEX-Version` missing or wrong | 1 | |
| `on_unload()` missing (first notice) | 1 | |
| Misleading description | 1 | → 3 if intentional |
| Undeclared dependency | 2 | |
| Forbidden file type (first) | 2 | → 3 if repeated |
| Undisclosed background network activity | 2 | → 3 if data transmitted |
| Incomplete `Background-Endpoints` | 2 | |
| Persistent background thread without permission | 2 | |
| Unpermitted V0RTEX API call | 2 | → 3 if data extracted |
| Level 1 ignored after 30 days | 2 | |
| Level 2 deadline expired without fix | 3 | |
| Confirmed malicious code | 3 | → 4 depending on severity |
| Confirmed data exfiltration | 3 | |
| Accessing V0RTEX internals | 3 | |
| Obfuscated code | 3 | |
| Plugin resubmitted after ban under different name | 3 | → 4 if account evasion |
| Bad-faith fix submission | 3 | |
| Redistributing V0RTEX code | 3 | |
| Three Level 2s on same plugin | 3 | |
| Forging digital signature | **4 — Immediate** | |
| Impersonating Verified / Elevated / V0RTEX-Made | **4 — Immediate** | |
| Bypassing class verification | **4 — Immediate** | |
| Plugin designed to harm users | **4 — Immediate** | |
| Backdoor / RAT / ransomware | **4 — Immediate** | |
| Attacking repository infrastructure | **4 — Immediate** | |
| Ban evasion (new account after Level 4) | **4 — Immediate** | |
| Coordinated mass policy violation | **4 — Immediate** | |

---

## Appeal Process

| Level | Appeal? | How | Deadline |
|-------|---------|-----|---------|
| 1 | N/A — fix within 30d | Fix the issue and notify S.E.A. | 30 days |
| 2 | Yes — one appeal | Open an issue in the Plugin Hub with explanation and fix | During 14-day window |
| 3 | Yes — limited | Open an issue in the Plugin Hub within 7 days of the ban | 7 days from ban date |
| 4 | No | — | No path |

Appeals are reviewed by Vider_06. A rejected appeal is final.

---

## Applying a Ban — Step-by-Step

After generating the ban instruction file with the Moderation Tool:

### Plugin Ban (Level 2 or 3)

1. Open your local clone of `V0rtex-Banned-Plugins`
2. Edit `banned.json`:
   - Add the JSON entry from the instruction file to `"banned_plugins"`
   - Update `"_info".last_updated"` to today's date
3. Edit `ENFORCEMENT_LOG.md` — add the row from the instruction file
4. Commit and push to `main`
5. In `V0rtex-Plugin-Official`: update the plugin's `manifest.json` entry (mark as suspended/removed)
6. Commit and push that repo too
7. Notify the developer on their Discussion thread with the violation, level, deadline, and fix instructions

### Account Ban (Level 4)

1. Open your local clone of `V0rtex-Banned-Plugins`
2. Edit `banned.json`:
   - Add the account entry to `"banned_accounts"`
   - Add plugin entries for all known plugins by that account to `"banned_plugins"`
   - Update `"_info".last_updated"`
3. Edit `ENFORCEMENT_LOG.md`
4. Commit and push to `main`
5. In `V0rtex-Plugin-Official`: remove all plugins by the account from `manifest.json`
6. Commit and push
7. Document publicly in the Plugin Hub (a pinned notice or issue)

---

## Enforcement Log Format

Every violation, suspension, ban, and resolution is recorded in `ENFORCEMENT_LOG.md` in `V0rtex-Plugin-Official` with this row format:

```
| date | plugin_id or account | entity_type | level | reason_category | notes |
```

Keep this log accurate and current — it is the authoritative record of all enforcement history.
