# Verification Workflow

This page documents the complete step-by-step process for reviewing and approving a plugin submission. Follow this workflow for every review — no shortcuts.

---

## Prerequisites

Before reviewing any plugin:
- Log in to the S.E.A. Moderation Tool
- Confirm the manifest and banned list loaded successfully (check the log at startup)
- If either failed to load, fetch them manually before proceeding

---

## Step 1 — Load the Plugin

Load the plugin from its GitHub repository:

1. Enter the repository URL in the **Repository URL** field
2. Enter the file path (e.g., `plugin.py` or `src/myplugin.py`) in the **File path** field
3. Click **Fetch & Analyze**

Alternatively, use **Load Local** if the plugin was submitted as a file attachment.

---

## Step 2 — Review Automatic Analysis Output

The report panel runs all checks automatically. Read the full output before taking any action.

**The review is not complete until every section shows a clear result.** If any section shows `⚠` or `✗`, investigate before proceeding.

### What each result means

| Symbol | Meaning |
|--------|---------|
| ✓ green | Check passed cleanly |
| ⚠ yellow | Warning — investigate, may not block approval |
| ✗ red | Failure — must be resolved before approval |

### Section-by-section guidance

**Header validation** — any `✗` here means the plugin cannot be processed at all. Tell the developer to fix the header and resubmit.

**AST / syntax check** — a syntax error is an automatic rejection. The plugin is not runnable.

**Hash computation** — always passes; just record the three hashes for your notes.

**Malware scan** — `⚠` for suspicious patterns does not mean the plugin is malicious, but every flagged pattern must be manually explained. Common false positives: `subprocess.call` used for legitimate OS operations, `base64.b64decode` for data processing. If you cannot explain a pattern with certainty, escalate to senior staff.

**Dependency audit** — "Undeclared dependency" is a Level 2 violation. "Declared but unused" is a Level 1 violation. Both must be resolved before approval. Tell the developer to fix the header.

**Repository cross-check:**
- If the plugin claims `Verified`, `Elevated`, or `V0RTEX-Made` but is not in the manifest → probable impersonation → escalate immediately, do not approve
- If there's a class mismatch or hash mismatch for a plugin already in the manifest → possible tampering → escalate

**Banned list check** — any `✗` here is an automatic hard stop. Do not approve. Escalate.

---

## Step 3 — Manual Code Review

Read the full plugin source code. The automated scan catches patterns but cannot replace human judgment.

Check every item in the **Manual Review Checklist** printed at the bottom of the automated report:

- [ ] **Plugin README is accurate and complete** — the plugin must have a public GitHub repo with a README describing its purpose clearly
- [ ] **Plugin purpose is legitimate and useful** — it must do something genuinely useful for V0RTEX users; not a duplicate of existing functionality without meaningful addition
- [ ] **No obfuscated or intentionally confusing code sections** — any section that appears deliberately hard to read is grounds for rejection
- [ ] **License is compatible with V0RTEX ecosystem** — GPL-incompatible licenses need case-by-case review; ask Vider_06
- [ ] **Plugin has its own public GitHub repo with README** — required for Verified status; the plugin must be independently hosted
- [ ] **Background endpoints are disclosed and legitimate** *(if applicable)* — verify each domain in `Background-Endpoints` is real, reachable, and matches the stated purpose
- [ ] **Elevated permissions are justified by use case** *(if applicable)* — each permission must be necessary; reject if the plugin could accomplish its purpose without it

**If the plugin passes all checks:** proceed to Step 4.  
**If any item fails:** reject with a clear explanation. See [Violation Handling](Violation-Handling) for the appropriate level.

---

## Step 4 — Approve the Plugin

Click **Approve Plugin**.

1. Select your local clone of the `V0rtex-Plugin-Official` repository as the output folder
2. The tool creates the staging folder under `Verified/` (or `Elevated/` / `V0rtex-made/` as appropriate)
3. Review the generated files:
   - `plugin.py` — the plugin source
   - `plugin.json` — metadata and all three hashes — **verify the data is correct before pushing**
   - `ABOUT.md` — fill in the description and usage sections
   - `CHANGELOG.md` — update if needed
   - `VERIFICATION.md` — add reviewer notes

4. Fill in the `ABOUT.md` description and `VERIFICATION.md` notes
5. Update `manifest.json` in the repository root with the new plugin entry (copy from `plugin.json`)
6. Commit and push the new folder and updated `manifest.json` to `main`

---

## Step 5 (Elevated only) — Grant Elevation

If the plugin requires Elevated permissions, do **not** use the standard Approve flow. Instead:

1. Confirm the plugin has already been reviewed and passes all checks as Verified
2. Contact Vider_06 to generate an elevation token for this plugin (via `sea_admin.py`)
3. Receive the token via secure channel
4. Click **Grant Elevation** in the Moderation Tool
5. Enter the token when prompted
6. Confirm the permissions shown (these were set by the admin — they cannot be changed)
7. The tool creates the `Elevated/` staging folder with `VERIFICATION.md` documenting all permissions
8. Complete steps 4–6 from above (fill in `ABOUT.md`, update manifest, push)

---

## Step 6 — Notify the Developer

After the push:
- Notify the developer on their submission issue/discussion thread that their plugin has been approved and is now listed
- If you added reviewer notes they should address, include them

---

## Update Reviews

Every plugin update requires a **full re-review from scratch** — treat it as a new submission. The update history in `VERIFICATION.md` must be updated with the result.

The developer submits an Update Request through the Plugin Hub. The S.E.A. re-reviews the full source for the new version.

- If approved: update the plugin file, `plugin.json` (new version, updated hashes), `CHANGELOG.md`, and `VERIFICATION.md` → push
- If rejected: notify the developer with specific reasons and a timeframe to fix

---

## Rejection Template

When rejecting a plugin, be specific. Include:

1. Which check(s) failed
2. Exactly what needs to change
3. Whether it's a definitive rejection or a "fix and resubmit"
4. If a violation is being issued, state the level and the 30-day / 14-day deadline (see [Violation Handling](Violation-Handling))

---

## Escalation

Escalate to Vider_06 (Founder) for:
- Any possible Level 4 violation (signature forgery, impersonation, backdoor, RAT)
- Ambiguous cases involving Elevated permission requests
- Any plugin where the automated scan flags something that cannot be confidently explained
- Any case where the same author has had prior violations
