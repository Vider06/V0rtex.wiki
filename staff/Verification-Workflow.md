# Verification Workflow

Step-by-step guide for S.E.A. members reviewing a plugin submission.

---

## 1. Receive Submission

Developer submits via the `V0rtex-Plugin-Official` repository following that repo's submission process. Each submission includes the plugin `.py` file and a description of what it does and why it needs its declared permissions.

---

## 2. Header Check

Parse the first 15 lines manually. Verify every field:

```python
# V0RTEX Plugin
# Name:                   ← unique, descriptive
# Version:                ← semver
# Author:                 ← must match GitHub username
# Description:            ← one line, accurate
# Dependencies:           ← none or exact PyPI names
# Class:                  ← must be Unverified for new submissions
# Elevated-Permissions:   ← none unless Elevation Request was approved first
# Background-Network:     ← yes or no
# Background-Endpoints:   ← none if no; domain list if yes
# Min-V0RTEX-Version:     ← valid semver ≤ current release
```

| Check | Issue if fails |
|-------|---------------|
| All 10 fields present | Reject — incomplete header |
| `Class: Unverified` on new submission | Reject — class is set by S.E.A., not the developer |
| `Min-V0RTEX-Version` valid and reachable | Level 1 if slightly wrong; reject if completely invalid |
| `Background-Network: yes` → `Background-Endpoints` not `none` | Reject — cannot approve undeclared endpoints |
| `Elevated-Permissions` — all entries in valid catalogue | Reject — unknown permissions |
| `Dependencies` lists everything actually imported | Level 2 if undeclared imports found in step 5 |

---

## 3. Code Review

Manual line-by-line review. Check everything.

**Imports:**
- Every third-party import must be in `Dependencies`
- Flag stdlib modules used in dangerous ways (`subprocess`, `ctypes`, `socket`, `winreg`)

**File I/O:**
- All writes must go through `vx.fs.write_file()` or to `.txt`/`.md` in plugin subfolder
- Any `open()` call writing outside the plugin subfolder = Level 2+

**Network:**
- User-triggered requests: acceptable
- Background threads making requests without `net.background` = Level 2
- Contacted domains not in `Background-Endpoints` = Level 2

**Threads:**
- `on_unload()` must stop all threads the plugin starts
- Missing `on_unload()` with threads = Level 1 (first notice)

**V0RTEX internals:**
- Any attempt to import, read, or modify `v0rtex.py` = Level 3
- Any monkey-patching of V0RTEX state = Level 3

**Obfuscation:**
- Any obfuscated code (encoded strings, eval chains, import tricks) = Level 3, immediate

**Forbidden patterns (from malware scanner):**
`subprocess.call` `os.system` `eval(` `exec(` `compile(` `__import__` `ctypes` `socket.connect` `urllib.request.urlopen` `requests.post/get` `base64.b64decode` `marshal.loads` `pickle.loads` `shutil.rmtree` `os.remove` `winreg` `DeleteFile` `FormatDisk`

If any of these appear and the plugin is not Elevated, investigate the use case. If Elevated and the use case is legitimate, document it.

---

## 4. Dependency Audit

In a clean environment (fresh virtualenv):

```bash
pip install <declared dependencies>
python -c "import <each one>"
```

Verify every declared dependency is real and installable. Then run:

```bash
python -c "import ast; tree = ast.parse(open('plugin.py').read()); [print(n.module) for n in ast.walk(tree) if isinstance(n, ast.ImportFrom)]"
```

Cross-reference actual imports with the header. Undeclared third-party imports = Level 2.

---

## 5. Test Run

Run the plugin in a sandboxed V0RTEX test instance:

- Does it import without errors?
- Does `on_load()` complete cleanly?
- Does `run()` behave as described in the header?
- Does it complete without blocking the main thread?
- Does `on_unload()` terminate all threads (verify via `threading.enumerate()`)?
- Does it write files only to its own subfolder?
- Are there any unexpected outbound network connections during load?

For plugins with `Background-Network: yes`: monitor outbound connections during test. Any connection to a domain not in `Background-Endpoints` = Level 2.

---

## 6. Hash Computation (for manifest)

Compute all three hashes for the manifest entry:

```python
import hashlib, ast, io, tokenize

# hash_full
with open("plugin.py", "rb") as f:
    data = f.read().replace(b"\r\n", b"\n").replace(b"\r", b"\n")
h_full = hashlib.sha256(data).hexdigest()

# hash_structural: strip comments + blank lines, hash token stream
# hash_ast: normalise all names, hash AST dump
# (use V0RTEX's _pl_hash_structural and _pl_hash_ast functions)
```

---

## 7. Decision

| Outcome | Action |
|---------|--------|
| ✅ Approved | Sign plugin, add to manifest with `class: Verified`, notify developer |
| ✅ Approved with issues | Issue Level 1 violation + approve — fix within 30 days |
| ❌ Rejected | Explain clearly on Discussion thread — developer may fix and resubmit |
| ⚡ Elevation requested | Forward to Vider_06 after Verified approval |

---

## 8. Update Submissions

When a developer submits a new version of an existing plugin:

- Review from scratch — treat as a new submission
- Diff against previous version — flag any new imports, new network calls, new file writes, changed permissions
- If declared permissions changed → user must re-confirm on next load
- Elevated plugins: if permission list expanded → Elevation Request required again
- Level 1 violation: cleared if the fix is confirmed
- Level 2 violation: plugin only reinstated after fix is verified and resubmission approved

---

## 9. Elevation Requests

After a plugin is Verified, the developer may request specific Elevated permissions:

1. Developer opens an Elevation Request in `V0rtex-Plugin-Official` with: permission needed, exact use case, why Verified API is insufficient
2. Vider_06 reviews directly
3. If approved: manifest entry updated with `elevated_permissions` list, plugin re-signed
4. V0RTEX will show the new permission list to the user before loading

The S.E.A. does not approve Elevation Requests — these go to Vider_06 only.
