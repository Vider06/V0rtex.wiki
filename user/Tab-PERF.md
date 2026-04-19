# Tab — PERF (Performance)

Real-time system performance monitor. Refreshes every 5 seconds using a background thread.

---

## Monitored Metrics

CPU % · RAM used/total · Disk I/O (read/write bytes/sec) · Network I/O · Per-process CPU and RAM breakdown.

---

## Tips

- Keep PERF open during sandbox analysis — CPU or network spikes after dropping a file indicate active behavior.
- Sudden disk I/O spikes from unexpected processes can indicate ransomware activity.
