# Security Notes

Important security information for running V0RTEX safely.

---

## Use V0RTEX on an Isolated Machine

V0RTEX is a power tool. It opens, parses, and inspects untrusted files using static techniques, but it also:

- Manages system-level operations (network capture, process control, registry access)
- Has a sandbox that can execute files
- Stores API keys in plain text

**Recommended:** Run V0RTEX on a dedicated analysis VM or air-gapped lab machine, not on a primary workstation.

---

## Privilege Model

V0RTEX uses a trampoline pattern for admin operations — the main window runs at user level:

1. A small stdlib-only script is written to the system TEMP folder
2. Launched via `ShellExecute` with `runas` (UAC prompt)
3. The trampoline performs the privileged action, then launches V0RTEX at user level and self-deletes
4. The admin process exits immediately — it does not persist

The main V0RTEX window runs at user level. Only specific operations trigger UAC.

**Operations requiring admin:**

- Windows Defender exclusion management
- SFC / DISM system integrity checks
- Raw PCAP capture via tshark
- Controlled Folder Access bypass
- Some registry reads and process tree inspection
- Reinstall / uninstall

---

## External Communications

V0RTEX only makes outbound connections when you explicitly trigger a lookup. There is no telemetry, no analytics, no background upload of any kind.

Services contacted:

| Service | Trigger |
|---------|---------|
| VirusTotal | File/URL scan button |
| Shodan | IP/host lookup |
| AbuseIPDB | IP reputation check |
| URLScan.io | URL submission |
| MalwareBazaar | Hash lookup |
| AlienVault OTX | Threat intelligence |
| GreyNoise | IP context |
| GitHub | Version check and update download |
| wireshark.org | tshark version check during setup |
| torproject.org | Only if you use the TOR install button |

No executable code is fetched from GitHub without your explicit click to apply an update.

---

## API Key Storage

Keys are stored in plain text in `config.json` inside the install directory.

- Never transmitted anywhere except the respective API endpoints
- Never written to any log file
- Automatically censored from logs if "Auto-censor logs" is enabled
- **Never commit `config.json` to a public repository**

---

## Log Privacy

Log files in `v0rtex_utils/debug_log/` may contain:

- File paths (which expose your system username)
- IP addresses seen in analyzed files
- Hostnames and domain names from analyzed files
- Scanned file names

Enable **Auto-censor logs** in SET → Privacy to redact this data automatically. Uncensored originals are saved in `debug_log/UNCENSORED/` if you need them.

---

## AV False Positives

V0RTEX may trigger AV engines due to:

- YARA rule strings that match malware patterns
- PowerShell command fragments assembled at runtime (intentional — reduces static AV hits)
- `ctypes` calls to `VirtualAlloc`, `NtQueryInformationProcess`, etc.
- PE parsing and entropy analysis code
- Quarantine and process-termination capabilities

The setup wizard automatically adds the install folder to Windows Defender exclusions. If Defender flags `v0rtex.py` after download, add it manually.

SHA-256 hashes for every release are published on the [Releases](https://github.com/Vider06/V0rtex/releases) page — verify before running.

---

## Analyzed Files

Static analysis operations are read-only and safe:

- SHA-256/MD5/SHA-1 hashing
- PE header parsing via `pefile`
- Entropy calculation
- String extraction
- YARA rule matching
- Hex viewer
- IOC extraction
- MITRE mapping

The Sandbox tab and Cuckoo/CAPE integration can execute files. When used, execution happens on your machine or your Cuckoo/CAPE instance — not inside V0RTEX itself. The author is not responsible for damage caused by running malware through the sandbox.

---

## Reporting Vulnerabilities

Do **not** open a public GitHub issue for security vulnerabilities in V0RTEX itself.

Report via **GitHub private security advisory**:
[Security → Report a vulnerability](https://github.com/Vider06/V0rtex/security/advisories/new)

Include: V0RTEX version, Python version, OS build, reproduction steps, privilege level required.

Response target: 7 days. Patch target for critical issues: 30 days.
