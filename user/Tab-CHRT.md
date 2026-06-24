# Tab — CHRT (Charts)

Visual representation of scan data, entropy analysis, and byte distribution heatmaps.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **Charts** | Session statistics visualized: scan totals, verdict distribution, top YARA rules, API hit rates |
| **ENT** | Entropy graph for a selected file — identifies packed sections, encrypted blobs, compressed data |
| **HEAT** | Byte distribution heatmap — visualizes data density and patterns across the file |

---

## Sub-tab: Charts

Bar and pie charts built from the current session database:

| Chart | Shows |
|-------|-------|
| Verdict distribution | Malicious / suspicious / clean / unknown counts |
| Scan volume over time | Files scanned per hour/day |
| Top YARA hits | Most frequently triggered rules |
| API response rate | Success / fail / timeout per API |
| File type breakdown | PE, Office, script, PDF, archive, other |

Charts update live as new scans complete.

---

## Sub-tab: ENT (Entropy)

Plots Shannon entropy across a file in a sliding window. High entropy areas indicate:

| Entropy | Likely content |
|---------|---------------|
| 0.0 – 3.0 | Repetitive data, null bytes, plaintext |
| 3.0 – 6.0 | Structured data, code |
| 6.5 – 7.0 | Compressed data |
| 7.0 – 8.0 | Encrypted or packed data |

**How to use:**

1. Browse to any file
2. Click **Analyze** — entropy graph renders in seconds
3. Click any spike to jump to that offset in the hex viewer (LOOK → HEX)

---

## Sub-tab: HEAT (Heatmap)

Visualizes the full byte distribution of a file as a color-coded grid. Useful for spotting patterns that entropy alone does not reveal:

- Dense dark areas → null padding
- Uniform bright areas → encrypted blob
- Regular patterns → structured data (PE sections, file headers)
- Random noise → packed or encrypted payload

---

## Tips

- Run **ENT** on any file before PE analysis — a uniform 7.9+ entropy score across the entire file often means the PE header is fake and the real payload is packed inside.
- Use **HEAT** alongside **ENT** for a second visual check — combined they make packing/encryption identification very fast.
- The **Charts** tab is a good end-of-session summary tool — screenshot it for incident reports.
