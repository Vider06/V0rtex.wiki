# Updating

Built-in updater in **CFG → UPDATER**.

---

## Workflow

1. Download new `v0rtex.py` from GitHub
2. Create timestamped backup ZIP (config, rules, reports, database)
3. Replace running `v0rtex.py`
4. Detect and update external launcher if present
5. Run full dependency reinstall pipeline

---

## What Is Preserved

| Item | Preserved? |
|------|-----------|
| `config.json` | ✅ |
| `scan_history.db` | ✅ |
| `whitelist.txt` | ✅ |
| `notes.txt` | ✅ |
| `rules/` and `rules/external/` | ✅ |
| `reports/` | ✅ |
| `plugins/` | ✅ |
| `v0rtex.py` | ⬆ Replaced |

---

## Rollback

Restore the backup ZIP created before the update via **PROT → Backup** or the Recovery Terminal.
