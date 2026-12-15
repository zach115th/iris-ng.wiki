# Analyst Time Tracking

A low-overhead way to record investigation hours per case, designed so analysts
enter as little as possible and reports stay correct as cases are reclassified or
reassigned.

## Model

A time entry stores only:

- case
- analyst
- minutes
- date
- an optional task of the case
- an optional note (free text)

The reporting dimensions — **customer, sector, incident type** — are **derived at
report time** by joining through the case. Analysts never tag them, and reports
self-correct when a case is reclassified or reassigned.

> **Design rule:** if a dimension already lives on the case, derive it at report
> time — don't make the analyst tag it.

### 15-minute increments

Minutes are enforced to positive multiples of 15 by a `CHECK(minutes > 0 AND
minutes % 15 = 0)` constraint on the model (`CaseTimeEntry`). The check lives on the
ORM `__table_args__` because IRIS runs `db.create_all()` before Alembic, so a
migration-only constraint would be dropped.

### Edit locking

Entries can be created, edited, and deleted only while the case is **open**
(`close_date IS NULL`). Closing a case locks its time entries; reopening unlocks
them. See [Case Lifecycle](Case-Lifecycle) for everything else closing changes, and for
the reviewer now required before a case can be closed at all.

## Logging time (UI)

A clock icon in the case header opens the time-log modal. The client JS is a static
file (`ui/public/assets/js/iris/case.time.js`) — no Vite build required to change it.

> **Gotcha:** the case **Summary** tab hand-rolls its own `{% block javascripts %}`
> instead of including the shared case footer, so any shared case-page JS must be
> added to that tab explicitly or it silently no-ops only on Summary.

### Editing an entry used to duplicate it

Up to and including `IRIS-NG-v1.3.0`, saving an edit to a time entry updated the original
**and** created a second copy ([#41](https://github.com/zach115th/iris-ng/issues/41)).
The break was wider than that: once the modal had been reset — which happens simply by
closing it — an ordinary *Log* click added **two** entries until the page was reloaded.

Fixed in `IRIS-NG-v1.4.0`. It was first staged under `IRIS-NG-v1.3.1`, which was
**never released** — no tag or image was ever produced for that number, and its contents
ride in `IRIS-NG-v1.4.0`. **Entries already duplicated
are not cleaned up automatically** — delete the extras from the case's Time tab. Totals,
the dashboard aggregates and estimated cost all recompute from the remaining rows, so
removing a duplicate is sufficient.

### Optional nudge

An opt-in "you haven't logged time" nudge is available. It is **off by default**
(`server_settings.time_tracking_nudge_enabled`, toggled in `/manage/settings`).

## Reporting

### Per-case

- A **Time** tab on the case, and a **Total time** field on the case-edit modal,
  broken down by user and by task.

### Cross-case (dashboard)

The **Metrics** tab has a **Time tracking** section with breakdowns by customer,
person, case, sector, and incident type, plus CSV export.

- **The card shows averages** (total ÷ distinct cases in the bucket) so buckets with
  more cases aren't overstated; **the CSV keeps raw totals** (with Cases / Total /
  Avg columns).

## Estimated case cost

Each user can carry an optional `hourly_rate` (nullable = unpriced), settable on the
user-edit **Billing** tab (admin) or self-service on the profile page.

Cost = Σ(analyst_minutes / 60 × rate). It surfaces on the case-edit **Time** tab
(Est. cost badge + Rate/Cost columns) and the case-info read view. **Unpriced
analysts count as \$0 but flag the estimate as partial** — the number is never
silently understated.

## Logged time in webhooks

Since `IRIS-NG-v2.45.0` ([#221](https://github.com/zach115th/iris-ng/issues/221)) adding, changing or deleting a time
entry fires the module hook **`on_postload_case_time_update`**, with the case as its data. Before, no hook was fired, so
a sync to another system saw logged time only when something else on the case changed.

- One hook covers the three. It fires after the entry is saved; an edit that changes nothing fires nothing.
- The case data carries **`total_minutes`**, the minutes logged on the case (0 when none). It is in the body of every
  case hook, so `on_postload_case_update` carries it too. Hourly rates and costs are not part of it.
- `on_postload_case_update` itself is **not** fired for time: the [MISP sync](MISP-Integration) listens to it and would
  refresh the case's MISP event for every entry.

Since `IRIS-NG-v2.46.0` IRIS's own [webhooks](Webhooks) send it as the event **`case.time_updated`**: choose that
event on Settings → Webhooks, and the body's `data` is the case, with `total_minutes`. A webhook copied by *Import*
from a module webhook on `all` or `all_update` has it.

To send it with the IrisWebHooks module (Settings → Modules), name the hook in a webhook's `trigger_on`:

```json
{
  "instance_url": "https://iris.example.org",
  "webhooks": [
    {
      "name": "Logged time",
      "active": true,
      "trigger_on": ["on_postload_case_time_update"],
      "request_url": "https://n8n.example.org/webhook/iris-time",
      "use_rendering": false,
      "request_rendering": "none",
      "request_body": {
        "case_id": "cases.case_id",
        "total_minutes": "cases.total_minutes",
        "link": "object_url"
      }
    }
  ]
}
```

The body is then, for a case with half an hour logged:
`{"case_id": 5, "total_minutes": 30, "link": "https://iris.example.org/case?cid=5"}`.

A webhook on `all` or `all_update` gets the hook too, once the module's configuration has been saved again after the
update: the module registers to hooks when it is saved.

## REST endpoints

| Method | Path |
|---|---|
| `GET` / `POST` | `/api/v2/cases/<cid>/time-entries` |
| `PUT` / `DELETE` | `/api/v2/cases/<cid>/time-entries/<entry_id>` |
| `GET` | `/api/v2/cases/time-nudge` |

The body of a `POST` or `PUT` takes `minutes`, `activity_date` (`YYYY-MM-DD`; today when a `POST` leaves it out),
`task_id` and `note`. You can change or delete only your own entries.

## Key files

- `models.py` — `CaseTimeEntry`
- `datamgmt/case/case_time_db.py` — `case_time_summary()` (+ cost calc)
- `business/case_time.py` — the rules and the module hook
- `business/dashboard_metrics.py::_time_tracking`
- `blueprints/rest/v2/cases/time.py`
