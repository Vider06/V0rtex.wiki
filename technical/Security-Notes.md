# Security Notes

## Administrator Rights

| Feature | Admin required? |
|---------|----------------|
| Full process monitoring | Yes |
| PCAP capture | Yes |
| System Check (SFC, DISM, Defender) | Yes |
| System Fixer | Yes |
| Writing Defender exclusions | Yes |
| Service start/stop | Yes |
| Self-defense | Yes (recommended) |
| Static analysis, YARA, IOC, hash lookup | No |
| API lookups | No |
| Report generation | No |

---

## AV False Positives

V0RTEX may be flagged because it contains strings and logic resembling malware behavior (process monitoring, PCAP, PowerShell commands, self-defense). Sensitive commands are assembled at runtime from string fragments to reduce static pattern matches.

The setup wizard adds the install folder to Defender exclusions automatically. If Defender re-flags after a definition update, re-run from the **SETUP** tab or add the exclusion manually.

---

## API Key Storage

Keys are stored in plain-text `config.json`. V0RTEX does not encrypt them at rest.

- Never share `config.json` or include it in screenshots or bug reports
- If a key is exposed, revoke and rotate it immediately in the service dashboard

---

## Network Behavior

V0RTEX makes outbound HTTPS connections only when:
- An API lookup is triggered
- The updater checks GitHub
- YARA community rules are downloaded

V0RTEX never exfiltrates files, results, or any data. It never connects to any V0RTEX-specific server. It does not run in the background when closed.

---

## Quarantine

Quarantined files are **moved** to `quarantine/` — not deleted, not encrypted. They remain fully accessible (and executable) in that directory. Never open quarantined files on a production machine.

---

## Analysis Environment

V0RTEX is designed for use on a **dedicated analysis machine or VM**. Recommended setup:
- Windows 10/11 VM (VMware, VirtualBox, Hyper-V)
- Snapshots taken before each analysis session
- Network isolated or behind a controlled gateway
