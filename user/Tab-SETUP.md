# Tab — SETUP

In-app reinstall wizard. Runs the same setup sequence as the first-launch wizard without closing V0RTEX.

---

## When to use

- A required dependency failed to install and you want to retry
- A new Python package was released that fixes a known issue
- You want to reset the folder structure without losing config, rules, or scan history
- After a major Python upgrade

---

## What it does

Same sequence as first launch:

1. Dependency check — identifies missing or outdated packages
2. Bulk pip install — reinstalls all dependencies
3. YARA engine verification — reinstalls if broken
4. Folder structure check — recreates any missing directories
5. Config validation — recreates `config.json` if missing or corrupted
6. Database check — recreates `scan_history.db` if missing
7. tshark detection — re-scans registry and PATH

---

## What it does NOT touch

- Existing `config.json` (your API keys and settings)
- `scan_history.db` (your scan history)
- `yara_rules/` (your YARA rule sets)
- `whitelist.txt`
- `notes.txt`
- Any reports

---

## Tips

- If V0RTEX shows errors about missing modules, run SETUP before anything else.
- SETUP is non-destructive by design — safe to run at any time.
