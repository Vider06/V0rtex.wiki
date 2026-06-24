# Tab — LOOK (Lookup)

A collection of file inspection, data conversion, and code analysis tools. All tools are self-contained — no API calls needed.

---

## Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **Hash** | Compute MD5/SHA-1/SHA-256/SHA-512 with optional API lookup (Quick Hash + Bulk Hash modes) |
| **HEX** | Hex viewer with ASCII side panel, offset jump, pattern search |
| **REGEX** | Live regex tester against any file, with match highlighting and export |
| **DOC** | Office file inspector: metadata, macros, OLE objects, external links |
| **SIG** | Magic bytes identifier — detects true file type regardless of extension |
| **BATCH** | Queue multiple files or a folder for bulk scanning; export results |
| **DIFF** | Side-by-side text file diff: additions, deletions, modifications |
| **ARCHIV** | Archive inspector for ZIP, 7z, RAR, TAR, GZ — list and extract entries |
| **B64** | Base64 encoder/decoder (standard and URL-safe, auto-padding) |
| **XOR** | XOR brute-force across all 256 keys, scored by readability |
| **BCONV** | Binary/hex/decimal/ASCII converter |
| **JWT** | JSON Web Token decoder — header, payload, signature sections |
| **ROT** | ROT13 and configurable rotation cipher |
| **PE-HDR** | Full PE header dump: DOS header, imports, exports, sections, TLS, signature |
| **UNICODE** | Unicode escape decoder and UTF-8/UTF-16/Latin-1 converter |
| **BINPAT** | Binary pattern search with wildcard support (e.g., `90 ?? 90`) |
| **FUZZY** | Rolling fuzzy hash and similarity score between two files (no extra dependencies) |
| **MUTEX** | Mutex race condition tester — useful for malware that uses mutexes as infection markers |

---

## Additional Sub-tabs

| Sub-tab | What it does |
|---------|-------------|
| **Strings** | Extract printable ASCII and Unicode strings from any binary, with length filter and export |
| **Shellcode** | Analyze raw shellcode: disassemble, detect common patterns (GetProcAddress stubs, VirtualAlloc), extract IOCs |
| **VSS** | List and interact with Windows Volume Shadow Copies — useful for recovering files deleted by malware *(Windows only)* |
| **Pipes/Mutex** | List active named pipes and mutexes on the system; cross-reference with running processes *(Windows only)* |
| **Schtasks** | Browse Windows scheduled tasks — detect persistence mechanisms added by malware *(Windows only)* |
| **Prefetch** | Parse Windows Prefetch files from `C:\Windows\Prefetch\` — shows execution history *(Windows only)* |

---

## Tips

- **SIG** is the fastest check to confirm a file type mismatch (e.g., a `.jpg` that is actually a PE).
- **XOR** → **RULE EDITOR** is a common workflow: decode an XOR-obfuscated string, then write a precise YARA condition.
- **MACRO** (inside DOC) flags `Shell`, `WScript`, `CreateObject`, `AutoOpen`, and similar keywords automatically.
- **FUZZY** works without ssdeep or tlsh — it uses a built-in rolling hash so no extra dependencies are needed.
- **BINPAT** supports `??` wildcards for byte-pattern matching, similar to YARA hex strings.
