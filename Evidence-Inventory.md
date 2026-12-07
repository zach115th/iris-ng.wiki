# Evidence Inventory

## Overview

The **Inventory** page (`/manage/inventory`) tracks the physical drives that hold digital evidence.
A drive is the barcoded physical object; evidence items (`CaseReceivedFile` rows) are the
logical files on it.

Key design decisions:
- One drive → one current case (but reusable across a wipe-and-rotate lifecycle)
- Wipe keeps evidence records (history must survive) — only the drive link is cleared
- Lookup and management are open to any logged-in user (evidence-locker workflow)

## Drive lifecycle

```
wiped ──► in_use ──► available ──► (wipe) ──► wiped    (back in rotation)
(in rotation)        (retention over,
                      awaiting wipe)
any status ──► retired                                 (out of service)
```

Read the labels carefully: **Wiped** means ready for reuse, and **Available** means the
opposite — a drive still holding old data that is waiting to be wiped.

- **wiped** — wiped and back in rotation, ready for a new case. A newly registered drive
  starts here, and *Wipe & return to rotation* sets it; `date_wiped` is stamped.
- **in_use** — holds the evidence of its assigned case; `date_assigned` is stamped. Linking
  evidence to a wiped drive with no case makes it in use. Flagged **Overdue** when its case
  closed longer ago than the retention period.
- **available** — retention is over but the old data is still on the drive. Set by hand:
  IRIS-NG never moves a drive here itself (overdue drives are only flagged). New evidence
  cannot be linked to it, except evidence of the case it is still assigned to.
- **retired** — out of service.

Changing the status by hand does not unlink evidence or clear the case; use **Wipe & return
to rotation** to free a drive for another case.

## Status visualization

The summary card at the top of the Inventory tab shows a **status donut chart** + **4 stat tiles**:

- **Wiped** (in rotation) — `#2dce89` (green)
- **Available** (awaiting wipe) — `#f4c430` (amber)
- **In use** — `#5e72e4` (indigo)
- **Retired** — `#f5365c` (red)

Center overlay shows the total drive count. The card is hidden when no drives are registered.

If a **data retention policy** is configured and any in-use drives are overdue, an amber
alert banner appears below the tiles:
> "X drive(s) have exceeded the configured retention period — consider wiping and rotating them."

## Data retention policy

Set at `/manage/settings` → **Storage tab**:

- **Retention period (months)** — blank = no policy (no overdue indicators anywhere)
- When set, `_is_overdue(drive, retention_months, case_close_date)` returns `True` when:
  - `status == 'in_use'`
  - The associated case has a `close_date` (open cases are never flagged overdue)
  - `(utcnow - close_date).days > retention_months * 30`

The clock starts at **case closure**, not at drive assignment — the intent is "how long has this drive been sitting around after the investigation finished."

**Two UI indicators when a drive is overdue:**
1. Amber `⚠ Overdue` badge inline next to the status chip in the drive table row
2. The amber alert banner in the summary card

No indicator appears when the policy is NULL.

## Barcode and case lookup

The **Scan a bar code or search by case** card at the top of the Inventory page resolves a
barcode to its drive, location, current case, and linked evidence items:

```
GET /api/v2/dashboard/inventory/lookup?barcode=<value>
```

Matching is exact first, then case-insensitive fallback. This form is unchanged and is
what the Register Evidence modal and the card view still call.

Since `IRIS-NG-v2.0.2` ([#97](https://github.com/zach115th/iris-ng/issues/97)) the scan
bar itself uses a search mode that also matches **a case**:

```
GET /api/v2/dashboard/inventory/lookup?q=<term>
```

`q` is tried as a barcode **and** as a case reference — a case name substring, a case
number (`19` or `#19`) or a SOC id, case-insensitive. Since
`IRIS-NG-v2.1.0` ([#106](https://github.com/zach115th/iris-ng/issues/106)) it also
matches the case's **customer name** the same way, so a customer search lists every
drive holding anything of that customer; each match then names the customer beside the
case, and the drive-inventory list's own search box and cards gain the customer too.
Case matches cover two relations:
the drive's **assigned** case, and any case whose evidence items are **stored on** the
drive (which is what answers "which drive holds case X's evidence" for drives registered
before the one-case-per-drive rule). The response keeps the two results apart:

```json
{
  "query": "19",
  "barcode_match": { ...drive payload... } | null,
  "case_matches": [ ...drive payloads... ],
  "case_matches_truncated": false
}
```

A term that is both a bar code and a case number returns **both** — neither shadows the
other. The barcode-matched drive is not repeated inside `case_matches`, and
`case_matches_truncated` is set when the list was capped (25), so a capped result never
reads as a complete one. The page renders a single hit in full, a single case match with
a *matched on the drive's case, not its bar code* note, and multiple hits as labelled
**Bar code match** / **Case matches** sections with a chooser.

### Barcode auto-link in the Register Evidence modal

When typing a barcode in the evidence modal and tabbing away, the field fires a lookup
automatically. If a drive is found:
- The "On physical drive" picker auto-selects that drive
- A green chip `→ <label> · <location>` appears
- An inline location editor is revealed — update the drive's location without leaving the modal

If no match: amber chip (non-blocking — the barcode may be new and not yet registered in Inventory).

## Registering a drive

Click **Register drive** on the Inventory tab. Required field: **Barcode** (must be unique).
Optional fields: Label, Serial number, Physical location, Capacity, Notes, Created by.

```
POST /api/v2/dashboard/inventory/drives
{
  "barcode": "EV-2026-0042",
  "label": "Seagate 4TB Evidence Drive",
  "serial_number": "ST4000LM024-12345",
  "physical_location": "Locker A / Shelf 3",
  "capacity": "4TB",
  "created_by": "Zachary Carter"
}
```

## Editing a drive

Sparse update — only fields present in the body are touched:

```
PUT /api/v2/dashboard/inventory/drives/<id>
{
  "physical_location": "Locker B / Shelf 1"
}
```

Assigning a different `case_id` flips status → `in_use` and stamps `date_assigned`, unless the same
request changes the status. `case_id: null` - *none* in the Edit dialog - clears the drive's case and its
`date_assigned`; the evidence linked to the drive keeps it. A `case_id` that names no case is refused with
`400` *Invalid case ID*. Before `IRIS-NG-v2.44.1` the Edit dialog, which always sends the drive's status, never set
a picked case's drive in use, and *none* never cleared the case.

## Wipe and rotate

```
POST /api/v2/dashboard/inventory/drives/<id>/wipe
```

Effect:
- All `case_received_file.drive_id` FKs pointing to this drive → `NULL` (evidence rows kept)
- `drive.case_id` → `NULL`
- `drive.status` → `wiped` (back in rotation)
- `drive.date_wiped` stamped, `drive.date_assigned` cleared

The drive is ready for the next case; its location and other details are kept, and the
evidence records stay in their cases. This records the wipe — erase the physical drive with
your usual tooling first.

## Linking evidence to a drive

Two paths:

1. **Barcode field** in the Register / Edit Evidence modal — typing a barcode that matches
   a drive auto-links `drive_id` on save (`_reconcile_evidence_drive` in `case_rfiles_db.py`)
2. **"On physical drive" picker** — explicit select2 dropdown; barcode is backfilled from
   the chosen drive if the barcode field is empty

`barcode ↔ drive_id` reconciliation rules (in priority order):
1. Explicit `drive_id` always wins
2. Typed barcode matching a drive → auto-link `drive_id`
3. `drive_id` set + barcode empty → backfill barcode from the drive

Retroactive backfill: `scripts/backfill_evidence_drive_links.py` (dry-run default, `--apply` to commit).

## Sortable column headers

All seven data columns in the Drive inventory table are clickable sort headers:
**Bar code / Label / Status / Physical location / Case / Capacity / Added**

- First click on a column → A→Z (ascending, ▲)
- Click the same column again → Z→A (descending, ▼)
- Click a different column → resets direction to A→Z on that column

Active sort column gets a violet ▲/▼ indicator; all other columns show a neutral ⇅.

**Capacity sorts numerically** — `iris_inv_capacity_bytes()` parses `"4TB"`, `"500GB"`,
`"256MB"`, etc. into byte values so `"1 TB"` correctly sorts after `"500 GB"` (plain
string sort would invert them).

**Case column** sorts by the underlying `case_id` integer regardless of display name.
Drives with no associated case sort last regardless of direction.

Sort state is **in-memory only** — clicking Refresh re-fetches from the server and
resets to natural insertion order.

## Adding a drive field

Six-touch pattern:
1. Model column on `EvidenceDrive` in `models/models.py`
2. Guarded Alembic migration (`_table_has_column` check)
3. `create_drive` / `update_drive` loop + `_serialize_drive` in `inventory_db.py`
4. Both REST endpoints (POST create + PUT update, `body.get(...)`)
5. Modal field + clear/populate/save JS in `index.html` (Inventory pane)
6. Update the lookup result card if the field belongs there

No bundle rebuild needed — all inline JS + server-side. `docker restart iriswebapp_app`
applies the migration and flushes the Jinja template cache.

## API endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/dashboard/inventory/drives` | List all drives (includes `overdue: bool` when policy is set) |
| `POST` | `/api/v2/dashboard/inventory/drives` | Register a new drive |
| `PUT` | `/api/v2/dashboard/inventory/drives/<id>` | Update drive (sparse) |
| `DELETE` | `/api/v2/dashboard/inventory/drives/<id>` | Delete drive (evidence rows survive, `drive_id` → NULL) |
| `POST` | `/api/v2/dashboard/inventory/drives/<id>/wipe` | Wipe and return to circulation |
| `GET` | `/api/v2/dashboard/inventory/lookup?barcode=` | Resolve barcode → drive + case + evidence items (400 on miss) |
| `GET` | `/api/v2/dashboard/inventory/lookup?q=` | Search by barcode **and** case name / number / SOC id → `barcode_match` + `case_matches` (since `IRIS-NG-v2.0.2`); customer name too, with `case.client_name` on each match (since `IRIS-NG-v2.1.0`, #106) |

`GET drives` response includes `overdue: bool` on each drive object when a retention policy is
configured. Clients that display a status should check this field.

## Scripts

| Script | Purpose |
|---|---|
| `backfill_evidence_drive_links.py` | Retroactively link evidence rows to drives via barcode matching (`--apply` to commit) |

## Capacity planning — drive runway

The summary card estimates how long your drives will last, assuming each new case needs one:

- **Intake** — the cases opened on the server per month, over a rolling window (3 months
  unless set)
- **Effective supply** — Wiped drives + Available drives (one wipe away) + In use drives
  whose case closed at least the retention period minus 30 days ago (only when a retention
  period is set)
- **Runway** = effective supply ÷ intake

Below the target runway (2 months unless set) the card suggests how many drives to order;
amber means under one and a half times the target. The window and the target live beside
`retention_months` under Settings → Server settings → Storage.
