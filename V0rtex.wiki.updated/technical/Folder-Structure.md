# Folder Structure

```
V0rtex_System/
├── V0RTEX_v<version>/               ← main install directory
│   ├── v0rtex.py                   ← the entire application
│   ├── config.json                 ← settings and API keys
│   ├── scan_history.db             ← SQLite scan database
│   ├── whitelist.txt               ← SHA-256 hash exclusions
│   ├── notes.txt                   ← persistent scratchpad
│   ├── todo_list.json              ← TODO tab data
│   ├── snippets.json               ← snippets library
│   ├── rules_state.json            ← YARA library download state
│   ├── launch.bat                  ← quick launch script
│   ├── requirements.txt            ← pip dependencies
│   ├── plugins/                    ← plugin files (.py)
│   │   └── <plugin_name>/          ← plugin subfolder (one per plugin)
│   ├── rules/                      ← YARA rule files (.yar / .yara)
│   │   └── external/               ← community rule sets
│   ├── reports/                    ← HTML/JSON reports
│   ├── reports_pdf/                ← PDF reports
│   ├── modules/                    ← embedded helper modules
│   │   ├── pe_analysis.py
│   │   ├── cuckoo_api.py
│   │   ├── secret_scanner.py
│   │   ├── wireshark.py
│   │   └── __init__.py
│   ├── debug_log/                  ← session logs and crash reports
│   ├── quarantine/                 ← isolated files
│   ├── backups/                    ← auto-created backup ZIPs
│   ├── _recovery/                  ← crash recovery working directory
│   ├── sandbox_env/
│   │   └── drop/                   ← auto-scan drop folder
│   ├── threat_feeds/               ← imported threat feed files
│   ├── pcap_dumps/                 ← packet capture output
│   ├── diff_workspace/             ← file diff temporary workspace
│   ├── AI_SECTOR/                  ← AI module data (created on first AI start)
│   │   ├── AI_ACCESS/
│   │   │   ├── AI_INPUT/
│   │   │   │   └── current_input.txt
│   │   │   ├── AI_OUTPUT/
│   │   │   │   ├── current_output.txt
│   │   │   │   └── action_results.json
│   │   │   ├── AI_WORK/
│   │   │   ├── AI_TERMINAL/
│   │   │   │   └── TERMINAL_ACTIVE.flag
│   │   │   ├── AI_POLICY.txt
│   │   │   └── AI_SKILLS.txt
│   │   ├── _protected/             ← security layer files (not exposed to AI)
│   │   │   ├── vx_ai_guardian.py
│   │   │   ├── vx_ai_guardian_hash.txt
│   │   │   ├── guardian_hash.txt
│   │   │   ├── vx_autodestruction_hash.txt
│   │   │   ├── guardian_config.json
│   │   │   ├── autodestruct_armed.flag
│   │   │   └── file_restore_log.json
│   │   └── AI_LOCKDOWN.flag        ← present when AI is in lockdown
│   └── VX_FAILSAFE/
│       └── vx_autodestruction.py
├── installation_media/
│   ├── v0rtex_reinstall.py
│   ├── v0rtex_uninstall.py
│   ├── debug_log/
│   └── backups/
└── V0rtex_backups/                 ← backup ZIPs (outside V0rtex_System)
```

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `v0rtex.py` | The entire application — single file |
| `config.json` | All settings, API keys, paths, preferences |
| `scan_history.db` | Every scan ever run |
| `whitelist.txt` | SHA-256 hashes to skip during scanning |
| `rules_state.json` | YARA community repo download state |
| `AI_POLICY.txt` | AI system prompt — regenerated at each AI startup |
| `AI_SKILLS.txt` | AI capability document — regenerated at each AI startup |
| `autodestruct_armed.flag` | Present only when AI autodestruct is armed |
| `AI_LOCKDOWN.flag` | Present only when AI security layer triggered lockdown |

---

## Notes

- `V0rtex_backups/` sits outside `V0rtex_System/` intentionally — backups survive even if the install directory is deleted.
- The `_protected/` folder contents are never exposed to the AI model. The AI knows this directory exists as "V0RTEX Security" but has no access to its contents.
- All paths are configurable in **CFG → CONFIGURATION**.
