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

## Upstream

Upstream DFIR-IRIS changes (versions ≤ v2.5.0-beta.1) are documented in
[upstream release notes](https://github.com/dfir-iris/iris-web/releases).

Upstream bugfixes can be cherry-picked via the `upstream-fixes` branch when they land.
iris-ng uses the `[ADD]/[FIX]/[IMP]/[DEL]` commit prefix convention for cherry-pick
continuity.
