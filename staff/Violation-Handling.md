# Violation Handling

Reference guide for S.E.A. members issuing and managing plugin violations.

---

## Escalation Path

```
🟡 Level 1 → fixed ✅ within 30d → closed
🟡 Level 1 → ignored 30d        → 🟠 Level 2 (automatic)

🟠 Level 2 → fixed ✅ within 14d → reinstated (one appeal only)
🟠 Level 2 → expired 14d        → 🔴 Level 3 (automatic)

🔴 Level 3 → severe violation / evasion → ⛔ Level 4
⛔ Level 4 → no path back
```

---

## Level Definitions

### 🟡 Level 1 — Warning

Plugin remains loadable. Warning badge appears in CFG → PLUGINS on all machines that fetch the manifest. Developer notified on the plugin's Discussion thread in `V0rtex-Plugin-Official`.

Fix window: **30 days** from notification date. If not fixed → automatic Level 2.

---

### 🟠 Level 2 — Plugin Suspension

Plugin immediately suspended and blocked on all machines. Developer has **14 days** to fix and re-submit. One appeal allowed per plugin. If the appeal window expires without a fix → automatic Level 3. If fix is accepted → plugin reinstated as Verified.

---

### 🔴 Level 3 — Permanent Plugin Ban

Plugin permanently added to `banned.json` in `V0rtex-Banned-Plugins`. Three hashes recorded (full / structural / AST) so refactored copies are also caught. Blocked on every machine forever — no override.

Developer may still submit other plugins but receives heightened scrutiny on all future submissions.

Appeal window: **7 days only** from notification date. Appeal goes directly to Vider_06 via GitHub private security advisory.

---

### ⛔ Level 4 — Permanent Account Ban

GitHub account permanently banned from the entire V0RTEX plugin ecosystem. All plugins from this account are banned. Account added to `banned_accounts` list — any plugin by this author is blocked regardless of content. Listed publicly in `V0rtex-Banned-Plugins`.

No appeal. Ever.

---

## Full Violation Reference

### Level 1 Triggers

| Violation | Notes |
|-----------|-------|
| Minor header inaccuracy (typo, wrong format) | |
| Unused declared dependency | |
| `Min-V0RTEX-Version` missing or incorrect | |
| `on_unload()` missing — first notice | |
| Misleading description (unintentional) | → Level 3 if intentional |
| Wrong version number format | |

### Level 2 Triggers

| Violation | Notes |
|-----------|-------|
| Undeclared third-party dependency | |
| Forbidden file type created — first offense | → Level 3 if repeated |
| Undisclosed background network activity | → Level 3 if user data was transmitted |
| `Background-Network: yes` but endpoints incomplete | |
| Persistent background thread without `net.background` | |
| Unpermitted `vx.*` API call | → Level 3 if data was extracted |
| Level 1 not fixed within 30 days | Automatic |
| Bad-faith fix (surface change, issue not resolved) | → Level 3 if repeated |

### Level 3 Triggers

| Violation | Notes |
|-----------|-------|
| Level 2 not fixed within 14 days | Automatic |
| Confirmed malicious code | → Level 4 depending on severity |
| Confirmed data exfiltration | |
| Accessing V0RTEX internals without permission | |
| Obfuscated code — any form | |
| Plugin resubmitted after Level 3 ban under different name | → Level 4 if account evasion confirmed |
| Bad-faith fix — repeated | |
| Redistributing V0RTEX source code in a plugin | |
| Three Level 2s on the same plugin | |
| Intentionally misleading description | |
| `fs.write.*` used to write outside plugin subfolder | |

### Level 4 Triggers (all immediate)

| Violation |
|-----------|
| Forging a digital signature |
| Impersonating Verified, Elevated, or V0RTEX-Made class |
| Bypassing or circumventing the class verification system |
| Plugin designed to harm, spy on, or deceive users |
| Backdoor, RAT, ransomware, or any credential-stealing code |
| Attacking `V0rtex-Plugin-Official` or `V0rtex-Banned-Plugins` repository infrastructure |
| Ban evasion via new account after Level 3 or Level 4 |
| Coordinated mass policy violation (organised abuse of the system) |

---

## Issuing a Violation

1. Open (or find) the plugin's Discussion thread in `V0rtex-Plugin-Official`
2. Post the violation notice including:
   - Violation level
   - Exact violation(s) from the reference table above
   - What needs to be fixed (Level 1/2)
   - Fix deadline
   - Appeal instructions (Level 3 only)
3. Update the plugin's manifest entry:
   - Add `"violation": {"level": N, "reason": "...", "fix_deadline": "YYYY-MM-DD"}`
   - For Level 2+: set `"status": "suspended"`
4. For Level 3: add to `banned.json` in `V0rtex-Banned-Plugins` — include all three hash values
5. For Level 3/4: escalate to Vider_06 for confirmation before publishing the ban
6. For Level 4: Vider_06 issues the account ban entry — S.E.A. provides the documentation

---

## Appeals

| Level | Window | Process |
|-------|--------|---------|
| Level 1 | 30 days | Fix the violation and open an Update Request |
| Level 2 | 14 days | Fix and re-submit; one appeal allowed |
| Level 3 | 7 days only | Submit directly to Vider_06 via GitHub private security advisory with full explanation |
| Level 4 | None | No appeal — ever |

---

## Notes for Reviewers

- Always document the specific line(s) of code or header fields that triggered the violation — vague notices will be disputed.
- For ambiguous cases (e.g. a flagged string that may be legitimate), ask the developer to explain before issuing a violation.
- Never issue Level 3 or Level 4 unilaterally — always escalate to Vider_06 first.
- If a banned plugin appears under a different name with >80% structural similarity, V0RTEX will auto-block it locally. Document the similarity score in the ban entry.
