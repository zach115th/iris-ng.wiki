# IRIS-NG Wiki — Community Edition

**IRIS-NG** is a community fork of [DFIR-IRIS](https://github.com/dfir-iris/iris-web) v2.5.0-beta.1 with native MISP integration, MISP nomenclature alignment, and an in-tree AI assistant layer. It builds on the upstream `v2.5.0-beta.1` release, keeping the existing API surface compatible so n8n workflows, custom modules, and external integrations keep working unchanged.

Everything documented in this wiki is the **Community Edition** — free and open source under LGPL-3.0, with no feature gates, no license key, and no telemetry. See [Community Edition](#community-edition) below.

## Pages

| Topic | Page |
|---|---|
| Install and run (Docker Compose) | [Getting Started](Getting-Started) |
| Updating a version 2 clone (one command, backup included) | [Getting Started](Getting-Started#upgrading-iris-ng) |
| Upgrading a 1.4.x install to version 2 | [Upgrading to Version 2](Upgrading-to-Version-2) |
| Something is broken — symptom-first index | [Troubleshooting](Troubleshooting) |
| The (i) help icons beside every field, and the Glossary | [Help Icons](Help-Icons) |
| Step-by-step walkthroughs on the real pages, and writing your own | [Tutorials](Tutorials) |
| Using your own TLS certificate (Let's Encrypt, internal CA) | [TLS Certificates](TLS-Certificates) |
| Hardening checklist, security-relevant settings, review history | [Security](Security) |
| SSO with OIDC or LDAP / Active Directory | [Single Sign-On](Single-Sign-On) |
| TOTP second factor, enrolment and recovery | [Multi-Factor Authentication](Multi-Factor-Authentication) |
| Helm chart, DOKS, cloud hosting | [Kubernetes](Kubernetes) |
| Three-layer architecture, APIs, module system | [Architecture](Architecture) |
| AI surfaces, model routing, async queue | [AI Features](AI-Features) |
| Native MISP sync, IOC taxonomy | [MISP Integration](MISP-Integration) |
| IRIS's events sent to other systems - Slack, Teams, Jira, n8n - with a delivery log, retries and signing | [Webhooks](Webhooks) |
| Version 2 feature tour and status | [Version 2 Preview](Version-2-Preview) |
| Mailbox → alerts: rules, ingest log, AI triage | [Mail Rules](Mail-Rules) |
| The Alerts page: views, search language, filters, the board | [Alerts](Alerts) |
| Grouping related alerts, cluster triage workspace | [Alert Clusters](Alert-Clusters) |
| Auto-attached checklists on alerts and clusters | [Investigation Flows](Investigation-Flows) |
| One asset identity across all cases and alerts | [Customer Asset Registry](Customer-Asset-Registry) |
| A vulnerability catalogue, findings on assets, war-room tracking | [Vulnerabilities](Vulnerabilities) |
| Status flags on case assets, exceptions backed by a decision | [Asset Flags](Asset-Flags) |
| Multi-case incident workspaces: Board, Stream, Scope, decisions, SitReps, a datastore; categories and archive | [War Rooms](War-Rooms) |
| ICS room notes (201/202/203; 204/205A/209/214), seeded then AI-completed, exported as the official FEMA PDFs | [ICS Forms](ICS-Forms) |
| Global event catalog, @mentions, email, following | [Notifications](Notifications) |
| Publishing a correlation cluster to MISP as a campaign event | [MISP Cluster Publishing](MISP-Cluster-Publishing) |
| Case notes: folders, editor, revisions, tags, indicators extracted and linked | [Case Notes](Case-Notes) |
| Guests in war rooms, the guest portal, tunnel exposure | [Guest Portal](Guest-Portal) |
| Working timeline, Hayabusa/EZ Tools ingest | [Dual Timeline](Dual-Timeline) |
| Event verdicts — what the AI, the report and the graph consider | [Event Triage](Event-Triage) |
| AI-proposed next tasks, reviewed and accepted by the analyst | [AI Task Suggester](AI-Task-Suggester) |
| Finding and merging duplicate indicators in a case, links carried over | [IOC Deduplication](IOC-Deduplication) |
| Cross-case IOC correlation, cluster narratives | [IOC Correlation](IOC-Correlation) |
| Per-case graph: typed relations between assets, IOCs and free nodes, data layers, paths, saved views, a Table view, undo, Insights, STIX export | [Knowledge Map](Knowledge-Map) |
| The Overview page: filters, stages, idle time | [Case Queue](Case-Queue) |
| The Search page: finding a value across cases, narrowed to the cases you pick | [Search](Search) |
| The case page's header: outcome, linked alerts, war rooms, your tasks, AI suggestions | [Case Header](Case-Header) |
| AI workflows: steps that read a case or an alert, ask the AI and leave suggestions an analyst accepts or dismisses; a keystore for the API keys they and webhooks use | [AI Workflows](AI-Workflows) |
| Case states, closing and reopening, the reviewer requirement | [Case Lifecycle](Case-Lifecycle) |
| Who created an object, and its recorded lifecycle | [Object History](Object-History) |
| Per-case updates bell, read watermarks | [Case Notifications](Case-Notifications) |
| Evidence drive inventory, barcode lookup, retention policy | [Evidence Inventory](Evidence-Inventory) |
| Dashboards you build yourself from widgets | [Custom Dashboards](Custom-Dashboards) |
| Metrics, Global tasks, and where the old Dashboard's views went | [Dashboard Analytics](Dashboard-Analytics) |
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

If you point the AI layer at a local model (LM Studio, Ollama), nothing leaves your network — and the AI layer is entirely optional, with every other feature working normally when no backend is configured. Two components reach the public internet on their own, both read-only against GitHub and both silent when it is unreachable: the Sponsor tab in Server settings (reads the project's `FUNDING.yml`) and the release check behind the update banner (reads the newest release; Server settings → System → Updates turns it off). Since `IRIS-NG-v2.10.0`, the vulnerability catalogue's cve.org lookup sends a CVE id to cve.org only when someone presses *Fill* or *Sync from cve.org*; Server settings → System turns it off.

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

### Since the 1.x line

Each of these has its own page (see the table above):

- **MISP** — native case ↔ event and IOC ↔ attribute sync with TLP-driven distribution; every IOC type mapped to a MISP attribute type; the bundled catalog (169 taxonomies, 122 galaxies) behind tag autocomplete; and [cluster publishing](MISP-Cluster-Publishing) with entity names redacted.
- **AI layer** — a [verified executive case summary](AI-Features#executive-case-summary) (since `IRIS-NG-v2.8.0`: sourced claims, deterministic checks, a verifier role and review questions) with server-computed evidence counts, case chat on six tabs, per-event analysis, the running timeline narrative, ATT&CK + Unified Kill Chain suggestions, IOC extraction from notes, evidence-type and case-template suggesters, the tag suggester (notes too, since `IRIS-NG-v2.3.0`), cluster narratives, [manual override](AI-Features#manual-override) of AI output, and an async job queue so AI calls never block web workers.
- **Dual timeline** — a working timeline for Hayabusa (CSV) and EZ Tools/KAPE ingest, promotion with asset materialization and IOC extraction, deduplication, [event triage verdicts](Event-Triage).
- **Case relationships** — task linking with a dependency tree, IOC ↔ note provenance, asset ↔ evidence links, [object history](Object-History), and the case graph: typed relations drawn between a case's assets, IOCs and free nodes (a threat actor, an account, a place...) and the timeline events behind them, with search, data layers, layouts, a path finder, actions on a selection, Paste indicators, saved views, a Table view, a time window, undo / redo, Insights (the gaps, and relations suggested by AI for review) and a STIX export (the [knowledge map](Knowledge-Map), since `IRIS-NG-v2.41.0`; events, selection and Paste indicators since `IRIS-NG-v2.41.1`; the rest since `IRIS-NG-v2.43.0`).
- **Operations** — the [per-case updates bell](Case-Notifications), [encrypted case export/import](Case-Export-Import), [time tracking](Analyst-Time-Tracking), [skills and teams](Analyst-Skills-and-Teams), sector tagging, [evidence drive inventory](Evidence-Inventory) with retention and capacity planning, [dashboard metrics](Dashboard-Analytics), the [reviewer-before-close rule](Case-Lifecycle), [IOC deduplication](IOC-Deduplication) and [@mention completion on every comment box](Notifications#mentioning-someone).
- **Vulnerabilities and recovery** (since `IRIS-NG-v2.10.0`) — a [vulnerability catalogue](Vulnerabilities) with CVSS, EPSS, KEV and cve.org fill, findings on case assets and registry entries with CISA VEX statuses; [asset flags](Asset-Flags) for containment and recovery status; and in war rooms a [decision register](War-Rooms#decisions) with approvals, a [Board](War-Rooms#the-board), a three-column [Stream](War-Rooms#the-stream) with an activity log, and a [Scope](War-Rooms#scope) workspace over the attached cases' assets and IOCs.
- **Settings** — any number of AI backends since `IRIS-NG-v2.7.0` (two slots before), each a card with per-feature overrides by label (OpenAI-compatible, since `IRIS-NG-v2.5.0` [AWS Bedrock](AI-Features#aws-bedrock) with its inference profiles listed by name, or since `IRIS-NG-v2.6.0` [OpenAI's own API](AI-Features#openai-apiopenaicom) with `max_completion_tokens`), the tabbed settings page with the *Verify executive summaries* switch (since `IRIS-NG-v2.8.0`), the Sponsor tab, and the [update banner](Getting-Started#update-notifications).
