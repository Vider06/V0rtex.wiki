# Tab — DZ (Danger Zone)

Destructive operations, database tools, diagnostics, secure wiping, crash testing, and nuclear options. Every action requires explicit confirmation before executing.

> ⚠ **All actions in this tab are irreversible unless a backup exists.** The Danger Zone cannot be accidentally triggered — every button opens a confirmation dialog before proceeding.

---

## Sections

### SCAN DATA

| Button | Action |
|--------|--------|
| **Reset DB** | Delete all scan history from `scan_history.db` |
| **Delete All Reports** | Remove all report folders from `reports/` |
| **Clear Logs** | Clear debug and operation log files |
| **VACUUM DB** | Compact the SQLite database and recover disk space |

---

### DATABASE TOOLS

| Button | Action |
|--------|--------|
| **DB Statistics** | Show row count, file size, oldest/newest entry |
| **Export DB → CSV** | Export full scan history to a CSV file |
| **Export DB → JSON** | Export full scan history to a JSON file |
| **Import DB** | Merge records from another V0RTEX SQLite database |
| **Delete Malicious Only** | Remove only rows where `malicious > 0` |

---

### CONFIGURATION

| Button | Action |
|--------|--------|
| **Edit config.json** | Open `config.json` in your system text editor |
| **Reset Config** | Restore `config.json` to factory defaults |
| **Reload Config** | Apply changes to `config.json` without restarting |
| **Reset Rules State** | Re-enable all YARA rules (clears all disabled flags) |
| **Clear Whitelist** | Delete all entries from the SHA-256 whitelist |

---

### YARA RULES

| Button | Action |
|--------|--------|
| **Delete External YARA** | Remove all downloaded `.yar` files |
| **Delete ALL Rules** | Remove all YARA rules including local ones |
| **Sanitize YARA** | Remove rules that contain binary payload patterns |
| **Force Recompile** | Recompile all rules from scratch and refresh the cache |

---

### QUARANTINE MANAGEMENT

| Button | Action |
|--------|--------|
| **Quarantine Stats** | Show quarantine folder size and file count |
| **Open Quarantine Folder** | Open `quarantine/` in the file browser |
| **Restore All** | Copy all quarantined files back to a target location |
| **Export Report** | Generate a text report listing all quarantined files |
| **Wipe Quarantine** | Permanently delete all quarantined files |

---

### SANDBOX & WATCHER

| Button | Action |
|--------|--------|
| **Delete Sandbox** | Remove the `sandbox_env/` folder entirely |
| **Stop Watcher** | Stop Watchdog and AutoScan |

---

### NETWORK & API

| Button | Action |
|--------|--------|
| **Test All API Keys** | Check all configured API keys for validity |
| **Ping VirusTotal** | Verify network connectivity to `virustotal.com` |
| **Flush API Cache** | Clear cached API results from memory |

---

### BACKUP & RESTORE

| Button | Action |
|--------|--------|
| **Full Backup (ZIP)** | Save config, database, whitelist, notes, and rules state to a ZIP archive |
| **Restore from Backup** | Restore a previous ZIP backup |

---

### LOGS & MEMORY

| Button | Action |
|--------|--------|
| **Clear Session Logs** | Delete old session log files |
| **Garbage Collect** | Force Python garbage collection to free memory |

---

### SECURE WIPE

Multi-pass secure deletion — data cannot be recovered after a secure wipe.

| Button | Action |
|--------|--------|
| **Secure Wipe Reports (3-pass)** | DoD 3-pass overwrite of all report files |
| **Wipe Quarantine** | Secure delete all quarantined files |
| **Delete Debug Logs** | Permanently delete all debug log files |
| **Secure Delete File (DoD/Gutmann)** | Secure delete a specific file with DoD 5220.22-M or Gutmann 35-pass |

---

### DIAGNOSTICS & DEBUG

| Button | Action |
|--------|--------|
| **Garbage Collect** | Force Python garbage collection |
| **Open Log Folder** | Open `debug_log/` in the file browser |
| **Open Reports** | Open `reports/` in the file browser |
| **System Info** | Show Python version, OS, memory, CPU, V0RTEX paths |

---

### DEBUG & CRASH TESTING

Developer and tester tools. Useful for verifying error handling and the crash theater.

| Button | Action |
|--------|--------|
| **FORCED_DEBUG_CRASH** | Trigger an unhandled exception intentionally |
| **Error code buttons** | Simulate any of V0RTEX's 105 SOC error codes and trigger the crash theater |
| **All Error Codes** | Show the full list of all 105 error codes and descriptions |
| **Open crash_log.txt** | Open the crash log in the text editor |
| **Delete crash_log.txt** | Delete the crash log file |

---

### AI MODULE TEST

Tests for the AI subsystem and guardian pipeline.

| Button | What it tests |
|--------|--------------|
| **Check Ollama + AI paths** | Verify Ollama install, service, model, and `AI_SECTOR` layout |
| **Test Context Builder** | Build and display the JSON context the AI receives |
| **Test Action Parser** | Run the parser against 4 test strings including injection attempts |
| **Test NAV Action** | Execute `_ai_execute_nav('NETWORK/EVTLOG')` directly |
| **Test Danger Gate (EXEC)** | Open the EXEC auth modal with 5-second countdown — no actual scan |
| **Write Test Gate Log Entry** | Append a test entry to `ai_gate_log.json` |
| **Test Memory Scrub** | Run `_ai_scrub_response` on a string with forbidden terms |
| **Simulate AI Lockdown** | Create `AI_LOCKDOWN.flag` — AI tab shows locked banner |
| **Clear AI Lockdown Flag** | Remove `AI_LOCKDOWN.flag` — unlocks AI without countdown |
| **Generate Violation ZIP** | Create a test diagnostic ZIP in `violation_reports/` |
| **Check Guardian Files** | Verify `vx_ai_guardian.py` and `vx_autodestruction.py` deployment |

---

### GUARDIAN PIPELINE TEST

| Button | What it tests |
|--------|--------------|
| **Test Guardian Pipeline** | Run full input → scrub → action → output pipeline test |
| **Test Input Sanitiser** | Check 6 sample inputs including injection attempts |
| **Test Path Scrubber** | Run path scrubbing on Windows and Linux path strings |
| **Test Terminal Validator** | Validate 8 commands (4 allowed, 4 blocked) |
| **Test Action Verification** | Run `_ai_action_verification` with a NAV test action |
| **Check AI Sector Layout** | List all `AI_SECTOR` paths and show which exist |
| **Test AI Wipe (AI_ACCESS)** | Wipe `AI_WORK/INPUT/OUTPUT/TERMINAL` contents — no full wipe |

---

### NUCLEAR OPTIONS

| Button | Action |
|--------|--------|
| **FACTORY RESET** | Delete everything and restart from scratch — the point of no return |

---

## Danger Popup Suppression

Every confirmation popup has a **"Don't ask again this session"** checkbox. To permanently suppress specific confirmations, go to **SET → Advanced → DANGER POPUP**.

---

## Tips

- Always run **Full Backup** before using NUCLEAR OPTIONS.
- **VACUUM DB** is safe and non-destructive — run it periodically to keep the database compact.
- The crash testing section is for developers verifying V0RTEX behavior — not needed during normal analysis.
