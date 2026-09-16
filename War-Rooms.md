# War Rooms

Since `IRIS-NG-v2.0.0`, a **war room** is a persistent workspace for an incident that
has outgrown one case — the first thing in IRIS-NG that is genuinely about several
cases at once. A room attaches cases, gives the responders a shared stream, tasks,
notes, timelines and situation reports, and carries the cross-case correlation view for
its cases.

Rooms live in the sidebar under **Investigation → War Rooms**, as a card grid filtered
by status chips.

## The one rule that governs everything

> **Membership is not case access.** Being in a room never lets you read a case you
> could not read otherwise. The stream's case-activity lane, the timelines, the notes
> and cases tabs, and the correlation view all filter **per viewer** by ordinary case
> access — and a case you cannot see is *marked* inaccessible rather than quietly
> dropped, so the room never looks smaller than it is.

Rooms therefore have no per-member "access" control, on purpose: access is managed
where it always was, on the case.

## Membership, roles, statuses

- **Roles**: *lead* > *responder* > *observer*. The last lead cannot be removed or
  demoted; anyone but the last lead can leave on their own. Adding a member notifies
  them ([Notifications](Notifications)).
- **Statuses**: *open*, *active*, *standby*, *closed*. Only a closed room is read-only.
  Closing a room that was promoted from a correlation group frees that group to be
  promoted again.
- **Deleting a room is lead-only** and removes the room and its own content (stream,
  tasks, notes, SitReps, room timelines). Linked cases are untouched — the room only
  ever referenced them.

## The stream

Chat with date separators and three lanes: **messages**, **case activity** mirrored
from the linked cases (per-viewer filtered), and a **system lane** derived from what
actually happened in the room — case attached, member added, SitRep published.

- **Replies** thread one level deep; `/thread` names a thread and keeps the composer
  posting to it.
- **Topics** partition the stream; **pins** mark what matters.
- **@mentions** autocomplete over the room's members (by login) and its teams (by
  slug). A mention notifies — including a self-mention, since typing a login is an
  explicit address. While the autocomplete is open, Enter completes instead of sending.
- **Teams** are named groups inside a room — `@ir-leads` reaches everyone in the team
  at send time. Teams accept **room members only**: they group, they never grant.
- **Polls** — 2 to 20 options, single- or multiple-choice, optional auto-close,
  optional anonymity. Anonymous polls withhold voter names **server-side**, not merely
  in the UI. Everyone with room access votes, observers included.
- **Slash commands** — 13 of them, with a completion palette: `/task` creates a room
  task, `/poll` a poll, `/topic` and `/thread` organize, `/summary` asks the AI for a
  draft, `/priority` sets severity, and so on.
- **Resource tokens** insert a case, asset or indicator inline as a linked chip, picked
  from the linked cases — so "this host again" can be *that host*, clickably.

The stream is REST polled every few seconds by design — no websocket dependency, and it
survives every proxy that plain HTTPS survives.

## Tasks, timelines, notes

- **Tasks** — room-level tasks (distinct from case tasks) with a list and a kanban
  board, subtasks, tags, due dates and assignment; re-assignment notifies. Below them,
  a read-only aggregation of the linked cases' tasks, per-viewer filtered.
- **Timelines** — read-only, toggleable views of each linked case's timeline, plus
  **room-level timelines** for coordination annotations (colour-coded rails). Case
  timelines are only ever read; the case pages remain the source of truth.
- **Notes** — room notes with one level of folders, Markdown with autosave; deleting a
  folder moves its notes to the root rather than deleting content. Linked-case notes
  appear read-only, viewer-access-checked.
- **ICS forms** (not yet released) — when the first case is attached to a room, three
  notes are seeded into an `ICS` folder from bundled Incident Command System templates:
  **ICS 201** Incident Briefing, **ICS 202** Incident Objectives and **ICS 203**
  Organization Assignment List. They are prefilled with what the room already knows —
  incident name, date/time, the attached cases (customer, severity, state, opened,
  owner), the lead as Incident Commander, the members and their room roles — and every
  other field is left as `—` for the Incident Commander. One set per room: attaching
  another case adds nothing and never edits a seeded note, which belongs to the analyst
  from then on. The clipboard icon in the Notes rail header ("Seed ICS forms") adds any
  form that is missing — a deleted one, or a room from before this feature — and leaves
  the rest alone. Templates are bundled with the release; editing them per instance is
  on the backlog.
- **AI pass over the ICS forms** (not yet released) — three passes, in order:
  the deterministic seed above, then the AI, then you. When an AI backend is configured
  ([AI Features](AI-Features)), the seed is followed by a pass that proposes text for
  the fields still marked `—` from the attached cases' material: the 201 situation
  summary, objectives, actions and resources; the 202 objectives, command emphasis and
  site-safety answer; and 203 positions, which may only name room members or case
  owners (the lead is already Incident Commander, and one person holds one position —
  anything else the model proposes is discarded). It fills only empty fields and never
  rewrites what the seed or an analyst wrote, so running it again is safe. Every fill is
  marked: a line at the top of the note lists what the AI filled, and each filled field
  carries an "AI draft" line to delete once reviewed. The sparkle icon in the Notes rail
  header runs the pass on demand; a failed call leaves the forms untouched.

## Situation reports

SitReps are drafted in a two-pane editor (rail of reports, inline Markdown editor with
preview), seeded from a Situation / Actions / Next-steps skeleton.

- **Publishing is lead-only** and notifies the room. Every edit of a published SitRep
  snapshots the pre-edit state as a **revision** — the version history is complete by
  construction. A lead can also delete a published SitRep.
- **Exports**: Markdown, HTML, and print-to-PDF.
- **AI drafts** ([AI Features](AI-Features)): the model composes a draft from the linked
  cases' cached summaries and the room's own activity, and it lands **as a draft in the
  editor**. AI never publishes.

## Correlation in the room

The correlation engine and every `/api/v2/correlation/` endpoint are unchanged
([IOC Correlation](IOC-Correlation)) — what moved is where you work with results.

- The war-rooms page carries a **discovery panel** of correlated case groups, each with
  **promote to war room**: creates the room, attaches the cases, and seeds the room
  summary and first SitRep from the correlation narrative you already reviewed.
  **Rooms are never created automatically**, and promoting the same group twice is
  refused while its room lives.
- Inside a room, the **Correlation tab** lists the shared indicators — as the same
  cards the [correlation workspace](IOC-Correlation) shows, rendered by one shared
  renderer since `IRIS-NG-v2.0.2` — plus campaign tagging, the per-IOC
  context drawer, the STIX export and the
  [MISP campaign push](MISP-Cluster-Publishing) over the room's attached cases.
- Outbound sharing keeps the TLP rules: most-restrictive-wins, unset TLP is not
  shareable, and both exports report how many indicators were withheld — a partial
  export never looks complete.

## Notifications

Room events ride the normal catalog ([Notifications](Notifications)): being added,
being mentioned, task assignment, and published SitReps. **Per-message stream
notifications exist but default to off** — they fire once per message, so members opt
in rather than being opted in.
