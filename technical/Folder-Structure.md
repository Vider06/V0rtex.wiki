# Folder Structure

V0RTEX creates its entire directory tree on first launch. The root is named `V0rtex_System/` and placed alongside `v0rtex.py`.

```
V0rtex_System/
└── V0RTEX_v<version>/
    ├── v0rtex_utils/
    │   ├── .vx_meta/
    │   │   ├── vx_version          ← current version string
    │   │   └── vx_manifest.json    ← update manifest cache
    │   ├── debug_log/
    │   │   ├── session_log/        ← per-session activity logs
    │   │   ├── silent_log/         ← pre-UI boot log
    │   │   ├── crash_log/          ← unhandled exception logs
    │   │   ├── trampoline_log/     ← admin elevation events
    │   │   ├── admin_log/          ← UAC and privilege events
    │   │   ├── update_log/         ← updater activity
    │   │   ├── setup_log/          ← installation log
    │   │   └── UNCENSORED/         ← uncensored copies (if censor is on)
    │   ├── backups/                ← checkpoint ZIP archives
    │   ├── threat_feeds/           ← imported external threat feed files
    │   ├── sandbox_env/
    │   │   ├── drop/               ← auto-scan drop folder
    │   │   └── results/            ← sandbox scan results
    │   ├── pcap_dumps/             ← tshark capture files
    │   ├── quarantine/             ← quarantined files
    │   └── violation_reports/      ← AI guardian violation ZIPs
    ├── AI_SECTOR/
    │   ├── _protected/
    │   │   ├── vx_ai_guardian.py   ← guardian process (deployed at AI start)
    │   │   └── vx_autodestruction.py ← autodestruct system
    │   └── AI_ACCESS/
    │       ├── AI_WORK/            ← files AI can read/write
    │       ├── AI_INPUT/           ← current_input.txt (sanitized before AI reads)
    │       ├── AI_OUTPUT/          ← current_output.txt
    │       └── AI_TERMINAL/        ← terminal command queue and results
    ├── yara_rules/
    │   ├── local/                  ← user-created rules
    │   └── downloaded/             ← rules from YARA → LIBRARY
    ├── reports/
    │   └── <timestamp>_<filename>/ ← one folder per scan report
    ├── scan_history.db             ← SQLite scan database
    ├── config.json                 ← all settings and API keys
    ├── whitelist.txt               ← SHA-256 exclusions
    ├── notes.txt                   ← NOTES tab content
    ├── notes_todo.json             ← TODO tab items
    ├── rules_state.json            ← YARA rule enable/disable state
    └── plugins/                    ← installed plugin files
```

---

## Key Files

| File | Description |
|------|-------------|
| `config.json` | All settings, API keys, and toggles — never commit to version control |
| `scan_history.db` | SQLite database of all scans — browsable in CFG → SCAN HISTORY |
| `whitelist.txt` | SHA-256 hashes of files to skip entirely |
| `vx_version` | Plain text file with the current version string |
| `vx_ai_guardian.py` | Guardian subprocess — deployed to `_protected/` at AI startup |
| `vx_autodestruction.py` | Autodestruct system — deployed alongside guardian |

---

## Notes

- The version folder is named after the running version. After an update, a new version folder is created and the old one is renamed with a `.bak` suffix.
- `_protected/` files are written from embedded Python source strings inside `v0rtex.py` at AI startup.
- `AI_INPUT/current_input.txt` is sanitized by the guardian before the AI reads it — the raw input is never accessible to the model directly.
- Log files in `debug_log/UNCENSORED/` are only created if the "Auto-censor logs" option is enabled. They contain the original uncensored data.
