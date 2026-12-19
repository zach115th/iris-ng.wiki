# Architecture

## Source layout

```
iris-ng/
├── source/
│   ├── app/
│   │   ├── blueprints/          # HTTP layer (auth, ACL, I/O validation)
│   │   │   ├── pages/           # Jinja-rendered pages
│   │   │   └── rest/
│   │   │       ├── case/        # Legacy verb-based API  (/case/..., /manage/...)
│   │   │       └── v2/          # REST-style API  (/api/v2/...)
│   │   ├── business/            # Business logic (no HTTP, no DB)
│   │   ├── datamgmt/            # DB access (SQLAlchemy ORM only)
│   │   ├── iris_engine/
│   │   │   ├── ai/              # All AI orchestrators
│   │   │   └── working_timeline/ # Working-timeline parsers + resolvers
│   │   ├── models/              # SQLAlchemy ORM models
│   │   ├── alembic/             # Schema migrations
│   │   └── resources/
│   │       └── ai_prompts/      # Markdown system-prompt files
│   └── iris_misp_sync_module/   # MISP sync module (iris module wheel)
├── ui/
│   ├── src/                     # Svelte 5 + Vite bundled pages
│   └── public/assets/           # Static assets (vendored libs, CSS, plain JS)
├── docker/
│   ├── webApp/                  # App + worker Dockerfile + entrypoint
│   ├── nginx/                   # TLS + proxy (conf baked at build, not volume-mounted)
│   └── db/                      # Postgres Dockerfile
└── scripts/                     # Dev and maintenance helpers
```

## Three-layer rule

Imports may only flow **downward**. Cross-layer imports in either direction are forbidden.

```
blueprints  (HTTP — auth, ACL, request/response I/O)
    ↓
business    (domain logic — no HTTP objects, no ORM session)
    ↓
datamgmt    (DB access — SQLAlchemy session, ORM queries)
```

## Two parallel APIs

Both are served by the same Flask app. Prefer `/api/v2/` for new clients.

| API family | Path prefix | Response shape | Notes |
|---|---|---|---|
| Legacy | `/case/...`, `/manage/...` | `{status, message, data}` wrapper | v2.0.2 spec |
| REST v2 | `/api/v2/...` | **Payload directly as JSON body** — no wrapper | iris-ng additions |

**Client gotcha:** a v2 endpoint returns the payload directly — reading `resp.data` (the
legacy shape) returns `undefined`. Read the body as-is: `Array.isArray(resp) ? resp : (resp.data ?? resp)`.

## Svelte + Jinja hybrid frontend

IRIS-NG v2.5.0-beta.1 introduced a Svelte 5 frontend under `ui/`; the Tailwind / shadcn-svelte
scaffolding that came with it was never used by a page and was removed in `IRIS-NG-v2.13.2`.
Legacy page templates are Jinja (`source/app/blueprints/pages/`).

- **Bundled JS** (`ui/src/pages/*.js` → Vite → image) — changes require an image rebuild
- **Static assets** (`ui/public/assets/`) — baked into the image at build time; deploy
  patches with `docker cp` and rebuild source to survive the next rebuild
- **Jinja templates** (`source/app/.../templates/`) — volume-mounted; take effect after
  `docker restart iriswebapp_app` (gunicorn caches templates; `auto_reload = False`)

## Module system

Iris modules are Python wheels loaded at runtime. Each module registers hook handlers
that celery dispatches via `task_hook_wrapper`.

**Celery fork-safety:** worker processes use `NullPool` (configured in `source/app/__init__.py`
when `"worker" in sys.argv`). This prevents Postgres connection fd corruption when prefork
children inherit a shared `QueuePool`. Do not add per-module `db.session.remove()` shims —
they detach ORM objects handed in by `task_hook_wrapper`.

### Module hooks fired

| Hook | Trigger |
|---|---|
| `on_postload_case_create` | Case created |
| `on_postload_case_update` | Case edited (the case-edit modal, `PUT /api/v2/cases/<id>`), closed, reopened — and a Summary edit that changes the stored text *(since `IRIS-NG-v2.4.1`; before that, a summary edit fired nothing, [#128](https://github.com/zach115th/iris-ng/issues/128))*; and a change to the **Executive Case Summary** — an analyst edit, a revert, a completed generation, and since `IRIS-NG-v2.8.0` an applied set of review answers — when the displayed text changed *(since `IRIS-NG-v2.4.6`, [#138](https://github.com/zach115th/iris-ng/issues/138))*. The case payload carries `executive_summary` from the same release, and `summary_status` / `summary_questions_open` since `IRIS-NG-v2.8.0`. A hook fired from a worker (the AI worker finishing a summary) is attributed to `system` |
| `on_postload_case_time_update` | A time entry of the case added, changed or deleted *(since `IRIS-NG-v2.45.0`, [#221](https://github.com/zach115th/iris-ng/issues/221))*. The data is the case, whose payload carries `total_minutes` from the same release. A hook of its own, so that the MISP sync, which listens to `on_postload_case_update`, is not run for every entry |
| `on_postload_ioc_create` | IOC created |
| `on_postload_ioc_update` | IOC updated |

### Webhooks

Since `IRIS-NG-v2.46.0` `call_modules_hook` hands every hook to IRIS's own [webhooks](Webhooks)
(`iris_engine/webhooks/`) before the modules, so a failing module cannot lose the event. The 105 events of IRIS-NG's
own features (war rooms, decisions, alert clusters, vulnerabilities, case files, asset flags, AI workflows) are not module hooks:
a session listener collects their changes when the session flushes and sends them after the outer commit - never for a
savepoint, never for a rollback. A delivery is a row in `webhook_delivery`, written on its own connection, sent by
the worker; a task run every minute sends what is due, takes up what a stopped worker left half-sent and deletes what
is older than 30 days, so retries survive a restart.

### AI workflows

Since `IRIS-NG-v2.49.0` the same events can start [AI workflows](AI-Workflows) (`iris_engine/ai_workflows/`). Once the
change is committed, the request that saved it writes the run on a connection of its own, so a run never commits the
caller's change and a rollback never loses a run for something that was saved; the run is committed without waiting
for the disk, as alert clustering is, so a database crash can lose the runs of its last moment, never the change
itself. A start refused by a limit only adds to the workflow's skip counter. A run's state is its row:
`task_run_workflow` on the `celery` queue steps through the nodes, and an AI step goes to the AI worker's `ai_queue` at
the lowest priority, after analysts' own AI requests. A task run every minute fires the schedules that are due, wakes
delays and questions whose time is up, takes up what a stopped worker left - an HTTP request or a notification that
may have gone out is marked interrupted, never sent twice - and deletes finished runs after 90 days and decided
suggestions after 365. A workflow writes nothing to a case or an alert: an accepted suggestion runs as the analyst who
accepts it, through the business functions the pages call (`business/ai_suggestion_actions.py`; the alerts' changes in
`business/alert_actions.py`, which the alert routes call too). Since `IRIS-NG-v2.50.0` who may open, change or
manage a workflow is decided per workflow (`business/ai_workflow_access.py`: its owner, what every builder may do,
the groups it is shared with); the list leaves out by that level the workflows nobody shared with a builder, and the
Runs page and the category counts leave them out in SQL by the same rule. What a workflow does by itself does not
depend on it.

## Database migrations

Alembic manages schema versions. The `begin_transaction()` wrapper in
`source/app/alembic/env.py` is critical — upstream left it commented out, causing
all column-add migrations to silently fail. iris-ng restores it.

New tables are also created via `db.create_all()` at startup (before Alembic runs),
so ORM `__table_args__` is the authoritative place for CHECK constraints and UNIQUE
constraints — don't rely on migration files alone for these.

## CSRF

All authenticated `POST/PUT/DELETE` to `/api/v2/` require an `X-CSRFToken` header.
Read the token from `<input id="csrf_token">` (rendered by `{{ form.hidden_tag() }}`
on every authenticated page). For `multipart/form-data` requests, append `csrf_token`
as a form field instead of (or in addition to) the header.

## TLP id mapping

| ID | Level |
|---|---|
| 1 | TLP:RED |
| 2 | TLP:AMBER |
| 3 | TLP:GREEN |
| 4 | TLP:CLEAR |
| 5 | TLP:AMBER+STRICT |
