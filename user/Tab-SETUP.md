# Tab — SETUP

The in-app setup and reinstall wizard — no restart required.

---

## What You Can Do

Reinstall dependencies · Reinstall YARA engine · Reconfigure paths · Full in-place reinstall (preserves config, rules, and scan history) · Re-add Defender exclusions · Reinstall tshark

---

## When to Use

- After updating Python to a new major version
- After a failed dependency install
- When moving the V0RTEX folder to a different location
- After a system migration or reimaging
- If YARA stops working after a Windows update

---

## Notes

- A timestamped backup ZIP is automatically created before any reinstall operation.
- Reinstalling does not reset API keys, YARA rules, scan history, or notes.
- For full uninstall, use `v0rtex_uninstall.py` from `installation_media/`.
