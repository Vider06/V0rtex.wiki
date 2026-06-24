# Tab — YARA

Full YARA scanning engine with rule library manager, rule editor, deobfuscator, and Sigma rule support.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **YARA** | Main scanner: select a file, run all loaded rules, view matches |
| **RULE EDITOR** | Write, test, and save custom YARA rules with syntax highlighting |
| **DEOBF** | String deobfuscator — helps clean malware strings before writing detection rules |
| **SIGMA** | Sigma rule viewer and converter |

---

## Sub-tab: YARA (Scanner)

The scanner loads all rules from `V0RTEX_v*/yara_rules/` and compiles them on startup.

- Select a file or paste raw bytes
- **Scan** — runs all compiled rules against the target
- Matches show: rule name, matched strings, offsets, tags, description
- Right-click a match → add to YARA Hits counter, jump to hex offset

### Inside YARA: Library sub-tabs

The YARA scanner sub-tab has its own internal notebook:

| Sub-tab | Purpose |
|---------|---------|
| **LIBRARY** | Browse, enable/disable, and download YARA rule sets from popular community repositories |
| **LOG** | Rule compilation log — errors and warnings per rule on startup |
| **EDITOR** | Quick inline editor for fast edits without switching to the main RULE EDITOR |

---

## Sub-tab: RULE EDITOR

Full rule editor with:

- Syntax highlighting for YARA keywords, strings, conditions
- Live syntax validation — errors shown inline
- **Test** button — runs the rule against a file immediately
- Save to local rules folder
- Import existing `.yar` files

### Rule structure reference

```yara
rule ExampleRule : tag1 tag2 {
    meta:
        description = "Description here"
        author      = "YourName"
        date        = "2026-06-01"
    strings:
        $s1 = "suspicious_string"
        $h1 = { 4D 5A ?? ?? 00 00 }
        $r1 = /regex_pattern/
    condition:
        uint16(0) == 0x5A4D and
        filesize < 2MB and
        ($s1 or $h1) and
        $r1
}
```

---

## Sub-tab: DEOBF

Attempts to clean obfuscated strings found in malware samples:

- XOR decode with brute-force key search
- Base64 decode
- ROT13
- Stack string reconstruction (partial)
- Output ready to paste directly into a YARA string definition

---

## Sub-tab: SIGMA

Browse and view Sigma rules. V0RTEX includes a built-in converter that translates Sigma rules to YARA format where applicable (primarily string-based conditions).

---

## YARA Engine Notes

V0RTEX uses a three-stage YARA installation to guarantee compatibility with Python 3.12+:

1. `yara-python-wheel` — pre-compiled wheel, fastest install, requires no build tools
2. `yara-x` via shim — alternative engine with API-compatible shim layer
3. Source compile via VS Build Tools — last resort, requires confirmation

The installed engine is shown in the LIBRARY log on startup. Both `yara-python` and the `yara-x` shim produce identical results from V0RTEX's perspective.

---

## Tips

- Use **LIBRARY** to download community rule sets (e.g., ESET, Neo23x0, CAPE). Rules are stored in `yara_rules/` and automatically compiled on next startup.
- Use **DZ → Force Recompile** after adding or editing many rules to refresh the compiled cache.
- Write narrow, specific rules using hex patterns and file size conditions to avoid false positives on legitimate software.
- Use **DEOBF** first on any sample with suspicious strings before writing detection rules — decoded strings produce much better signatures.
