# Tab — NOTES

A built-in scratchpad and reference system for use during analysis sessions.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **NOTES** | Freeform notepad — save analysis notes, observations, IOCs manually |
| **MITRE** | ATT&CK technique reference — browse by tactic, search by keyword or ID |
| **TODO** | Task list for the current investigation |
| **SNIPPETS** | Save and reuse YARA snippets, regex patterns, decode scripts |

---

## Sub-tab: NOTES

- Auto-saves on every keystroke to `notes.txt`
- Supports plain text and Markdown rendering (toggle with button)
- **Export** — save to `.txt` or `.md`
- The AI tab can append to NOTES via `vx.notes.append()` if a plugin is authorized

---

## Sub-tab: MITRE

Offline ATT&CK reference covering all tactics and techniques:

- Browse by tactic: Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, C2, Exfiltration, Impact
- Click any technique to see: description, sub-techniques, detection guidance, mitigation
- Search by keyword or technique ID (e.g., `T1055`)

---

## Sub-tab: TODO

Task list for the current investigation. Each item has:

- Description
- Priority (High / Medium / Low)
- Status (Open / In Progress / Done)

Persisted to `notes_todo.json`.

---

## Sub-tab: SNIPPETS

Save frequently used patterns:

| Type | Examples |
|------|---------|
| YARA strings | Common PE import conditions |
| Regex | IPv4, domain, email patterns |
| IOC formats | MSThreat XML template |
| Scripts | Base64 decode one-liners |

---

## Tips

- Use NOTES as your running investigation log — timestamp entries with the current scan and verdict.
- MITRE reference works fully offline — no internet required.
- SNIPPETS dramatically speeds up YARA rule writing for analysts who write many similar rules.
