# Tab — CFG (Configuration)

Configuration and management center. Eight sub-tabs.

---

## API KEYS

Enter keys for: VirusTotal, MalwareBazaar, AbuseIPDB, URLScan.io, AlienVault OTX, Shodan, GreyNoise, HybridAnalysis. All stored locally in `config.json`. No key is required — they only unlock cloud features.

---

## CONFIGURATION

tshark path · Proxy · Request delay · Auto-update toggle · Cuckoo/CAPE API endpoint.

---

## WHITELIST

SHA-256 hash exclusions. Files in `whitelist.txt` are skipped entirely during scanning — no scan, no report, no alert. Use for known-good tools that trigger false positives.

---

## EXPORT

Export config (JSON) · Scan history (CSV/JSON/HTML) · Notes (TXT) · Rules state (JSON).

---

## CHECKPOINT

Save and restore named snapshots of the complete application state (config, database, whitelist, notes, rules state). Stored as ZIP archives in `backups/`.

---

## SCAN HISTORY

Full SQLite browser for `scan_history.db`. Filter by verdict, file type, date range. Text search by file name or hash. Export filtered results to CSV, JSON, or HTML.

---

## DEBUG LOG

Browse and open timestamped debug log files from `debug_log/`.

---

## UPDATER

Check for updates · Auto-check toggle · Update history · Apply update. See [Updating](Updating) for the full workflow.

---

## PLUGINS

Lists all installed plugins with class and status. Enable/Disable per plugin. Shows violation badges, Elevated permission lists with confirmation dialogs, and ban reasons for blocked plugins. See [Plugins Tab](Tab-PLUGINS) for user-facing details.

---

## Additional Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **API Usage** | Live counters for each configured API: requests made, rate limit status, quota remaining where available |
| **Bookmarks** | Save named shortcuts to tabs, files, or scan results for quick access during long investigations |
| **Theme** | Customize V0RTEX colors: select from built-in themes or define custom hex values for each UI element |
