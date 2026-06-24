# Violation Handling

Reference guide for S.E.A. members handling plugin violations.

---

## Escalation Path

```
🟡 Level 1 → fixed ✅ / ignored 30d → 🟠 Level 2
🟠 Level 2 → fixed ✅ / expired 14d → 🔴 Level 3
🔴 Level 3 → severe / evasion   → ⛔ Level 4
⛔ Level 4 → no path back
```

---

## Level Definitions

### 🟡 Level 1 — Warning
Plugin stays loadable. Warning badge in CFG → PLUGINS. Developer notified on the plugin's Discussion thread. Fix required within **30 days** or escalates to Level 2.

### 🟠 Level 2 — Plugin Suspension
Plugin immediately suspended and blocked. Developer has **14 days** to fix and re-submit. One appeal allowed. Expiry = automatic Level 3.

### 🔴 Level 3 — Permanent Plugin Ban
Plugin permanently added to the banned list. Blocked on every machine forever. Developer may still submit other plugins but receives heightened scrutiny. Appeal within **7 days** only.

### ⛔ Level 4 — Permanent Account Ban
GitHub account permanently banned from the entire V0RTEX ecosystem. All associated plugins banned. Account listed publicly. No appeal. Ever.

---

## Full Violation Reference

| Violation | Level | Notes |
|-----------|-------|-------|
| Minor header inaccuracy | 1 | |
| Unused declared dependency | 1 | |
| `Min-V0RTEX-Version` missing or wrong | 1 | |
| `on_unload()` missing (first notice) | 1 | |
| Misleading description | 1 | → 3 if intentional |
| Undeclared dependency | 2 | |
| Forbidden file type (first offense) | 2 | → 3 if repeated |
| Undisclosed background network | 2 | → 3 if data transmitted |
| Incomplete `Background-Endpoints` | 2 | |
| Persistent thread without permission | 2 | |
| Unpermitted V0RTEX API call | 2 | → 3 if data extracted |
| Level 1 ignored after 30 days | 2 | |
| Level 2 expired after 14 days | 3 | |
| Confirmed malicious code | 3 | → 4 depending on severity |
| Confirmed data exfiltration | 3 | |
| Accessing V0RTEX internals | 3 | |
| Obfuscated code | 3 | |
| Plugin resubmitted after ban (different name) | 3 | → 4 if account evasion |
| Bad-faith fix submission | 3 | |
| Redistributing V0RTEX code | 3 | |
| Three Level 2s on same plugin | 3 | |
| Forging digital signature | 4 | Immediate |
| Impersonating Verified / Elevated / V0RTEX-Made | 4 | Immediate |
| Bypassing class verification | 4 | Immediate |
| Plugin designed to harm users | 4 | Immediate |
| Backdoor / RAT / ransomware | 4 | Immediate |
| Attacking repository infrastructure | 4 | Immediate |
| Ban evasion via new account | 4 | Immediate |
| Coordinated mass policy violation | 4 | Immediate |

---

## Issuing a Violation

1. Open the plugin's Discussion thread in `V0rtex-Plugin-Official`
2. Post the violation notice with: level, specific violation(s), fix requirements, deadline
3. Update the plugin's manifest entry with the current violation level
4. For Level 2+: suspend the plugin in the manifest immediately
5. For Level 3+: add to `V0rtex-Banned-Plugins` and escalate to Author for confirmation
6. For Level 4: Author issues the ban — S.E.A. provides documentation

---

## Appeals

| Level | Appeal window | Process |
|-------|--------------|---------|
| Level 1 | 30 days | Fix the violation and re-submit |
| Level 2 | 14 days | Fix and re-submit; one appeal allowed |
| Level 3 | 7 days only | Submit appeal to Author via GitHub private advisory |
| Level 4 | None | No appeal |
