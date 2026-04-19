# Tab — LOOK (Lookup)

16 specialized tools for file inspection, data conversion, and code analysis.

---

| Sub-tab | What it does |
|---------|-------------|
| **Hash** | Compute MD5/SHA-1/SHA-256/SHA-512 and optional API lookup |
| **HEX** | Hex viewer with ASCII side panel, offset jump, pattern search |
| **REGEX** | Live regex tester against any file, with match highlighting and export |
| **DOC** | Office file inspector: metadata, macros, OLE objects, external links |
| **SIG** | Magic bytes identifier — detects true file type regardless of extension |
| **BATCH** | Queue multiple files or a folder for scanning; export results |
| **DIFF** | Side-by-side text file diff: additions, deletions, modifications |
| **ARCHIV** | Archive inspector for ZIP, 7z, RAR, TAR, GZ — list and extract entries |
| **MACRO** | VBA macro extractor with suspicious keyword flagging |
| **B64** | Base64 encoder/decoder (standard and URL-safe, auto-padding) |
| **XOR** | XOR brute-force across all 256 keys, scored by readability |
| **BCONV** | Binary/hex/decimal/ASCII converter |
| **JWT** | JSON Web Token decoder — header, payload, signature sections |
| **ROT** | ROT13 and configurable rotation cipher |
| **PE-HDR** | Full PE header dump: DOS header, imports, exports, sections, TLS, signature |
| **UNICODE** | Unicode escape decoder and UTF-8/UTF-16/Latin-1 converter |
| **BINPAT** | Binary pattern search with wildcard support (e.g., `90 ?? 90`) |

---

## Tips

- **SIG** is the fastest check to confirm a file type mismatch (e.g., a `.jpg` that is actually a PE).
- **XOR** → **RULE EDITOR** is a common workflow: decode an XOR-obfuscated string, then write a precise YARA condition.
- **MACRO** flags `Shell`, `WScript`, `CreateObject`, `AutoOpen`, and similar keywords automatically.

---

## Additional Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **Strings** | Extract printable ASCII and Unicode strings from any binary file, with length filter and export |
| **Shellcode** | Analyze raw shellcode: disassemble, detect common patterns (GetProcAddress, VirtualAlloc stubs), extract IOCs |
| **VSS** | List and interact with Windows Volume Shadow Copies — useful for recovering files deleted by malware |
| **Pipes/Mutex** | List active named pipes and mutexes on the system; cross-reference with loaded processes |
| **Schtasks** | Browse Windows scheduled tasks — detect persistence mechanisms added by malware |
| **Prefetch** | Parse Windows Prefetch files from `C:\Windows\Prefetch\` — shows execution history of programs |
| **Fuzzy Hash** | Compute and compare ssdeep/tlsh fuzzy hashes — detect near-duplicate malware samples |
| **Mutex Race** | Test mutex creation race conditions — useful when analyzing malware that uses mutexes as infection markers |
| **Crypto** | Two sub-tabs: **Hash** (compute hashes of text or files) and **Vigenère** (encode/decode Vigenère cipher) |
