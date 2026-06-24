# AI System Internals

Technical reference for the V0RTEX AI subsystem: file layout, guardian pipeline, autodestruct system, and startup sequence.

---

## Overview

The AI subsystem wraps a local [Ollama](https://ollama.com) instance behind a security layer called V0RTEX Security (the Guardian). All AI activity is isolated to the `AI_SECTOR/` directory. The main `v0rtex.py` process communicates with the AI and the guardian via files — there are no network sockets between components.

---

## Directory Layout

```
AI_SECTOR/
├── _protected/
│   ├── vx_ai_guardian.py       ← guardian subprocess
│   └── vx_autodestruction.py   ← autodestruct system
└── AI_ACCESS/
    ├── AI_WORK/                 ← shared working area (AI can read/write)
    ├── AI_INPUT/
    │   └── current_input.txt   ← sanitized user input
    ├── AI_OUTPUT/
    │   └── current_output.txt  ← AI response
    └── AI_TERMINAL/
        ├── cmd_queue.txt        ← command the AI wants to run
        └── cmd_result.txt       ← result returned to AI
```

`AI_POLICY.txt` and `AI_SKILLS.txt` are written to `AI_WORK/` on every AI startup. These define the model's permitted actions and available capabilities.

---

## Guardian Pipeline

Every message through the AI follows this path:

```
User input
    │
    ▼
[1] Input Sanitizer       ← strips dangerous patterns, path traversal, injections
    │
    ▼
[2] Path Scrubber          ← removes file system paths from input
    │
    ▼
current_input.txt         ← written to AI_INPUT/
    │
    ▼
[3] Ollama (LLM)          ← reads sanitized input, generates response
    │
    ▼
current_output.txt        ← AI writes response to AI_OUTPUT/
    │
    ▼
[4] Action Parser          ← detects structured JSON actions in response
    │
    ├── NAV action         ← tab navigation (e.g., NETWORK/EVTLOG)
    ├── EXEC action        ← file scan (requires EXEC auth modal + 5s countdown)
    ├── TERMINAL action    ── goes to Terminal Validator (step 5)
    └── no action          ── goes directly to Output Filter (step 6)
    │
    ▼
[5] Terminal Validator     ← checks command against allowlist before execution
    │
    ▼
[6] Output Filter          ← removes any leaked paths or forbidden terms from AI response
    │
    ▼
Chat display
    │
    ▼
[7] Gate Log               ── every action logged to ai_gate_log.json
```

---

## Action Types

| Action | Description | Auth required |
|--------|-------------|--------------|
| `NAV` | Navigate to a V0RTEX tab | No |
| `EXEC` | Trigger a scan on a file | Yes — EXEC modal with 5s countdown |
| `TERMINAL` | Run a validated terminal command | Yes — guardian allowlist check |

---

## Context Loss Detection

The guardian monitors for 6 patterns indicating the AI has lost its operational context:

1. Response contains no structured action but was expected
2. AI asks for clarification about its own role
3. AI refuses to perform a capability it was trained for
4. AI output contains forbidden terms after scrubbing
5. Response loop detected (same output 3+ times)
6. AI reports it cannot access files in `AI_WORK/`

On detection: policy and skills are automatically reinjected into the context. If detection fires 3 times in one session, V0RTEX recommends TERMINATE & RESET.

---

## Lockdown

Creating the file `AI_LOCKDOWN.flag` in `AI_SECTOR/` causes the AI tab to show a red/black locked banner and prevents any new interactions. The lockdown can be cleared from **DZ → AI MODULE TEST → Clear AI Lockdown Flag**.

---

## Autodestruct System

`vx_autodestruction.py` is a standalone stdlib-only script (no V0RTEX imports) that accepts panic level flags:

```bash
python vx_autodestruction.py --panic-level <1-4> [--model <model_name>]
```

| Level | Action |
|-------|--------|
| 1 | Wipe `AI_SECTOR/` contents |
| 2 | Level 1 + remove specified Ollama model |
| 3 | Level 2 + remove all Ollama models |
| 4 | Level 3 + uninstall Ollama |

The script is designed to run even if `v0rtex.py` itself is broken or unrunnable.

---

## Global State Variables

| Variable | Type | Description |
|----------|------|-------------|
| `_ai_running` | `bool` | AI session active flag |
| `_ai_model` | `str` | Currently selected model |
| `_ai_guardian_active` | `bool` | Guardian subprocess alive |
| `_ai_lockdown` | `bool` | Lockdown state |
| `_ai_gate_log` | `list` | In-memory gate log (also written to disk) |
| `_ai_context_loss_count` | `int` | Context loss event counter |

---

## Configuration

All AI config is stored in `config.json` under the `ai_*` namespace:

| Key | Description |
|-----|-------------|
| `ai_ollama_url` | Ollama API base URL (default: `http://localhost:11434`) |
| `ai_model` | Selected model name |
| `ai_timeout` | Request timeout in seconds |
| `ai_history_length` | Max messages kept in context |
| `ai_streaming` | Enable streaming responses |
| `ai_thinking_mode` | Show model thinking blocks |
| `ai_scrub_paths` | Enable path scrubbing in input |
| `ai_autostart` | Start AI automatically on V0RTEX launch |
