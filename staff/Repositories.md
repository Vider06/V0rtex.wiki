# Repositories

The V0RTEX plugin ecosystem uses two dedicated repositories separate from the main application.

---

## V0rtex-Plugin-Official

**URL:** [github.com/Vider06/V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official)

The official hub for all Verified, Elevated, and V0RTEX-Made plugins. Contains:

- Plugin submission process and guidelines
- The signed plugin manifest (list of all verified plugins with their class, version, SHA-256, and signature)
- Plugin update requests and discussion threads
- S.E.A. review notes

V0RTEX fetches this manifest on startup to verify plugins installed locally and check for updates.

---

## V0rtex-Banned-Plugins

**URL:** [github.com/Vider06/V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins)

Registry of permanently banned plugins. Contains:

- Plugin name and SHA-256 of all known versions
- Date banned
- Ban level (3 or 4)
- Reason for ban (when safe to disclose)
- Whether the associated account received a Level 4 ban

V0RTEX fetches this list on startup and checks every installed plugin against it. A match = blocked, no override.

---

## Main Repository

**URL:** [github.com/Vider06/V0rtex](https://github.com/Vider06/V0rtex)

Contains:
- Installer (`v0rtex_installer.py`) on `main`
- Platform builds on `Windows_Release`, `Linux_Release`, `Macos_Release`
- Active development on `TESTING-GENERAL`
- Documentation (this wiki)
- License, security policy, contributing guide, code of conduct
