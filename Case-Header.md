# Case Header

The header at the top of every case page carries the case's identity - its name, customer, owner, state and severity.
Since `IRIS-NG-v2.48.0` it also shows the case's **outcome**, its **linked alerts**, the **war rooms** it is attached to
and **your open tasks** on it, and since `IRIS-NG-v2.49.0` the **suggestions** AI workflows left on it. Each shows
only what you may see. Since `IRIS-NG-v2.53.0` it also holds a [Run](#run) menu.

## Outcome

The **Outcome** chip shows the verdict on the incident as a whole, separate from the case's state: *Unknown* (the
default), *False Positive*, *True Positive with impact*, *True Positive without impact*, *Legitimate* or *Not
applicable* - the choices of **Edit Case Details**. With full access to the case you change it from the chip, on a
closed case too. Closing a case closes its linked alerts with the resolution matching the outcome
([Case Lifecycle](Case-Lifecycle#what-closing-a-case-changes)).

Every case update - Edit Case Details, `PUT /api/v2/cases/<id>`, the GraphQL case update - refuses an outcome that is
not one of these six, with a message naming them. Before `IRIS-NG-v2.48.0` any number was stored, and a value outside
the list made every page naming the outcome fail.

## Linked alerts

A bell with the number of alerts linked to the case - merged into it, or escalated to create it. It lists the newest
20 of the customers you can open, each with its title, source, status, severity and time, opening the alert on the
Alerts page; alerts of other customers are counted as hidden. The list needs read access to the case and the
**Alerts read** permission.

**Unlink** takes an alert out of the case and changes nothing else: the alert keeps its status and resolution, and
can be merged into a case again. It is offered with full access to the case and the **Alerts write** permission, and
calls `POST /alerts/unmerge/<id>`, which checks the same ([Alerts](Alerts#escalating-to-a-case)).

## War rooms

A shield with the number of war rooms the case is attached to. The number counts every room; the list names the rooms
you can open - those you are a member of, or every room for a server administrator or a holder of the permission to
read all war rooms - with their status, active and open rooms first and archived ones last, and counts the others.
Being in a room and having access to the case stay separate: a room member gains no access to the case, and a reader
of the case does not learn the name of a room they are not in ([War Rooms](War-Rooms)).

## Tasks for you

*N tasks for you* counts this case's tasks assigned to you that are not Done or Canceled; a task with no status counts.
Point at it to read the first 10 titles; it opens the Tasks tab.

## Suggestions

*Since `IRIS-NG-v2.49.0`.* **Suggestions · N** counts the open suggestions and questions [AI workflows](AI-Workflows)
left on the case that you may see - those whose every cited object you can open. It shows while one is open, or while
AI workflows are switched on with at least one workflow on, and refreshes every minute. It opens the Suggestions panel:
**Accept**, **Edit and accept** or **Dismiss** a suggestion, answer a question, read the **History**, or **Run
workflow…** on this case ([AI Workflows](AI-Workflows#suggestions-and-questions)). Since `IRIS-NG-v2.50.0`
**Accept** asks first, listing what will run with a tick box for each action of a bundle, and **Dismiss** asks for
an optional reason.

## Run

*Since `IRIS-NG-v2.53.0`.* **Run**, with a lightning bolt, lists what can run on the case in three groups: the
[AI workflows](AI-Workflows#run-menus) whose Cases menu is ticked, the [webhooks](Webhooks#item-menus) with a case
entry and the modules' case actions. A long menu gets a filter. Running needs full access to the case: with less,
the entries are greyed out and a line says why. An empty menu says how to add something, naming only the Settings
pages you can open; a list that could not be read offers **Try again**. The modules' case actions (*Processors*)
left the *Case actions* menu for it. The same button sits beside **Edit** on an asset, an IOC, a task and an
evidence item, and in a note's toolbar.

## The API

`GET /api/v2/cases/<id>/header` (read access to the case) carries, since `IRIS-NG-v2.48.0` (the last two since
`IRIS-NG-v2.49.0`):

| Key | What |
|---|---|
| `status_id`, `outcome_name` | The outcome's number and name |
| `outcomes` | The six outcomes as `{id, name}`, in Edit Case Details' order |
| `can_edit` | `true` with full access to the case |
| `my_tasks` | `{count, tasks}`: your open tasks on the case, the first 10 as `{id, title}` |
| `war_rooms` | `{total, hidden, rooms}`: the rooms you can open as `{id, name, status, severity, archived}` |
| `suggestions_open` | The open AI suggestions and questions on the case that you see; `null` when they could not be counted (the chip then stays hidden) |
| `ai_workflows_active` | `true` while AI workflows are switched on and at least one workflow is on |

`GET /api/v2/cases/<id>/linked-alerts` (read access to the case and the Alerts read permission, `403` without it)
answers `{total, shown_max, visible, hidden, alerts, can_unlink}`: `alerts` newest first as `{alert_id, title, source,
status, severity, created}`, `can_unlink` true with full access to the case and the Alerts write permission.

The chip changes the outcome with `PUT /api/v2/cases/<id>` and `{"status_id": <outcome>}` (full access to the case).
