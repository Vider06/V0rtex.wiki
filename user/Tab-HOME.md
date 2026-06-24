# Tab — HOME

The HOME tab is the main dashboard of V0RTEX. It gives a real-time overview of your session at a glance and provides quick navigation to every other tab.

---

## Sub-tabs

| Sub-tab | Description |
|---------|-------------|
| **DASHBOARD** | Live counters, recent scans table, quick actions panel, threat level bar |
| **INFO** | V0RTEX build info, API list, feature summary |
| **README** | In-app README viewer |

---

## Live Scan Counters

| Counter | Description |
|---------|-------------|
| **Total** | Total files scanned this session |
| **Malicious** | Files flagged as malicious |
| **Clean** | Files that passed all checks |
| **YARA Hits** | Total YARA rule matches |
| **Queue** | Files currently waiting to be scanned |
| **Active APIs** | Number of threat APIs currently responding |

---

## Threat Level Bar

A visual indicator of the overall threat level for the current session. Updates dynamically based on the ratio of malicious to clean files and YARA hit severity.

---

## Recent Scans Table

Shows the most recent scan results with file name, verdict, detection count, timestamp, and YARA hits. Clicking any row opens the full scan report popup for that file.

---

## Quick Actions Panel

| Button | Action |
|--------|--------|
| **Add File** | Queue a single file for scanning |
| **Add Folder** | Queue all files in a folder |
| **Scan URL** | Submit a URL for reputation lookup |
| **Sandbox** | Open the Sandbox tab with a file pre-loaded |
| **AutoScan** | Toggle automatic scanning of the drop folder |
| **Watch Folder** | Configure and start folder watching |

---

## Tips

- Use **Add Folder** to batch-scan a directory — results appear as each file finishes.
- **AutoScan** + **Watch Folder** turns V0RTEX into a passive monitor: drop files into the watched folder and results appear automatically.
- The **INFO** sub-tab shows the full API list and feature summary without leaving the dashboard.
