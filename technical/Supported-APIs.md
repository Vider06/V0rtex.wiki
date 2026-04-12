# Supported APIs

Eight integrated external services. All are optional. Keys configured in **CFG → API KEYS**, stored in `config.json`.

---

| Service | Free tier | Used for |
|---------|-----------|---------|
| [VirusTotal](https://www.virustotal.com) | Yes (rate limited) | File scan, hash lookup, bulk batch, URL scan, rescan scheduling |
| [MalwareBazaar](https://bazaar.abuse.ch) | Yes | Hash lookup, malware family, first-seen date |
| [AbuseIPDB](https://www.abuseipdb.com) | Yes (rate limited) | IP abuse confidence score, report history |
| [URLScan.io](https://urlscan.io) | Yes | URL rendering, DOM analysis, redirects |
| [AlienVault OTX](https://otx.alienvault.com) | Yes | IOC reputation, pulses, threat context |
| [Shodan](https://www.shodan.io) | Limited | Open ports, services, banners, CVEs |
| [GreyNoise](https://www.greynoise.io) | Yes (community) | IP noise classification, intent, tags |
| [HybridAnalysis](https://www.hybrid-analysis.com) | Yes | Sandbox submission and behavioral results |

---

## API Call Behavior

- All calls are made over HTTPS directly from your machine
- Keys are never sent to any V0RTEX server — there is no V0RTEX server
- Rate limiting handled by the **Request delay** setting in **CFG → CONFIGURATION**
- A failing API call (timeout, rate limit, invalid key) is logged and skipped — it never blocks a scan
- Individual APIs can be enabled/disabled per scan in **SET → Scan**
