# Updating V0RTEX

---

## Built-in Updater

Open **CFG → UPDATER** and click **Check for Updates**.

V0RTEX fetches `version.txt` and `update_manifest.json` from the GitHub `Windows_Release` (or your OS branch) and compares against the running version.

If an update is available:
1. The changelog for the new version is shown in the panel
2. Click **Apply Update** to download the new `v0rtex.py`
3. V0RTEX backs up the current file as `v0rtex.py.update_bak`
4. The new file is written and V0RTEX relaunches via the trampoline

All config, rules, scan history, and reports are preserved.

---

## Emergency Rollback

If an update breaks something:

**PROT → BACKUP → Emergency Rollback**

This instantly reverts `v0rtex.py` to the most recent backup (`.update_bak`, `.bak`, or `.pre_rollback`). No internet connection required.

---

## Manual Update

```bash
git pull origin Windows_Release
```

Or download the latest `v0rtex.py` from the [Releases](https://github.com/Vider06/V0rtex/releases) page and replace the existing file.

---

## Auto-Update Toggle

**CFG → UPDATER → Auto-check on startup** — checks for updates silently each time V0RTEX opens. Never applies an update without your click.

---

## Update Log

All update events are logged in **CFG → UPDATE LOG** — checks, downloads, applies, rollbacks, and errors with timestamps.
