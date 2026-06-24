# Tab — REP (Reports)

Browse, read, compare, and export V0RTEX scan reports.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **REPORTS** | Browse all saved reports, open or delete individual ones |
| **DIFF** | Side-by-side comparison of two reports — useful for tracking changes between scans of the same file |

---

## Sub-tab: REPORTS

All scan reports are saved to `reports/<timestamp>_<filename>/` as structured text files. The browser shows:

| Column | Description |
|--------|-------------|
| File | Target file name |
| Date | When the scan ran |
| Verdict | Malicious / suspicious / clean / YARA hit |
| Size | Report file size |

**Actions:**
- **Open** — view the full report in the integrated reader
- **Export** — save the report as HTML, PDF, or plain text
- **Delete** — remove the report folder permanently
- **Open Folder** — reveal the report folder on disk

---

## Sub-tab: DIFF

Compare two reports side by side:

- Select a **baseline** report (before)
- Select a **comparison** report (after)
- **Diff** highlights: new findings in red, resolved findings in green, unchanged in grey

Useful for:
- Comparing two samples suspected to be from the same family
- Tracking behavioral changes between versions of the same malware
- Verifying that a clean sample stays clean after a system change

---

## Tips

- Reports are plain text inside the report folder — open them in any editor.
- Use **DIFF** when analyzing a patched or repacked version of a known sample to spot what changed.
- HTML exports are self-contained and can be attached to incident tickets or shared with colleagues.
