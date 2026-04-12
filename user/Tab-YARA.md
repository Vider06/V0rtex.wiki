# Tab — YARA

Signature-based detection with two engines, a built-in rule editor, community library, deobfuscation tools, and Sigma viewer.

---

## Engines

V0RTEX selects the best available engine automatically:

| Engine | Notes |
|--------|-------|
| **yara-python** | Classic engine, precompiled wheel preferred |
| **yara-x** | Rust-based, no compiler required |

---

## Sub-tab: YARA (Scanner)

Run YARA rules against any file. Results show rule name, namespace, matched strings with offsets, and rule file path. Right-click any hit to copy strings, open the rule file, or search online.

---

## Sub-tab: LIBRARY

Download community rule sets from GitHub:

| Repository | Focus |
|------------|-------|
| Neo23x0 | General purpose |
| Elastic | Endpoint detection |
| Avast | Malware families |
| JPCERT/CC | APT and targeted attacks |
| VirusTotal | Crowdsourced rules |
| Yara-Rules | Community contributed |
| mikesxrs | Curated collection |

Download state tracked per-repo in `rules_state.json`. Rules stored in `rules/external/`.

---

## Sub-tab: RULE EDITOR

Full YARA authoring with syntax highlighting, compile, test-on-file, and template insertion.

---

## Sub-tab: DEOBF (Deobfuscator)

| Tool | Description |
|------|-------------|
| XOR Brute-force | All 256 single-byte XOR keys, scored by readability |
| Base64 | Decode with auto-correction |
| ROT | ROT13 and configurable rotation |
| Hex Decode | Convert hex to ASCII or bytes |

---

## Sub-tab: SIGMA

Load and browse Sigma `.yml` detection rules for reference during analysis. Read-only — no conversion or deployment.

---

## Tips

- Run the DEOBF tab first on samples with XOR-obfuscated strings, then write precise YARA conditions in the RULE EDITOR based on the decoded output.
- The LIBRARY download is incremental — you can add new repos without re-downloading existing ones.
