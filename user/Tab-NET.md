# Tab — NET (Network)

Network analysis and monitoring: live connections, DNS, WHOIS, SSL, port scanning, packet capture, and more.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **CONNECTIONS** | Live TCP/UDP connections with process, remote IP/port, state. Inline filters for process name and port. Right-click to look up or WHOIS the remote IP |
| **URL TOOLS** | URL encode/decode, expand shortened URLs, extract all URLs from text |
| **IP/DOMAIN REP.** | Bulk reputation via AbuseIPDB, OTX, GreyNoise, Shodan, URLScan simultaneously |
| **DNS** | A, AAAA, MX, TXT, NS, CNAME, PTR lookups |
| **WHOIS** | Full WHOIS data with parsed summary for key fields |
| **HTTPHDR** | Raw HTTP response header inspector — fingerprint web infrastructure |
| **SSL** | Certificate chain viewer: subject, issuer, validity, SANs, fingerprints. Flags self-signed, expired, mismatched |
| **PORTSCAN** | TCP port scanner with configurable range, timeout, thread count |
| **PCAP** | Start/stop tshark capture, save to `pcap_dumps/`, view summary/packets/conversations/IOCs |
| **PING** | ICMP ping with latency graph — quick reachability check for suspicious hosts |
| **PROXY** | Configure and toggle a local HTTP/HTTPS proxy for routing V0RTEX traffic through an intercepting proxy |
| **TOR** | Route V0RTEX network activity through TOR — requires TOR to be installed |
| **NOISE GEN** | Generate background network noise to mask analysis traffic — configurable rate and destination patterns |
| **LIVE TRAFFIC** | Real-time display of active network connections, updating every second with per-connection byte counters |
| **CONN STATS** | Aggregate session statistics: total connections, top remote IPs, protocol breakdown |
| **EVTLOG** | Windows Security Event Log browser filtered to network-related events (logon, Kerberos, RDP, etc.) *(Windows only)* |
| **CERT CT** | Certificate Transparency log search via crt.sh — find all SSL certificates issued for a domain, including subdomains |
| **USN** | Parse the Windows NTFS USN (Update Sequence Number) journal — shows file system changes at the NTFS level *(Windows only)* |
| **FAKE C2** | Simulate a C2 server response to trick malware into revealing its communication protocol and payload structure |

---

## CONNECTIONS — Inline Filters

The Connections sub-tab has two live filters directly in the panel:

| Filter | Description |
|--------|-------------|
| **Filter process** | Show only connections from processes matching the entered name |
| **Filter port** | Show only connections on the specified port |

Use **Apply** to filter, **Clear** to reset both filters and refresh.

---

## Tips

- Start a PCAP capture, drop a suspicious file in the sandbox, stop the capture — the PCAP sub-tab shows a full breakdown of packets, conversations, and extracted IOCs.
- **SSL** is useful for C2 identification — look for certificates with unusual issuer chains or very short validity periods.
- **CERT CT** via crt.sh reveals subdomain infrastructure even when the main domain looks clean.
- **USN** shows file creation and deletion events at the filesystem level — useful for detecting dropped files that were immediately deleted.
- Only scan hosts you are authorized to test.
