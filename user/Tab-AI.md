# Tab — AI

The AI tab integrates a local language model via [Ollama](https://ollama.com) directly into V0RTEX for assisted malware analysis. All processing runs locally — no data leaves your machine.

> **Status:** Optional feature. Requires Ollama installed and a model loaded. Not required for any other V0RTEX functionality.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **ASSISTANT** | Main chat interface with the AI |
| **CONFIG** | Ollama URL, timeout, history length, scrub settings, autostart |
| **MODELS** | Browse and select available Ollama models |
| **SETTINGS** | Guardian settings, log level, streaming, thinking mode |
| **TERMINAL** | Command terminal with allowlist — guardian-validated before execution |
| **GUARDIAN** | Status display and log for V0RTEX Security |

---

## Starting the AI

Press **START AI** in the ASSISTANT sub-tab. V0RTEX runs a startup sequence:

1. V0RTEX Security (Guardian) initialization — animated splash
2. Autodestruct system armed
3. AI policy and skills injected into context
4. Chat becomes active

---

## What the AI Can Do

The AI helps with analysis tasks such as:

- Explaining YARA rule matches or PE header anomalies
- Summarizing IOC extraction results
- Suggesting MITRE ATT&CK mappings for observed behaviors
- Navigating V0RTEX tabs directly via structured actions (`NAV`)
- Reading files from `AI_WORK/` and returning analysis
- Executing terminal commands (guardian-validated before running)

The AI can trigger V0RTEX actions by outputting structured JSON. Results are automatically fed back into the conversation.

---

## Security — V0RTEX Security (Guardian)

The AI runs behind a security layer that:

- Filters all inputs and outputs for dangerous patterns
- Sanitizes `current_input.txt` before the AI processes it
- Validates every terminal command against an allowlist before execution
- Detects context loss (6 patterns) and automatically reinjects policy and skills
- Monitors for response loops — max 3 fix attempts, then recommends TERMINATE & RESET
- Triggers a red/black lockdown overlay on severe violations

**V0RTEX Security is always active when the AI is running.** It cannot be disabled from the UI.

---

## TERMINAL Sub-tab

A command-line terminal inside V0RTEX controlled by the guardian. The AI can request terminal commands, but each one is validated against an allowlist before execution. If blocked, the AI receives an explicit rejection message with the reason.

The terminal can also be used manually — the same allowlist applies.

---

## Terminating the AI

Use the **TERMINATE** button. This:

- Disarms the autodestruct system
- Cleans up the AI sector working files
- Resets the chat history

If the AI becomes unresponsive, use **TERMINATE & RESET** from the GUARDIAN sub-tab.

---

## Autodestruct (Panic)

If the AI sector needs to be wiped urgently, V0RTEX includes a command-line autodestruct system:

```bash
python vx_autodestruction.py --panic-level <1-4> [--model <model_name>]
```

| Level | Action |
|-------|--------|
| 1 | Wipe `AI_SECTOR/` |
| 2 | Level 1 + remove specified model |
| 3 | Level 2 + remove all Ollama models |
| 4 | Level 3 + uninstall Ollama |

See [AI System Internals](AI-Internals) for full technical details.

---

## Tips

- `phi3:mini` is a tested model for lower-end hardware.
- The AI does not have access to your API keys or the contents of `config.json`.
- The **CONFIG** sub-tab lets you adjust the Ollama URL if your instance is on a different port or host.
- Extended chat logs (including thinking blocks if enabled) are written to `extended_chat.log` in `AI_SECTOR/`.
