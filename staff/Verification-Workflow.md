# Verification Workflow

Step-by-step guide for S.E.A. members reviewing a plugin submission.

---

## 1. Receive Submission

A developer submits a plugin via the `V0rtex-Plugin-Official` repository (submission process defined in that repo's README).

---

## 2. Header Check

Verify all required header fields are present and accurate:

```
# V0RTEX Plugin
# Name:
# Version:
# Author:
# Description:
# Dependencies:
# Class:
# Elevated-Permissions:
# Background-Network:
# Background-Endpoints:
# Min-V0RTEX-Version:
```

| Check | Issue if fails |
|-------|----------------|
| All fields present | Level 1 |
| `Min-V0RTEX-Version` valid | Level 1 |
| `Class: Unverified` on new submission | Reject — class is set by S.E.A., not developer |
| Dependencies listed accurately | Level 1 (undeclared = Level 2) |
| `Background-Network: yes` only if `net.background` granted | Level 2 |

---

## 3. Code Review

Manual review of the plugin source:

- Read all imports — flag any not declared in the header
- Check for file I/O — is it limited to the plugin subfolder?
- Check for network calls — are they user-triggered only (or declared background)?
- Check for `on_unload()` — threads must be cleanly terminated
- Check for any access to `v0rtex.py`, V0RTEX internals, or other plugins
- Check for obfuscation — any obfuscated code is an immediate Level 3
- Check `run()` is present and does not block the main thread

---

## 4. Dependency Audit

Install each declared dependency in a clean environment and verify the import matches what the code actually uses. Undeclared imports = Level 2 violation.

---

## 5. Test Run

Run the plugin in a test V0RTEX instance:

- Does it load without errors?
- Does `on_load()` complete cleanly?
- Does `run()` behave as described?
- Does `on_unload()` terminate all threads?
- Does it write files only to its subfolder?
- Are there any unexpected network connections?

---

## 6. Decision

| Outcome | Action |
|---------|--------|
| Approved | Sign the plugin, set `Class: Verified` in manifest, notify developer |
| Approved with issues | Level 1 violation + approval — developer must fix within 30 days |
| Rejected | Explain rejection clearly on Discussion thread — developer may re-submit after fixing |
| Elevated requested | Forward to Author for decision after Verified approval |

---

## 7. Update Submissions

When a developer submits a plugin update:

- Re-review from scratch — treat it as a new submission
- Compare against the previous version — flag any new behavior
- If permissions changed, re-run full audit
- Elevated plugins require re-confirmation from the user if their permission list changes
- Reset any Level 1 violation status if the fix is confirmed
