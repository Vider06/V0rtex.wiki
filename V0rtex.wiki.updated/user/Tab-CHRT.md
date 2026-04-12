# Tab — CHRT (Charts)

Visual representations of your scan data across three sub-tabs.

---

## Sub-tab: Charts

Live bar and pie charts that update after each scan — verdict distribution over time and proportion across all scanned files.

---

## Sub-tab: ENT (Entropy)

An entropy distribution histogram across all scanned files.

**Entropy reference:**

| Range | Typical Meaning |
|-------|-----------------|
| 0.0 – 3.5 | Plain text, source code |
| 3.5 – 6.5 | Mixed content, some compression |
| 6.5 – 7.5 | Compressed / encrypted sections |
| 7.5 – 8.0 | Packed malware, encrypted payloads |

The histogram helps you prioritize which files warrant deeper inspection.

---

## Sub-tab: HEAT (Heatmap)

A heatmap of threat categories vs file types. Hot colors indicate higher concentrations. Useful for spotting patterns across file types — e.g., all `.dll` files hitting the same YARA category.
