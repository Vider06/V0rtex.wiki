# Tab — NET (Network)

Network analysis and monitoring: live connections, DNS, WHOIS, SSL, port scanning, and packet capture.

---

| Sub-tab | What it does |
|---------|-------------|
| **Connections** | Live TCP/UDP connections with process, remote IP/port, state. Right-click to look up or WHOIS the remote IP |
| **URL Tools** | URL encode/decode, expand shortened URLs, extract all URLs from text |
| **IP/Domain Rep.** | Bulk reputation via AbuseIPDB, OTX, GreyNoise, Shodan, URLScan simultaneously |
| **DNS** | A, AAAA, MX, TXT, NS, CNAME, PTR lookups |
| **WHOIS** | Full WHOIS data with parsed summary for key fields |
| **HTTP Headers** | Raw HTTP response header inspector — fingerprint web infrastructure |
| **SSL/TLS** | Certificate chain viewer: subject, issuer, validity, SANs, fingerprints. Flags self-signed, expired, mismatched |
| **Port Scan** | TCP port scanner with configurable range, timeout, thread count |
| **PCAP** | Start/stop tshark capture, save to `pcap_dumps/`, open in Wireshark (admin required) |

---

## Tips

- Start a PCAP capture, drop a suspicious file in the sandbox, stop the capture, open in Wireshark.
- **SSL/TLS** is useful for C2 identification — look for certificates with unusual issuer chains or very short validity.
- Only scan hosts you are authorized to test.

---

## Additional Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **Ping** | ICMP ping with latency graph — quick reachability check for suspicious hosts |
| **Proxy** | Configure and toggle a local HTTP/HTTPS proxy for routing V0RTEX traffic through an intercepting proxy |
| **TOR** | Route V0RTEX network activity through TOR — requires TOR to be installed separately |
| **Noise Generator** | Generate background network noise to mask analysis traffic — configurable rate and destination patterns |
| **Live Traffic** | Real-time display of active network connections updating every second, with per-connection byte counters |
| **Connection Stats** | Aggregate statistics for the current session: total connections, top remote IPs, protocol breakdown |
| **Event Log** | Windows Security Event Log browser filtered to network-related events (logon, Kerberos, RDP, etc.) |
| **Cert CT** | Certificate Transparency log search — find all SSL certificates issued for a domain, including subdomains |
| **USN** | Parse the Windows NTFS USN (Update Sequence Number) journal — shows file system changes at the NTFS level |
| **Fake C2** | Simulate a C2 server response to trick malware into revealing its communication protocol and payload structure |
