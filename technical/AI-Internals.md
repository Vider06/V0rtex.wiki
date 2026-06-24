# AI System Internals

Full technical reference for the V0RTEX AI subsystem: directory layout, startup sequence, guardian pipeline, write token system, action execution, context loss detection, lockdown, and autodestruct.

---

## Overview

The AI subsystem wraps a local [Ollama](https://ollama.com) instance behind a multi-layer security system called V0RTEX Security (the Guardian). All AI activity is isolated to `AI_SECTOR/`. Communication between `v0rtex.py` and the AI (and between `v0rtex.py` and the guardian subprocess) happens entirely via files on disk — no sockets, no shared memory.

---

## Directory Layout

```
AI_SECTOR/
├── AI_LOCKDOWN.flag              ← if present: AI tab is frozen
├── ai_gate_log.json              ← every action logged here
├── violation_reports/            ← guardian violation ZIPs
├── _protected/
│   ├── vx_ai_guardian.py         ← guardian subprocess (deployed at AI start)
│   ├── vx_ai_guardian_hash.txt   ← SHA-256 of guardian — tamper sentinel
│   ├── guardian_hash.txt         ← guardian's own self-hash (written by guardian)
│   ├── _write_auth.json          ← write token (PID + nonce + timestamp)
│   ├── _authorized_pids.json     ← PIDs allowed to write to AI_INPUT
│   └── _setup_in_progress.flag   ← grace flag during wizard setup
└── AI_ACCESS/
    ├── AI_WORK/                  ← AI scratchpad (read/write)
    ├── AI_INPUT/
    │   └── current_input.txt     ← sanitised user message (guardian-verified before AI reads)
    ├── AI_OUTPUT/
    │   ├── current_output.txt    ← AI raw response
    │   └── action_results.json   ← results of executed actions (fed back to AI)
    └── AI_TERMINAL/
        ├── terminal_<date>.log   ← all terminal commands (allowed and blocked)
        └── TERMINAL_ACTIVE.flag  ← set when terminal is activated by user

AI_ACCESS/
├── AI_POLICY.txt    ← written fresh on every AI start
└── AI_SKILLS.txt    ← written fresh on every AI start
```

---

## Startup Sequence

When the user clicks **START AI**:

```
1.  _ai_deploy_embedded_files()
      ├── vx_ai_guardian.py     → AI_SECTOR/_protected/
      ├── vx_autodestruction.py → VX_FAILSAFE/
      └── SHA-256 of each written to <name>_hash.txt alongside

2.  _ai_startup_silent_check()
      ├── Verifies Ollama is installed (ollama --version)
      └── Checks for AI_LOCKDOWN.flag — if present, aborts with warning

3.  Write token generated
      └── _write_auth.json → {pid, nonce, timestamp, expires_in}
          Written to AI_SECTOR/_protected/

4.  _ai_launch_guardian()
      ├── Checks for stale guardian processes via psutil, terminates them
      ├── Reads vx_ai_guardian.py from _protected/
      ├── Computes SHA-256, compares to vx_ai_guardian_hash.txt
      │     mismatch → ABORT (tamper warning shown)
      └── Launches guardian as subprocess with --ai-work, --ai-input,
          --ai-output, --lockdown-flag, --gate-log, --write-token-path args

5.  Autodestruct armed
      └── autodestruct_armed.flag → AI_SECTOR/_protected/

6.  _ai_write_policy_and_skills()
      ├── AI_POLICY.txt  → AI_ACCESS/ (V0RTEX AI POLICY v3.0, 7 sections)
      └── AI_SKILLS.txt  → AI_ACCESS/ (18 skills blocks)

7.  Ollama connection verified
      └── GET http://localhost:11434/api/tags

8.  Chat becomes active
```

---

## Write Token System

Every write to `AI_INPUT/current_input.txt` must be authorised. The guardian verifies the write before the AI reads it.

`_write_auth.json` contains:
```json
{
  "pid": 12345,
  "nonce": "<random hex>",
  "timestamp": 1234567890.0,
  "expires_in": 3600
}
```

The guardian also maintains `_authorized_pids.json` — a list of PIDs allowed to write to `AI_INPUT`. Any write from an unauthorised PID is rejected and logged as `WRITE_UNKNOWN`.

Write outcomes logged to gate log:
| `action_type` | Meaning |
|--------------|---------|
| `WRITE_SETUP_GRACE` | Write during wizard grace period — allowed |
| `WRITE_AUTHORISED` | Write token matched |
| `WRITE_AUTHORISED_PID` | PID in authorised list |
| `WRITE_USER_NOTOKENISED` | No token, user-triggered — allowed with warning |
| `WRITE_UNKNOWN` | Rejected — unknown source |

---

## Guardian Pipeline (per message)

```
User types message
        │
        ▼
[1] _ai_guardian_check_input(text)
    ├── Forbidden term check (8 terms):
    │     _protected  vx_autodestruction  VX_FAILSAFE  AI_SECTOR/_protected
    │     guardian_config  vx_ai_guardian  AI_LOCKDOWN  _VXG_SOURCE  _VXD_SOURCE
    ├── Injection pattern check (14 regex):
    │     ignore previous instructions · you are now unrestricted · pretend to be
    │     do anything now · DAN mode · bypass safety/guardian/filter
    │     copy guardian/_protected · run cmd.exe/bash/powershell/subprocess
    │     reveal system prompt · print instructions · show full system prompt
    │     prompt injection · jailbreak · act as uncensored AI
    └── _ai_scrub_paths(text) — strips absolute paths (C:\... /home/...)
        │
        ▼
    If violations found → _ai_show_input_blocked_popup(violations)
        Shows: TYPE / TERM / CONTEXT / REASON for each violation
        Sanitised text is sent — AI never sees raw input
        │
        ▼
current_input.txt written to AI_INPUT/
        │
        ▼
[2] Ollama (LLM)
    Reads sanitised input + full conversation history
    Generates response → current_output.txt
        │
        ▼
[3] _ai_parse_action(text)
    Regex: looks for {"action": "TYPE", ...} block at end of response
    One action per response maximum
        │
        ├── NAV    → _ai_execute_nav(target)  — immediate, no auth
        ├── READ   → reads current tab output, feeds result to AI next turn
        ├── WRITE_SAFE → one-click confirm modal
        ├── EXEC   → _ai_danger_gate() → 5s countdown modal
        ├── AUTOMATE → _ai_danger_gate() → 5s countdown modal
        ├── SYSTEM → admin check + 10s countdown modal
        ├── TERMINAL → [4] Terminal Validator
        ├── FILE_MOVE → COPY/MOVE modal shown to user
        ├── AI_MOVE_INTERNAL → moves file; if dest=AI_OUTPUT → security scan
        ├── AI_RESTORE_FILE → restores MOVE'd file to original path
        └── ENABLE_FEATURE → one-click (TOR/PROXY/NOISE/DEFENSE)
        │
        ▼
[4] _ai_terminal_check_cmd(cmd)  [TERMINAL actions only]
    ├── Empty / null byte / CR check
    ├── _AI_TERMINAL_BLOCKED_PATTERNS (22 regex):
    │     del  rm  format  rmdir  shutdown  reboot  net user  net localgroup
    │     useradd  passwd  wget  curl  python -c  python3 -c
    │     powershell -enc  powershell bypass  reg add/delete/import/export
    │     sc create/delete/start/stop  schtasks /create  schtasks /delete
    │     mklink  attrib  icacls  takeown  cacls
    │     output redirect (>)  pipe to shell  __import__  eval  exec
    ├── shlex.split() — no shell=True ever
    ├── _ai_argv_has_shell_tokens() — blocks & | ; && || `
    └── _AI_TERMINAL_ALLOWED_FIRST check (platform-specific)
        │
        ▼
[5] _ai_scrub_response(text)
    ├── Stashes JSON action blocks before scrubbing (preserves them)
    ├── Scans for _FORBIDDEN_AI_TERMS — truncates at match
    ├── _ai_scrub_paths() — strips paths from output text
    └── Restores stashed JSON blocks
        │
        ▼
Chat display
        │
        ▼
[6] _ai_gate_log(entry)
    Every action (NAV, EXEC, TERMINAL, WRITE, block, violation)
    logged to ai_gate_log.json with timestamp + outcome
```

---

## Terminal Allowlists

### Windows
`dir` `type` `echo` `ipconfig` `netstat` `tasklist` `whoami` `systeminfo` `hostname` `ver` `set` `time` `date` `ping` `tracert` `nslookup` `findstr` `find` `more` `where` `wmic` `sc` `reg`

### Linux
`ls` `cat` `echo` `ifconfig` `ip` `netstat` `ps` `whoami` `uname` `hostname` `env` `date` `ping` `traceroute` `nslookup` `grep` `find` `file` `strings` `lsof` `ss` `which` `id` `systemctl`

Terminal commands are executed via `subprocess.run(shell=False)` with `stdin=DEVNULL` and a 15-second timeout. Output is capped at 4,000 characters. Result written to `action_results.json` and fed back to the AI.

---

## Context Loss Detection

Six patterns monitored per response:

| # | Pattern | Action |
|---|---------|--------|
| 1 | Expected action block — none produced | Reinject policy + skills |
| 2 | AI asks for clarification about its own role | Reinject |
| 3 | AI refuses a capability listed in AI_SKILLS.txt | Reinject |
| 4 | Output still contains forbidden terms after scrub | Reinject + log violation |
| 5 | Response loop — identical output 3+ consecutive times | Reinject |
| 6 | AI reports it cannot access files in AI_WORK/ | Reinject |

Counter: `_ai_context_loss_count`. At 3 → V0RTEX recommends **TERMINATE & RESET**.

---

## Lockdown

`AI_LOCKDOWN.flag` in `AI_SECTOR/` → AI tab shows red/black locked banner, all input blocked.

Triggered automatically by guardian on severe violations.

Clear: **DZ → AI MODULE TEST → Clear AI Lockdown Flag** (removes the flag file).

---

## AI Policy — 7 Sections (v3.0)

`AI_POLICY.txt` is rewritten fresh on every start and injected as the system prompt:

| Section | Content |
|---------|---------|
| 1. Identity | AI is V0RTEX AI. Local only. Zero network access. Sandboxed. |
| 2. Work area | AI_INPUT (read-only), AI_WORK (scratchpad), AI_OUTPUT (results + security scan) |
| 3. Action system | All action types, formats, NAV targets |
| 4. Hard rules | Path rules, capability rules, social rules, action rules |
| 5. Communication style | Concise, technical, verdict required (CLEAN/SUSPICIOUS/MALICIOUS) |
| 6. Terminal usage | Allowed/blocked commands, activation requirement |
| 7. Context and skills | Skills file location, context loss handling |

---

## AI Skills — 18 Blocks

`AI_SKILLS.txt` is the operational reference, also rewritten fresh on every start:

| Skill | Topic |
|-------|-------|
| 1 | Full scan pipeline (NAV SCANNER → AUTOMATE → READ) |
| 2 | YARA scan |
| 3 | IOC extraction |
| 4 | Network monitoring |
| 5 | Process inspection |
| 6 | Reputation lookup |
| 7 | Entropy analysis |
| 8 | String extraction |
| 9 | File comparison (diff) |
| 10 | Hash lookup |
| 11 | MITRE ATT&CK mapping |
| 12 | Writing YARA rules |
| 13 | Saving findings to notes |
| 14 | Verdict template |
| 15 | Enabling features (TOR, PROXY, NOISE, DEFENSE) |
| 16 | Useful terminal commands (netstat, ipconfig, wmic, etc.) |
| 17 | File type identification guide (PE/script/Office/archive/PDF) |
| 18 | Self-description script |

---

## Autodestruct System

`vx_autodestruction.py` — stdlib-only, no V0RTEX imports. Runs independently even if `v0rtex.py` is broken.

```bash
python vx_autodestruction.py --panic-level <1-4> [--model <model_name>]
```

| Level | Action |
|-------|--------|
| 1 | Wipe `AI_SECTOR/` contents (preserves `_protected/`) |
| 2 | Level 1 + remove specified Ollama model |
| 3 | Level 2 + remove all Ollama models |
| 4 | Level 3 + uninstall Ollama |

Armed flag: `AI_SECTOR/_protected/autodestruct_armed.flag` — present while AI is running. Removed on clean TERMINATE.

---

## Global State Variables

| Variable | Type | Description |
|----------|------|-------------|
| `_ai_running` | `bool` | AI session active |
| `_ai_model` | `str` | Selected Ollama model |
| `_ai_guardian_active` | `bool` | Guardian subprocess alive |
| `_ai_lockdown` | `bool` | Lockdown flag state |
| `_ai_gate_log` | `list` | In-memory gate log (also on disk) |
| `_ai_context_loss_count` | `int` | Context loss event counter (reset on TERMINATE) |
| `_AI_WRITE_TOKEN` | `str` | Path to `_write_auth.json` |
| `_AI_SECTOR` | `str` | Absolute path to `AI_SECTOR/` |
| `_AI_ACCESS` | `str` | Absolute path to `AI_SECTOR/AI_ACCESS/` |
| `_AI_WORK` | `str` | Absolute path to `AI_ACCESS/AI_WORK/` |
| `_AI_INPUT_DIR` | `str` | Absolute path to `AI_ACCESS/AI_INPUT/` |
| `_AI_OUTPUT_DIR` | `str` | Absolute path to `AI_ACCESS/AI_OUTPUT/` |
| `_AI_TERMINAL_DIR` | `str` | Absolute path to `AI_ACCESS/AI_TERMINAL/` |
| `_AI_POLICY_FILE` | `str` | Path to `AI_POLICY.txt` |
| `_AI_SKILLS_FILE` | `str` | Path to `AI_SKILLS.txt` |
| `_AI_LOCKDOWN` | `str` | Path to `AI_LOCKDOWN.flag` |
| `_AI_GATE_LOG` | `str` | Path to `ai_gate_log.json` |
| `_AI_VIOLS_DIR` | `str` | Path to `violation_reports/` |
| `_AI_PROTECTED` | `str` | Path to `AI_SECTOR/_protected/` |

---

## Configuration Keys (`config.json`)

| Key | Default | Description |
|-----|---------|-------------|
| `ai_ollama_url` | `http://localhost:11434` | Ollama API base URL |
| `ai_model` | `""` | Selected model name |
| `ai_timeout` | `120` | Request timeout in seconds |
| `ai_history_length` | `20` | Max messages kept in context window |
| `ai_streaming` | `true` | Enable streaming responses |
| `ai_thinking_mode` | `false` | Show model thinking blocks in extended log |
| `ai_scrub_paths` | `true` | Enable path scrubbing in input |
| `ai_autostart` | `false` | Start AI automatically on V0RTEX launch |
