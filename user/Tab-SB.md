# Tab — SB (Sandbox)

Dynamic analysis environment: file drop scanning, live process monitoring, and external sandbox integration.

---

## Sub-tab: Auto-Scan

Watches `sandbox_env/drop/` and automatically queues any file dropped into it for a full scan. Enable with the toggle, drop a file, see results in HOME.

---

## Sub-tab: Process

Live process list with right-click menu:

- **Scan** — run V0RTEX analysis on the executable
- **Kill** — terminate the process
- **Inspect** — full detail view: path, parent PID, command line, loaded modules

---

## Sub-tab: File Analyzer

Deep static analysis of a single file: magic bytes, entropy, PE info, strings, IOC extraction, YARA. The fastest way to triage one suspicious file without switching tabs.

---

## Sub-tab: Cuckoo/CAPE

Submit files to a locally running Cuckoo or CAPE sandbox and retrieve behavioral analysis results (process tree, network connections, file drops, registry changes). Configure the API endpoint in **CFG → CONFIGURATION**.

> Cuckoo/CAPE must be separately installed. V0RTEX does not install or manage it.

---

## Tips

- Drop a file into the auto-scan folder, then immediately switch to Process to watch for any new processes that spawn.
- Combine Cuckoo/CAPE dynamic results with V0RTEX static analysis for the most complete picture.
