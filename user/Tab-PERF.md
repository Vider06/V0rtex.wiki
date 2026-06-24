# Tab — PERF (Performance)

Real-time system performance monitor. Useful during dynamic analysis sessions to detect resource abuse by the sample being studied.

---

## Displayed Metrics

| Metric | Description |
|--------|-------------|
| **CPU usage** | Per-core and overall CPU percentage |
| **RAM usage** | Used / available / total, with usage percentage |
| **Disk I/O** | Read and write bytes per second per disk |
| **Network I/O** | Sent and received bytes per second per interface |
| **V0RTEX RAM** | Memory used by the V0RTEX process itself |
| **Top processes** | Sorted by CPU, refreshed every second |

---

## Tips

- Watch CPU and disk I/O spikes after dropping a sample in the sandbox — sudden activity often indicates the sample is running something.
- V0RTEX itself is lightweight when idle — if RAM climbs unexpectedly, check the DEBUG log for background threads that may have stalled.
- The top processes list updates every second — use it instead of Task Manager while the sandbox is running.
