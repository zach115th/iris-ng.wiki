# AI Workflows

*Since `IRIS-NG-v2.49.0`.* An AI workflow is a chain of steps IRIS runs on one case or one alert: it reads data, asks
the AI, decides, and leaves **suggestions** and **questions** for analysts. A workflow never changes a case or an
alert by itself: what it suggests is done only when someone accepts it, and then with that person's own access.

Workflows are built in **Settings → AI → Workflows** (`/manage/ai-workflows`; *AI workflows* before
`IRIS-NG-v2.50.0`). Analysts meet what they leave in the [case header](Case-Header#suggestions), the alert's
[detail pane](Alerts#the-detail-pane) and the **Suggestions** page in the sidebar (`/suggestions`; *AI Suggestions*
before `IRIS-NG-v2.50.0`).

## Before you start

- **Who builds them:** server administrators and the groups given **AI workflows manage** (`ai_workflows_manage`) in
  Manage → Groups. The Administrators group has it; no other group until you grant it. Each workflow has an owner,
  and other builders open it only as it is shared with them ([Who may do what](#who-may-do-what)).
- **An AI backend** (Server settings → AI) for the AI steps. The per-feature table has an *AI workflows (AI steps)*
  row, so the workflows can use a backend of their own ([AI Features](AI-Features#backend-configuration)).
- **What leaves the instance:** a Gather data step reads the case or alert, and an AI step sends what was read to the
  AI backend chosen for AI workflows; read what your backend's terms allow. TLP:RED IOCs are left out unless you untick
  it on the step.
- **Nothing runs until someone makes a workflow and switches it on.** A new, imported or duplicated workflow, and one
  added from the library, starts switched off; the [switch for every workflow](#the-switch-and-the-daily-budget)
  pauses them all.

## The switch and the daily budget

Since `IRIS-NG-v2.50.0` both are the *Workflows* card of **Settings → AI backends** (Server settings' AI tab,
`/manage/settings?tab=ai`; above the workflow list before), a server administrator's to change; each change is saved
at once.

- **Workflows run:** off pauses every workflow at once - nothing starts, test runs included, and runs already going
  are cancelled at their next step.
- **Daily AI token budget:** the AI tokens every workflow together may use in a UTC day, 1,000,000 by default. Once it
  is spent, new runs are skipped, test runs included, and AI steps are refused until midnight UTC; 0 means no AI step
  runs at all. The card shows what was used today.

The Workflows page shows a line only while workflows are switched off or the day's budget is spent.

## The page

The page lists the workflows you may open (an instance holds up to 200). Above the list: **Runs** ([the Runs
page](#runs)), **JSON guide** ([below](#the-json-guide)), **Library** ([below](#the-library)), **Refresh**, **Import**
(a file made by **Export**, format `iris-ng-ai-workflow/1`: it opens in the editor, not saved yet and switched off)
and **New workflow** (an empty one; the [templates](#templates) are in the library).

Each row shows:

- the **Active** switch, which only the workflow's owner or a server administrator moves;
- its name and description, its category, its number of nodes, *AI* when it has an AI step, *Published* when it is in
  the library, and its open suggestions;
- what starts it - Event, Schedule, Manual, Workflow (point at one to read the events, or when the schedule runs next);
- its **Owner**, *Shared* when it is shared (point at it to read with whom), and what you may do when it is less than
  everything;
- its version;
- its runs in the last 24 hours with the failed ones, the starts it skipped with the last reason, and its last run;
- its buttons: **Run**, **Edit** (**View** when it is shared with you to view), **Export**, **Duplicate** (an unsaved
  copy of your own, without its HTTP secrets; a keystore reference stays) and, for its owner and the server administrators, **Share**, **Move**,
  **Publish** and **Delete**. On a narrow screen they wrap onto two rows.

The search box reads names, descriptions, owners, categories and what starts each workflow.

### Categories

The panel beside the list files the workflows under categories from one list every builder shares (up to 100, names
up to 64 characters): **All**, **Uncategorised**, then each category, each with the number of workflows you may open
in it. Any builder adds, renames or deletes a category; deleting one leaves its workflows uncategorised. A workflow's
owner, or a server administrator, files it by dragging its row onto a category, by its **Move** menu or in the
editor's settings; filing it makes no new version.

### The library

**Library** (`?view=library`) holds the five built-in [templates](#templates) and the workflows builders publish for
each other, under fixed categories - Triage, Investigation, Enrichment, Hunting, Reporting, Operations and Other - with
a search. Each entry shows what starts it, whether it has an AI step and its number of nodes; **View JSON** shows its
file. **Add to my workflows** opens it in the editor as a new workflow of your own, not saved yet and switched off:
read each step, then **Save**.

**Publish** (on a row: the owner or a server administrator) puts the workflow as saved into the library, under a name,
a description and one of those categories; publishing it again replaces its entry with the workflow as saved then. An
entry never carries an HTTP request's password or secret header values: whoever adds it enters them again (a
[keystore](#the-keystore) reference stays: it names an entry, never holds a value). Every
builder reads every entry, whether the workflow itself is shared with them or not. An entry is replaced or removed
(**Unpublish**, **Remove from the library**) by its publisher or a server administrator, and stays after its workflow
is deleted. Two entries never share a name, nor an entry and a built-in template; the library holds up to 200.

### Who may do what

Every workflow has an **owner**: its maker, until a server administrator hands it to another builder (**Share**).
Besides its owner and the server administrators, a workflow is open to **every builder** - *Nobody else*, *May view
and test it* or *May edit it* - and to the **groups** it is shared with, each to view or to edit (up to 50 groups).
Only people who build workflows (*AI workflows manage* or server administrator) reach any of it: a member of a shared
group without the permission opens nothing. A new workflow is its owner's alone until shared; one made before
`IRIS-NG-v2.50.0` belongs to its maker and is open to every builder to edit.

| You may | With |
|---|---|
| Open it, its versions and its runs, test it, export it, duplicate it | View |
| Also change and save its graph, name and description, restore a version, cancel a run | Edit |
| Also switch it on or off, file it, change its limits, share it, publish it and delete it | Its owner or a server administrator |

A workflow nobody shared with you is left out of the list, the Runs page and the category counts. What a workflow
does by itself - started by an event, a schedule or another workflow - and a run an analyst starts from a case or an
alert do not depend on any of this. Since `IRIS-NG-v2.51.0` the keystore entries a workflow reads are its
owner's, and only its owner adds one to it ([The keystore](#the-keystore)).

## The editor

A workflow opens on its canvas. The bar above it holds the name; the version (*Not saved yet* before the first save),
with *Unsaved changes* and *Read only* when they apply; the **Active** switch (applied when you save; its owner's or a
server administrator's); and **Settings**, **Canvas**, **Versions**, **Runs**, **JSON**, **Validate**, **Run**,
**Export**, **Share**, **Delete** and **Save**.

- **Building:** the palette lists the steps in groups - Trigger, AI, Logic, Integration, Human, IRIS and Flow - with a
  search; click a step, or drag it onto the canvas. Drag from a step's output port onto another step to connect them.
  The panel beside the canvas edits the selected step; the problems left to fix are listed while you work (**Validate**
  asks the server at once), and a workflow with something left to finish cannot be switched on.
- **The canvas:** **Left to right** or **Top to bottom** places the steps again in that direction, which is saved with
  the graph (`"direction": "TB"`; left to right stores nothing); **Arrange** places every step in steps from the
  trigger; zoom, **Show the whole workflow**, and a minimap to click or drag the view around.
- **Keyboard:** Tab moves between steps and Enter moves into the selected one's settings; the arrow keys move it (with
  Shift, five times as far); Delete removes it; Ctrl + C / Ctrl + X / Ctrl + V copy, cut and paste, Ctrl + D duplicates,
  Ctrl + Z / Ctrl + Y undo and redo, Ctrl + A selects every step (Cmd on a Mac); Escape clears the selection.
- **Settings** (a panel beside the canvas): the description, the category and the [limits](#limits). A builder it is
  shared with to edit changes the description only.
- **Versions:** every save is a version, the newest 50 kept; **Restore** makes an earlier one the workflow again, as a
  new version.
- **JSON:** the workflow as text - its name, settings and graph - to copy, or to change and **Apply**: IRIS checks it
  first, Undo takes an Apply back, and nothing is saved until **Save**. A saved secret shows as its mask, which keeps it.
- **Export / Import:** a workflow as a file. Secrets are never exported, while a `{{ key('NAME') }}` reference is
  kept wherever it is written - it names a [keystore](#the-keystore) entry, never holds its value (since
  `IRIS-NG-v2.51.1`; 2.51.0 left one in a password or secret header empty) -, and an imported workflow opens
  unsaved and switched off.

A graph holds up to 200 steps and 400 connections, and has no cycles, so every run ends. There is no step that runs
code of your own.

### Steps

| Step | What it does | Leaves by |
|---|---|---|
| Trigger | What starts a run ([below](#starting-a-run)) | next |
| Gather data | Reads the run's case - its details, IOCs, assets, timeline, tasks, notes, evidence, linked alerts, war rooms and recent activity - or alert - its details, IOCs, assets, its cluster, linked cases and recent alerts sharing an IOC - as you tick them. Each part is capped in size | next |
| Find related | Lists open cases and recent alerts (30 days by default) that share IOC values or asset names with the run's case or alert, ranked by how much they share - by default the same customer only, 10 of each | next |
| AI step | Sends your instructions and the data read before it to the AI and asks for a reply holding up to 20 fields you list, each with a type (text, number, whole number, yes / no, one of a list, list of texts). Later steps read them as `nodes.<id>.output.<field>` | ok / error |
| Condition | Sends the run one way or the other: it can read an AI step's reply, an analyst's answer, a variable, the case or alert, and the trigger | yes / no |
| Set variables | Up to 30 named values (text, number or JSON) from templates, read later as `vars.<name>` | next |
| Suggest | Leaves a suggestion: a title, a reason, a confidence, a severity and up to 10 [actions](#what-a-suggestion-can-do), optionally only when a condition holds. It tells the owner (the default), the owner and the assigned analysts, or nobody | next |
| Ask an analyst | Puts a question with a form of up to 30 fields (text, one of a list, yes / no, number) on the case or alert and waits - 24 hours by default, 1 hour to 7 days | answered / timed out |
| HTTP request | Calls a web address of yours, for example a lookup service, with up to 20 headers and a body; later steps read `nodes.<id>.output.status`, `.json` and `.reply`. Redirects are not followed, link-local addresses and cloud metadata services are refused, and it waits 30 seconds at most. A password, token or secret header is stored sealed and never shown again; it may name a [keystore](#the-keystore) entry instead, `{{ key('NAME') }}`, as may the address, a header or the body | ok / failed |
| Notify | A message about the case or alert on the bell, and by email as each person chose, to its owner, its assigned analysts or up to 20 people you name - only those who can open it. It changes no record | next |
| Delay | Waits 1 minute to 7 days | next |
| Run workflow | Starts another workflow on the same case or alert, at most two deep; that workflow must allow it (*Another workflow can run it*) and be switched on | next |
| Stop | Ends the run, as succeeded or as failed | - |
| Note | A comment on the canvas; never run | - |

Text in a step is a template over `trigger`, `entity`, `nodes.<id>.output` and `vars`; `{{ key('NAME') }}`
reads a plain [keystore](#the-keystore) entry. An AI step's reply that does not
hold the fields it lists, and an HTTP request answered other than 2xx, leave by *error* / *failed*; a run whose graph
connects nothing there fails at that step.

### Starting a run

A Trigger step starts a run by any of four ways, together:

- **An event:** any of the [webhooks' events](Webhooks#events) - a new alert, a case update, a new IOC - once the
  change is saved; optionally only when the event matches a condition. An event runs on its alert, or its case (an
  IOC's event on the IOC's case); an event that belongs to neither starts nothing. The AI workflows' own events never
  start one.
- **A schedule:** every 15 minutes to 12 hours (counted from midnight UTC), or every day at a time in UTC, once for
  each open case or open alert that matches a condition - cases idle longest and alerts oldest first, 10 a time by
  default and 50 at most. A run reads the matching values as `trigger.record` (for example `trigger.record.idle_days`).
- **By hand:** the [Run menus](#run-menus) its trigger ticks - a case's, an alert's, or those of a case's items -,
  **Run workflow…** in the Suggestions panel, and a run for real from the [Run dialog](#running-one-from-the-page).
  Anybody who can open the case or alert may start it from the Suggestions panel; a case's Run menus ask full access
  to the case.
- **Another workflow:** its Run workflow step.

Before a run starts IRIS checks that AI workflows and the workflow are switched on, the [limits](#limits) and the day's
token budget. A start they refuse writes no run: it adds to the workflow's *Skipped* count with the reason.

### Run menus

*Since `IRIS-NG-v2.53.0`.* Under *Somebody can run it by hand* and its **Menu label**, the trigger lists **Run
menus**: where analysts find the workflow. A trigger saved before (and a workflow file without `manual_menus`)
keeps Cases and Alerts; *Run by hand* with none ticked leaves the workflow incomplete, so it cannot be switched on.

| Menu | Where | The run |
|---|---|---|
| Cases | **Run**, the lightning bolt in a case's header (on every case tab) | On the case |
| Alerts | An alert's menus on the Alerts page | On the alert |
| Assets, IOCs, Tasks, Evidence | **Run** beside **Edit** on the item's pane | On the item's case |
| Notes | **Run** in the note's toolbar | On the note's case |
| Timeline events | The menu of the event's dialog | On the event's case |

A **Run** menu lists, in three groups, the AI workflows offered there, the [webhooks](Webhooks#item-menus) with an
entry for that kind of item and the modules' manual actions; a long menu gets a filter, and every name is shown as
text. Running needs full access to the case: with less, the entries are greyed out and a line says why. An empty
menu names the Settings pages that add to it - AI workflows, Webhooks, Modules - among those you can open; a list
that could not be read offers **Try again**. Run on several rows of a legacy table (behind *Show legacy*), a
workflow starts one run each, for 50 rows at most.

Run from an item of a case, the workflow runs on that case - the case the page is on; an item of another case is
refused - and reads the item in `trigger`: `trigger.object_type` (`asset`, `ioc`, `note`, `task`, `evidence` or
`timeline_event`), `trigger.object_id`, `trigger.object_name`, and the item's fields as `trigger.data`, for example
`trigger.data.ioc_value` - the body a [webhook](Webhooks#item-menus) sends by hand. The case's activity line names
the item.

**Run workflow…** in a case's or an alert's Suggestions panel offers a workflow only when its Cases or Alerts menu
is ticked. The case's *Case actions* menu no longer lists the modules' actions (*Processors*), and a note's
three-dot menu is gone: both are in the Run menus; the IOC intel panel's *Run enrichment* and the menus of the
legacy tables stay. An alert's IOC menu on the Alerts page offers no AI workflow: a workflow runs on the case of what
it is run on, and an alert's IOC has none. A workflow file imported into `IRIS-NG-v2.52.0` or earlier loses
`manual_menus` and is offered in the case's and the alert's menus.

### Limits

| Limit | Default | What happens |
|---|---|---|
| Runs per hour | 60 (1 - 1,000) | More starts in an hour are skipped and counted |
| AI tokens per run | 50,000 (1,000 - 1,000,000) | Once a run has used them, its next AI step is refused |
| Dedup window | 10 minutes (up to 7 days) | An event on the same case or alert within it starts nothing, so a burst of updates starts one run |
| Skip while a run is active | - | An event for a case or alert that already has a run going starts nothing |

Every run also stops at 50 steps run, 10 AI steps and one hour of work (waits do not count), and leaves at most 5
suggestions and questions.

## The keystore

*Since `IRIS-NG-v2.51.0`.* **Settings → AI → Keystore** (`/manage/ai-keystore`) keeps API keys and other values
that workflows and [webhooks](Webhooks#secrets) read by name: write `{{ key('NAME') }}` where the value goes, and
IRIS fills it in when the step runs. The page is open to everybody who builds workflows and to server
administrators.

- **An entry** has a name (A-Z, 0-9 and _, up to 64 characters), a value (up to 8,192 characters), a description
  and a *Secret* switch. A secret's value is stored encrypted and never shown again: the list says only that it is
  set, and an edit that leaves the value empty keeps it. A plain entry may be made secret, never the other way
  round; the name and the scope stay as they were made. **Copy key()** copies the reference, and the list shows
  when a step or a webhook last used each entry. The keystore holds up to 2,000 entries.
- **Personal entries** are their maker's: only the workflows they own read them, and only they or a server
  administrator change or delete them.
- **Shared entries** are a server administrator's: every webhook reads them, and every workflow (*Every workflow*)
  or only the workflows whose owner is in one of the groups the entry names (up to 50). A shared secret must name
  the hosts it may be sent to.
- **Allowed hosts** (up to 50, one per line): `example.org`, or `*.example.org` for every host below it (not
  `example.org` itself). An entry that names hosts is sent to no other.
- **Who sees what:** a server administrator sees every entry; anybody else sees their own entries and the shared
  ones their workflows may read. When their own entry and a shared one have the same name, their workflows read
  their own, and the list marks the shared one. A secret's value reaches nobody, through the API either.

**Where `{{ key('NAME') }}` works** - written as the whole of a `{{ }}`, nothing else inside it:

- A **secret** entry only in an HTTP request step: as the whole of its password, token or a secret header, or
  inside its address, a header or its body.
- A **plain** entry in any template of any step.

When you save, a step naming a missing entry, or an HTTP request to a host its entry does not allow, is marked, and
the workflow cannot be switched on until that is fixed; a secret anywhere but an HTTP request is refused. Each
request checks again before it is sent: when the check fails, the step fails, says why, and nothing is sent. The
value is masked in the run's steps, in the address too. A secret shorter than four characters is sent but not
masked.

**Whose keystore a workflow reads:** its owner's, once the owner has saved it or switched it on - the owner's
personal entry first, then a shared one the owner's groups allow. So:

- Anybody else who may edit it, a server administrator too, cannot add a `key()` reference to it, send an HTTP
  request that reads one to another scheme or host, or stop such a request checking its receiver's certificate:
  the save answers `403`.
- A workflow handed to a new owner (**Share**) reads no entry until that owner saves it or switches it on, and one
  that was switched on and reads entries is switched off as it changes hands.
- The library, Export and **Duplicate** keep a `key()` reference - a name, never a value -, in a password or secret
  header too (Export and Duplicate since `IRIS-NG-v2.51.1`; 2.51.0 left one there empty, as they leave every typed
  secret). A copy, an imported file and a workflow added from the library read the keystore of whoever owns them:
  a name that owner's keystore lacks is marked when they save.
- A server administrator can change a shared entry's allowed hosts: whoever holds that role decides where a shared
  secret may go.

## Running one from the page

**Run** (on a row, or in the editor) opens the Run dialog on the saved workflow: pick a case or an alert you can open,
by name or number. Unsaved changes are saved first.

- **Test run** (the default): the saved version runs whether the workflow is switched on or not. What it would suggest
  or ask stays with the run as a **dry run** - nobody is told and nothing changes - and is listed under *Dry runs* on
  the [Suggestions page](#suggestions-and-questions) for those who build workflows. HTTP requests are only built and
  Notify steps tell nobody, unless you tick them; a Delay does not wait; its AI steps count against the day's budget.
  Anybody who may open the workflow may test it.
- **For real:** switch *Test run* off. It is offered only when workflows run, the workflow is switched on and its
  trigger lets it be run by hand; otherwise the dialog says why not. It runs as when somebody runs it from the case or
  the alert: its suggestions and questions reach the people who can open it, its Notify messages and HTTP requests are
  sent, and it counts against its limits.

Neither starts while workflows are switched off or the day's budget is spent.

### Runs

The editor's **Runs** tab lists the workflow's runs; the **Runs** page (`?view=runs`, or `?view=runs&run=<id>` for one)
lists every run of the workflows you may open, newest first, filtered by workflow, status, and case or alert. Each run
shows its status (queued, running, waiting, succeeded, failed, cancelled, skipped), how it started and what it ran on.
A run opens in the inspector: every step with its input, its output, the AI request and reply, the tokens and the time
it took. A run that waits can be cancelled there by those who may edit the workflow. Runs are kept 90 days; decided
suggestions 365.

### The JSON guide

**JSON guide** describes the workflow file - its fields, every step with its settings, the events, the actions a
Suggest step proposes, the fields a template can read and the limits - built from the same lists the server checks
against, with an example (the built-in template with the fewest steps). **Copy as Markdown** puts the whole guide on
the clipboard, for example for an AI asked to write a workflow; what it writes comes in through **Import**.

## Suggestions and questions

A suggestion carries a title, a reason, the workflow that made it and the actions it would do; a question carries a
form. Both show:

- in the [case header](Case-Header#suggestions)'s **Suggestions · N** chip and the alert's detail pane, which open the
  Suggestions panel - **Accept**, **Edit and accept**, **Dismiss**, **Send answer**, **History** and **Run workflow…**;
- on the **Suggestions** page (`/suggestions`; *AI Suggestions* before `IRIS-NG-v2.50.0`): those on the cases and
  alerts you can open, as a review queue.

On the page, since `IRIS-NG-v2.50.0`:

- **Tabs:** *To review* (the open suggestions and questions and, for those who build workflows, the dry runs), *Open*,
  *Dry runs* (only for those who build workflows: what test runs left, read-only - a dry run is never accepted and goes
  with its run), *Accepted*, *Dismissed*, *Expired* and *All*. Since `IRIS-NG-v2.50.1` a builder sees the dry runs of
  the workflows they may open only ([Who sees one](#who-sees-one)).
- **Filters:** the workflow (those of the suggestions listed and, for a builder, the workflows they may open - every
  workflow before `IRIS-NG-v2.50.1`), cases or alerts, the severity, and *Addressed to me* (the cases you own or are
  on the team of, the alerts you own); **Reset** clears them, and a line says how many are shown.
- **Rows** unfold into the reason, the actions or the question, and what each action did; those who build workflows
  get a **Why?** link to the run that made it when they may open its workflow (since `IRIS-NG-v2.50.1`). A link to
  one (`/suggestions?suggestion=<id>`) unfolds and outlines it, on any tab.
- **While AI workflows are switched off** a note at the top says so: nothing new is suggested until a server
  administrator switches them on again in Server settings → AI ([the switch](#the-switch-and-the-daily-budget); a
  link for a server administrator since `IRIS-NG-v2.50.1`), and what is listed can still be decided.

### Who sees one

Anybody who can open its case (read or full access) or its alert (the **Alerts read** permission and the alert's
customer), and every object it cites - a case, an asset or an IOC through its case, a war room by those who can open it. A cited
object you cannot open, or one that is gone, hides the suggestion. Guests never see one. A dry run is seen only by
those who build workflows and may open its workflow ([Who may do what](#who-may-do-what); every builder before
`IRIS-NG-v2.50.1`), when they can open what it is about and everything it cites.

### Accepting

**Accept** asks first (since `IRIS-NG-v2.50.0`): a dialog lists what will run, each action of a bundle with a tick
box. An unticked action is not run and is recorded as *skipped*; at least one runs (to run none, dismiss). What runs
runs in order, as you and with your access: each goes through the same code as the page that change belongs to, so
module hooks, webhooks, activity lines, history and notifications follow, and each needs the access its page needs.
**Edit and accept** lets you change the values first; the server checks them again, and a case, an asset or a war
room you name must be one the suggestion cites. The first action that fails stops the rest: the suggestion is marked
failed, and each action says done, failed, not run or skipped. A task an accepted suggestion creates carries the tag
`ai-suggested`; a note goes to the folder *AI suggestions* unless the action names another.

**Dismiss** asks for an optional reason, then hides it, and the same suggestion is not offered again for 30 days. A
question is answered, never dismissed: anybody who can open it may answer, the run goes on by *answered*, and
without an answer in time it goes on by *timed out*.

### What a suggestion can do

| On | Action |
|---|---|
| A case | Create a task (title, description, assignee); add case tags; add a note; add an IOC; add an asset; change the case (owner, state, outcome); flag an asset; attach to a war room |
| An alert | Merge into a case; escalate to a new case (each optionally with its IOCs and assets, and as a timeline event); change the alert (status, severity, owner, tags); comment on the alert |

## Templates

The [library](#the-library) holds five ready-made workflows (**New** offered them before `IRIS-NG-v2.50.0`), filed
under Triage, Investigation, Reporting, Operations and Enrichment, in the order of the table. **Add to my workflows**
opens one as a new, unsaved workflow: read each step and change what does not fit your team, then save; it stays
switched off until you switch it on.

| Template | Starts on | What it does |
|---|---|---|
| Alert triage | a new alert | Reads the alert and the open cases that share its IOCs or assets, then suggests merging it into one of them, escalating it to a new case or closing it as a false positive; when unsure it asks the alert's owner |
| Case kickoff | a new case | Reads its details, IOCs, assets and linked alerts, then suggests the first two investigation tasks and a few case tags |
| Closure review | a case update to Reporting or Closed | Reviews the case for gaps; when it is not ready, suggests the most important task and asks the owner whether it can close as it is |
| Stale case nudge | every day at 08:00 UTC | For open cases with no activity for more than 7 days (at most 20 a day), tells the owner and suggests the one next step that would move the case forward |
| IOC enrichment over HTTP | a new IOC that is not TLP:RED or TLP:AMBER+STRICT | Asks a lookup service you set up (its address and token in the HTTP request step), has the AI summarise the answer, and suggests a note and case tags when the IOC looks malicious or suspicious |

## Notifications and webhooks

- **The bell:** *An AI workflow suggests something or asks you* (a Suggest or Ask an analyst step) and *A message from
  an AI workflow* (a Notify step), on the bell by default and by email where you choose it
  ([Notifications](Notifications)).
- **Webhooks:** `ai_suggestion.created`, `ai_suggestion.accepted`, `ai_suggestion.dismissed`, `ai_suggestion.answered`
  and `ai_workflow_run.failed`, in the group *AI workflows* ([Webhooks](Webhooks#events)). They never start a workflow,
  and a test run's suggestions and failures send none. Since `IRIS-NG-v2.50.0` an `ai_suggestion.accepted` body marks
  an action left out *skipped* in its results.

## The API

Building workflows and reading their runs needs *AI workflows manage* or server administrator, and then the level the
workflow gives you ([Who may do what](#who-may-do-what)): a workflow you may not open is left out of the lists and
answers `404`, and a change your level does not allow answers `403` naming it.

| Route | What | Who |
|---|---|---|
| `GET` / `POST /api/v2/manage/ai-workflows` | The workflows you may open, with the two settings and the categories / a new one, yours | any builder |
| `GET .../<id>`, `GET .../<id>/versions`, `GET .../<id>/versions/<n>` | One workflow; its versions | view |
| `PUT .../<id>` | Its graph, name and description; the owner's fields (`is_enabled`, `category_id`, `runs_per_hour`, `tokens_per_run`, `dedup_minutes`, `skip_while_active`) only as stored | edit |
| `POST .../<id>/versions/<n>/restore` | Restores a version | edit |
| `PUT .../<id>/switch {is_enabled}`, `DELETE .../<id>` | Switches it; deletes it | owner |
| `POST .../<id>/test {entity_type, entity_id, allow_http, allow_notify}` | A test run | view |
| `GET .../<id>/runs?status=&before=&limit=`, `GET .../runs?workflow_id=&status=&entity_type=&entity_id=&before=&limit=`, `GET .../runs/<run>` | Its runs; every run of the workflows you may open; one run | view |
| `POST .../runs/<run>/cancel` | Cancels a run | edit |
| `GET` / `PUT .../<id>/sharing {owner_id, builders, groups}` | Who may open it: `builders` is `none`, `view` or `edit`, `groups` at most 50 `{id, can_edit}`; `owner_id` only a server administrator changes, to an active user who builds workflows (`switched_off` in the reply: the change switched off a workflow that reads the keystore) | owner |
| `GET` / `POST .../categories {name}`, `PUT` / `DELETE .../categories/<id>` | The categories | any builder |
| `PUT .../<id>/category {category_id}` | Files it (`null` = uncategorised) | owner |
| `GET .../library`, `GET .../library/<id>` | The library; one entry's file, without HTTP secrets | any builder |
| `POST .../<id>/publish {name, description, category}` | Publishes it (`201`), or replaces its entry (`200`) | owner |
| `DELETE .../library/<id>` | Removes an entry | its publisher or a server administrator |
| `POST /api/v2/manage/ai-workflows/check {graph, workflow_id}` | A graph's problems; nothing saved | any builder |
| `GET .../vocab`, `GET .../templates`, `GET .../targets?entity_type=&q=`, `GET .../users` | The steps, events and limits; the templates; what a run can run on; the people a Notify step can name | any builder |
| `GET` / `PUT /api/v2/manage/ai-workflows/settings {enabled, daily_tokens}` | The switch for every workflow and the daily budget | any builder; `PUT`: server administrators |

*Owner* is the workflow's owner or a server administrator. A workflow in a reply carries `owner_id`, `owner`,
`builders_access`, `shares`, `category_id`, `published_id` and your `access` (`view`, `edit` or `manage`).

The keystore (*AI workflows manage* or server administrator; [The keystore](#the-keystore)):

| Route | What |
|---|---|
| `GET /api/v2/manage/ai-keystore` | The entries you may see, `{entries, can_share, groups, limits}` |
| `POST /api/v2/manage/ai-keystore {name, value, is_secret, description, scope, every_workflow, groups, allowed_hosts}` | A new entry (`201`); `scope` `shared`, `every_workflow` and `groups` a server administrator's |
| `GET` / `PUT` / `DELETE /api/v2/manage/ai-keystore/<id>` | One entry; a change (`name` and `scope` stay, an empty `value` keeps a secret); deleting it - its owner's or a server administrator's, a shared one a server administrator's |

An entry in a reply carries `is_secret`, `value` (`null` for a secret, with `value_set`), `scope`, `owner`,
`every_workflow`, `groups`, `allowed_hosts`, `last_used_at`, `can_edit` and `shadowed` (a shared entry your own
entry of the same name is read before).

Running one by hand needs access to the case or alert: `GET /api/v2/ai-workflows/manual?entity_type=&entity_id=` lists
the workflows that run by hand there (since `IRIS-NG-v2.53.0` those whose Cases or Alerts [Run menu](#run-menus) is
ticked), and `POST /api/v2/ai-workflows/<id>/run {entity_type, entity_id}` starts one. The Run menus read
`GET /dim/hooks/options/<type>/list`, where an AI workflow's entry has `module_name` `aiwf:<id>`, and start it with
`POST /dim/hooks/call?cid=<case>` (full access to the case; an item of another case is refused in the reply). A
trigger names its menus in `manual_menus`, and `GET .../vocab` carries `menus` and `menus_default`.

Suggestions - anybody signed in, each seeing those of the cases and alerts they can open:

| Route | What |
|---|---|
| `GET /api/v2/ai-suggestions?entity_type=&entity_id=&status=&kind=&about=&workflow_id=&severity=&mine=&before=&limit=` | Newest first, `{suggestions, next_before, manager}` (`manager`: whether you build workflows). `status` is `open` (the default), `decided`, `all`, `review` (the open ones and, for somebody who builds workflows, the dry runs of the workflows they may open), one status, or several separated by commas - `test` (the dry runs of the workflows they may open) only for those who build workflows, `403` for others; `kind` is `action` or `question`, `about` `case` or `alert`, `mine=1` your own cases and alerts |
| `GET /api/v2/ai-suggestions/count?entity_type=&entity_id=` | The open ones on a case or an alert: `{open, actions, questions, workflows_active}` |
| `GET /api/v2/ai-suggestions/<id>` | One suggestion (a dry run's to somebody who builds workflows, may open its workflow and can open what it is about and cites) |
| `POST .../<id>/accept {edits, skip}` | Does its actions as the caller; `edits` is optional, a list with one entry per action - `null` or the values to change; `skip` the places of the actions to leave out (0 = the first; at least one is left to run) |
| `POST .../<id>/dismiss {reason}` | Dismisses it |
| `POST .../<id>/answer {answer}` | Answers a question: `answer` holds a value per form field |

Each suggestion in a reply carries `run_open`: `true` when you may open the run that made it (since
`IRIS-NG-v2.50.1`). A suggestion decided already answers `409`. `GET /api/v2/cases/<id>/header` carries `suggestions_open` and
`ai_workflows_active` ([Case Header](Case-Header#the-api)).

## Troubleshooting

- **A workflow never runs:** check that it and the switch for every workflow (Settings → AI backends, the *Workflows*
  card) are on, then its *Skipped* count - the dedup window, a run still going on the same case or alert, the
  runs-per-hour limit or the day's budget.
- **An AI step leaves by *error*:** open the run in the inspector - the request and the reply are kept. A reply that
  does not hold every listed field is an error; a reasoning model may need a larger reply budget on the step.
- **Settings → AI has no *Workflows* entry** (*AI workflows* before `IRIS-NG-v2.50.0`): the account needs *AI workflows
  manage* ([Troubleshooting](Troubleshooting)).
- **A workflow another builder made is not in your list:** it is its owner's alone until shared - its owner shares it
  with every builder or with one of your groups (**Share**).
- **Active, Move, Share, Publish or Delete is missing, or a save answers `403`:** those are the workflow's owner's or a
  server administrator's ([Who may do what](#who-may-do-what)).
- **Run offers a test run only:** the dialog says why - workflows are switched off, the workflow is off, or its trigger
  does not let it be run by hand.
- **A workflow is missing from a Run menu:** its trigger must tick *Somebody can run it by hand* and that [Run
  menu](#run-menus), and it and AI workflows must be switched on; reload the page after a change.
- **A Run menu's entries are greyed out:** running needs full access to the case.
- **Nobody sees a suggestion:** it needs readers of its case or alert who can also open every object it cites.
- **A dry run, a workflow in the filter or a Why? link is missing on the Suggestions page:** since
  `IRIS-NG-v2.50.1` a builder sees a dry run and a Why? link only for the workflows they may open, and the filter
  offers those workflows besides the workflows of the suggestions listed - its owner shares it ([Who may do
  what](#who-may-do-what)).
- **"No keystore entry NAME that this workflow may use":** the workflow's owner has no personal entry of that
  name and no shared entry allows them - add one, or ask a server administrator to share it with one of the
  owner's groups ([The keystore](#the-keystore)).
- **"The keystore entry NAME may not be sent to" a host:** the entry's allowed hosts leave the request's host
  out; its owner (a shared entry: a server administrator) adds the host to the entry.
- **A workflow reads no keystore entry after it changed hands, or was switched off:** its new owner saves it or
  switches it on again - from then on it reads their keystore.
- **A save answers `403` naming key():** only the workflow's owner adds a keystore reference, sends a request that
  reads one to another address or stops it checking the certificate.
- **A duplicated or imported workflow lost `{{ key('NAME') }}` from a password or secret header:** before
  `IRIS-NG-v2.51.1` Export and Duplicate left every password and secret header empty, a keystore reference too;
  since then they keep a reference. A file exported by 2.51.0 still holds the empty value: type the reference
  again after importing it.
