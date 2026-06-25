# V0RTEX Panic
> **INFO!** This system is deprecated at this point. I have implemented it at a good 86% we can say. Still, VSEAS will take the spot. This will be used as a immediate fallback.

> **Status:** Planned — dedicated implementation session. Not yet part of `v0rtex.py`.

V0RTEX Panic is an emergency response system (`v0rtex_utils/panic_module.py`) designed for situations where V0RTEX itself may be compromised, under attack, or in an unrecoverable state. It orchestrates a controlled multi-step response that escalates progressively — from isolation and analysis through to full self-destruction if necessary.

Panic is the last resort. It is not a troubleshooting tool.

---

## Token System

Panic uses a dedicated token system separate from the Admin Manager.

| Property | Value |
|----------|-------|
| Length | 250 characters, split into 5 parts of 50 |
| Lifetime | Regenerated at every V0RTEX session start and after every panic event |
| Scope | Each internal thread receives a unique per-thread token for broadcast |
| Admin Manager token | 300-character token, generated separately when contacting the Admin Manager |

---

## Panic Steps

Panic executes eight steps in sequence. Each step only runs if the previous one completed or failed gracefully.

### Step 1 — Main Thread Announcement

The panic signal is sent to the main V0RTEX thread.

- Main thread accepts the panic signal
- Returns: `is_admin`, `pid`, current application state
- All non-essential UI is frozen

### Step 2 — Internal Thread Broadcast

Every internal V0RTEX thread is notified using its unique per-thread token.

- Each thread updates `panic_state.json` with `state: "panic_mode"`
- Threads stop processing normal work and respond only to panic commands from this point forward

### Step 3 — Admin Manager Notification

Panic contacts the [Admin Manager](Admin-Manager) using a 300-character token and requests an **Unmanaged Hook** without immediate revocation (needed for the operations in later steps).

Fallback cascade if the Admin Manager is unavailable or the Unmanaged Hook fails:

```
Normal Hook → elevated threads → COM elevation →
token duplication from winlogon → UAC 20s countdown →
proceed without admin with warning
```

If all fallbacks fail, Panic continues without admin rights and logs a warning.

### Step 4 — External Panic Unit Construction

Panic builds and deploys a self-contained external unit that operates independently of V0RTEX:

- Reconstructs the V0RTEX Security layer (`vx_ai_guardian.py`) and the autodestruct module
- Arms them with the standard splash sequence (same as normal AI startup)
- This unit persists even if V0RTEX itself is terminated during later steps

### Step 5 — Thread Isolation

All V0RTEX threads enter full isolation:

- They stop responding to normal V0RTEX signals
- They respond only to Panic commands (authenticated with the per-thread token)
- Network activity from non-Panic threads is suspended

### Step 6 — Problem Identification

An unrestricted admin terminal is opened for manual investigation.

Automated fallback cascade runs in parallel:

```
V0RTEX Security layer →
Autodestruct module →
AI Emergency Mode →
Windows Defender API →
Other installed AV engines
```

Each layer attempts to identify and isolate the threat. Results are written to `panic_report.json`.

### Step 7 — Global Fallback

If Step 6 does not resolve the situation:

- Windows Defender full scan triggered via API
- All other detected AV engines on the system are also invoked
- Results aggregated into `panic_report.json`

### Step 8 — Self-Destruction (Last Resort)

The final step. Only reached if all previous steps fail to contain the situation.

Actions performed in order:

1. Remove the V0RTEX install folder from Windows Defender exclusions
2. Copy the destruction module to `%TEMP%` (so it can run after V0RTEX files are gone)
3. Delete the entire V0RTEX installation directory

This step is irreversible. After Step 8, V0RTEX is gone from the system.

---

## Parameters

Panic accepts the following parameters when triggered:

| Parameter | Type | Description |
|-----------|------|-------------|
| `panic_level` | int 1–4 | How far to escalate (1 = isolate only, 4 = full destruction) |
| `trigger_source` | string | What triggered the panic (logged in `panic_report.json`) |
| `allow_ai_assist` | bool | Whether AI Emergency Mode is allowed in Step 6 |
| `allow_destruction` | bool | Whether Step 8 (self-destruction) is permitted |

`allow_destruction` must be explicitly set to `True` — it defaults to `False`. Step 8 is never reached accidentally.

---

## AI Emergency Mode

When `allow_ai_assist` is `True` and the AI is available, Panic can invoke **AI Emergency Mode**:

- The AI system prompt changes to `"EMERGENCY ASSISTANT"`
- Policy and Skills files are replaced with emergency-specific versions
- The AI terminal has extended permissions (more commands allowed, full verbose logging)
- The AI assists with threat identification and recommended actions in Step 6

AI Emergency Mode is terminated automatically when Panic completes or is aborted.

---

## panic_state.json

Written by Step 2 and updated throughout the panic process. Location: V0RTEX work directory.

```json
{
  "state": "panic_mode",
  "panic_level": 2,
  "trigger_source": "guardian_lockdown",
  "step_current": 6,
  "steps_completed": [1, 2, 3, 4, 5],
  "is_admin": true,
  "allow_destruction": false,
  "timestamp": "2025-01-01T12:00:00"
}
```

---

## Relationship to Other Systems

| System | Role during Panic |
|--------|------------------|
| [Admin Manager](Admin-Manager) | Provides the Unmanaged Hook in Step 3 |
| V0RTEX Security (guardian) | Reconstructed as part of the external unit in Step 4; used in Step 6 fallback cascade |
| Autodestruct | Reconstructed in Step 4; armed for use in Step 6 cascade |
| AI Emergency Mode | Optional assist in Step 6 |
