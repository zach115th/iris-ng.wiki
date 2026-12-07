# Dual Timeline

## Overview

IRIS-NG adds a **working timeline** panel alongside the existing master timeline.
The working timeline is a staging area: import bulk forensic tool output, review
events individually, and promote the ones worth keeping to the master timeline.

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Case timeline page                             │
│                                                 │
│  [Master timeline]  │  [AI analysis panel]      │
│  (permanent record) │  (always-visible prose)   │
│                     │                           │
│  ─────────────────────────────────────────────  │
│                                                 │
│  [Working timeline panel] (right side)          │
│  import → review → promote / reject             │
└─────────────────────────────────────────────────┘
```

**Master timeline** events are permanent. **Working timeline** events are ephemeral
staging entries in `case_working_event`.

## Importing events

### Hayabusa (CSV timeline)

Produce the CSV with Hayabusa itself, in UTC:

```
# Hayabusa 4.x
hayabusa dfir-timeline -t csv -d <evtx-dir> -o results.csv --utc
# Hayabusa 3.x
hayabusa csv-timeline -d <evtx-dir> -o results.csv --UTC
```

Any output profile works (`standard`, `verbose`, `super-verbose`, …): the column names
are the same in 3.x and 4.x, and the importer needs only `Timestamp`, `RuleTitle`,
`Level`, `Computer`, `Channel` and `EventID`. Whatever the other columns carry is kept
on the card (`Details`, `ExtraFieldInfo`, `MitreTags`, `OtherTags`, `RuleFile`, `EvtxFile`).

```
POST /api/v2/cases/<cid>/working-timeline/import/hayabusa
Content-Type: multipart/form-data

file=<results.csv>        # or results.csv.gz (since IRIS-NG-v2.8.2)
[begin_date=YYYY-MM-DD]   # optional, inclusive
[begin_time=HH:MM]        # optional, UTC, needs begin_date (since IRIS-NG-v2.8.2)
[end_date=YYYY-MM-DD]     # optional, inclusive
[end_time=HH:MM]          # optional, UTC, needs end_date; includes that whole minute
[levels=low,med,high,crit]  # optional; omitted = every level (since IRIS-NG-v2.1.1)
csrf_token=<token>
```

Hayabusa's sigma-rule fan-out (1 EVTX event → N matched rules) is collapsed on
`(Timestamp, Computer, Channel, EventID, RecordID)` so the panel shows one reviewable
event per source event, not one per matched rule.

**Full-host runs (since `IRIS-NG-v2.1.1`).** A `dfir-timeline` export over a
whole host is hundreds of megabytes and well over a million detections, almost all of
them `info`. Three things make that importable:

- The upload has no size limit on the import routes (earlier releases returned a bare
  `413 Request Entity Too Large` from the reverse proxy above 100 MB, which read like a
  format problem — it was not; see issue #119).
- The import modal has a **severity filter**: critical / high / medium / low / info
  checkboxes, info off by default. The filter is per event: a card keeps every rule that
  fired on it and is dropped only when its highest-level rule is unticked. Send it as
  `levels` on the API (`medium` and `critical` are accepted spellings). An unknown level
  is refused with a 400 rather than silently importing everything.
- Imports stop at **25,000 events**, the same cap as the EZ Tools import. The response
  and the modal say when the cap stopped the import (`truncated`), how many events were
  skipped by level and by date, and how many rows were read, so narrow the window or the
  levels for the rest. The file is streamed, so memory does not grow with its size.
  Since `IRIS-NG-v2.8.2` the response also carries `truncated_at` — the newest event the
  import kept — and the modal shows it (*reached 2026-10-14 08:41:07 UTC*) and stays open
  instead of closing. A day that holds more than the cap can be imported in several
  windows with the [From / To times](#date-and-time-window).

Uploading the file is covered under [Large files](#large-files).

Channel abbreviations follow Hayabusa's own table (`Sec`, `RDS-LSM`, `BitsCli`, and the
generic `MS-Win-…/Op` shortening), with the older spellings still accepted, so the Event
Source of a promoted event reads as the Windows log name either way.

The EVTX filename in each card shows the **basename only** (full path preserved in
`event_raw.evtx_file`). Collection paths from Windows tools use backslashes; always
split on `[\\/]` — not `os.path.basename()` — in parsers running inside Linux containers.

### EZ Tools / KAPE CSV (11 sub-formats)

```
POST /api/v2/cases/<cid>/working-timeline/import/eztools
Content-Type: multipart/form-data

file=<EZTools-output.csv>   # or .csv.gz (since IRIS-NG-v2.8.2)
[begin_date=YYYY-MM-DD]
[begin_time=HH:MM]
[end_date=YYYY-MM-DD]
[end_time=HH:MM]
csrf_token=<token>
```

Sub-formats are auto-detected by column-header signature:

| Sub-format | Source tool |
|---|---|
| `evtxecmd` | EvtxECmd |
| `mft-usn` | MFTECmd (USN journal) |
| `mft-full` | MFTECmd (full MFT) |
| `prefetch-timeline` | PECmd Timeline CSV |
| `prefetch-full` | PECmd Output CSV |
| `appcompat` | AppCompatCacheParser |
| `amcache-unassoc` | AmcacheParser (unassociated) |
| `amcache-prog` | AmcacheParser (programs) |
| `recycle-bin` | RBCmd |
| `jumplist` | JLECmd |
| `lnk` | LECmd |

**JumpList must be detected before LNK** — the JumpList CSV is a superset of LECmd
columns and would be mis-classified if the order were reversed.

**`csv.field_size_limit`** is set to `sys.maxsize` at module load — PECmd's `Files` /
`Directories` cells routinely exceed Python's 128 KB default limit.

**AppCompatCache forensic note:** shimcache indicates the file **existed**, not that it
executed. `LastModifiedTimeUTC` is MFT `$STANDARD_INFORMATION ModifiedTimeUTC`, not a
last-run time. The parser emits `<basename> present on disk` titles (no "executed" suffix),
severity stays `None`. Use Prefetch / Security 4688 / Sysmon 1 for execution confirmation.

**PECmd prefetch folding:** `prefetch-full` (PECmd_Output.csv) emits one event per prefetch
keyed on `LastRun`, with previous run timestamps listed in the body. This avoids flooding
the panel with 9 events per prefetch entry. Use `prefetch-timeline` if you want one event
per run.

**The 25,000-event cap** (since `IRIS-NG-v2.44.3`): the date window is applied first and the cap counts the events
kept, as for Hayabusa; the reply carries `truncated` (the cap stopped the import), `cap` and `rows_read`, and the
modal says so. EZ Tools rows are read in the file's order, which is not time order, so there is no *reached* time:
narrow the window and import again for the rest. Before, the import read the file's first 25,000 rows, then applied
the window - a window past them imported nothing - and never said it had stopped.

### Master-timeline CSV → working timeline

The "Upload CSV of events" modal now offers a **Master timeline / Working timeline** radio.
Choosing Working timeline routes to:

```
POST /api/v2/cases/<cid>/working-timeline/import/master-csv
Content-Type: multipart/form-data

file=<iris-export.csv>      # or .csv.gz (since IRIS-NG-v2.8.2)
[begin_date=YYYY-MM-DD]
[begin_time=HH:MM]
[end_date=YYYY-MM-DD]
[end_time=HH:MM]
csrf_token=<token>
```

The canonical 10-column export format is accepted:
`event_date,event_tz,event_title,event_category,event_content,event_raw,event_source,event_assets,event_iocs,event_tags`

`event_date` is read in the offset `event_tz` gives and stored in UTC, the rule the
master-timeline CSV import has always applied (since `IRIS-NG-v2.9.0`; earlier releases
read it as UTC and kept `event_tz` only as a note). A date that carries its own offset or
`Z` uses that offset; a blank or unreadable `event_tz` is read as UTC. The master
timeline's **Download as CSV** writes each event's time as it was entered, next to its
offset, so a downloaded file imports back with every event at the same moment. Files
downloaded before `IRIS-NG-v2.9.0` put the UTC time next to the original offset, which moves
events entered with an offset when they are imported.

Assets and IOCs are **not** auto-linked at import — promote individually to trigger resolution.
A promoted row keeps its `event_source` as the event's Source (since `IRIS-NG-v2.44.1`; it read `master-csv`, and the
source - *Hayabusa*, *Analyst* - was made a host asset). Rows imported before 2.44.1 promote the same way.

### Large files

The server reads the whole upload before it starts parsing, so on an instance you reach
over a network the upload of a full-host run is most of the wait. Since `IRIS-NG-v2.8.2`:

- **The import modal compresses a file over 1 MB in your browser** (gzip) before sending it.
  Hayabusa output compresses about 40×: a 963 MB run goes over the network as 24 MB, and
  compressing it takes a few seconds. The status line shows each phase — *Compressing…
  N / M MB (%)*, *Uploading N / M MB (%) — compressed from X MB*, then *Parsing on the
  server… N s* — so a slow link reads as slow, not stuck.
- **A `.csv.gz` you pick is sent as is.** A browser without `CompressionStream` (current
  Chrome, Edge, Firefox and Safari all have it) sends the raw file, as earlier releases did;
  compress it yourself and pick the `.gz`.
- **Every import endpoint accepts a gzip-compressed `file`**, recognised by its first two
  bytes rather than its name or content type. A damaged or truncated gzip is a 400 that says
  so. Hayabusa and EZ Tools decompress as they read and stop at their 25,000 cap; the
  master-timeline CSV import holds the file in memory and refuses more than 512 MB once
  decompressed.

From a script:

```bash
gzip -k results.csv
curl -H "Authorization: Bearer <api-key>" \
  -F file=@results.csv.gz -F levels=crit,high,med \
  -F begin_date=2026-10-14 -F begin_time=00:00 -F end_date=2026-10-14 -F end_time=11:59 \
  https://<iris-host>/api/v2/cases/<cid>/working-timeline/import/hayabusa
```

## Date and time window

All three import endpoints accept optional `begin_date` / `end_date` (`YYYY-MM-DD`) and,
since `IRIS-NG-v2.8.2`, `begin_time` / `end_time` (`HH:MM` or `HH:MM:SS`, UTC). Filtering is
server-side with inclusive UTC bounds:

| Sent | Lower bound | Upper bound |
|---|---|---|
| dates only | `begin_date 00:00:00` | `end_date 23:59:59.999999` |
| with times | `begin_date begin_time` | `end_date end_time`, through the end of that minute (or second) |

So `end_time=11:59` keeps an event at 11:59:30, and `begin_time=10:00` with `end_time=10:00`
on the same day imports that one minute. A time without its date is a 400, as is a window
whose start is after its end. An ISO datetime sent in `begin_date` / `end_date` still counts
as its date only — the time of day travels in its own field. The import modal has an
optional time input beside each date.

The date window never drops a row it cannot place: a master-timeline CSV row without a
parseable timestamp is kept. Hayabusa and EZ Tools rows without a timestamp are skipped by
their parser.

## Reviewing events

Each working-timeline card shows:
- Event timestamp, title, sigma rule match (Hayabusa), channel/EventID
- ✨ **Explain pill** — LLM 3-paragraph explanation (what it detects / what happened / triage hint)
- Promote / Reject / Reset buttons

**Explain pill 3-state toggle:**
1. First click — fetches cached explanation (or generates if not cached)
2. Second click — hides (artifact stays cached)
3. Third+ click — re-renders from in-memory cache, no API call

The list endpoint bulk-joins cached explanations so they remain visible after
promote/reject without N+1 follow-up GETs.

**How many** (since `IRIS-NG-v2.44.3`): the panel loads 500 events at a time and says *Showing N of M events*;
**Load 500 more** (fewer at the end) adds the next ones, the day groups continuing across them. A promote, reject,
reset or delete reloads as many events as were shown. Before, the panel showed the first 500 events of the chosen
status with no total.

## Promoting events

`POST /api/v2/cases/<cid>/working-timeline/events/<eid>/promote`

At promote time (not import time):

1. **Asset materialization** — `asset_resolver.py` auto-creates `CaseAssets` rows for
   the host computer and subject/target users
   - Windows Computer/Server/DC heuristic by hostname
   - Windows Account AD/Local heuristic by domain presence
   - `asset_domain` populated from FQDN (bare hostnames and IPv4-prefixed strings → None)
2. **AI IOC extraction** — `ioc_resolver.py` calls the IOC extractor (confidence at least
   Settings → AI's *Confidence threshold* - 0.70 when it is empty, and before `IRIS-NG-v2.44.3`; noise-flagged
   candidates dropped), find-or-creates on `(case_id, type_id, value)`
3. **Cross-links** — `update_event_assets(..., sync_iocs_assets=True)` creates
   `case_events_assets` and `IocAssetLink` rows

Promoted events arrive on the master timeline **flagged** (`event_is_flagged=True`) — the
flag is a "needs review" marker. Unflag once reviewed.

They also arrive with the verdict **To be determined**, which is the point: promoting an
event means you have moved it somewhere to work on it, not that you have ruled on it.
Until you mark it a false positive it counts towards the AI summaries, the report and the
graph. See [Event Triage](Event-Triage).

## ISO timestamp serialization

Working timeline events store `event_date` as a **naive datetime representing UTC**.

The serializer appends `Z` (`_iso_utc()` in `working_timeline.py`) so browsers
parse it as UTC rather than local time. Without the `Z`, `new Date(iso)` interprets
the string as local time, and `.getUTCHours()` adds the offset on display.

This same latent bug exists on master-timeline `cases_events.event_date` — watch for
it if you add new ingest sources that store naive non-UTC timestamps.

## Master-timeline flag-by-default

New master-timeline events (manual add or promote from working) arrive with
`event_is_flagged = True`. The flag means "needs review"; analysts uncheck it once
verified. The running AI analysis panel treats:
- `is_flagged: false` → HIGH confidence (reviewed, treat as fact)
- `is_flagged: true` → MEDIUM confidence (provisional, hedge in narrative)

## Event history

A **History** item in the event modal's ⋮ dropdown shows the event's full lifecycle
from `CasesEvent.modification_history` JSONB. Lifecycle points recorded:
- `created (manual)`
- `promoted from working timeline (<source>)`
- `flagged` / `unflagged`

### Who added an event

> **Available from `IRIS-NG-v1.3.0`.**

The same fact the history panel records as *Created … by X* is shown directly, so it can
be read without opening the panel:

- On each **timeline card**, at the end of the footer row, next to the timestamp.
- In the **event modal**, beneath the event UUID, as *Added by \<name\> on \<date\> UTC*.

This is the **creator**, not the last person to edit the event. Editing an event never
reassigns its creator or its creation time, so the attribution stays correct however many
times an event is subsequently changed — including edits made through the API.

Events created before this shipped are covered too: the value has always been recorded,
it simply was not displayed anywhere except the history panel. The name shown is the
user's display name, falling back to their login if no display name is set.

IOCs and assets have the same panel and the same *Added by* line, with one important
difference in what the underlying field means on an IOC — see
[Object History](Object-History).

## IOC highlighting

> **Since `IRIS-NG-v2.16.7`.**

The master timeline highlights every IOC of the case where it appears in an event's title and, in the expanded view,
its content; hovering a highlight shows the IOC's description. The compact view highlights titles only.

- A match is a **whole token**: no letter, digit or underscore directly before or after it. `10.0.0.1` is not
  highlighted inside `10.0.0.15`, nor `evil.com` inside `notevil.com`; `evil.com` is highlighted in `sub.evil.com`
  and in `https://evil.com/x`.
- **Letter case is ignored** (`EVIL.COM` is the IOC `evil.com`); the text keeps the case it was written in.
- IOCs of **any length** are highlighted, and of two IOCs that overlap, the **longer** one is.
- Only **text** is highlighted - in code and in links too. A link's address, an image's alt text and everything else
  inside markup stay as written.

## Date sort toggle

Both timelines have a **violet sort pill** that toggles between newest-first and
oldest-first display. The master timeline sorts in the page; the working timeline asks the server (`order=desc`)
since `IRIS-NG-v2.44.3`, so *Newest first* starts at the newest event of the whole list - before, it re-sorted the
500 events loaded.

### Master timeline

A violet `Newest first ▼` / `Oldest first ▲` pill appears immediately to the right
of the first grey date badge in the master timeline. Clicking it reverses the display
order and re-injects the pill next to the new first date badge.

The sort state is preserved across `build_timeline()` calls (e.g. when a new event is
added or filtered) via the module-scoped `_tm_sort_dir` variable.

### Working timeline

Each date group row in the working timeline panel shows:
- **Left** — violet sort pill (`Oldest first ▲` / `Newest first ▼`)
- **Right** — grey date badge

Clicking the pill calls `irisWorkingTimeline.toggleSort()`, which reverses
`_wt_sort_dir` and reloads the panel via `irisWorkingTimeline.refresh()` - the first page in the new order.

Both sort toggles start **oldest-first** (`▲`); the master timeline remembers your last
choice in this browser.

## Collapsible day groups

> Added in [`IRIS-NG-v2.0.2`](https://github.com/zach115th/iris-ng/releases/tag/IRIS-NG-v2.0.2) ([#105](https://github.com/zach115th/iris-ng/issues/105)).

Every **date pill is clickable** — on the master timeline and in the working-timeline
panel — and folds that day's events to cut scrolling on large timelines. A folded day
keeps its pill with a caret state marker and an explicit **"N hidden"** count, so a
collapsed day is never mistaken for an empty one. **Collapse all days / Expand all
days** live in the case header's `⋯` menu under a *Days* section and act on both
timelines.

Behaviour worth knowing:

- **Everything starts expanded.** Folded days are remembered **per case in your
  browser** (localStorage) and survive reloads, filter re-renders and sort flips.
  The memory is per browser — another analyst, or another machine, starts expanded.
- **Deep links always win on arrival.** Opening a shared-event link whose target
  sits in a remembered-folded day auto-opens that day before the scroll-and-highlight
  runs. The lingering URL fragment does not pin the day open afterwards — folding it
  again by hand sticks.
- Folding is **display-only**: filters, search, exports and the AI timeline surfaces
  see every event regardless of fold state.
- The sort pill next to the first date badge is never folded.

## Adding a new ingest source

1. Create `source/app/iris_engine/working_timeline/<source>_parser.py`
   - Return a list of `CaseWorkingEvent` objects
   - Split Windows paths on `[\\/]` not `os.path.basename()`
   - Fold repeated-execution records (one card + secondaries in body, not N cards)
2. Add an `IMPORT_SOURCES` JS entry and a dropdown item in the import modal
3. Add a new `/import/<source>` endpoint in `working_timeline.py`
   - Read the upload through `upload_stream.open_upload(request.files['file'].stream)`
     so a gzip-compressed file works, and hand the parser that stream rather than
     `.read()` bytes; answer `UploadDecodeError` with a 400
   - Reuse `_read_date_window` for the date and time window, and apply it inside the parser, before the
     25,000-event cap, as `parse_hayabusa_csv_ex` and `parse_eztools_csv_ex` do (reporting `truncated` / `cap`);
     `_filter_rows_by_window` after the parse is the master-CSV path's
   - Set `working_event.source` to a descriptive discriminator string

The `case_working_event.source` column already carries the discriminator for
filtering and display.

## Deduplication

On-demand duplicate detection on both timelines. Access via:

- **Master timeline** — "Find duplicates" item in the ⋮ dropdown
- **Working timeline** — clone icon on the panel header

### Exact duplicates

Auto-resolved in one click. Duplicates are identified by a normalized key:

| Timeline | Key |
|---|---|
| Master | `(event_date, norm(event_title), norm(event_content))` |
| Working | `(event_date, norm(event_title), norm(event_content), norm(event_source_host))` |

*Normalization = lowercase, trim, collapse whitespace.*

The earliest `event_added` / `created_at` row is kept; the rest are deleted.

```
POST /api/v2/cases/<cid>/timeline/dedup/scan
→ { exact_groups: [...], near_pairs: [...] }

POST /api/v2/cases/<cid>/timeline/dedup/auto-exact
→ { resolved_groups: N, deleted_events: M }
```

### Near duplicates

Pairs where `difflib.SequenceMatcher` token-sort ratio ≥ 0.75 **and** `event_date` is
within 5 minutes are surfaced in a side-by-side modal.

Actions per pair:
- **Keep left** — delete the right event
- **Keep right** — delete the left event
- **Merge** — edit the merged content in the pre-populated editor, then choose which
  event ID to keep (the other is deleted)
- **Base on left / Base on right** — swaps the pre-populated content in the merge editor

```
POST /api/v2/cases/<cid>/timeline/dedup/resolve
Body: { keep_id, delete_ids[], merged_fields?, target: "master"|"working" }
```

### Load-bearing: event deletion requires FK cleanup

The upstream schema has no `ON DELETE CASCADE` on four join tables. Always use
`_delete_master_event()` in `dedup.py` (or an equivalent) before deleting any
`CasesEvent` row — bare `db.session.delete(ev)` raises `IntegrityError`:

| Table | FK column |
|---|---|
| `case_events_assets` | `event_id` |
| `case_events_ioc` | `event_id` |
| `case_events_category` | `event_id` |
| `event_comments` | `comment_event_id` |

### No migration, no rebuild

All dedup files are volume-mounted Python + Jinja templates. Deploy with:

```
docker restart iriswebapp_app iriswebapp_worker
```
