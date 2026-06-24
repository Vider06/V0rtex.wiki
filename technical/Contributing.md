# Contributing

## License and Ownership

V0RTEX is proprietary software. Copyright © 2024–2026 Vider_06. All rights reserved.

By submitting a contribution (Pull Request, patch, or any code change), you grant the Author a perpetual, worldwide, irrevocable, royalty-free license to use, modify, integrate, and distribute your contribution as part of V0RTEX.

You acknowledge that your contribution may be modified or merged without further notice and becomes subject to the V0RTEX license terms. You retain authorship of your original submission, but not exclusive rights once merged.

If you do not agree, do not submit a contribution.

---

## Before You Start

V0RTEX is a **single-file project** — all code lives in `v0rtex.py`. Contributions must fit within this constraint. No new top-level files or external launchers unless specifically discussed with the maintainer first.

Read through the existing code style and tab structure before writing anything.

---

## Reporting Bugs

Open an issue and include:

- V0RTEX version (shown in the bottom status bar)
- Python version (`python --version`)
- Operating system and version
- Relevant crash report from `v0rtex_utils/debug_log/`
- Steps to reproduce

---

## Suggesting Features

Open an issue with the label `enhancement`. Include:

- What the feature does
- Which tab or workflow it belongs to
- Why it's useful for malware analysis or cybersecurity work

---

## Submitting a Pull Request

1. Fork the repository and create a branch from `main`
2. Make changes in `v0rtex.py` only (unless agreed otherwise)
3. Do **not** add `#` comments — V0RTEX intentionally has no inline comments
4. Test on Python 3.12+ on your target OS
5. Update `CHANGELOG.md` with a short description of your change
6. Open a PR against `main` with a clear title and description

---

## Code Style

- Python 3.12+
- Tkinter for all UI — no third-party UI frameworks
- No inline `#` comments in touched code
- Keep new functionality self-contained within its relevant tab

---

## What Not To Do

- Do not submit live malware samples or weaponized payloads in any form
- Do not open PRs that add external dependencies without prior discussion
- Do not modify `version.txt` or `update_manifest.json` — those are maintainer-only
- Do not submit code copied from other projects without prior explicit written permission from the Author

---

## Questions

Open a [Discussion](https://github.com/Vider06/V0rtex/discussions) for anything that does not fit into an issue.

For permissions beyond personal use, contact the Author directly: [@Vider06](https://github.com/Vider06)
