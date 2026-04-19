# Tab — SET (Global Settings)

All global preferences in nine categories. Changes save immediately to `config.json`.

---

| Category | Key settings |
|----------|-------------|
| **Interface** | Theme, font size, tab layout, window behavior |
| **Scan** | Scan depth, auto-report, timeout, hash algorithms, parallel threads |
| **Privacy** | Auto-send to VT, anonymous mode (strips paths from reports), log retention |
| **Paths** | Override rules, reports, quarantine, PCAP, drop folder paths |
| **Network** | API timeout, retry count, rate limiting delay, proxy |
| **Defense** | Auto-quarantine threshold, watchdog sensitivity, self-defense toggle |
| **Notifications** | Desktop alerts, sound, email (requires SMTP config) |
| **Advanced** | Debug verbosity, experimental features, performance mode |
| **Automatic Actions** | Post-scan automation: auto-VT, auto-report, auto-quarantine, auto-IOC, auto-MITRE |

---

## Tips

- Enable **anonymous mode** in shared or corporate environments to avoid logging paths that may contain sensitive data.
- **Automatic Actions** lets you build a fully automated triage pipeline with no manual steps.
