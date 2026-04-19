# Tab — AI Assistant

The AI tab integrates a local AI model (via [Ollama](https://ollama.com)) directly into V0RTEX for assisted malware analysis. All processing runs locally — no data leaves your machine.

> **Status:** The AI module is an advanced optional feature. It requires Ollama to be installed and a model to be running. It is not required for any other V0RTEX functionality.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **ASSISTANT** | Main chat interface with the AI |
| **CONFIG** | Ollama URL, timeout, history length, scrub settings, autostart |
| **MODELS** | Browse and select available Ollama models |
| **SETTINGS** | Guardian settings, log level, streaming, thinking mode |
| **TERMINAL** | Command terminal with allowlist — limited commands, guardian-validated |
| **GUARDIAN** | Status and log of the V0RTEX Security layer |

---

## Starting the AI

Press **START AI** in the ASSISTANT sub-tab. V0RTEX runs a startup sequence:

1. Security layer initialization (animated splash)
2. Autodestruct system armed
3. Policy and skills injected into context
4. Chat becomes active

---

## What the AI Can Do

The AI can help with analysis tasks such as:

- Explaining YARA rule matches or PE header anomalies
- Summarizing IOC extraction results
- Suggesting MITRE ATT&CK mappings for observed behaviors
- Navigating V0RTEX features via voice-like instructions

The AI can trigger certain V0RTEX actions directly (e.g., scan a file, move a file to the work area, enable a feature) when instructed. Results are fed back into the conversation automatically.

---

## Security

The AI runs behind a security layer called **V0RTEX Security** that:

- Filters inputs and outputs for dangerous patterns
- Validates all terminal commands against an allowlist before execution
- Detects context loss and automatically reinjects policy and skills
- Monitors for response loops and halts with a recovery prompt if detected
- Uses a lockdown overlay (red screen) on severe violations

**V0RTEX Security is always active when the AI is running.** It cannot be disabled from the UI.

---

## Terminating the AI

Use the **TERMINATE** button. This:

- Disarms the autodestruct system
- Cleans up the AI sector working files
- Resets the chat history

If the AI becomes unresponsive, use **TERMINATE & RESET** from the neuron popup or the GUARDIAN sub-tab.

---

## Autodestruct (Panic)

If the AI sector needs to be wiped urgently (e.g., the AI has been compromised or is in an unrecoverable state), V0RTEX includes an autodestruct system. This is triggered from the command line, not from the UI. See [AI System Internals](AI-Internals) for technical details.

For a broader emergency involving V0RTEX itself (not just the AI sector), see [V0RTEX Panic](V0RTEX-Panic).

---

## Tips

- The **CONFIG** sub-tab lets you adjust the Ollama URL if your instance is on a different port or host.
- For best results, use a model with good instruction-following — `phi3:mini` is a tested option for lower-end hardware.
- The AI does not have access to your API keys or the contents of `config.json`.
