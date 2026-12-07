# War Rooms

Since `IRIS-NG-v2.0.0`, a **war room** is a persistent workspace for an incident that
has outgrown one case — the first thing in IRIS-NG that is genuinely about several
cases at once. A room attaches cases, gives the responders a shared stream, tasks,
notes, timelines and situation reports, and carries the cross-case correlation view for
its cases.

Rooms live in the sidebar under **Investigation → War Rooms**, as a card grid filtered
by status chips. Since `IRIS-NG-v2.12.0` a sidebar of [categories](#categories-and-archive) files
them, and archived rooms wait in an *Archived* section below the grid.

Since `IRIS-NG-v2.10.0` a room's tabs run Board, Stream, Scope, Decisions, Summary, Timelines,
Tasks, Notes, SitReps, Cases, Members, Teams and Correlation, and a room opens on its
[Board](#the-board); `?pane=<tab>` in the address opens another tab.
Since `IRIS-NG-v2.12.0` the **Datastore** button in the room header opens the room's own files
([Datastore](#datastore)).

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
  them ([Notifications](Notifications)). Since `IRIS-NG-v2.39.0` a lead can give a [team](#the-stream)
  a room role: its members act with the highest of their own role and their teams', and
  the members list shows it ("lead via @ops").
- **Who creates and who reads** *(since `IRIS-NG-v2.39.0`)*: creating a room - or promoting a
  correlation group into one - needs the `war_rooms_create` permission, which every group had
  when it came. `war_rooms_read_all` lists every room and opens any of them as an observer
  who changes nothing (no message, reaction or vote); a lead adds that user to let them take
  part. A server administrator who is not a member still acts as the room's lead.
- **Statuses**: *open*, *active*, *standby*, *closed*. Only a closed room is read-only.
  Closing a room that was promoted from a correlation group frees that group to be
  promoted again.
  Archiving is not a status: an archived room keeps its own (see
  [Categories and archive](#categories-and-archive)).
- **Deleting a room is lead-only** and removes the room and its own content (stream,
  tasks, notes, SitReps, room timelines, the files of the Stream and the datastore). Linked cases are untouched — the room only
  ever referenced them.
- **Guests** *(since `IRIS-NG-v2.4.0`)* Outside participants — the affected
  organisation's lead, a partner liaison — can be invited into one room without becoming
  IRIS-NG users. They sign in through the guest portal with email and password, take part
  as responders - or, since `IRIS-NG-v2.39.0`, read only as observers when the lead invites them
  so - on the room's own content (stream, polls, room tasks, room notes,
  SitRep drafts, room timelines, teams, ICS forms, and since `IRIS-NG-v2.12.0` the [datastore](#datastore)
  apart from copying to a case; since `IRIS-NG-v2.10.0` they read the Decisions and Board
  tabs and change nothing, and get no Scope tab), see every attached case read-only
  (attaching is the sharing decision; since `IRIS-NG-v2.39.1` a lead can limit a guest to the room's own
  content and to some Stream topics - [What a guest reads](Guest-Portal#what-a-guest-reads)), get no AI feature, and lose access at expiry, on
  revoke, or when the room closes (archiving it does not). Rooms also carry a
  **slug** (Edit dialog) for their portal address. Everything about them is on
  [Guest Portal](Guest-Portal).

## Categories and archive

*(Since `IRIS-NG-v2.12.0`.)*

**Categories** file rooms on the War Rooms page. Its sidebar lists *All*, *Uncategorised* and one
entry per category, each with the number of rooms in it; picking one filters the grid, and your
choice is remembered in your browser. The list is shared by everyone:

- Anyone signed in adds a category (*+* at the top of the sidebar) or renames one (the pencil).
  A name has 1 to 64 characters and is unique whatever its letter case; there can be 200
  categories.
- Deleting a category (the bin) is for the person who created it or a server administrator. Its
  rooms become uncategorised; nothing else changes.
- A room's **leads** file it: drag its card onto a category (or onto *Uncategorised*), or pick one
  from the card's **Move** menu. The *New war room* dialog files a new room as it is created
  (*Category (optional)*).

**Archiving** takes a room off the list and changes nothing in it. Archived is neither closed nor
deleted:

| | Closed | Archived | Deleted |
|---|---|---|---|
| On the War Rooms page | in the grid (the *Closed* chip lists them) | in the *Archived* section | no |
| Content | read-only | unchanged (read-only only if the room is also closed) | gone |
| Guests | lose access until the room is reopened | keep their access | gone |
| Undo | choose another status | *Restore* | none |

A lead archives a room with **Archive** on its card or in its header, and brings it back with
**Restore** - on its card in the *Archived* section, or in the banner an archived room shows at the
top ("This room is archived ... It keeps its state and works as usual; it is only off the War
Rooms list."). The room keeps its status, members, guests, cases and content, and still opens from
its address and its notifications. The *Archived* section at the bottom of the War Rooms page opens
on a click, follows the selected category and status chip, and gives each room the date it was
archived. Archiving, restoring and filing each write a line in the room's activity log
([the Stream's Activity panel](#the-stream)).

As everywhere in war rooms, a server administrator who is not a member of a room acts as its lead.

## The stream

Since `IRIS-NG-v2.10.0` the **Stream** tab has three columns:

- **Conversation** (left): the room's topics, its threads, a searchable **Decisions & Pins**
  list (decisions, pinned messages and notes; a click jumps to the entry) and the slash
  commands.
- **The chat** (middle): messages grouped by author, polls, and the lanes you send to the
  chat. Older messages load as you scroll up, and the search box searches the whole room on
  the server.
- **Activity** (right): activity on the attached cases you can open, changes in the room,
  room tasks assigned or completed, and system events — with a filter, lane chips with
  counts, hour headers, runs of similar events folded into one line (*Show all* opens
  them), pause / resume, *Discuss in chat* (quotes the line into the message box with a
  link back) and a bell on each line that mutes that kind of event, that case or that
  lane. Drag its edge to resize it, or hide it; a thread opens in its place.

**Activity settings** decide where each lane goes — *Rail* (the Activity panel), *Chat*
(inline in the conversation) or *Off*. Messages and polls always stay in the chat.

| Lane | Carries | Default |
|---|---|---|
| Case activity | Notes, IOCs, assets, evidence, datastore files, tasks, timeline events and the lifecycle of the attached cases you can open (a guest: every attached case) | Rail |
| War-room activity | Changes in the room, by family: the room, members, teams, topics, notes and folders, tasks, timelines and their events, SitReps, tracked vulnerabilities | Rail |
| Tasks | Room tasks assigned or completed | Rail |
| System | The room created, its state changed, a guest joining | Rail |
| Notes / Pins | Room notes created, messages pinned | Chat |
| Decisions | The [register](#decisions)'s events — proposed, registered from a `/decision` message, approved, rejected, superseded, implemented, reopened — each with an *Open* link | Chat |
| SitReps | SitReps published | Chat |
| Case attached / detached | Cases joining or leaving the room | Chat |

*Fold bursts* turns three or more similar events in a row into one line; *Quiet mode* hides
case "updated" events and keeps creations, deletions and state changes; under *Cases* you
mute an attached case or single kinds of its activity. The settings are saved to your
profile and apply in every war room you open; a guest's stay in its browser.

**The room's activity is a log.** Every change to a room's members, guests, teams, notes
and folders, tasks, timelines and their events, SitReps, attached cases (attach and
detach), tracked vulnerabilities, topics, pins, state, priority and Board layout writes one
line naming who made it, in the same transaction as the change. A change made outside a
request (a background task) reads as *IRIS*, and repeated saves of one object by one person
within 10 minutes stay one line. The upgrade to 2.10.0 fills the log once from what each
room already recorded, so existing rooms keep their history.

In the chat:

- **Editing and deleting** *(since `IRIS-NG-v2.10.0`)*: the author edits a message (marked
  *(edited)*) and deletes it; a lead deletes any message. A deleted message leaves the
  stream and stays in the database. Since `IRIS-NG-v2.16.10` nothing reads it any more: the room's
  message list, a file only deleted messages carried (no longer served, and it cannot be
  attached again), the `/decision` messages *From chat* offers, and the AI room summary and
  SitRep drafts. A pin line for it reads *Pinned a message* without its first words, and a
  search no longer finds it.
- **Reactions** *(since `IRIS-NG-v2.10.0`)*: hover a message to react with an emoji; a click
  on a reaction adds or takes back yours, and each shows its count and who reacted (20
  different reactions per message at most). Everyone in the room reacts, observers
  included.
- **Threads**: *Reply in thread* (or the replies chip under a message) opens the thread
  beside the chat; replies stay in their thread and the chat shows how many there are.
  `/thread <title>` starts a named one, which its author or a lead can rename. Since
  `IRIS-NG-v2.10.0` the author of the first message and everyone who replies follow the thread
  and are told of each new reply (guests by email); *Follow* / *Unfollow* changes that for
  you.
- **Topics** partition the chat; *# Main* always exists. *+* or `/topic <name>` creates
  one, and *Posting to* above the message box shows and changes where your next message
  goes. Since `IRIS-NG-v2.10.0` a lead or the topic's creator can archive a topic: its messages
  leave the chat and it turns read-only, listed under *Archived* until it is restored (since
  `IRIS-NG-v2.16.10` that covers reactions and thread renames too; a message can still be deleted). Since
  `IRIS-NG-v2.39.1` a lead can limit a guest to some topics: the others do not exist for that guest
  ([What a guest reads](Guest-Portal#what-a-guest-reads)), and *Not emailed: @handle ...* under the message box
  says a mentioned guest does not read the topic.
- **Pins** mark what matters (*Pin* on a message, or `/pin <text>`); pinned messages and
  `/decision` entries are copied into the ICS 214 activity log when the
  [ICS forms](ICS-Forms) are created.
- **Files** *(since `IRIS-NG-v2.10.0`)*: the paperclip, a file dropped on the chat or a pasted
  picture attaches files to a message — ten at most, 25 MB each. A picture shows in the
  message; every other file downloads. Files are kept with the server's datastore (the
  `server_data` volume, under `datastore/war-rooms/room-<id>/`, so a backup of that volume holds
  them) and removed with the room. Since `IRIS-NG-v2.12.0` the room's [Datastore](#datastore) lists them
  under *Stream attachments* and keeps larger files (100 MB each) in folders of its own.
- **Emoji**: the smiley inserts one, and `:name` completes one as you type (`:tada:`).
- **@mentions** autocomplete over the room's members (by login) and its teams (by
  slug). A mention notifies — including a self-mention, since typing a login is an
  explicit address. While the autocomplete is open, Enter completes instead of sending.
  Messages highlight the mentions that resolved (since `IRIS-NG-v2.2.0`); the same palette
  now sits on every comment box outside the room — see [Notifications](Notifications#mentioning-someone).
- **Teams** are named groups inside a room — `@ir-leads` reaches everyone in the team
  at send time. Teams accept **room members only**: they group, and never make anyone a
  member. Since `IRIS-NG-v2.39.0` a lead can give a team a room role (the Teams tab's select); its
  members and guests act with the highest of their own role and the team's (a guest at most
  responder), and only a lead then changes who is in it, deletes it or changes the role.
  Administrators can define **default teams** under Settings → War room teams (name,
  description, colour, order, enabled) (since `IRIS-NG-v2.2.0`). Every *new* room — created or
  promoted from a correlation cluster — starts with one empty team per enabled default,
  and the lead adds the people; existing rooms are not changed, and a seeded team is an
  ordinary room team afterwards.
- **Polls** — 2 to 20 options, single- or multiple-choice, optional auto-close,
  optional anonymity. Anonymous polls withhold voter names **server-side**, not merely
  in the UI. Everyone with room access votes, observers included. Since `IRIS-NG-v2.39.1` a poll belongs to the
  topic it was started in - it shows with that topic and hides with it, and a vote is refused once the topic is
  archived; a poll from before has no topic and shows in every topic. A poll is closed by the member or guest who
  started it, or by a lead (since `IRIS-NG-v2.44.1` a guest sees *Close poll* only on its own polls).
- **Slash commands** — 13 of them, with a completion palette: `/task` creates a room
  task, `/decision` proposes a decision (since `IRIS-NG-v2.38.1` it is added to the
  [Decisions](#decisions) tab as it is posted), `/topic` and `/thread` organize, `/summary` asks the AI for a
  draft, `/priority` sets severity, and so on. Since `IRIS-NG-v2.5.0` `/note <text>` creates
  a note on the **Notes** tab (first line = title, the whole text = body) and links to it
  from the command status; `/pin` keeps the stream note. Command arguments may span lines.
  Typing `/` in the message box lists the commands: since `IRIS-NG-v2.38.1` the arrow keys
  move the highlight, Tab fills in the highlighted command and a space, and Escape closes
  the list. Enter sends what is typed, so a half-typed command answers *Unknown command*.
- **Resource tokens** insert a case, asset or indicator inline as a linked chip, picked
  from the linked cases — so "this host again" can be *that host*, clickably. A guest picks from Events and Tasks
  only (since `IRIS-NG-v2.44.1`; IOCs and Assets read case pages a guest does not reach), and a guest who reads no
  attached case has no picker.

The stream is REST polled every few seconds by design — no websocket dependency, and it
survives every proxy that plain HTTPS survives.

A room address with `?pane=<tab>` opens that tab (`?pane=decisions&d=<id>` opens one
decision, `?pane=stream&thread=<id>` one thread), which is the link approvers and thread
followers receive; the mention, chat-message, task and SitRep notifications link to their
tab the same way. Opening the Stream shows its newest message.

## Tasks, timelines, notes

- **Tasks** — room-level tasks (distinct from case tasks) with a list and a kanban
  board, subtasks, tags, due dates and assignment; re-assignment notifies. A task is assigned to a member of the
  room or an active guest of it (since `IRIS-NG-v2.44.1`; any active user was accepted): the task form lists the
  room's members and guests, and `/task` / `/assign` answer *@login is not a member or guest of this room* for anyone
  else. A task keeps its assignee when it is edited, even one no longer in the room (*Name (not in this room)*).
  Below them,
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

## Datastore

*(Since `IRIS-NG-v2.12.0`.)* **Datastore** in the room header opens the room's own files: a folder
tree on the left (*Room files*, its folders with their file counts, and *Stream attachments*) and,
on the right, the files of the selected folder with their size, when they were added and by whom,
their description and tags.

| Who | What |
|---|---|
| Observers | Browse, search and download |
| Responders, leads and guests | Also upload, edit (name, description, tags), replace the contents, move files, and create, rename and move folders |
| Whoever created a file or folder, and the room's leads | Delete it |
| Responders and leads, not guests | Copy a file to a case |

- **Upload** (or drop files on the list) takes up to 20 files at once, 100 MB each, into the folder
  you are in. **Edit** changes a file's name, description and comma-separated tags, and can replace
  its contents.
- **Folders** nest eight deep at most, 500 per room; a folder's name is unique in its parent
  whatever its letter case. **Deleting a folder deletes no file**: what it holds moves up one
  level, and a subfolder whose name is taken there gets a number added.
- **Search** looks through every folder of the room's files at once (names, descriptions and tags;
  not the Stream attachments) and shows each file's folder.
- **Stream attachments** lists the files attached to messages in the [Stream](#the-stream) that have
  not been deleted, read-only: they download, link and copy to a case like the others and are managed in
  the Stream.
- **Copy as Markdown link** copies a Markdown link to the file, to paste into a room note, a SitRep
  or the chat.
- **Copy to a case** puts a copy in the datastore of a case attached to the room, in a folder named
  *War rooms*, described as `Copied from war room WR#<id> (<name>)` followed by the file's own
  description, with its tags; the room keeps its own copy, and the case's activity log
  records the copy. It needs full access to that case; the dialog lists the attached cases you can
  open.
- A **closed** room's datastore is read-only. Every upload, change, move and deletion writes a line
  in the room's activity log.

The files are kept with the Stream's, in the `server_data` volume under
`datastore/war-rooms/room-<id>/datastore/`, and are removed with the room. They are served as
downloads, never run in the page ([Security](Security)).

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
separate field under it, edited from the room's *Edit* button; both exports send it, and the
room's name, with client and case names redacted by the MISP cluster module's rule (the STIX
export since `IRIS-NG-v2.44.2`). Detail on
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

Since `IRIS-NG-v2.10.0` the **Decisions** tab is the room's register of what was decided, numbered
**D-1, D-2…** per room. A decision has its text (the *Decision* field), a Markdown
rationale, an owner, a target date and time (UTC), optional **approvers**, and what it
**applies to**: chosen cases (as chips) and assets (by a search) of the attached cases, or
— nothing chosen — the whole room (a case you cannot open shows as restricted).

- **Proposing**: responders and leads use *+ Propose*, or post `/decision <text>` in the
  [stream](#the-stream): since `IRIS-NG-v2.38.1` their `/decision` is added to the register
  as it is posted - a pending decision linked to its message, its first line the title (cut
  on a word at 256 characters), the whole message the rationale when it says more. The
  message box names its D-number, an open Decisions tab shows it at once, and the message's
  chip reads *decision D-n* and opens it. *From chat* (*Promote a chat decision*) lists the
  `/decision` messages of the stream not registered yet - a guest's, and those posted before
  2.38.1 - and *Register* turns one into a decision linked to its message. An empty register
  says what a decision is and offers the same two buttons.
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

Since `IRIS-NG-v2.10.0` the **Board** tab — the first tab, where a room opens — shows the room at a glance, built from what the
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
| Cases | One card per attached case: customer, owner, state, severity, the share of its assets done, compromised assets, case tasks open and in progress, exceptions, open findings, and its assets by flag (a guest's card has no customer, owner or case task counts, since `IRIS-NG-v2.16.10`) |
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

Since `IRIS-NG-v2.10.0` the **Scope** tab is the room's working view of what its attached cases
hold, in sub-tabs with counts: [Assets](#assets), [IOCs](#iocs), [Customers](#customers),
[Vulnerabilities](#vulnerabilities) and [Staging](#staging). It covers the attached cases
**you** can open; the others are counted, never listed. Guests do not get this tab.

**Every change follows the case's rules.** A change goes through the case's own paths —
flag history, the case's activity log, object history, module hooks — and needs **full
access to each case it touches**: the room role is not enough. The server answers one
result per asset (and per flag or target case), so a selection spanning cases can partly
succeed, and the page lists what was refused and why. Observers, guests and closed rooms
change nothing.

**A copy across customers asks first.** A push, an add to several cases, a staged object
or a registry asset going into another customer's case is refused until you confirm: the
dialog names the customers, and *Share across customers* sends it again. Confirm only when the data may be
shared between them — the same call as attaching their cases to one room.

### Assets

Every asset of those cases: its type, IP and domain, its case and customer, its compromise
and analysis status, its [flags](Asset-Flags) (with the decision each cites), its linked
IOCs, its open [vulnerability findings](Vulnerabilities) — exploited, in CISA KEV, overdue
— and its last update. Filter by case, customer, flag (one flag, *No flag*, any "done" flag
or any exception flag), *Compromised only*, findings (open, exploited, CISA KEV, overdue
or none) and a vulnerability identifier (any letter case), and search by name, IP, domain,
type or tags; sort by case, name, most findings, compromised first or last update; group
by case, by vulnerability or not at all; 100 to a page. An asset's name opens it on its
case's Assets page, its findings on that asset's Vulnerabilities tab. The **flag board**
view shows one column per flag, and dragging a card onto a flag sets it (a flag that needs
a reason or a decision asks for it first).

Responders and leads of an open room **select assets** and, in one go:

- set or remove flags (a flag that needs a reason or an approved decision asks for it);
- set the compromise status, the analysis status or both;
- *Record vulnerability*: one [finding](Vulnerabilities#findings) of the same vulnerability
  on each asset (an asset that already carries it is reported, not duplicated);
- *Push to cases*: copy them into other attached cases — name, type, description, IP,
  domain, tags, compromise and analysis status, never the flags; a case that already holds
  the asset is skipped.

A group copies as a table (pick the columns) to paste into a sheet or a note, or downloads
as CSV.

Below the table, **Attached from the Assets Manager** lists the
[registry](Customer-Asset-Registry) entries put in the room's scope with *Attach from
Assets Manager*, each linked to one of the cases or to none, with a note. You see the
attachments of customers you have access to and a count of the others. *Push* copies one
into attached cases as a case asset — name, type, compromise status, and the IP, domain,
tags and description of its latest sighting — where flags and statuses then apply;
*Detach* removes it from the room, never from the registry.

### IOCs

Every IOC of those cases, deduplicated: one row per indicator (the same type, and the same
value once defanged spellings and letter case are set aside — the rule of
[IOC Deduplication](IOC-Deduplication)), one column per case. A tick means the case holds
it; a dashed cell is a case missing it, and a click on it copies the IOC there (value,
type, TLP, description and tags). A row's TLP is the most restrictive of its cases'.
Select rows to push several at once.

### Customers

The scope summed per customer: cases, assets, compromised assets, assets with a "done"
flag, IOCs (distinct per case, summed) and open findings; a button shows that customer's
assets.

### Vulnerabilities

The entries of the [vulnerability catalogue](Vulnerabilities) the room follows
(**Tracked**, each with the room's note — responders and leads add, annotate and remove
them), and every vulnerability recorded on the assets of the attached cases you can open,
with open / recorded counts per case. `?pane=vulnerabilities` opens this sub-tab.

### Staging

Assets and IOCs typed into the room before they land in a case (*Add asset* or *Add IOC*
with *Stage for later*), kept with the cases they are meant for and a note. Edit one,
*Discard* it, or *Push* it: it is created in each chosen case through the case's own path,
and the row goes once every target case holds it - since `IRIS-NG-v2.16.10` only when you can open
every target case: a row with a target you cannot open stays, for someone who can push it there.
A room keeps 500 staged objects at most.
Responders and leads of an open room change the list; every member reads it.

### Adding, exporting and the address

The header carries:

- **Add asset** / **Add IOC**: one object created in several attached cases at once (an
  asset with initial flags if you like; an IOC needs a TLP), or kept in Staging for later.
- **Export**: the IOCs you can see, deduplicated, as a file — a **blocklist** (`.txt`, one
  value per line) or **CSV** (value, type, TLP, description, tags, cases and customers),
  both leaving TLP:RED out unless *Include TLP:RED* is ticked (an IOC with no TLP goes
  out); or **STIX 2.1**, TLP:GREEN and TLP:CLEAR only, whatever is ticked. How many were
  left out is shown after the download.
- **Attach from Assets Manager** (above).

The Board's tiles and flag legend open the Assets sub-tab already filtered, and an address
does the same: `?pane=scope&compromised=1`, or `flag=` (a flag id or `none`), `kind=`
(`status`, `done` or `exception`), `vulnerable=` (`open`, `exploited`, `kev`, `overdue` or
`none`), `vuln=` (an identifier), `case_id=`, `customer_id=`, `q=`; `tab=` opens another
sub-tab (`?pane=scope&tab=iocs`).

## Correlation in the room

The correlation engine and every `/api/v2/correlation/` endpoint are unchanged
([IOC Correlation](IOC-Correlation)) — what moved is where you work with results.

- The war-rooms page carries a **discovery panel** of correlated case groups, each with
  **promote to war room** (with `war_rooms_create`, since `IRIS-NG-v2.39.0`): creates the room, attaches the cases, and seeds the room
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
  export never looks complete. Since `IRIS-NG-v2.44.2` the STIX export is fetched before it
  is saved: when nothing may be shared the pane says why (the link opened the refusal as a
  JSON page), and after a download or a push it gives the withheld count and the names that
  may not have been redacted ([IOC Correlation](IOC-Correlation#stix-21-export)).

## Notifications

Room events ride the normal catalog ([Notifications](Notifications)): being added,
being mentioned, task assignment, being named a decision's approver or following a
thread that gets a reply (both since `IRIS-NG-v2.10.0`), and
published SitReps (with a separate, email-on
**leadership** event for the `@leadership` team since `IRIS-NG-v2.2.1` — see *Situation
reports* above). **Per-message stream notifications exist but default to off** — they
fire once per message, so members opt in rather than being opted in. Since `IRIS-NG-v2.10.0` each opens the
tab it concerns (`?pane=stream`, `tasks`, `sitreps`, `decisions`; a thread reply opens its
thread); being added opens the Board.
