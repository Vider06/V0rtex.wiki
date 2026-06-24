# Tab — IOC

Automatic extraction and intelligence enrichment of indicators of compromise, plus IMPHASH analysis and RAT config extraction.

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

## Sub-tab: REPUT

Bulk IP and domain reputation lookup via AbuseIPDB, OTX, GreyNoise, and Shodan simultaneously.

---

## Sub-tab: IMPHASH

Computes the PE import hash (imphash) for a file — a fingerprint of its imported DLL functions used for malware family clustering.

| Feature | Details |
|---------|---------|
| Single file | Browse and compute imphash instantly |
| Bulk mode | Process an entire folder, export results |
| VT link | Generates a direct VirusTotal search URL for the imphash |
| Requires | `pefile` (installed by setup wizard) |

Imphash is particularly effective at grouping samples from the same malware family even when they have different file hashes.

---

## Sub-tab: MITRE

Maps extracted IOCs to MITRE ATT&CK techniques. Windows API calls are automatically matched to technique IDs (e.g., `CreateRemoteThread` → T1055). Clickable links to the official MITRE website.

---

## Sub-tab: SECRETS

Detects embedded sensitive data: API keys, credentials, private keys, cloud tokens, high-entropy strings. Uses the bundled `secret_scanner.py` module.

---

## Sub-tab: FEEDS

Import external threat feed files (CSV, JSON, TXT) and cross-reference them against extracted IOCs. Files stored in `threat_feeds/`.

---

## Sub-tab: STATS

Aggregate statistics across all extracted IOCs for the current session: counts by type, top domains, top IPs.

---

## Sub-tab: IOCEXP

Export extracted IOCs in structured formats: CSV, JSON, STIX — ready for import into SIEMs or threat platforms.

---

## Sub-tab: SCORE

Composite threat score (0–100) for the analyzed file based on IOC reputation, count, and type weighting. Scores are saved to the scan database and visible in CFG → SCAN HISTORY.

---

## Sub-tab: CORRELATE

Cross-reference IOCs from multiple scan sessions to find shared infrastructure — IPs or domains appearing in more than one sample. Useful for campaign tracking.

---

## Sub-tab: CONFIG — RAT Config Extractor

Extracts embedded C2 configuration from known RAT families directly from binary samples:

| Family | Extracted fields |
|--------|----------------|
| **AgentTesla** | SMTP credentials, email targets |
| **AsyncRAT** | C2 host/port, mutex, AES key |
| **njRAT** | C2 host/port, campaign ID, mutex |
| **RedLine** | C2 endpoint, build tag |

---

## Sub-tab: ACTOR

Maps extracted IOCs to known threat actor profiles and campaigns via OTX and AbuseIPDB. Shows associated pulses, TTPs, and historical context.

---

## Sub-tab: GEOIP

Geolocates extracted IP addresses: country, ASN, organization. Displayed as a table and optionally on a map view.

---

## Sub-tab: TIMELINE

Chronological timeline of behavioral IOCs — useful when combined with sandbox output to correlate network activity with process events.

---

## Tips

- Run IOC extraction immediately after a positive YARA hit — it quickly maps what the file is communicating with and what techniques it uses.
- Use **SECRETS** on any unknown binary — hardcoded credentials are common in commodity malware.
- Use **CORRELATE** across multiple samples from the same incident to identify shared C2 infrastructure.
- **IMPHASH** is most useful for PE files — non-PE files will return no results.
