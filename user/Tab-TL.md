# Tab — TL (Timeline)

Visual scan history chart showing activity over time.

---

## What it shows

- Number of files scanned per time unit (hour / day / week)
- Verdict breakdown per bar: malicious (red), suspicious (orange), clean (green), YARA hit (yellow)
- Hover any bar to see exact counts

---

## Controls

| Control | Effect |
|---------|--------|
| **Granularity** | Switch between hourly, daily, weekly view |
| **Date range** | Filter to a specific date window |
| **Refresh** | Reload from the database |
| **Export** | Save the chart as a PNG image |

---

## Tips

- Use the TL tab after a batch scan to quickly see which time windows had the most detections.
- The chart reads directly from `scan_history.db` — all historical sessions are included, not just the current one.
