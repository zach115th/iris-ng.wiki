# Changelog

The full changelog is maintained in the repository at [`CHANGELOG.md`](../blob/main/CHANGELOG.md).

## Version scheme

Versions follow [SemVer 2.0](https://semver.org/) with `+iris-next.<build>` build
metadata appended to the upstream version this fork was cut from:

```
v2.5.0-beta.1+iris-next.1
│             │
│             └─ iris-ng build number
└─ upstream DFIR-IRIS version (API compatibility baseline)
```

## Releases

| Version | Date | Highlights |
|---|---|---|
| `v2.5.0-beta.1+iris-next.1` | 2026-06-28 | Native MISP integration, AI assistant layer (12+ surfaces), dual timeline (Hayabusa + EZ Tools/KAPE), Jira-style task linking, IOC↔Note + Asset↔Evidence linking, cross-case IOC correlation, dashboard metrics + inventory, case export/import (AES-256-GCM), analyst time tracking + skills + team building, async AI job queue |
| `v2.5.0-beta.1+iris-next.0` | 2026-04-28 | Initial fork from DFIR-IRIS v2.5.0-beta.1 |

## Post-release fixes

| Commit | Date | Description |
|---|---|---|
| [`42208bc`](../commit/42208bc) | 2026-07-04 | Security: vite-plugin-static-copy 1.0.6→3.4.0 (dev-server path traversal; 3.3.0 first to declare Vite 8 peer support), picomatch 2.3.1→2.3.2 (method injection via POSIX bracket exprs, transitive via tailwindcss→chokidar→micromatch) |
| [`fcd2027`](../commit/fcd2027) | 2026-07-03 | Build: Vite 8/rolldown 1.1.4 compat — 36 import-free JS files moved to `ui/public/` (bypasses rolldown tree-shaking that dropped globally-exported functions), popper.js restored to `package.json`, jqvmap removed |
| [`61d5412`](../commit/61d5412) | 2026-07-03 | Dependencies: 8 Dependabot security patches (urllib3, Flask, flask-cors, marshmallow, requests, Werkzeug, PyJWT, azure-identity) |

## Upstream

Upstream DFIR-IRIS changes (versions ≤ v2.5.0-beta.1) are documented in
[upstream release notes](https://github.com/dfir-iris/iris-web/releases).

Upstream bugfixes can be cherry-picked via the `upstream-fixes` branch when they land.
iris-ng uses the `[ADD]/[FIX]/[IMP]/[DEL]` commit prefix convention for cherry-pick
continuity.
