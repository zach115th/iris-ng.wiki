# Scripts Reference

All scripts live in `scripts/`. An install built from source (`docker-compose.dev.yml`, which
`scripts/update.sh` uses too) mounts them read-only into the `app`, `worker` and `ai_worker` containers at
`/iriswebapp/scripts/`, so no `docker cp` is needed:

```powershell
docker exec iriswebapp_app python /iriswebapp/scripts/<script.py> [args]
```

The published images (`docker-compose.yml`) carry no `scripts/` and mount none. A script that needs no other file of
`scripts/` can be read from standard input instead, which needs no mount; the three scans below are run that way:

```bash
docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app python - [args] < scripts/<script.py>
```

---

## `iris_misp_sync_dev.py`

MISP integration development and maintenance helper.

```
configure                  Configure the IrisMISPSync module via API (reads from .env)
smoke-test                 Create a case + IOC, verify MISP sync, clean up
cleanup-smoke              Remove objects created by a previous smoke-test run
seed-known-good            Seed a reference case with known-good MISP-synced IOCs
backfill-type-taxonomy     Backfill IocType.type_taxonomy from the bundled MISP catalog
test-ai-fallback           Test the AI type resolver for unmatched IOC types
resync-ioc --ioc-id <id>   Re-sync one IOC to MISP inline (bypasses celery)
```

`resync-ioc` is the recovery path for IOCs that the `on_postload_ioc_create` hook
silently dropped (e.g. during MISP outages or pre-fork-safety-fix concurrency crashes).

---

## `validate_misp_sync.py`

Validate the MISP sync state: checks that every case with a `misp_event_link` row has a
corresponding MISP event, and every linked IOC has a corresponding MISP attribute.

---

## `misp_sync_repair.py`

From `IRIS-NG-v2.8.6`. Finds and repairs the MISP attributes the sync's lookup overwrote on MISP
2.5.32 and earlier before that release (one attribute holding the newest IOC's value and every
IOC's tags), and the IOCs that never reached MISP. It imports the app, so run it with the app's
working directory and path:

```bash
docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python /iriswebapp/scripts/misp_sync_repair.py [--case <id> ...] [--apply] [--sync-missing]
```

```
(no flag)        Report only: damaged attributes and IOCs without an attribute; changes nothing
--case <id>      Limit to this case (repeatable)
--apply          Soft-delete each damaged attribute in MISP and sync its IOCs again
--sync-missing   With --apply, also sync the IOCs that have no attribute
```

From `IRIS-NG-v2.8.7` it compares an attribute's value with its IOCs' values as the sync sends
them (`tcp/8070` is sent as `8070`), and the IOCs whose values MISP refused before that release
are listed as IOCs without an attribute, which `--apply --sync-missing` adds.

Exit status 0 when nothing is damaged or everything requested was repaired, 1 on an error.
Details and the upgrade order: [MISP Integration → Repairing overwritten attributes](MISP-Integration#repairing-overwritten-attributes).

---

## `scan_markdown_images.py`

From `IRIS-NG-v2.37.1`. Lists stored Markdown whose image address holds a double quote - what 2.37.1's fix to
server-rendered Markdown stops ([Security](Security#security-review-history)) - and the addresses 2.37.1 writes
percent-encoded. It reads the fields the server renders as Markdown (an alert's description and note, a case's
description and closing note, case notes, war-room notes, SitReps, a decision's rationale, Board notes, the AI
artifacts), every string inside a JSON value too. It only reads: its database transaction is read-only. Since
`IRIS-NG-v2.43.1` it also reads an image in a table's header row, counts an image inside a JSON value once (each
address once a row), and is run from standard input:

```bash
docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python - [--examples N] < scripts/scan_markdown_images.py
```

```
--examples N   How many percent-encoded addresses to show (default 10)
```

FLAG lines name the table, the row and the start of an address holding a quote; INFO lines show an address written
percent-encoded since 2.37.1. Exit status 0 when nothing is flagged, 1 when an address holds a quote, 2 when the scan
could not run.

---

## `scan_report_links.py`

From `IRIS-NG-v2.43.1`. Lists stored case content whose link text a `.docx` report printed wrongly before
`IRIS-NG-v2.42.0`, which fixed the report: a link's text could carry Word markup into the document, and an `&` in it
could cost characters elsewhere in the report ([Security](Security#security-review-history)). Run it to see whether
anything relied on it and which cases' reports to look at again
([Troubleshooting](Troubleshooting#a-report-from-a-template-of-your-own-looks-different-after-iris-ng-v2420)). It
reads every text field the .docx reports draw on - a case's own fields, its protagonists, customer and tags, timeline
events, IOCs, assets, tasks, notes, comments, evidence, the activity log, the executive summary and user names (login,
name and email; never a secret-named field) - and every string inside a JSON field. It only reads: its database
transaction is read-only.

```bash
docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python - [--examples N] < scripts/scan_report_links.py
```

```
--examples N   How many link texts with an '&' to show (default 10)
```

It reads the same on a release before 2.42.0 and after. On an install not yet updated, read it from the tag without
changing the checkout:

```bash
git fetch origin --tags
git show IRIS-NG-v2.43.1:scripts/scan_report_links.py | \
    docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app python -
```

FLAG lines name the field, the row, its case and each link text holding a `<` (IRIS's own link icon aside); INFO
lines name link texts holding an `&` that is not a character reference. A link a report before 2.42.0 could not print
at all (formatting, code or an image in its text) failed the whole report then: it is counted as "not printable",
never flagged. Per field it prints the rows parsed and the counts. Exit status 0 when nothing is flagged, 1 when a
link text holds a `<`, 2 when the scan could not run or a text could not be read as Markdown.

---

## `scan_orphaned_rows.py`

From `IRIS-NG-v2.44.0`. Lists the asset and IOC rows that no case and no alert holds - what deleting a case or an
alert left behind before 2.44.0: once any alert held an asset, deleting a case kept every asset of the case, cleared
of its case; deleting an alert kept its IOCs, and the single-alert delete its assets too. Nothing reaches such a row -
no page, search, report or export shows it - but it keeps the deleted case's or alert's asset names, addresses,
descriptions and IOC values, and an asset or IOC type cannot be deleted while one uses it
([Troubleshooting](Troubleshooting#cannot-delete-a-referenced-asset-type-or-ioc-type-though-no-case-uses-it)).

```bash
docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python - [--examples N] [--show-values] [--delete] [--only asset:ID,ioc:ID,...] < scripts/scan_orphaned_rows.py
```

```
--examples N     How many rows of each kind to list, newest first (default 10)
--show-values    Also print each listed row's name or value (left out by default)
--delete         Delete the rows found, KEPT rows aside, in one transaction (2.44.0 or later)
--only ...       Only these rows: asset:ID and ioc:ID, comma-separated
```

Without `--delete` it only reads - its database transaction is read-only - and it reads the same on a release before
2.44.0. On an install not yet updated, read it from the tag without changing the checkout:

```bash
git fetch origin --tags
git show IRIS-NG-v2.44.0:scripts/scan_orphaned_rows.py | \
    docker exec -i -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app python -
```

Per kind it prints how many rows no case and no alert holds, the tables that still name them (read from the
database's foreign keys, with each one's delete rule) and the newest of them: the id, the type and, for an asset, the
day it was added. A row a comment still names is KEPT, by `--delete` too: a comment carries the id of the case it was
written in, so the KEPT line names that case and whether it still exists - such a row is what a case delete that
failed before 2.44.0 left of a case. `--delete` deletes the other rows with every row naming them - comments, IOC-asset
links, event links, alert-similarity rows, MISP attribute links (the attributes in MISP are not touched) - through
IRIS's own delete functions, so it needs 2.44.0 (before, it stops with exit status 2 and deletes nothing). Take a
database dump first: `scripts/update.sh` keeps one in `backups/` at every update. A row `--only` names that the scan
does not find - no such row, or a case or an alert holds it - is reported NOT FOUND and left as it is. Exit status 0
when no such row is left among those looked at, 1 when one is (a scan without `--delete`, or a KEPT row), 2 when the
scan or the delete could not run; a delete that fails is rolled back whole.

---

## `sim_alert_template_pick.py`

Regression harness for the AI case-template suggester.

```
--list                    List available test scenarios
--scenario <name>         Run a single scenario
--all                     Run all scenarios (exit 2 on any non-MATCH)
```

Useful as a pre-commit / CI gate when editing `case_template_suggester.md`.
All 13 template-match scenarios should pass at ≥ 0.92 confidence.

---

## `seed_2025_test_case.py`

Seed a realistic 2025 incident case for testing AI surfaces and correlation. Creates
cases, IOCs, assets, timeline events, notes, and evidence.

---

## `seed_wayne_demo.py`

Seed a demo customer ("Wayne Enterprises") with four interlinked, backdated cases —
each with IOCs, assets, timeline events, a structured-Markdown triage note and tasks.
Intended for populating an empty dev instance so the Metrics, Correlation and Graph
surfaces have realistic data.

```bash
python scripts/seed_wayne_demo.py --dry-run
python scripts/seed_wayne_demo.py --iris-url http://localhost:18000
```

The customer is looked up by name and reused, so re-running will not duplicate it;
cases are always created fresh.

Two details that make the demo actually exercise the features:

- **All IOCs are written at TLP:GREEN.** Cross-case correlation only considers
  TLP green and clear, so seeding at the amber default leaves the Correlation tab
  empty.
- **Several IOCs are shared across cases so one campaign cluster forms at the
  default threshold.** Correlation weights an edge by how many distinct IOC values
  a case *pair* shares (`min_shared`, default 2) — not by how many cases a single
  IOC appears in. A shared staging-server indicator present in all four cases is
  what lifts every adjacent pair to weight 2.

All indicators are fictional and non-routable (RFC 5737 TEST-NET addresses and
`.example` domains).

---

## `download_misp_tag_bundles.py`

Download the latest MISP taxonomies and galaxies from GitHub and bundle them into
`source/app/resources/`. Refresh when new MISP taxonomy versions are released.

---

## `backfill_ioc_note_links.py`

Retroactively create `ioc_note_link` rows by substring-matching IOC values against
note bodies. Refangs `[.]/[:]/[/]/(.)/hxxp://` before matching.

Useful for cases created before the IOC ↔ Note provenance feature shipped, and to
populate the Notes layer on the [Knowledge Map](Knowledge-Map).

```bash
docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
  python /iriswebapp/scripts/backfill_ioc_note_links.py --case 9 --dry-run

docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
  python /iriswebapp/scripts/backfill_ioc_note_links.py --all-cases
```

`PYTHONPATH=/iriswebapp` is required: Python puts the *script's* directory on
`sys.path`, not the working directory, so `from app import app` fails without it.
On Git Bash / MSYS, also `export MSYS_NO_PATHCONV=1` or the container path is
rewritten to a Windows path before Docker sees it.

Matching is intentionally conservative — exact substring only. Truncated hashes
written as `9f2c…40b2c` in a note will not match the full IOC value.

Idempotent: existing `(ioc_id, note_id)` pairs are counted as skipped, not
re-created.

---

## `backfill_evidence_drive_links.py`

Retroactively link evidence rows to drives via barcode matching. Run with `--apply`
to commit changes (dry-run by default).

---

## `backfill_hayabusa_evtx_basename.py`

Rewrite the EVTX filename line in pre-existing Hayabusa working-timeline events to
show basename only (full path still in `event_raw.evtx_file`). Dry-run by default;
pass `--apply` to commit.

---

## `reconcile_vanilla_schema.py`

Fix schema gaps that can occur when importing a vanilla DFIR-IRIS database. Vanilla's
upstream `alembic/env.py` left `ADD COLUMN` migrations partially uncommitted while
advancing `alembic_version` — this script reconciles both phases.

---

## `import_vanilla_db.sh`

Full database migration from vanilla DFIR-IRIS to iris-ng. Two commands: one on the
old host to export, one on the new host to import.

**Step 1 — on the source (vanilla DFIR-IRIS) host:**

```bash
# Run from the root of the vanilla iris-web checkout.
# --out is optional; omit it for an auto-named directory.
bash scripts/import_vanilla_db.sh export --out ./iris-export
```

This creates a **directory** containing up to five files:

```
iris-export/
├── iris.dump              ← Postgres dump (required)
├── server_data.tar.gz     ← uploaded evidence files
├── user_templates.tar.gz  ← uploaded .docx report templates
├── iris-downloads.tar.gz  ← generated reports
└── secrets.env            ← IRIS_SECRET_KEY + IRIS_SECURITY_PASSWORD_SALT
```

Copy the **entire directory** to the new iris-ng host.

**Step 2 — on the destination (iris-ng) host:**

```bash
# Run from the root of the iris-ng checkout.
# --from is REQUIRED and must be the path to the exported directory.
bash scripts/import_vanilla_db.sh import --from /path/to/iris-export
```

Since `IRIS-NG-v2.16.2` `import` changes into the clone root itself and reads a relative `--from` from
the folder you start in, so it also runs from another folder; on Windows that `cd` also keeps Compose's build from
being refused (see [Getting Started](Getting-Started#on-windows)). `export` still runs in the folder it is started in:
it reads that install's `.env` and project name there.

Example with a timestamped bundle name:

```bash
bash scripts/import_vanilla_db.sh import --from /root/iris-ng/iris-export-20260629-184838
```

The script asks for confirmation, then: stops app/worker/ai_worker, drops+restores
`iris_db`, sanity-checks the schema, restores named volumes, carries secrets into
`.env`, reconciles any columns vanilla's broken `alembic/env.py` left uncommitted,
brings the app back up (Alembic adds iris-ng tables on startup), and runs a
post-Alembic table-presence check.

**Flags:**

| Flag | Mode | Description |
|---|---|---|
| `--out <dir>` | export | write bundle to this path (default: auto-named) |
| `--project <name>` | export | compose project name on the source host (default: cwd basename) |
| `--db-container <name>` | export | override DB container name (default: `iriswebapp_db`) |
| `--from <dir>` | import | **required** — path to the exported bundle directory |
| `--skip-volumes` | import | do not restore evidence/template volumes |
| `--skip-secrets` | import | do not carry over `IRIS_SECRET_KEY` / `IRIS_SECURITY_PASSWORD_SALT` |
| `-f` / `--force` | both | skip confirmation prompts |

Supports vanilla DFIR-IRIS v2.4.x and v2.5.0-beta.1.

`IRIS_NG_NEW_TABLES` in the script lists all iris-ng-specific tables; the post-import
sanity check verifies they exist. When adding a new iris-ng table, add it to that array.

**Common post-migration issue — login fails with valid credentials:**
`IRIS_SECURITY_PASSWORD_SALT` was not applied to the destination `.env` (or the wrong
value was applied). Diagnose with `diff` on the two secrets files; apply manually with
Python `re.sub`; restart with `--force-recreate` (not `docker restart`).
See [Getting Started → Troubleshooting](Getting-Started#troubleshooting--post-migration-login-failure) for the full procedure.

---

## `migrate_postgres_17.sh`

One-time upgrade of the iris-ng database from PostgreSQL 12 to PostgreSQL 17.
Run in two phases — dump while pg12 is still running, then restore after the
image swap.

**Phase 1 — with the pg12 stack running:**

```bash
bash scripts/migrate_postgres_17.sh dump
```

This writes a timestamped `iris-pg12-backup-YYYYMMDD-HHMMSS.sql` to the
working directory and prints the exact next steps.

**Between phases — follow the printed instructions:**

1. Edit `docker/db/Dockerfile`: `FROM postgres:12-alpine` → `FROM postgres:17-alpine`
2. `docker compose -f docker-compose.dev.yml down`
3. `docker volume rm <project>_db_data` (run `docker volume ls | grep db_data` if unsure of the name)
4. `docker compose -f docker-compose.dev.yml up -d --build --no-deps db`
5. Wait ~10s for pg17 to initialize.

**Phase 2 — restore into pg17:**

```bash
bash scripts/migrate_postgres_17.sh restore
```

Auto-finds the most recent `iris-pg12-backup-*.sql` in the working directory,
or pass the filename explicitly: `restore <file>`.

After restore, bring up the rest of the stack:

```bash
docker compose -f docker-compose.dev.yml up -d --force-recreate
```

`--force-recreate` is required — without it, `worker` and `ai_worker` may stay
on the old image with stale import caches.

> **scram-sha-256 password re-issue (handled automatically).** pg17 defaults to
> `scram-sha-256` auth for remote connections. A pg12 dump stores role passwords
> as MD5 hashes, which are incompatible with scram-sha-256 auth. The `restore`
> phase automatically re-issues the `postgres` and `raptor` passwords in plaintext
> (read from `.env`) so pg17 stores them as scram-sha-256. If you restore manually
> without this step, the app container cannot connect to the database.

> **Why pg_dumpall, not pg_upgrade?** `pg_dumpall` produces version-independent
> SQL — a single dump jumps directly from pg12 to pg17 with no intermediate steps
> and no need for both pg binaries to be present simultaneously.

---

## Private / internal helpers (prefixed `_`)

These are not meant to be run directly — they're imported by other scripts or used for
one-off debugging:

| Script | Purpose |
|---|---|
| `_check_chat_csrf.py` | Verify CSRF token flow for the chat endpoint |
| `_test_hayabusa_parser.py` | Unit-test the Hayabusa parser against a sample file |
| `_verify_ai_panel_template.py` | Verify the AI case-summary panel template renders |
