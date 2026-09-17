# ICS Forms

Since `IRIS-NG-v2.1.1`. Every [war room](War-Rooms) gets a set of Incident Command System
forms as room notes, filled in three passes, in this order:

1. **Deterministic seed** — the moment the first case is attached, the notes are created
   in an `ICS` folder on the room's Notes tab and prefilled with what the database can
   answer directly.
2. **AI pass** — when an AI backend is configured, a second pass proposes text for the
   fields that are still empty, from the attached cases' material. Every fill is marked.
3. **The Incident Commander** — reviews, edits and owns the notes from then on. Neither
   earlier pass ever rewrites what a person wrote.

Each note keeps the FEMA block numbering and field labels, so it reads as the real form —
and it **downloads as the real form**: the button on the note fills the official FEMA
fillable PDF from what is written in the note (see [Exporting the official PDF](#exporting-the-official-pdf)).

## The seven forms

`IRIS-NG-v2.1.1` seeds ICS 201, 202 and 203. The four other forms and the PDF export are
on `main` and not yet released.

| Form | What it is for on a cyber incident |
|---|---|
| **ICS 201** Incident Briefing | The first picture: what happened, the affected environment, who is in charge, what is being done |
| **ICS 202** Incident Objectives | The objectives and command emphasis for an operational period; which forms make up the Incident Action Plan |
| **ICS 203** Organization Assignment List | Who holds which ICS position |
| **ICS 204** Assignment List | Who is assigned to what: resources, work assignments, special instructions, how to reach people |
| **ICS 205A** Communications List | The contact list, alphabetized |
| **ICS 209** Incident Status Summary | The upward status report to the emergency-management reporting chain (Cal OES and the like) |
| **ICS 214** Activity Log | The unit's log of notable activities — the documentation record |

The blocks of the 209 that cannot apply to a cyber incident (structures threatened,
casualties, weather, geospatial coordinates) are omitted from the note and left blank on
the PDF.

## What the seed fills

Only what the room already knows. Nothing is invented at this stage.

| Form | Prefilled from room and case data |
|---|---|
| ICS 201 | Incident name (the room), incident number (`WR#<id>` and the case ids), date/time initiated, the attached cases as the "map/sketch" of the affected environment (customer, severity, state, opened, owner), room severity and status, the room summary, prepared-by, the lead as Incident Commander, the member list with room roles |
| ICS 202 | Incident name, the room summary as situational awareness, the attached cases inline, the IAP checklist ticked for the forms this room carries, prepared-by, the lead as approving Incident Commander |
| ICS 203 | Incident name, the lead as Incident Commander, responders in the Operations Section, observers as Agency / Organization Representatives, prepared-by |
| ICS 204 | Incident name; one resource row per responder (login, name, 1 person, account e-mail); the open room tasks and case tasks as work assignments (status, title, assignee); leads and responders in the communications block |
| ICS 205A | Incident name; every member as a row — ICS position from the room role, name, account e-mail — alphabetized |
| ICS 209 | Incident name and number; report version *Initial*; the lead as IC and approver; incident start (earliest case open date); a server-computed scope line (cases, assets, IOCs, evidence items, timeline events); the case classifications as the incident definition; the customers as the affected area and as cooperating organizations; the team headcount |
| ICS 214 | Incident name; the lead as the unit keeping the log, position Incident Commander; every member as an assigned resource; the room stream up to seed time as the activity log — messages, decisions and notes (tagged), cases attached, members added, tasks created and completed, SitReps published — oldest first, capped at 200 rows |

Every other field is a dash (`—`) for the Incident Commander to fill.

Rules that matter:

- **One set per room.** Attaching a second case adds nothing and changes nothing. The
  tables on the forms are a snapshot at seed time, not a live view — the 214 log in
  particular is the stream *up to the seed*; keep logging below it.
- **A seeded note is never edited by the seed.** Once it exists it belongs to the
  analyst. Deleting a form and seeding again re-creates that one form from current
  data; the others are untouched.
- **Seeding is keyed on the note titles, not the folder.** Deleting the `ICS` folder
  moves its notes to the root, as any folder delete does, and the forms are still
  recognised there. The title is also what names the form for the PDF export.
- **A room from before a form existed gets it on its next seed.** The clipboard icon in
  the Notes rail header, **Seed ICS forms**, adds any form that is missing — deleted, or
  newer than the room — and leaves the rest alone. It is safe to click repeatedly.
- A seeding failure never fails the case attachment. The forms are a convenience; the
  attachment is the analyst's action.
- Per-case audit activity (every IOC added, every note edited) stays on the case pages
  and is not copied into the 214: it is per action, not per decision, and would bury the
  log.

## What the AI pass fills

The AI pass runs automatically after the seed when an AI backend is configured
([AI Features](AI-Features)), and on demand from the sparkle icon in the Notes rail
header. It is given the room, the attached cases (descriptions, classification, tags,
their cached executive summaries when one exists, open tasks and server-computed
counts), the members with their roles, and recent room and case activity. It returns a
proposal for these fields only:

| Form | Fields the AI may propose |
|---|---|
| ICS 201 | §5 situation summary and health & safety, §7 objectives, §8 actions to date, §10 resources |
| ICS 202 | §3 objectives, §4 command emphasis and situational awareness, §5 site safety plan required |
| ICS 203 | Deputy IC, Liaison Officer, Planning Section Chief, Situation Unit, Documentation Unit, Technical Specialists, Operations Section Chief |
| ICS 204 | §6 work assignments, §7 special instructions |
| ICS 209 | §9 incident definition (when the cases carry no classification), §28 significant events, §36 projected activity and §38 threat summary per horizon, §37 strategic objectives, §39 critical resource needs, §40 strategic discussion, §41 planned actions |

Deliberately not proposed: operational periods (a command decision), the 201 Current
Organization positions, the Safety and Public Information Officers — and **the ICS 205A
contact list and the ICS 214 activity log**, which are records. A record is seeded from
the database and maintained by people; it is never drafted.

How it behaves:

- **Only empty fields are filled.** A list where the analyst has already written one
  item, a table with a real row, a summary the seed already carried — all left alone.
  Running the pass again is safe; it fills nothing and says so.
- **Every fill is marked.** A line at the top of the note lists which fields the AI
  filled, with the model and time, and each filled block carries the line
  *AI draft — review before relying on it*. Delete that line once you have reviewed
  the content. The PDF export counts the lines still present and tells you.
- **ICS 203 names are constrained.** The model may only name room members and owners
  of the attached cases. The lead is already Incident Commander and is not a
  candidate. One person holds one position; a second placement for the same person
  is dropped, and so is any name the model invents. On a room with only a lead, the
  203 stays as seeded — that is the honest answer, not a failure.
- **Health & safety is usually left empty.** The model fills it only when the case
  material mentions physical or personnel conditions.
- **A failed call changes nothing.** No backend configured, a backend outage, a reply
  the server cannot parse — the forms are untouched and the Notes rail says why.
- The proposal is cached, so re-running over unchanged case data costs no model call.
  Re-seed a deleted form and the cached proposal fills it immediately.
- The pass runs as a background job. If you have one of the forms open in the editor
  when it finishes, the view is not replaced under you; reopen the note to see the
  fill. Editing a form while the pass is running means your next autosave wins over
  the fill.

## Exporting the official PDF

Not yet released. Each ICS note has a download icon in its header. It fills the
**official FEMA fillable PDF** of that form — the files published at
[training.fema.gov](https://training.fema.gov/emiweb/is/icsresource/icsforms/), bundled
with iris-ng as downloaded — from the note's text, and hands you the form alone (FEMA's
instruction pages are dropped). It is the real form, not a rendering that looks like it.
Anyone who can read the note can export it.

What the note's blocks become on the form:

- The note's `## N. Heading` blocks map onto the FEMA block with that number. A note
  seeded before the numbering was aligned (`IRIS-NG-v2.1.1` numbered the 201 differently)
  still exports — blocks are matched by heading, not number.
- Text is exported with the Markdown taken off: headings, emphasis, links and code marks
  go, lists keep their markers, a table becomes one line per row. The template's italic
  hint lines are guidance and are not exported.
- A seeded `—` exports as an **empty field**, never as a dash. Blank stays blank.
- Position tables fill the named position boxes; row tables fill the form's lines in
  order. A table with more rows than the form has lines fills what fits and the
  download reports the remainder — the 214 holds 60 log lines, the 201 22 action rows,
  the 205A 34 contacts. Two ICS 209 blocks (38 and 39) are carried in block 47 Remarks:
  FEMA's file gives them one shared field, so a value would print five times over.
- Checkboxes are set from the note's `[x]` items (202 IAP checklist, 209 report
  version, 201 resources arrived).
- Signature fields stay empty for a pen. Prepared-by names and the UTC date/time are
  printed.
- The forms' text fields draw with a font that lacks arrows and box glyphs, so those
  few symbols are transliterated (`→` becomes `->`, `[x]` stays as text).

After the download the note's status line says three things a file cannot: how many
rows did not fit, per block; how many **AI-drafted fields still carry their review
marker** (a form handed upward should not hide that it skipped the human pass); and any
section you added to the note that has no block on the form. Long field text wraps in
the viewer, which regenerates the field appearance from the value — a viewer that does
not (some print pipelines) shows the first lines only.

## Endpoints

All under `/api/v2/war-rooms/<id>` and gated by room role, like the rest of the room
API. A non-member gets a 404.

| Method | Path | Role | Description |
|---|---|---|---|
| `GET` | `/notes/ics` | observer | Which forms are present and missing, with note ids |
| `POST` | `/notes/ics/seed` | responder | Create the missing forms (deterministic seed); existing forms untouched. Returns `created`, `skipped`, `note_ids`, and `ai_task_id` when the AI pass was queued |
| `POST` | `/notes/ics/ai-draft` | responder | Seed any missing form, then run the AI pass. Returns `202` with a `task_id` to poll at `/api/v2/ai/jobs/<task_id>`; `?sync=true` runs inline and returns what was filled (`filled`, `untouched`, `not_drafted`). Body `{"force": true}` bypasses the proposal cache |
| `GET` | `/notes/room/<note_id>/ics-pdf` | observer | The filled FEMA PDF (not yet released). Headers `X-IRIS-ICS-Overflow` (JSON, rows that did not fit per block), `X-IRIS-ICS-Unreviewed` (AI-drafted fields still marked), `X-IRIS-ICS-Unmapped` (note sections with no block). `?format=json` returns the field values and the same report instead. A note whose title does not start with `ICS <number> - ` gets a 400 |

The case-attach response carries `ics_seeded` (the titles created) and `ics_ai_task_id`
(the queued AI job, or `null`). A closed room refuses the three writes; the export is a
read and works on a closed room too. A room note's payload carries `ics_form` (`"201"`,
`"205A"`, … or `null`).

## Templates

The templates are bundled with the release under
`source/app/resources/ics_note_templates/`, and the FEMA PDFs under
`source/app/resources/ics_forms/`. Editing the note templates per instance is on the
backlog. Until then, an instance that wants different wording edits the seeded notes;
the seed never overwrites them, and the export reads whatever the note says.
