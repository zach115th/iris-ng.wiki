# IRIS-NG Wiki — Community Edition

**IRIS-NG** is a community fork of [DFIR-IRIS](https://github.com/dfir-iris/iris-web) v2.5.0-beta.1 with native MISP integration, MISP nomenclature alignment, and an in-tree AI assistant layer. It builds on the upstream `v2.5.0-beta.1` release, keeping the existing API surface compatible so n8n workflows, custom modules, and external integrations keep working unchanged.

Everything documented in this wiki is the **Community Edition** — free and open source under LGPL-3.0, with no feature gates, no license key, and no telemetry. See [Community Edition](#community-edition) below.

## Pages

| Topic | Page |
|---|---|
| Install and run (Docker Compose) | [Getting Started](Getting-Started) |
| Upgrading a 1.4.x install to version 2 | [Upgrading to Version 2](Upgrading-to-Version-2) |
| Something is broken — symptom-first index | [Troubleshooting](Troubleshooting) |
| Using your own TLS certificate (Let's Encrypt, internal CA) | [TLS Certificates](TLS-Certificates) |
| Hardening checklist, security-relevant settings, review history | [Security](Security) |
| SSO with OIDC or LDAP / Active Directory | [Single Sign-On](Single-Sign-On) |
| TOTP second factor, enrolment and recovery | [Multi-Factor Authentication](Multi-Factor-Authentication) |
| Helm chart, DOKS, cloud hosting | [Kubernetes](Kubernetes) |
| Three-layer architecture, APIs, module system | [Architecture](Architecture) |
| AI surfaces, model routing, async queue | [AI Features](AI-Features) |
| Native MISP sync, IOC taxonomy | [MISP Integration](MISP-Integration) |
| Version 2 feature tour and status | [Version 2 Preview](Version-2-Preview) |
| Mailbox → alerts: rules, ingest log, AI triage | [Mail Rules](Mail-Rules) |
| Grouping related alerts, cluster triage workspace | [Alert Clusters](Alert-Clusters) |
| Auto-attached checklists on alerts and clusters | [Investigation Flows](Investigation-Flows) |
| One asset identity across all cases and alerts | [Customer Asset Registry](Customer-Asset-Registry) |
| Multi-case incident workspaces, SitReps, stream | [War Rooms](War-Rooms) |
| ICS room notes (201/202/203; 204/205A/209/214 not yet released), seeded then AI-completed, exported as the official FEMA PDFs | [ICS Forms](ICS-Forms) |
| Global event catalog, @mentions, email, following | [Notifications](Notifications) |
| Publishing a correlation cluster to MISP as a campaign event | [MISP Cluster Publishing](MISP-Cluster-Publishing) |
| Working timeline, Hayabusa/EZ Tools ingest | [Dual Timeline](Dual-Timeline) |
| Event verdicts — what the AI, the report and the graph consider | [Event Triage](Event-Triage) |
| Cross-case IOC correlation, cluster narratives | [IOC Correlation](IOC-Correlation) |
| Per-case graph with note/evidence layer filter | [Knowledge Map](Knowledge-Map) |
| Case states, closing and reopening, the reviewer requirement | [Case Lifecycle](Case-Lifecycle) |
| Who created an object, and its recorded lifecycle | [Object History](Object-History) |
| Per-case updates bell, read watermarks | [Case Notifications](Case-Notifications) |
| Evidence drive inventory, barcode lookup, retention policy | [Evidence Inventory](Evidence-Inventory) |
| Dashboard metrics tabs (Metrics / Correlation / Inventory) | [Dashboard Analytics](Dashboard-Analytics) |
| Logging investigation hours, cost estimation | [Analyst Time Tracking](Analyst-Time-Tracking) |
| Skill catalog, per-case team building | [Analyst Skills and Teams](Analyst-Skills-and-Teams) |
| Encrypted `.iris-case` export / import | [Case Export / Import](Case-Export-Import) |
| `/api/v2/` endpoint catalogue | [API Reference](API-Reference) |
| Dev loop, rebuild rules, load-bearing gotchas | [Development Guide](Development-Guide) |
| Why some dependencies are pinned, and how to verify a bump | [Dependency Policy](Dependency-Policy) |
| Scripts in `scripts/` | [Scripts Reference](Scripts-Reference) |
| Feature changelog | [Changelog](Changelog) |

## Community Edition

Everything in the [iris-ng repository](https://github.com/zach115th/iris-ng) and everything documented in this wiki is the Community Edition:

| | |
|---|---|
| **License** | LGPL-3.0 — the same license as upstream DFIR-IRIS |
| **Feature gates** | None. Nothing is disabled, trialled, or unlocked by a key |
| **Activation** | None. No license server, no registration, no phone-home |
| **Telemetry** | None. IRIS-NG does not report usage anywhere |
| **Hosting** | Self-hosted. Case data, evidence, and AI prompts stay on your infrastructure |

If you point the AI layer at a local model (LM Studio, Ollama), nothing leaves your network — and the AI layer is entirely optional, with every other feature working normally when no backend is configured. Two components reach the public internet on their own, both read-only against GitHub and both silent when it is unreachable: the Sponsor tab in Server Settings (reads the project's `FUNDING.yml`) and the release check behind the update banner (reads the newest release; Server Settings → System → Updates turns it off).

## Contributing and support

IRIS-NG is community-maintained. Issues and pull requests are welcome.

| | |
|---|---|
| **Bugs and feature requests** | [GitHub Issues](https://github.com/zach115th/iris-ng/issues) — please check the [roadmap](https://github.com/users/zach115th/projects/4/views/1) first |
| **Pull requests** | Target the `main` branch. See [CONTRIBUTING.md](https://github.com/zach115th/iris-ng/blob/main/CONTRIBUTING.md) and [CODESTYLE.md](https://github.com/zach115th/iris-ng/blob/main/CODESTYLE.md) |
| **Security issues** | Follow [SECURITY.md](https://github.com/zach115th/iris-ng/blob/main/SECURITY.md) rather than opening a public issue |
| **Development setup** | [Development Guide](Development-Guide) |
| **Support development** | [Patreon](https://patreon.com/zach115th) · [Buy Me a Coffee](https://buymeacoffee.com/zach115th) — entirely optional, and unlocks nothing |

## Compatibility

| Dimension | Status |
|---|---|
| **API** | Compatible with v2.5.0-beta.1 — n8n workflows and IRIS API clients work unchanged |
| **Database** | **Not** backwards-compatible — iris-ng adds tables and columns vanilla DFIR-IRIS does not have |

Migrating from vanilla DFIR-IRIS? See [Getting Started → Migrating from vanilla DFIR-IRIS](Getting-Started#migrating-from-vanilla-dfir-iris).

## What's new at a glance

### Version 2 (`IRIS-NG-v2.0.0`, 2026-09-04)

A detection-to-coordination pipeline on top of the existing case management: alerts
arrive by [email](Mail-Rules), group themselves into [clusters](Alert-Clusters), carry
[investigation checklists](Investigation-Flows), and — when an incident outgrows one
case — get worked in a shared [war room](War-Rooms). Around that: a persistent
[customer asset registry](Customer-Asset-Registry), a real
[notification system](Notifications) with @mentions and following, a `/home` landing
page, and a redesigned case interface. Full tour on
[Version 2 Preview](Version-2-Preview); upgrade procedure on
[Upgrading to Version 2](Upgrading-to-Version-2) — the jump is one-way, back up first.

### MISP integration
- Native sync module (`IrisMISPSyncModule`) — case ↔ MISP event, IOC ↔ MISP attribute, TLP-driven distribution
- `IocType.type_taxonomy` — every IOC type maps to a MISP attribute type; LLM fallback for edge cases
- Bundled MISP catalog (169 taxonomies, 122 galaxies, 66k machine-tags) powers tag autocomplete everywhere
- Publish a cross-case correlation cluster to MISP as one campaign event — narrative as an Event Report, notes as analyst Notes on their indicator, entity names redacted automatically — see [MISP Cluster Publishing](MISP-Cluster-Publishing)

### AI assistant layer
- Async AI request queue — AI calls never block web workers; poll `GET /api/v2/ai/jobs/<id>`
- Executive case summary (multi-pass map-reduce, 5 domain specialists) — including an **Evidence Preservation** section covering what was preserved and how defensible it is; counts are computed server-side rather than by the model, and no artifact is ever named in a briefing
- Case-scoped chat on six tabs with per-tab specialized prompts, over the whole case rather than just the active tab
- Per-event analysis right-drawer (cached per event)
- Running master-timeline narrative panel (flag-aware confidence)
- MITRE ATT&CK + Unified Kill Chain v1.3 suggestions on event create/edit
- IOC extraction from notes (type-validated, noise-flagged, deduped)
- AI-suggested evidence type (auto-fires on upload, analyst can override)
- AI-suggested case template on alert escalation
- AI tag suggester (MISP taxonomies + galaxies) on all object modals
- AI cluster narrative on the Correlation tab (cached, per-cluster)
- Manual override of the executive summary and the cluster narrative — correct AI output by hand, keep the original, revert any time; regeneration is guarded so edits are never silently discarded

### Dual timeline
- Working timeline panel alongside the master timeline
- Hayabusa (JSONL) and EZ Tools/KAPE CSV ingest (11 sub-formats auto-detected)
- Master-timeline CSV → working timeline destination picker
- Promote-time: asset materialization + AI IOC extraction + cross-links
- Date sort toggle on both master and working timelines (oldest/newest first, violet pill)

### Case relationships
- Jira-style task linking (blocks / depends-on, cycle-warning advisory, tree view)
- IOC ↔ Note provenance links
- Object history — timeline events, IOCs and assets each record their own lifecycle and surface it as a History panel on their modal, with an *Added by* line naming the creator rather than the last editor — see [Object History](Object-History)
- Asset ↔ Evidence linking (M2M, inverse chips in both modals)
- Knowledge map on the case Graph tab — note and evidence layers plus direct link-table edges, with per-layer toggles — see [Knowledge Map](Knowledge-Map)

### Notifications
- Case-updates bell in the header, scoped to the case you are working — per-case read watermarks that survive logout, your own interactive edits filtered out while API and automation changes still notify — see [Case Notifications](Case-Notifications)

### Dashboard
- Metrics tab: sector / case-tagging quarterly matrices, 3-state flip card (table → donut → multi-year bar); time-tracking aggregates (by customer / person / sector / incident type + CSV)
- Correlation tab: shared IOC clusters, D3 force-directed graph, campaign-tag application, AI cluster narrative, STIX 2.1 bundle export, and a TLP column marking which indicators may leave the instance — correlation itself shows every TLP, since case access and permission to redistribute are different questions
- Inventory tab: physical evidence drive tracking, barcode lookup, custody lifecycle, status donut chart + stat tiles, data retention overdue indicators, sortable column headers (numeric capacity sort)
- Operational tab: attributed open tasks now excludes tasks in closed cases

### Operations
- Case export/import (AES-256-GCM encrypted `.iris-case` format) — see [Case Export / Import](Case-Export-Import)
- Analyst time tracking (15-min increments, locked on case close) — see [Analyst Time Tracking](Analyst-Time-Tracking)
- Analyst skills catalog (34 skills / 8 categories) + per-case team building (greedy set-cover suggest) — see [Analyst Skills and Teams](Analyst-Skills-and-Teams)
- Mandatory sector tag enforcement (DHS CIIP + threatmatch multi-taxonomy)
- Master timeline events flag-by-default (unflag = reviewed)

### Settings
- Two-slot AI backend admin UI (primary + alt, hot-swap with no restart)
- Per-feature AI backend overrides (pin individual surfaces to a specific slot)
- Tabbed `/manage/settings` (General / Security / AI / Analyst / Storage / System)
- Sponsor tab — funding links read from the project's GitHub `FUNDING.yml` at runtime; degrades to an empty panel when unreachable
- Update banner — a strip on every page except Home when a newer release is available; administrators get the release link and upgrade commands, everyone can hide it until the next release; toggle under System → Updates. See [Getting Started](Getting-Started#update-notifications)
- Data retention policy (Storage tab) — configures a threshold in months; evidence drives in use beyond the threshold receive an overdue indicator on the Inventory tab
