# AI System Internals

This page documents the internal architecture of the V0RTEX AI module for advanced users and developers. For end-user documentation, see [AI Assistant Tab](Tab-AI).

---

## Overview

The AI module integrates a local Ollama-hosted language model into V0RTEX. It is entirely optional and self-contained. All AI processing runs on the local machine — no data is sent externally.

The module consists of three layers:

1. **V0RTEX core** — chat UI, config, action dispatcher, logging
2. **V0RTEX Security (Guardian)** — input/output filtering, terminal validation, integrity monitoring
3. **Autodestruct** — armed sentinel, multi-level wipe on panic

---

## Filesystem — Path Constants

```python
_AI_SECTOR        = BASE_DIR / "AI_SECTOR"
_AI_ACCESS        = _AI_SECTOR / "AI_ACCESS"
_AI_WORK          = _AI_ACCESS / "AI_WORK"
_AI_INPUT_DIR     = _AI_ACCESS / "AI_INPUT"
_AI_OUTPUT_DIR    = _AI_ACCESS / "AI_OUTPUT"
_AI_RESULTS_FILE  = _AI_OUTPUT_DIR / "action_results.json"
_AI_CURRENT_INPUT = _AI_INPUT_DIR / "current_input.txt"
_AI_CURRENT_OUTPUT= _AI_OUTPUT_DIR / "current_output.txt"
_AI_TERMINAL_DIR  = _AI_ACCESS / "AI_TERMINAL"
_AI_TERMINAL_LOCK = _AI_TERMINAL_DIR / "TERMINAL_ACTIVE.flag"
_AI_POLICY_FILE   = _AI_ACCESS / "AI_POLICY.txt"
_AI_SKILLS_FILE   = _AI_ACCESS / "AI_SKILLS.txt"
_AI_PROTECTED     = _AI_SECTOR / "_protected"
_AI_GUARDIAN_CFG  = _AI_PROTECTED / "guardian_config.json"
_AI_LOCKDOWN      = _AI_SECTOR / "AI_LOCKDOWN.flag"
ARMED_FILE        = _AI_PROTECTED / "autodestruct_armed.flag"
```

### `_protected/` Contents

| File | Purpose |
|------|---------|
| `vx_ai_guardian.py` | The security layer script, deployed at AI start |
| `vx_ai_guardian_hash.txt` | Hash for V0RTEX launcher integrity check |
| `guardian_hash.txt` | Hash for guardian self-check at runtime |
| `vx_autodestruction_hash.txt` | Hash for autodestruct script |
| `guardian_config.json` | Guardian settings (thresholds, log level, custom terms) |
| `autodestruct_armed.flag` | Present only when armed — checked by autodestruct at run() |
| `file_restore_log.json` | Log of files moved by user/AI — never exposed to AI |

> The contents of `_protected/` are never exposed to the AI model. The AI knows this area as "V0RTEX Security" only.

---

## Startup Sequence

1. **Guardian splash** — 7 animated processes (red/black)
2. **Guardian deployed** — `vx_ai_guardian.py` and hash files written to `_protected/`
3. **Autodestruct splash** — shorter
4. **Autodestruct armed** — `autodestruct_armed.flag` written; `_AI_ARMED = [True]`
5. **"SETTING UP AI" wall** — displayed in chat
6. **Prime session** — policy (truncated to 1200 chars) + skills (800 chars) injected into context, `num_predict: 80`, `timeout: 120s`. Failure = hard stop.
7. **Chat active**

> The guardian does **not** start at V0RTEX boot — only when the user presses **START AI**.

---

## V0RTEX Security (Guardian)

The guardian runs as a separate Python process (`vx_ai_guardian.py`) monitoring the AI session.

**Functions:**
- `_ai_neuron_check()` — detects response loops; max 3 fix attempts, then recommends TERMINATE & RESET
- `_ai_context_watchdog()` — 6 patterns for context loss; triggers policy+skills reinjection
- Guardian scrub — rewrites `current_input.txt` with sanitized content before AI processes it; filters output before display
- Input validation — every terminal command checked against allowlist before execution

**Hash integrity:**  
The guardian checks two hash files on startup:
- `vx_ai_guardian_hash.txt` — "authorized by V0RTEX" hash, written by deploy
- `guardian_hash.txt` — self-check hash

If current file matches `vx_ai_guardian_hash.txt` but not `guardian_hash.txt`, it is a legitimate redeploy → updates `guardian_hash.txt` and continues. If neither matches → `VIOLATION` → lockdown.

**Lockdown:**  
A red/black overlay with ⛔ covers the entire chat frame. A **View Report** button and an **UNLOCK** button are shown in the overlay.

---

## Action System

The AI can trigger V0RTEX actions by outputting structured JSON. Supported action types (non-exhaustive):

| Action | Description |
|--------|-------------|
| `AUTOMATE` / `EXEC_SCAN` | Queue a file for scanning |
| `ENABLE_FEATURE` | Toggle a V0RTEX feature |
| `IMPORT_FILE` / `FILE_MOVE` | Copy or move a file into an AI_SECTOR directory |
| `AI_RESTORE_FILE` | Restore a previously moved file to its original path |
| `AI_MOVE_INTERNAL` | Move files between AI_* directories without a user dialog |
| `NAV` | Navigate V0RTEX to a specific tab |
| `READ` | Read a file in `AI_WORK` |
| `TERMINAL` | Execute a command (guardian-validated) |

After each action, a `[SYSTEM]` message is injected into the chat history so the AI knows the action was executed. If TERMINAL is blocked, the AI receives a specific message with the reason.

Results are stored in `action_results.json`.

---

## Autodestruct (Panic) System

`vx_autodestruction.py` in `VX_FAILSAFE/` — triggered from command line only.

```bash
python vx_autodestruction.py --panic-level <1-4> [--model <model_name>]
```

| Level | Action |
|-------|--------|
| 1 | Wipe `AI_SECTOR/` (default) |
| 2 | Level 1 + `ollama rm <model>` |
| 3 | Level 2 + `ollama rm` all models |
| 4 | Level 3 + uninstall Ollama |

The script checks for `autodestruct_armed.flag` in `run()` — if the flag is absent (AI not started or already terminated), it aborts immediately: `[AUTODESTRUCTION] Not armed — aborting.`

---

## Global State Variables

```python
_AI_SETUP_WALL       = [None]   # wall widget reference
_AI_EXT_CHAT_FILE    = [None]   # extended_chat.log file handle
_AI_THREAD_ALIVE     = [False]  # AI worker thread running
_AI_CHAT_HISTORY     = []       # conversation history
_AI_LAST_PARAMS      = {}       # last params snapshot (logged after every response)
_AI_ARMED            = [False]  # autodestruct armed state
_AI_LOCKDOWN_OVERLAY = [None]   # lockdown overlay widget
_CONTEXT_LOSS_WALL   = [None]   # context loss wall widget
_CONTEXT_LOSS_LOCK   = [False]  # prevents re-entrant context recovery
```

---

## Tab Order

The AI notebook (`_ai_nb`) sub-tabs are ordered as:

```
0: ASSISTANT  1: CONFIG  2: MODELS  3: SETTINGS  4: TERMINAL  5: GUARDIAN
```

> `_tab_ai_host` is declared immediately after the HOME tab — do not move it.

---

## Extended Chat Log

Every AI session writes an `extended_chat.log` file including:

- Full conversation with thinking blocks (if thinking mode enabled)
- After every response: params snapshot (`temperature`, `top_p`, `top_k`, `repeat_penalty`, `num_ctx`, `seed`) and memory snapshot (`history_messages`, `ctx_tokens_est`, `model`, `session_uptime_s`)
- Guardian events

---

## AI Emergency Mode

> **Status:** Planned — implemented as part of the [V0RTEX Panic](V0RTEX-Panic) system.

AI Emergency Mode is a restricted operating mode activated by V0RTEX Panic when `allow_ai_assist` is `True`. It is not accessible from the normal AI interface.

When active:

- The AI system prompt is replaced with `"EMERGENCY ASSISTANT"`
- `AI_POLICY.txt` and `AI_SKILLS.txt` are replaced with emergency-specific versions focused on threat analysis and incident response
- The AI terminal has extended command permissions and full verbose logging
- The AI assists with threat identification and recommended actions during the Panic Step 6 cascade

AI Emergency Mode is terminated automatically when the Panic process completes or is aborted. All Emergency Mode files are wiped and the normal policy/skills are restored.

---

## Known Naming Convention

The AI model is always referred to as the AI or assistant in user-facing contexts. The security layer is called "V0RTEX Security" — the words "guardian" and "autodestruct" are never used in the AI's system prompt, policy, or skills files.
