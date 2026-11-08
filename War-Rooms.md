# War Rooms

Since `IRIS-NG-v2.0.0`, a **war room** is a persistent workspace for an incident that
has outgrown one case — the first thing in IRIS-NG that is genuinely about several
cases at once. A room attaches cases, gives the responders a shared stream, tasks,
notes, timelines and situation reports, and carries the cross-case correlation view for
its cases.

Rooms live in the sidebar under **Investigation → War Rooms**, as a card grid filtered
by status chips.

*(on `main`, not yet released)* A room's tabs run Board, Stream, Scope, Decisions, Summary, Timelines, Tasks,
Notes, SitReps, Cases, Members, Teams, Correlation and Vulnerabilities, and a room opens on its
[Board](#the-board); `?pane=<tab>` in the address opens another tab.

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
- **Guests** *(since `IRIS-NG-v2.4.0`)* Outside participants — the affected
  organisation's lead, a partner liaison — can be invited into one room without becoming
  IRIS-NG users. They sign in through the guest portal with email and password, take part
  at responder level on the room's own content (stream, polls, room tasks, room notes,
  SitRep drafts, room timelines, teams, ICS forms; *(on `main`, not yet released)* they read the Decisions and Board
  tabs and change nothing, and get no Scope tab), see every attached case read-only
  (attaching is the sharing decision), get no AI feature, and lose access at expiry, on
  revoke, or when the room closes. Rooms also carry a
  **slug** (Edit dialog) for their portal address. Everything about them is on
  [Guest Portal](Guest-Portal).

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
  Messages highlight the mentions that resolved (since `IRIS-NG-v2.2.0`); the same palette
  now sits on every comment box outside the room — see [Notifications](Notifications#mentioning-someone).
- **Teams** are named groups inside a room — `@ir-leads` reaches everyone in the team
  at send time. Teams accept **room members only**: they group, they never grant.
  Administrators can define **default teams** under Settings → War Room Teams (name,
  description, colour, order, enabled) (since `IRIS-NG-v2.2.0`). Every *new* room — created or
  promoted from a correlation cluster — starts with one empty team per enabled default,
  and the lead adds the people; existing rooms are not changed, and a seeded team is an
  ordinary room team afterwards.
- **Polls** — 2 to 20 options, single- or multiple-choice, optional auto-close,
  optional anonymity. Anonymous polls withhold voter names **server-side**, not merely
  in the UI. Everyone with room access votes, observers included.
- **Slash commands** — 13 of them, with a completion palette: `/task` creates a room
  task, `/decision` logs a decision, `/topic` and `/thread` organize, `/summary` asks the AI for a
  draft, `/priority` sets severity, and so on. Since `IRIS-NG-v2.5.0` `/note <text>` creates
  a note on the **Notes** tab (first line = title, the whole text = body) and links to it
  from the command status; `/pin` keeps the stream note. Command arguments may span lines.
- **Resource tokens** insert a case, asset or indicator inline as a linked chip, picked
  from the linked cases — so "this host again" can be *that host*, clickably.

The stream is REST polled every few seconds by design — no websocket dependency, and it
survives every proxy that plain HTTPS survives.

*(on `main`, not yet released)* A **Decisions** lane carries the register's events — proposed, registered from a
`/decision` message, approved, rejected, superseded, implemented, reopened — each with an
*Open* link to the decision. A room address with `?pane=<tab>` opens that tab
(`?pane=decisions&d=<id>` opens one decision), which is the link approvers receive; the
mention, chat-message, task and SitRep notifications link to their tab the same way.
Opening the Stream shows its newest message.

## Tasks, timelines, notes

- **Tasks** — room-level tasks (distinct from case tasks) with a list and a kanban
  board, subtasks, tags, due dates and assignment; re-assignment notifies. Below them,
  a read-only aggregation of the linked cases' tasks, per-viewer filtered.
- **Timelines** — read-only, toggleable views of each linked case's timeline, plus
  **room-level timelines** for coordination annotations (colour-coded rails). Case
  timelines are only ever read; the case pages remain the source of truth. Since
  `IRIS-NG-v2.4.4` a room entry is created like a case event — date, time and the
  `+HH:MM` offset it is entered in (default `+00:00`) — stored in UTC with the offset
  remembered, and the whole tab displays UTC (`HH:MM:SS UTC`, UTC day separators) for
  room and case entries alike; an entry typed in another zone carries an info hint with
  the local time and offset, and the editor reopens with what was typed. Entries saved
  before 2.4.4 keep their stored value as UTC.
- **Notes** — room notes with one level of folders, Markdown with autosave; deleting a
  folder moves its notes to the root rather than deleting content. Linked-case notes
  appear read-only, viewer-access-checked. Since `IRIS-NG-v2.5.0` the rail has right-click
  menus like the case notes tree: a folder offers *Add note / Rename / Delete*, a note *Open /
  Rename / Move to… / Copy link / Delete*, the empty rail *Add note / Add folder*. Items that
  change something follow the hover-icon rule (responder or above, room not closed);
  otherwise only *Open* and *Copy link* show. *Copy link* is the room URL with `?note=<id>`,
  which opens that note on the Notes tab.
- **ICS forms** (since `IRIS-NG-v2.1.1`) — when the first case is attached, Incident
  Command System forms are seeded into an `ICS` folder from bundled templates (**ICS
  201** Incident Briefing, **ICS 202** Incident Objectives, **ICS 203** Organization
  Assignment List; since `IRIS-NG-v2.2.0`: **ICS 204** Assignment List, **ICS
  205A** Communications List, **ICS 209** Incident Status Summary, **ICS 214** Activity
  Log), prefilled with what the room already knows, then completed by an AI pass that
  fills only the fields still empty and marks every fill, then handed to the Incident
  Commander. One set per room; a seeded note is never rewritten. The clipboard and
  sparkle icons in the Notes rail header run the seed and the AI pass on demand, and
  each ICS note downloads as the filled official FEMA PDF (since `IRIS-NG-v2.2.0`). Full
  detail on the [ICS Forms](ICS-Forms) page.

## The Summary tab

*(Since `IRIS-NG-v2.4.0`.)* The tab carries an **operational summary** of the
room's cases at ICS / Emergency Support Function level, maintained by the AI and editable
by the analyst: eight ICS-209-shaped sections (situation, significant events, life safety
and threat, projected activity, objectives, critical resource needs, planned actions,
cooperating agencies and ESFs). The ESFs are derived on the server from the attached cases'
sector tags, using the California ESF list with CA-ESF 18 Cybersecurity on every room. The
summary regenerates itself on room events (case attached or detached, status change, SitRep
publish, ICS note save) as long as nobody has edited it; an edit freezes it until *Revert to
AI*. An amber badge says when the inputs have changed since the text was written. It never
reads the SitReps, and the SitRep drafter never reads it, so the two cannot feed each other.
The short export description (the campaign text on STIX export and MISP push) stays a
separate field under it, edited from the room's *Edit* button. Detail on
[AI Features → War-room operational summary](AI-Features#war-room-operational-summary).

## Situation reports

SitReps are drafted in a two-pane editor (rail of reports, inline Markdown editor with
preview), seeded from a Situation / Actions / Next-steps skeleton.

- **Publishing is lead-only** and notifies the room. Every edit of a published SitRep
  snapshots the pre-edit state as a **revision** — the version history is complete by
  construction. A lead can also delete a published SitRep.
- **Who is told** *(since `IRIS-NG-v2.2.1`)*: the members
  of the room's **`@leadership` team** receive the **full report** in the mailbox and by
  email (the *SitRep published (leadership team / room lead)* event, on for both
  channels by default; the org matrix and personal settings still win). Everyone else
  in the room keeps the in-app teaser. A room with no `leadership` team, or an empty
  one, addresses the **room leads** instead. Only the first publish notifies — later
  edits of a published SitRep write revisions and tell nobody.
- **Exports**: Markdown, HTML, and print-to-PDF.
- **AI drafts** ([AI Features](AI-Features)): the model composes a draft from the linked
  cases' cached summaries and the room's own activity, and it lands **as a draft in the
  editor**. AI never publishes. *(since `IRIS-NG-v2.2.1`)* After a room's first published SitRep,
  drafts are **deltas** — what changed since that report, opened by a server-written
  "Delta since …" line, with still-open decisions carried forward; the status line under
  the AI button reports how many draft lines repeat the previous SitRep verbatim, so a
  model that ignored the rule is caught before review.

## Decisions

*(on `main`, not yet released)* The **Decisions** tab is the room's register of what was decided, numbered
**D-1, D-2…** per room. A decision has its text (the *Decision* field), a Markdown
rationale, an owner, a target date and time (UTC), optional **approvers**, and what it
**applies to**: chosen cases (as chips) and assets (by a search) of the attached cases, or
— nothing chosen — the whole room (a case you cannot open shows as restricted).

- **Proposing**: responders and leads use *+ Propose*; *From chat* (*Promote a chat
  decision*) lists the `/decision` messages of the stream not registered yet, and
  *Register* turns one into a decision linked to its message. An empty register says what
  a decision is and offers the same two buttons.
- **Recording a call already made**: the *Status* field of the form is *Pending* (put it
  to its approvers) or *Approved* (record a decision already taken). *Approved* is offered
  only without approvers — naming one sets the field back to *Pending* and locks it — and
  only a lead or the decision's owner may record it (the proposer is the owner unless
  another member is named).
- **Outcome**: a decision with approvers is **approved** once every approver approves and
  **rejected** as soon as one rejects; each approver votes with *Approve* / *Reject*.
  Approvers are notified when they are named (the *A war-room decision awaits your
  approval* event, [Notifications](Notifications#the-event-catalog)). A decision without
  approvers is approved or rejected by a lead or its owner. Approvers and scope can change
  only while the decision is proposed. A proposed decision reads **Pending**.
- **After approval**: a lead or the owner can *Mark implemented* (and *Reopen*); an
  implemented decision is no longer open. *Supersede with a new decision…* proposes a
  replacement — the old decision becomes **superseded** when the new one is approved.
- **Open and overdue**: a decision is open while proposed, or approved and not
  implemented; an open decision past its target is overdue (and appears on the Board).
- **Filters**: status chips with live counts — All, Open, Pending, Approved, Rejected,
  Superseded, Overdue, Implemented — a case, and a search over the D-number, the title and
  the owner.
- **Edits** by a lead, the owner or the proposer; every change is kept in the decision's
  trail. **Deleting** is lead-only, and refused while an
  [asset flag](Asset-Flags#flags-that-require-a-decision) or a
  [vulnerability finding](Vulnerabilities#findings) cites the decision.

An approved decision is what an asset flag marked *Requires a decision* — *Accepted
risk*, for instance — must cite: one of a room the case is attached to, deciding for that
room, that case or that asset. A vulnerability finding may cite one under the same rule.

## The Board

*(on `main`, not yet released)* The **Board** tab — the first tab, where a room opens — shows the room at a glance, built from what the
room and its attached cases already hold. Figures cover the attached cases **you** can
open — membership still grants nothing (a guest sees every attached case, read-only); an
attached case you cannot open shows as a locked card and counts in no figure. The header
says how many cases that is and when the board was computed, and the board refreshes
itself every minute while it is on screen and nobody is editing it.

It has three zones. **Indicator tiles** run across the top; each opens the tab that
explains it, already filtered:

| Tile | Shows | Opens |
|---|---|---|
| Compromised | Compromised assets, and how many carry no flag yet | [Scope](#scope): compromised assets |
| Open decisions | Open decisions; how many are overdue and how many are due within 24 hours | Decisions, on the *Open* chip |
| Exceptions | Assets with an exception flag | Scope: exception flags |
| Open tasks | Open room tasks; how many are in progress and how many overdue | Tasks |
| Flags | The share of assets done, and how many carry each [asset flag](Asset-Flags) or none (a double-width tile) | Scope; each flag in its legend opens Scope on that flag |
| Open vulnerabilities | Open findings on the assets of the attached cases | Scope: vulnerable assets |
| Exploited & open | Exploited findings not fixed yet (the tile turns red) | Scope: exploited findings |
| Overdue | Open findings past their due date | Scope: overdue findings |
| KEV open | Open findings listed in CISA KEV | Scope: KEV findings |
| Vulnerable assets | Assets with an open finding | Scope: vulnerable assets |

**Panels** fill a wide main column and a narrow side column:

| Panel | Shows |
|---|---|
| Cases | One card per attached case: customer, owner, state, severity, the share of its assets done, compromised assets, case tasks open and in progress, exceptions, open findings, and its assets by flag |
| Open decisions | The open decisions with their targets (overdue in red, due within 24 hours in amber), votes still pending, and *awaits your vote* |
| Needs attention | What nobody has acted on yet — below |
| Open tasks | Open room tasks, the ones in progress first; can be limited to chosen teams or to the tasks in progress |
| Note | A Markdown note for everyone in the room |

**Needs attention** lists, the most urgent first:

- a compromised asset with **no flag at all** (high) — any flag set on it shows someone
  has looked;
- an exception flag that cites **no decision** (medium);
- a decision past its target (high), due within 24 hours or awaiting your vote (medium);
- each exploited finding still open (high), and each open finding past its due date
  (medium) — one line per finding;
- a room task past its due date (medium).

Each line names its case and carries an **Open** or **Review** button; the panel says when
it was computed and shows 50 lines at most. A guest's list has no finding lines and no
links into the cases.

A **lead** sets the room's board for everyone with *Edit board*: an editor showing the
three zones, where widgets are dragged between compatible zones (a tile stays among the
tiles), added with *Add an indicator* or *Add a widget*, set up (title, column, task
options, note text) or removed — arrow buttons do the same from the keyboard. A board
holds 40 widgets at most, and a closed room's board cannot be changed. Anyone can
**Customize** the board for themselves — show or hide widgets, reorder them, move a panel
to the other column — and that choice is kept in their browser only. The default board has
every tile and the Cases, Open decisions, Needs attention and Open tasks panels.

## Scope

*(on `main`, not yet released)* The **Scope** tab lists every asset of the attached cases you can open: its type, IP and
domain, its case, its compromise status, its [flags](Asset-Flags) (with the decision each
cites) and its open [vulnerability findings](Vulnerabilities) — exploited, in CISA KEV,
overdue. Quick filters with counts — *Compromised*, *Without a flag*, *Done*,
*Exceptions*, *Vulnerable*, *Exploited*, *KEV*, *Overdue findings* — combine with a case
picker, a flag picker and a search over name, IP, domain and type; rows sort by case, by
name, compromised first or most findings first, 100 to a page. An asset's name opens it
on its case's Assets page, its findings on its Vulnerabilities tab.

The Board's tiles and flag legend open this tab already filtered, and an address does the
same: `?pane=scope&compromised=1`, or `flag=` (a flag id or `none`), `kind=` (`status`,
`done` or `exception`), `vulnerable=` (`open`, `exploited`, `kev` or `overdue`), `case_id=`,
`q=`. The attached cases you cannot open are counted, never listed. Guests do not get this
tab.

## Vulnerabilities

*(on `main`, not yet released)* The **Vulnerabilities** tab lists the entries of the
[vulnerability catalogue](Vulnerabilities) the room follows (**Tracked**, each with the
room's note — responders and leads add, annotate and remove them), and every
vulnerability recorded on the assets of the attached cases you can open, with open /
recorded counts per case. Guests do not get this tab.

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
being mentioned, task assignment, being named a decision's approver (*(on `main`, not yet released)*), and
published SitReps (with a separate, email-on
**leadership** event for the `@leadership` team since `IRIS-NG-v2.2.1` — see *Situation
reports* above). **Per-message stream notifications exist but default to off** — they
fire once per message, so members opt in rather than being opted in. *(on `main`, not yet released)* Each opens the
tab it concerns (`?pane=stream`, `tasks`, `sitreps`, `decisions`); being added opens the
Board.
