# AI Workflows

*Since `IRIS-NG-v2.49.0`.* An AI workflow is a chain of steps IRIS runs on one case or one alert: it reads data, asks
the AI, decides, and leaves **suggestions** and **questions** for analysts. A workflow never changes a case or an
alert by itself: what it suggests is done only when someone accepts it, and then with that person's own access.

Workflows are built in **Settings → AI → AI workflows** (`/manage/ai-workflows`). Analysts meet what they leave in the
[case header](Case-Header#suggestions), the alert's [detail pane](Alerts#the-detail-pane) and the **AI Suggestions**
page in the sidebar (`/suggestions`).

## Before you start

- **Who builds them:** server administrators and the groups given **AI workflows manage** (`ai_workflows_manage`) in
  Manage → Groups. The Administrators group has it; no other group until you grant it.
- **An AI backend** (Server settings → AI) for the AI steps. The per-feature table has an *AI workflows (AI steps)*
  row, so the workflows can use a backend of their own ([AI Features](AI-Features#backend-configuration)).
- **What leaves the instance:** a Gather data step reads the case or alert, and an AI step sends what was read to the
  AI backend chosen for AI workflows; read what your backend's terms allow. TLP:RED IOCs are left out unless you untick
  it on the step.
- **Nothing runs until someone makes a workflow and switches it on.** A new, imported or duplicated workflow starts
  switched off.

## The list

Each workflow with its switch, its name, what it starts on, its last run, its runs in the last 24 hours, its open
suggestions and the starts it skipped. Above the list:

- **The switch for every workflow:** off pauses them all at once - nothing starts, and runs already going are
  cancelled at their next step.
- **The daily AI budget:** the AI tokens every workflow together may use in a UTC day, 1,000,000 by default. Once it is
  spent, new runs are skipped and AI steps are refused until midnight UTC; 0 means no AI step runs at all.

Both are a server administrator's to change. **New** starts blank or from a [built-in template](#templates);
**Import…** reads a file made by **Export** (format `iris-ng-ai-workflow/1`). An instance holds up to 200 workflows.

## The editor

A workflow opens on its **Graph** tab, beside **Settings**, **Runs** and **Versions**.

- **Building:** drag a step from the palette onto the canvas, then drag from a step's output port onto another step to
  connect them. The panel beside the canvas edits the selected step; the problems left to fix are listed while you
  work, and a workflow with something left to finish cannot be switched on.
- **Keyboard:** Tab moves between steps and Enter moves into the selected one's settings; the arrow keys move it (with
  Shift, five times as far); Delete removes it; Ctrl + C / Ctrl + V copy and paste, Ctrl + Z / Ctrl + Y undo and redo, Ctrl + A
  selects every step (Cmd on a Mac); Escape clears the selection.
- **Settings:** the name, the description, the switch and the [limits](#limits).
- **Versions:** every save is a version, the newest 50 kept; **Restore** makes an earlier one the workflow again, as a
  new version.
- **Export / Import:** a workflow as JSON. Secrets are never exported, and an imported workflow starts switched off.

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
| HTTP request | Calls a web address of yours, for example a lookup service, with up to 20 headers and a body; later steps read `nodes.<id>.output.status`, `.json` and `.reply`. Redirects are not followed, link-local addresses and cloud metadata services are refused, and it waits 30 seconds at most. A password, token or secret header is stored sealed and never shown again | ok / failed |
| Notify | A message about the case or alert on the bell, and by email as each person chose, to its owner, its assigned analysts or up to 20 people you name - only those who can open it. It changes no record | next |
| Delay | Waits 1 minute to 7 days | next |
| Run workflow | Starts another workflow on the same case or alert, at most two deep; that workflow must allow it (*Another workflow can run it*) and be switched on | next |
| Stop | Ends the run, as succeeded or as failed | - |
| Note | A comment on the canvas; never run | - |

Text in a step is a template over `trigger`, `entity`, `nodes.<id>.output` and `vars`. An AI step's reply that does not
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
- **By hand:** **Run workflow…** in the Suggestions panel, and the item menus of cases and alerts. Anybody who can open
  the case or alert may start it.
- **Another workflow:** its Run workflow step.

Before a run starts IRIS checks that AI workflows and the workflow are switched on, the [limits](#limits) and the day's
token budget. A start they refuse writes no run: it adds to the workflow's *Skipped* count with the reason.

### Limits

| Limit | Default | What happens |
|---|---|---|
| Runs per hour | 60 (1 - 1,000) | More starts in an hour are skipped and counted |
| AI tokens per run | 50,000 (1,000 - 1,000,000) | Once a run has used them, its next AI step is refused |
| Dedup window | 10 minutes (up to 7 days) | An event on the same case or alert within it starts nothing, so a burst of updates starts one run |
| Skip while a run is active | - | An event for a case or alert that already has a run going starts nothing |

Every run also stops at 50 steps run, 10 AI steps and one hour of work (waits do not count), and leaves at most 5
suggestions and questions.

## Test runs, runs and versions

**Test run** runs the saved workflow on a case or alert you pick, switched on or not. What it would suggest or ask
stays with the run, marked *Test*, where nobody else sees it, and nothing changes. HTTP requests are only built and
Notify steps tell nobody, unless you allow them in the dialog; a Delay does not wait; its AI steps count against the
day's budget.

The **Runs** tab lists each run with its status (queued, running, waiting, succeeded, failed, cancelled, skipped), how
it started and what it ran on. A run opens in the inspector: every step with its input, its output, the AI request and
reply, the tokens and the time it took. A run that waits can be cancelled there. Runs are kept 90 days; decided
suggestions 365.

## Suggestions and questions

A suggestion carries a title, a reason, the workflow that made it and the actions it would do; a question carries a
form. Both show:

- in the [case header](Case-Header#suggestions)'s **Suggestions · N** chip and the alert's detail pane, which open the
  Suggestions panel - **Accept**, **Edit and accept**, **Dismiss**, **Send answer**, **History** and **Run workflow…**;
- on the **AI Suggestions** page (`/suggestions`): every suggestion and question on the cases and alerts you can open,
  filtered by kind and by open, decided or all.

### Who sees one

Anybody who can open its case (read or full access) or its alert (the **Alerts read** permission and the alert's
customer), and every object it cites - a case, an asset or an IOC through its case, a war room by those who can open it. A cited
object you cannot open, or one that is gone, hides the suggestion. Guests never see one.

### Accepting

**Accept** does every action in order, as you and with your access: each goes through the same code as the page that
change belongs to, so module hooks, webhooks, activity lines, history and notifications follow, and each needs the
access its page needs. **Edit and accept** lets you change the values first; the server checks them again, and a
case, an asset or a war room you name must be one the suggestion cites. The first action that fails stops the rest:
the suggestion is marked failed, and each action says done, failed or not run. A task an accepted suggestion creates
carries the tag `ai-suggested`; a note goes to the folder *AI suggestions* unless the action names another.

**Dismiss** (with an optional reason) hides it, and the same suggestion is not offered again for 30 days. A question
is answered, never dismissed: anybody who can open it may answer, the run goes on by *answered*, and without an
answer in time it goes on by *timed out*.

### What a suggestion can do

| On | Action |
|---|---|
| A case | Create a task (title, description, assignee); add case tags; add a note; add an IOC; add an asset; change the case (owner, state, outcome); flag an asset; attach to a war room |
| An alert | Merge into a case; escalate to a new case (each optionally with its IOCs and assets, and as a timeline event); change the alert (status, severity, owner, tags); comment on the alert |

## Templates

**New** offers five ready-made workflows. A template opens as a new, unsaved workflow: read each step and change what
does not fit your team, then save; it stays switched off until you switch it on.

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
  and a test run's suggestions and failures send none.

## The API

Building workflows and reading their runs needs *AI workflows manage* or server administrator:

| Route | What |
|---|---|
| `GET` / `POST /api/v2/manage/ai-workflows` | The workflows (with the two settings) / a new one |
| `GET` / `PUT` / `DELETE /api/v2/manage/ai-workflows/<id>`, `PUT .../<id>/switch {is_enabled}` | One workflow |
| `GET .../<id>/versions`, `GET .../<id>/versions/<n>`, `POST .../<id>/versions/<n>/restore` | Its versions |
| `POST .../<id>/test {entity_type, entity_id, allow_http, allow_notify}` | A test run |
| `GET .../<id>/runs?status=&before=&limit=`, `GET .../runs/<run>`, `POST .../runs/<run>/cancel` | Its runs |
| `POST /api/v2/manage/ai-workflows/check {graph, workflow_id}` | A graph's problems; nothing saved |
| `GET .../vocab`, `GET .../templates`, `GET .../targets?entity_type=&q=`, `GET .../users` | The steps, events and limits; the templates; what a test run can run on; the people a Notify step can name |
| `GET` / `PUT /api/v2/manage/ai-workflows/settings {enabled, daily_tokens}` | The switch for every workflow and the daily budget (`PUT`: server administrators) |

Running one by hand needs access to the case or alert: `GET /api/v2/ai-workflows/manual?entity_type=&entity_id=` lists
the workflows that run by hand there, and `POST /api/v2/ai-workflows/<id>/run {entity_type, entity_id}` starts one.

Suggestions - anybody signed in, each seeing those of the cases and alerts they can open:

| Route | What |
|---|---|
| `GET /api/v2/ai-suggestions?entity_type=&entity_id=&status=&kind=&before=&limit=` | Newest first, `{suggestions, next_before}`; `status` is `open` (the default), `decided`, `all` or one status; `kind` is `action` or `question` |
| `GET /api/v2/ai-suggestions/count?entity_type=&entity_id=` | The open ones on a case or an alert: `{open, actions, questions, workflows_active}` |
| `GET /api/v2/ai-suggestions/<id>` | One suggestion |
| `POST .../<id>/accept {edits}` | Does its actions as the caller; `edits` is optional, a list with one entry per action - `null` or the values to change |
| `POST .../<id>/dismiss {reason}` | Dismisses it |
| `POST .../<id>/answer {answer}` | Answers a question: `answer` holds a value per form field |

A suggestion decided already answers `409`. `GET /api/v2/cases/<id>/header` carries `suggestions_open` and
`ai_workflows_active` ([Case Header](Case-Header#the-api)).

## Troubleshooting

- **A workflow never runs:** check that it and the switch for every workflow are on, then its *Skipped* column - the
  dedup window, a run still going on the same case or alert, the runs-per-hour limit or the day's budget.
- **An AI step leaves by *error*:** open the run in the inspector - the request and the reply are kept. A reply that
  does not hold every listed field is an error; a reasoning model may need a larger reply budget on the step.
- **Settings → AI has no *AI workflows* entry:** the account needs *AI workflows manage*
  ([Troubleshooting](Troubleshooting)).
- **Nobody sees a suggestion:** it needs readers of its case or alert who can also open every object it cites.
