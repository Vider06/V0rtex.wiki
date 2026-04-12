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
