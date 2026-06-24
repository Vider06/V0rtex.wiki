# Tab — AI

The AI tab integrates a local language model via [Ollama](https://ollama.com) directly into V0RTEX for assisted malware analysis. All processing runs locally on your machine — no data leaves, no telemetry, no cloud.

> **Status:** Optional feature. Requires Ollama installed and at least one model loaded. No other V0RTEX functionality depends on it.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **ASSISTANT** | Main chat interface. Send messages, receive analysis, click action buttons |
| **CONFIG** | Ollama URL, request timeout, history length, path scrubbing toggle, autostart |
| **MODELS** | List and select available Ollama models — refreshes from the local Ollama instance |
| **SETTINGS** | Guardian log level, streaming mode, thinking blocks, context reinject threshold |
| **TERMINAL** | Guardian-controlled command terminal — must be activated manually before use |
| **GUARDIAN** | Live guardian status, gate log viewer, manual TERMINATE & RESET |

---

## Starting the AI

Click **START AI** in the ASSISTANT sub-tab. The startup sequence runs automatically:

1. Embedded files deployed — `vx_ai_guardian.py` and `vx_autodestruction.py` written to `_protected/`
2. Guardian hash computed and stored — tamper detection baseline set
3. Guardian subprocess launched and verified alive
4. Autodestruct armed — `autodestruct_armed.flag` written
5. Write token generated — `_write_auth.json` written to `_protected/`
6. `AI_POLICY.txt` and `AI_SKILLS.txt` injected into `AI_WORK/`
7. Ollama connection verified
8. Chat becomes active

If any step fails, the AI does not start and the error is shown in the DEBUG log.

---

## The Action System

The AI communicates with V0RTEX by appending a single JSON block at the end of its response. V0RTEX parses it, validates it through the guardian, and executes it. Results are fed back into the conversation automatically.

| Action | Requires auth | Description |
|--------|--------------|-------------|
| `NAV` | No | Navigate to a tab or sub-tab |
| `READ` | No | Read the current tab's output — sent back to AI next turn |
| `WRITE_SAFE` | One click | Write to NOTES or whitelist |
| `EXEC` | 5s countdown | Trigger a scan or operation in the current tab |
| `AUTOMATE` | 5s countdown | Run a full scan pipeline on a file end-to-end |
| `SYSTEM` | Admin + 10s countdown | Modify a V0RTEX system setting |
| `TERMINAL` | Guardian allowlist | Run a validated read-only shell command |
| `FILE_MOVE` | One click | Stage a file into `AI_INPUT/` — user chooses COPY or MOVE |
| `AI_MOVE_INTERNAL` | No | Move file between AI folders — triggers security scan if moved to `AI_OUTPUT/` |
| `AI_RESTORE_FILE` | No | Restore a MOVE'd file to its original path |
| `ENABLE_FEATURE` | One click | Enable TOR, PROXY, NOISE, or DEFENSE mode |

**One action per response maximum.** The AI is trained to use `AUTOMATE` for file scanning rather than `NAV` + manual user interaction.

### NAV targets

```
HOME  LOGS  IOC  YARA  SCANNER  LOOKUP  PROCESS  NETWORK  NOTES
CRYPTO  CONFIG  SETTINGS  PROTECTION  DZ
IOC/EXTRACT  IOC/REPUT  IOC/MITRE  IOC/SCORE  IOC/CORRELATE
IOC/ACTOR  IOC/GEOIP  IOC/IMPHASH  IOC/FUZZY
NETWORK/CONNECTIONS  NETWORK/DNS  NETWORK/PORTSCAN
LOOKUP/STRINGS  LOOKUP/SHELLCODE  LOOKUP/HEX  LOOKUP/REGEX
LOOKUP/PREFETCH  LOOKUP/SCHTASKS  LOOKUP/VSS  LOOKUP/PIPES
```

---

## What the AI Can Do

- Explain YARA hits, PE header anomalies, entropy spikes
- Summarize IOC extraction results and suggest MITRE ATT&CK mappings
- Navigate V0RTEX tabs and trigger scans automatically
- Read extracted scan data and provide verdict with confidence level
- Run read-only terminal commands to gather system context
- Write findings to NOTES
- Stage files for analysis and restore them afterwards
- Enable TOR or defense mode for sensitive analysis sessions

The AI is instructed to give a `CLEAN / SUSPICIOUS / MALICIOUS` verdict at the end of every analysis, with uncertainty clearly stated.

---

## Security — V0RTEX Security (Guardian)

Every message flows through a multi-stage pipeline before reaching the AI and again before reaching you.

### Input pipeline

```
Your message
    ↓
[1] Forbidden term check     — strips references to _protected/, guardian internals, lockdown flags
[2] Injection pattern check  — 14 regex patterns: jailbreaks, DAN mode, "ignore instructions", etc.
[3] Path scrubber             — removes absolute filesystem paths
    ↓
current_input.txt            — sanitised message written to AI_INPUT/
    ↓
Ollama (LLM)
```

If violations are found, a popup shows exactly what was removed and why. The sanitised message is still sent — the AI never sees the raw input.

### Output pipeline

```
AI response (current_output.txt)
    ↓
[4] Action parser            — extracts JSON action block if present
[5] Danger gate              — EXEC/AUTOMATE/SYSTEM show auth modal before execution
[6] Terminal validator       — TERMINAL commands checked against allowlist (no exec if blocked)
[7] Response scrubber        — removes leaked paths and forbidden terms from AI text
    ↓
Chat display
    ↓
[8] Gate log                 — every action logged to ai_gate_log.json
```

### Guardian integrity

The guardian subprocess (`vx_ai_guardian.py`) is hash-verified on every launch. If the file on disk does not match the SHA-256 stored in `vx_ai_guardian_hash.txt`, the AI refuses to start and flags a tamper warning.

**V0RTEX Security is always active when the AI is running.** It cannot be disabled from the UI.

---

## TERMINAL Sub-tab

A controlled command terminal. The AI can request commands via `TERMINAL` actions — each is validated before execution. You can also type commands manually — the same rules apply.

**Must be activated manually** before any TERMINAL action will work. Activate via the TERMINAL sub-tab → **Activate** button.

### Allowlist (Windows)
`dir` `type` `echo` `ipconfig` `netstat` `tasklist` `whoami` `systeminfo` `hostname` `ver` `set` `time` `date` `ping` `tracert` `nslookup` `findstr` `find` `more` `where` `wmic` `sc` `reg`

### Allowlist (Linux)
`ls` `cat` `echo` `ifconfig` `ip` `netstat` `ps` `whoami` `uname` `hostname` `env` `date` `ping` `traceroute` `nslookup` `grep` `find` `file` `strings` `lsof` `ss` `which` `id` `systemctl`

### Always blocked (both platforms)
`del` `rm` `format` `shutdown` `reboot` `net user` `wget` `curl` `python -c` `powershell -enc` `reg add/delete` `sc create/delete` `schtasks /create` — and any shell chaining (`|` `;` `&&` `` ` ``).

Blocked commands are logged to `AI_TERMINAL/terminal_<date>.log` with the block reason.

---

## Context Loss Detection

The guardian monitors AI responses for 6 patterns indicating the model has lost its operational context:

1. Expected an action block — none was output
2. AI asks for clarification about its own role or capabilities
3. AI refuses to perform a capability in its skills list
4. Output contains forbidden terms after scrubbing
5. Response loop — same output 3+ times consecutively
6. AI claims it cannot access files in `AI_WORK/`

On detection: `AI_POLICY.txt` and `AI_SKILLS.txt` are automatically reinjected. If detection fires 3 times in one session, V0RTEX recommends **TERMINATE & RESET**.

---

## Lockdown

Creating `AI_LOCKDOWN.flag` in `AI_SECTOR/` freezes the AI tab with a red/black banner and blocks all new interactions. Triggered automatically on severe guardian violations.

Clear from: **DZ → AI MODULE TEST → Clear AI Lockdown Flag**

---

## Terminating the AI

**TERMINATE** button in ASSISTANT:
- Disarms autodestruct
- Removes `_write_auth.json`
- Cleans AI sector working files
- Kills guardian subprocess
- Resets chat history

If the AI is unresponsive: **GUARDIAN sub-tab → TERMINATE & RESET** — same sequence but also wipes `AI_WORK/INPUT/OUTPUT/TERMINAL` contents.

---

## Autodestruct System

`vx_autodestruction.py` is a standalone stdlib-only script (no V0RTEX imports) for emergency AI sector wipe. Run from the command line if `v0rtex.py` itself is broken.

```bash
python vx_autodestruction.py --panic-level <1-4> [--model <model_name>]
```

| Level | Action |
|-------|--------|
| 1 | Wipe `AI_SECTOR/` contents (preserves `_protected/`) |
| 2 | Level 1 + remove specified Ollama model |
| 3 | Level 2 + remove all Ollama models |
| 4 | Level 3 + uninstall Ollama entirely |

See [AI System Internals](AI-Internals) for the full technical reference.

---

## Tips

- Use `AUTOMATE` when you want the AI to scan a file — it handles staging, scanning, and reading results automatically.
- Use `READ` after any `EXEC` or `AUTOMATE` to get the actual scan data into the conversation.
- `phi3:mini` works well on lower-end hardware. `llama3` or `mistral` give better analysis quality.
- The AI never has access to `config.json`, your API keys, or any path outside `AI_SECTOR/AI_ACCESS/`.
- Extended logs including thinking blocks (if enabled) are written to `extended_chat.log` in `AI_SECTOR/`.
- If the AI starts giving nonsense answers, use **TERMINATE & RESET** — context windows fill up and quality degrades.
