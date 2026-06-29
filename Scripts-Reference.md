# Scripts Reference

All scripts live in `scripts/` and are mounted read-only into the `app` and `worker`
containers at `/iriswebapp/scripts/`. No `docker cp` needed.

Run scripts via:

```powershell
docker exec iriswebapp_app python /iriswebapp/scripts/<script.py> [args]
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

## `download_misp_tag_bundles.py`

Download the latest MISP taxonomies and galaxies from GitHub and bundle them into
`source/app/resources/`. Refresh when new MISP taxonomy versions are released.

---

## `backfill_ioc_note_links.py`

Retroactively create `ioc_note_link` rows by substring-matching IOC values against
note bodies. Refangs `[.]/[:]/[/]/(.)/hxxp://` before matching.

Useful for cases created before the IOC ↔ Note provenance feature shipped.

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

Full database migration from vanilla DFIR-IRIS to iris-ng.

```bash
# On the source host (vanilla DFIR-IRIS):
bash scripts/import_vanilla_db.sh export

# On the destination host (iris-ng):
bash scripts/import_vanilla_db.sh import <path-to-export-bundle>
```

Steps: Postgres dump + restore, named-volume copy (uploaded evidence, report templates),
secret carry-over, post-restore schema sanity check.

Supports vanilla DFIR-IRIS v2.4.x and v2.5.0-beta.1.

`IRIS_NG_NEW_TABLES` in the script lists all iris-ng-specific tables; the post-import
sanity check verifies they exist. When adding a new iris-ng table, add it to that array.

---

## Private / internal helpers (prefixed `_`)

These are not meant to be run directly — they're imported by other scripts or used for
one-off debugging:

| Script | Purpose |
|---|---|
| `_check_chat_csrf.py` | Verify CSRF token flow for the chat endpoint |
| `_test_hayabusa_parser.py` | Unit-test the Hayabusa parser against a sample file |
| `_verify_ai_panel_template.py` | Verify the AI case-summary panel template renders |
