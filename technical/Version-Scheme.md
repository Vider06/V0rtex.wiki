# Version Scheme

```
MAJOR . BIG_UPDATE . SMALL_UPDATE . X[BUGFIX]

Example: 1.0.1.X1
  1  = major version
  0  = significant feature batch
  1  = incremental features
  X1 = first bugfix release on 1.0.1
```

The `.X` suffix (max 3 alphanumeric characters) is used exclusively for bug fix patches. Feature additions always bump the numeric part.

Current version is shown in the bottom status bar and stored in `v0rtex_utils/.vx_meta/vx_version`.

Releases: [github.com/Vider06/V0rtex/releases](https://github.com/Vider06/V0rtex/releases)

---

## Supported Versions

| Version | Support status |
|---------|---------------|
| 1.0.1.X1 (current) | ✅ Active — all fixes applied here |
| 1.0.0.X0 | ⚠ Best-effort — upgrade strongly recommended |
| < 0.9.8 | ❌ No support |
