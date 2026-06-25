# Tab — CFG (Configuration)

Configuration and management center for V0RTEX. All sub-tabs are accessible at any time — no restart required.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **API KEYS** | Enter and save keys for all integrated external services |
| **API USAGE** | Live counters: requests made per API, rate limit status, quota remaining |
| **CONFIGURATION** | tshark path, proxy, request delay, auto-update toggle, Cuckoo/CAPE endpoint |
| **WHITELIST** | SHA-256 hash exclusions — whitelisted files are skipped entirely |
| **EXPORT** | Export config (JSON), scan history (CSV/JSON/HTML), notes (TXT), rules state (JSON) |
| **CHECKPOINT** | Save and restore named snapshots of complete app state (config, DB, whitelist, notes, rules) |
| **DEBUG LOGS** | Browse and open timestamped debug log files from `debug_log/` |
| **SCAN HISTORY** | Full SQLite browser for `scan_history.db` — filter, search, export |
| **UPDATE LOG** | Timestamped log of all update events: checks, downloads, rollbacks |
| **UPDATER** | Check for updates, apply update, auto-check toggle |
| **BOOKMARKS** | Named shortcuts to tabs, files, or scan results for quick access |
| **THEME** | Customize V0RTEX colors — built-in themes or custom hex values per UI element |
| **PLUGINS** | All installed plugins with class badge, status, violation flags, and enable/disable toggle |
| **ADMIN MANAGER** | Admin Manager settings — only visible when the Admin Manager is running |

---

## API KEYS

Supported services:

| Service | Key type |
|---------|---------|
| VirusTotal | API key |
| MalwareBazaar | Auth-Key header |
| AbuseIPDB | API key |
| URLScan.io | API key |
| AlienVault OTX | API key |
| Shodan | API key |
| GreyNoise | API key |
| HybridAnalysis | API key |

All keys stored locally in `config.json`. Never transmitted to any V0RTEX server. (There is no such a thing as a "V0rtex server" i ain't rich)

---

## SCAN HISTORY

Full SQLite browser for `scan_history.db`:

- Filter by verdict (malicious, suspicious, clean, YARA hit)
- Filter by file type and date range
- Text search by file name or hash
- Export filtered results to CSV, JSON, or HTML

---

## CHECKPOINT

Save named snapshots of the complete application state as ZIP archives in `backups/`. Includes config, database, whitelist, notes, and rules state. Restore any snapshot at any time without restarting.

---

## PLUGINS

| Feature | Description |
|---------|-------------|
| Plugin list | All installed plugins with class badge and current status |
| Enable / Disable | Toggle individual plugins without deleting them |
| Violation badge | Shown for plugins flagged by the S.E.A. |
| Elevated confirmation | Elevated plugins display their granted permissions before enabling |
| Ban reason | Banned plugins are listed but cannot be enabled |

See [Plugins Tab](Tab-PLUGINS) for the full plugin class system.

---

## UPDATE LOG

Logs every update event with timestamp: update checks, downloaded versions, successful applies, rollbacks, and errors. Useful when diagnosing update issues.

---

## Tips

- **WHITELIST** is ideal for known-good tools that trigger false positives — add their SHA-256 and V0RTEX will skip them entirely.
- **CHECKPOINT** before any major change (new rule set, Python upgrade, config overhaul) — restoring takes seconds.
- Never include `config.json` in screenshots or bug reports — it contains your API keys in plain text.
