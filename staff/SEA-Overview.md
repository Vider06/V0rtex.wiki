# S.E.A. Overview

**S.E.A.** — *Security & Enforcement Authority* — is the moderation and enforcement body responsible for reviewing plugins, managing the official repository, handling violations, and running the S.E.A. account system.

The S.E.A. is run by Vider_06 and authorized staff members. All enforcement decisions are final unless an appeal process applies (see [Violation Handling](Violation-Handling)).

---

## Responsibilities

| Area | Description |
|------|-------------|
| **Plugin review** | Review submitted plugins for code quality, correctness, and policy compliance |
| **Signing** | Digitally sign approved plugins and update the manifest |
| **Enforcement** | Issue violations, suspend or ban plugins and accounts |
| **Elevation grants** | Evaluate and grant Elevated permissions on a case-by-case basis |
| **Manifest maintenance** | Keep `manifest.json` in the Plugin-Official repo current |
| **Banned list** | Maintain `banned.json` in the Banned-Plugins repo |
| **Account management** | Create, revoke, and restore S.E.A. moderator accounts |

---

## Staff Roles

| Role | Permissions |
|------|------------|
| `moderator` | Review submissions, issue Level 1 warnings, flag for senior review |
| `senior_moderator` | Issue Level 1 and Level 2 violations, suspend plugins |
| `reviewer` | Review code and provide analysis; no enforcement action |
| *(Author)* | Full authority — Vider_06 only. Issue any level, grant Elevated, permanent bans |

Roles are assigned by the S.E.A. Admin Console. Account credentials are managed through the S.E.A. system.

---

## Tooling

The S.E.A. uses two internal tools:

| Tool | Who uses it |
|------|------------|
| [`sea_admin.py`](SEA-Admin) | Vider_06 (Author) only — account creation, elevation tokens, public JSON management |
| [`sea_moderation_tool.py`](SEA-Tool) | All authorized S.E.A. staff — plugin review, violations, manifest updates |

Both tools require authentication. The admin console is protected by a master key known only to Vider_06.

---

## Repositories

| Repository | URL | Content |
|-----------|-----|---------|
| V0rtex-Plugin-Official | [github.com/Vider06/V0rtex-Plugin-Official](https://github.com/Vider06/V0rtex-Plugin-Official) | Manifest, verified plugins, account registry |
| V0rtex-Banned-Plugins | [github.com/Vider06/V0rtex-Banned-Plugins](https://github.com/Vider06/V0rtex-Banned-Plugins) | Banned plugin list |

See [Repositories](Repositories) for detailed structure.

---

## S.E.A. Principles

- Reviews are conducted in good faith but carry no warranty
- Every plugin update triggers a full re-review from scratch
- Enforcement is consistent — rules apply equally regardless of who submitted the plugin
- Appeals are allowed at Level 2 (one appeal) and Level 3 (within 7 days). Level 4 bans have no appeal path
