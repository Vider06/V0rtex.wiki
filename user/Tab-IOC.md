# Tab — IOC

Automatic extraction and intelligence enrichment of indicators of compromise.

---

## Sub-tab: IOC

Automatic extraction from any file:

| Type | Examples |
|------|---------|
| IP addresses | IPv4, IPv6 |
| Domains | Hostnames, FQDNs |
| URLs | Full URLs with path |
| Hashes | MD5, SHA-1, SHA-256 |
| Email addresses | RFC-compliant |
| CVEs | `CVE-YYYY-NNNNN` |
| Registry keys | `HKLM\...`, `HKCU\...` |
| Windows APIs | `VirtualAlloc`, `CreateRemoteThread`, etc. |

Right-click any IOC to look it up in external services.

---

## Sub-tab: EXTRACT

Targeted extraction with custom regex patterns — for non-standard formats or internal infrastructure identifiers.

---

## Sub-tab: MITRE

Maps extracted IOCs to MITRE ATT&CK techniques. Windows API calls are automatically matched to technique IDs (e.g., `CreateRemoteThread` → T1055). Clickable links to the official MITRE website.

---

## Sub-tab: Feed

Import external threat feed files (CSV, JSON, TXT) and cross-reference them against extracted IOCs. Files stored in `threat_feeds/`.

---

## Sub-tab: Reputation

Bulk IP and domain reputation lookup via AbuseIPDB, OTX, GreyNoise, and Shodan simultaneously.

---

## Sub-tab: Secrets

Detects embedded sensitive data: API keys, credentials, private keys, cloud tokens, high-entropy strings. Uses the bundled `secret_scanner.py` module.

---

## Tips

- Run IOC extraction immediately after a positive YARA hit — it quickly maps what the file is communicating with and what techniques it uses.
- Use **Secrets** on any unknown binary — hardcoded credentials are common in commodity malware.
