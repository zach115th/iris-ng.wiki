# MISP Integration

## Overview

IRIS-NG ships two complementary MISP integration features:

1. **Goal #1 — Native MISP sync module** (`IrisMISPSyncModule`): bidirectional sync of
   cases and IOCs to MISP events and attributes
2. **Goal #2 — MISP nomenclature alignment**: every IOC type maps to a canonical MISP
   attribute type via `IocType.type_taxonomy`

A third, separate module publishes *correlation results* rather than individual cases:
**`IrisMISPCluster`** pushes a cross-case IOC cluster to MISP as a single campaign event,
on demand and one-directionally. See
[MISP Cluster Publishing](MISP-Cluster-Publishing). It shares this module's REST client,
so the tag-search fix below applies to both.

## Goal #1 — IrisMISPSyncModule

### What it syncs

| iris-ng event | MISP result |
|---|---|
| Case created | New MISP event created; link stored in `misp_event_link` |
| Case updated | MISP event info updated |
| IOC created on case | New MISP attribute created on the event; link stored in `misp_attribute_link` |
| IOC updated | MISP attribute updated |

The IOC's TLP drives the MISP attribute distribution and applies the matching `tlp:<level>`
tag on the attribute.

### How an IOC finds its attribute

Each attribute's comment carries a provenance marker,
`dfir_ioc_id=<id> | dfir_ioc_uuid=<uuid> | dfir_case_id=<case>` followed by the TLP, description
and tags. An IOC that already has a row in `misp_attribute_link` updates that attribute. An IOC
without one (new, recreated, or whose link was lost) first looks in the case's event, in two
passes:

1. an attribute whose marker carries this IOC's `dfir_ioc_uuid`, which still finds it after the
   value was edited in IRIS;
2. an attribute with this IOC's MISP type and value ([as sent](#values-misp-refuses)), which is
   how MISP itself identifies an attribute within an event: a recreated IOC, or a second IOC with the same type and value,
   shares that attribute.

Only if neither pass finds one is a new attribute added. The search asks MISP to filter, but
MISP versions filter differently, so every attribute it returns is checked again in IRIS-NG:
it must belong to the case's event and carry the marker (pass 1) or the type and value
(pass 2).

> **Before `IRIS-NG-v2.8.6` this went wrong on MISP 2.5.32 and earlier.** Those versions
> ignore the full-text filter (`searchall`) on attribute searches without an error, so pass 1
> returned every attribute in the event and the module took the first one. Every IOC after the
> first was linked to that attribute and updated it: its value and comment were replaced and
> the IOC's tags were added to it, so the case's event ended up with one attribute holding the
> newest IOC's value and every IOC's tags, while the module's task log reported success. On
> MISP 2.5.33 and later the filter works but replaces the event filter and matches a whole
> field, so pass 1 never matched there: IOCs were added correctly, but a lost link could not be
> recovered. Update, then [repair the events](#repairing-overwritten-attributes).

### Values MISP refuses

MISP checks each attribute's value against its type and drops an attribute that does not fit:
the add fails, and MISP's application log records
`Attribute dropped due to validation for Event <id> failed: <category>/<type> <value>` followed by
the reason. From `IRIS-NG-v2.8.7` the sync fits the values MISP always refuses but whose meaning
is clear:

| IOC | MISP's rule | Sent as |
|---|---|---|
| A hostname with no domain part, such as a workstation name (`DESKTOP-1A2B3C`) | A hostname needs a dot and a top-level part of two characters or more | Type `other`, in Network activity where the MISP allows it; it still takes part in correlation |
| A bare hash typed `filename\|sha256` (or another `filename\|<hash>` type) | A composite type needs both halves | The hash type (`sha256`) |
| A port written with its protocol: `tcp/8070`, `8070/udp` | A port is an integer from 1 to 65535 | The number, `8070` |
| A value with a line break in it | Most types refuse a line break | The lines joined by one space |

Every value also loses its leading and trailing whitespace. When the type changes, the attribute's
comment records the IRIS type (`iris_type=hostname`); when the value changes beyond whitespace, it
records the value as typed (`iris_value=tcp/8070`). The second lookup pass searches for the value
as sent, so a recreated IOC still finds its attribute.

A value that does not belong to its type at all is still refused; the sync does not guess. A URL
typed `ip-dst` and a bare filename typed `filename|sha256` are the usual cases: change the IOC's
type in IRIS (to `url`, or to `filename`), and saving it syncs it while **Trigger on IOC update**
is on. Before 2.8.7 the IOCs in the table never reached MISP; after updating,
[the repair script](#repairing-overwritten-attributes) with `--apply --sync-missing` adds them.

### Schema additions

| Table | Purpose |
|---|---|
| `misp_event_link` | Maps `case_id` ↔ `misp_event_uuid` |
| `misp_attribute_link` | Maps `ioc_id` ↔ `misp_attribute_uuid` |

### Module configuration

Navigate to `/manage/modules` → **IrisMISPSync** → Configure:

| Setting | Description |
|---|---|
| MISP URL | Base URL of your MISP instance |
| MISP API key | Authkey from MISP `/auth_keys` |
| Verify TLS | Uncheck for self-signed certificates (lab/internal MISP) |
| AI API key | For the AI type resolver fallback (Goal #2) |

**No restart required** when changing module settings — parameters are read per-call.

### TLS

If your MISP uses a self-signed certificate, disable **Verify TLS** in the module config.
This skips MITM protection — acceptable for internal/lab use. For stricter environments,
add the MISP CA to the `app` and `worker` container trust stores; since `IRIS-NG-v2.36.0` (Python 3.14) that
authority's certificates must carry RFC 5280's extensions, or the connection is refused
([Troubleshooting](Troubleshooting#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360)).
A self-signed MISP certificate with no authority is accepted as before.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Database protocol errors on hook tasks (psycopg2, before `IRIS-NG-v2.29.0`, said `PGRES_TUPLES_OK ... no message from the libpq`) | Celery fork-safety | Already fixed via `NullPool` in `__init__.py` — do not add `db.session.remove()` shims |
| `NotImplementedError` in `_indexes_for_keys` before module runs | app/worker code skew after upgrade | Run `up --build --force-recreate` |
| `SSLCertVerificationError: self-signed certificate` | TLS | Uncheck Verify TLS in module config |
| `(406) PRECONDITION_FAILED - inequivalent arg 'x-max-priority'` on case import | Wrong celery queue-priority config | Fixed in `configuration.py` — `ai_queue` only; `celery` default queue is bare |
| A case's MISP event holds one attribute with the newest IOC's value and every IOC's tags | The attribute lookup before `IRIS-NG-v2.8.6`, on MISP 2.5.32 or earlier ([details](#how-an-ioc-finds-its-attribute)) | Update to `IRIS-NG-v2.8.6` or later, then [repair](#repairing-overwritten-attributes) |
| An IOC never appears in the case's MISP event; MISP's log shows `Attribute dropped due to validation` | MISP refused the value for its type ([details](#values-misp-refuses)) | Update to `IRIS-NG-v2.8.7` or later, then run the [repair](#repairing-overwritten-attributes) with `--apply --sync-missing`; a value of the wrong type needs the IOC's type changed |

### Repairing overwritten attributes

`scripts/misp_sync_repair.py` (from `IRIS-NG-v2.8.6`) finds what the lookup defect left behind
and repairs it. Until you have updated, turn off **Trigger on IOC create** and **Trigger on IOC
update** in the module configuration, or every new or edited IOC overwrites again. Then, on a
Docker Compose install:

```bash
# Report only: changes nothing in IRIS or MISP
docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python /iriswebapp/scripts/misp_sync_repair.py

# One case first, if you like
docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python /iriswebapp/scripts/misp_sync_repair.py --case <case id>

# Repair, and also sync the IOCs that never reached MISP
docker exec -w /iriswebapp -e PYTHONPATH=/iriswebapp iriswebapp_app \
    python /iriswebapp/scripts/misp_sync_repair.py --apply --sync-missing
```

The report reads every case linked to a MISP event and lists:

- **damaged attributes**: one attribute linked to IOCs of different types or values, or holding
  a value none of its linked IOCs has (the IOC that wrote it last was deleted since). Values are
  compared as the sync sends them, so `8070` for an IOC typed `tcp/8070` is not damage;
- **IOCs without an attribute**: never synced (on MISP 2.5.32 and earlier, before
  `IRIS-NG-v1.3.0`, every IOC after the first in an event failed with a duplicate-key error
  instead of overwriting; before `IRIS-NG-v2.8.7`, MISP refused the
  [values in this table](#values-misp-refuses)), or linked to an attribute MISP no longer has.
  An IOC whose value MISP still refuses stays on this list, and the script reports its sync as
  a failure, until its type is changed in IRIS.

`--apply` soft-deletes each damaged attribute (MISP keeps it under the event's **Deleted**
view, where it can be restored; the tags it accumulated go with it), removes the IRIS links
that pointed at it and syncs each of those IOCs again, so each gets its own attribute and only
its own tags. `--sync-missing` also syncs the IOCs without one. Several IOCs that share a type
and value are left on their shared attribute. The script uses the module's own configuration,
reports per IOC, and exits non-zero if MISP could not be read or an IOC did not sync; run the
report again afterwards, it should list nothing. Turn the two triggers back on when it does.

The script lives in the clone's `scripts/` directory, which Docker Compose mounts into the app
container; it is not part of the image, so on a Helm install copy it into the app pod first.

### Developer helpers

```bash
# Configure module via API (reads from .env)
docker exec iriswebapp_app python /iriswebapp/scripts/iris_misp_sync_dev.py configure

# Smoke test: create a case + IOC, verify MISP sync
docker exec iriswebapp_app python /iriswebapp/scripts/iris_misp_sync_dev.py smoke-test

# Re-sync a single IOC (bypasses celery, recovers dropped syncs)
docker exec iriswebapp_app python /iriswebapp/scripts/iris_misp_sync_dev.py resync-ioc --ioc-id <id>

# Validate MISP sync state
docker exec iriswebapp_app python /iriswebapp/scripts/validate_misp_sync.py
```

### MISP tag search API note

`GET /tags/search/<term>` silently returns `[]` for any tag name containing `:` — which
is every MISP taxonomy tag (`tlp:green`, `circl:incident-classification="…"`, etc.).

Always use `POST /tags/index` with body `{"searchall": term}` when looking up a tag by name.

## Goal #2 — MISP nomenclature alignment

### `IocType.type_taxonomy` column

Every row in the `ioc_type` table carries a `type_taxonomy` column mapping it to the
canonical MISP attribute type. This is populated at app startup from the bundled MISP
catalog (`source/app/resources/misp.attribute_types.json`, 193 types).

### AI fallback for unmatched types

Three IRIS-local types have no clean MISP match (`account`, `file-path`, `ip-any`).
For these, `source/iris_misp_sync_module/ai_type_resolver.py` calls LM Studio
(`gpt-oss-20b`) at confidence ≥ 0.70 to resolve them.

```bash
# Test the AI fallback resolver
docker exec iriswebapp_app python /iriswebapp/scripts/iris_misp_sync_dev.py test-ai-fallback
```

## MISP catalog in the UI

The bundled MISP taxonomy + galaxy catalog powers tag autocomplete across every object
modal in the UI (cases, IOCs, assets, tasks, events, evidence).

The catalog lazy-loads once on first `/manage/tags/suggest` call (~52 MB in-memory).
Each search is a linear scan with early-exit at limit 25 (~30-50 ms per call).

### Refreshing the catalog

```bash
# Download the latest taxonomies + galaxies from GitHub
docker exec iriswebapp_app python /iriswebapp/scripts/download_misp_tag_bundles.py
```

## Celery fork-safety — load-bearing rule

Celery prefork workers inherit the parent's SQLAlchemy `QueuePool` and the live database
connection file descriptors (psycopg 3's since `IRIS-NG-v2.29.0`, psycopg2's before). Concurrent children corrupt each other's protocol state on
a shared fd.

**The fix** is `NullPool` for worker processes only, configured in `source/app/__init__.py`
keyed on `"worker" in sys.argv`. Every query opens a fresh connection and closes it on
return.

**Do not** add per-module `db.session.remove()` at the top of `hooks_handler` — this
detaches ORM objects handed in by `task_hook_wrapper` and causes `DetachedInstanceError`.

The `task_prerun` / `worker_process_init` session-drop handlers in `tasker/tasks.py`
remain as defense-in-depth but are not the primary fix.
