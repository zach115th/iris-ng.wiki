# Alerts

Since `IRIS-NG-v2.11.0`, the **Alerts** page (`/alerts`) is a triage queue: a search bar, quick
tabs, three views and a detail pane. It opens on the open queue, meaning alerts that are not
Closed, Merged or Escalated. The address always reproduces what you are looking at, so a link
opens the same view.

## Views

The three buttons at the top right switch views. Your choice is remembered in this browser.

| View | What it shows |
|---|---|
| **List** | One line per alert across the page. Opening an alert replaces the list with its details; **Back to queue** or Esc returns. |
| **Split** | The queue beside the selected alert (the default). Drag the divider to resize the queue and double-click it to reset; with the divider focused, the arrow keys resize and Home resets. |
| **Board** | Open alerts in columns. See [The board](#the-board). |

## The queue

| Tab | The search it stands for |
|---|---|
| **My queue** | `is:open owner:me` |
| **Unassigned** | `is:open owner:none` |
| **Escalated** | `status:Escalated` |
| **All open** | `is:open` |

A tab replaces the previous tab's conditions and leaves the rest of your search alone. Its count
covers everything you can see, whatever you are searching for.

Click a column heading to sort by **Severity** (by rank, not by name), **Alert**, **Customer**,
**Status** or **Event time**; click again to reverse. Pages hold 10, 25, 50 or 100 rows, and the
size is remembered in this browser. **Refresh** shows a count when new alerts have arrived.

## Searching

Type in the search bar and press Enter. Each condition becomes a chip: **×** removes it, clicking
its text moves it back into the bar to edit, and Backspace in an empty bar takes the last one back.
Press `/` anywhere on the page to jump to the bar. As you type it suggests fields and your own
statuses, customers and users; an empty bar lists your recent searches, kept in this browser.

| Write | Means |
|---|---|
| `a b` or `a AND b` | Both must match |
| `a OR b` | Either. `OR` joins everything written before it with everything after it |
| `NOT a` or `-a` | Must not match |
| `(a OR b) c` | Brackets group |
| `"two words"` | A phrase |

`AND`, `OR` and `NOT` must be upper case; in lower case they are ordinary words.

A word with no field matches the title, description, source, source reference or tags. Any other
search names a field:

| Field | Value |
|---|---|
| `title`, `description` (`desc`), `source`, `ref` (`source_ref`), `note` | Contains the text. An unquoted `*` or `?` is a wildcard over the whole value, so `title:phish*` means "starts with phish" |
| `tag` (`tags`) | One exact tag, ignoring case. A wildcard stays inside one tag |
| `asset`, `ioc` | Any attached asset name or IOC value containing the text |
| `status`, `classification`, `resolution`, `customer` (`client`) | By name, in quotes if it has a space: `status:"In progress"` |
| `severity` | By name, or compared: `severity:>=High`. The order is Unspecified, Informational, Low, Medium, High, Critical |
| `owner` (`assignee`) | `me`, `none`, a login or a name |
| `created`, `event_time` (`seen`) | A date, in UTC. See below |
| `id`, `case` | An alert ID; the ID of a linked case |
| `cluster` | A cluster ID, or `none` for an alert in no cluster |
| `is` | `open` or `closed` |

`none` also works on `resolution` and `classification`.

| Date form | Means |
|---|---|
| `created:2026-10-01` | That whole day |
| `created:>=2026-10-01` | Also `<=`, `>` and `<`. `>` means after that whole day |
| `created:[2026-10-01 TO 2026-10-31]` | Both days included. `{ }` excludes the ends, and `*` leaves one open |
| `created:2026-10-01T09:30` | That exact time |

A value naming something that does not exist, such as `status:Nope`, is reported under the bar
with the text kept for you to fix, rather than returning an empty list. A customer you cannot see
reads the same as a typo. A search holds at most 2,000 characters and 100 terms, nests 12 levels,
and each value is at most 200 characters.

## The Filter panel

**Filter** opens a form of the same fields the previous Alerts page offered, plus **Alert cluster ID**
(`-1` means none). It applies together with the search bar, and a badge counts the fields in use.
A date range needs both of its dates.

**Custom conditions (JSON)** reach fields the form does not show:

```json
[{"field": "severity.severity_name", "operator": "like", "value": "Critical"}]
```

The operators are `eq`, `not`, `in`, `not_in` and `like`. `like` matches a field that contains the
value, ignoring case; on a field that does not hold text - an ID, a date, JSON - it compares the
field's text, so `alert_id like 12` matches alerts 12, 112 and 120 (since `IRIS-NG-v2.43.2`; such a
condition was refused before). Use `eq` for one ID. Conditions that cannot be applied are reported
above the list.

A condition on an alert's linked case (`cases.<field>`) matches only cases you can open, and one on the alert's owner
takes only `owner.id`, `owner.user`, `owner.name` and `owner.email` - what the alert shows; any other owner field is
skipped (both since `IRIS-NG-v2.16.9`).

### Saved filters

**Save filter…** stores the panel's fields and the search bar under a name, private by default.
Pick one from **Saved filters…** to apply it. Filters saved before `IRIS-NG-v2.11.0` keep working;
they hold no search, so they match closed alerts too, as they always did.

## Clusters in the queue

Alerts grouped by a [clustering rule](Alert-Clusters) appear as one expandable row with the number
that match your search. Only the matching ones are listed, five at first and the rest on request.
A cluster with a single match is an ordinary row. Pages count these rows, so the range at the bottom
can be smaller than the total in the title. **Open** goes to the cluster's own page. Filtering by
alert IDs or by a cluster lists the alerts one by one.

## The detail pane

The header holds **Escalate to case**, the status menu, **Assign** (to you, to someone else, or
unassign), edit, copy a link, the follow star and a **More** menu: merge into a case, close with a
note, copy a Markdown link, any module actions, and delete.

The tabs are **Overview**, **Investigation** (when an [investigation flow](Investigation-Flows) is
attached), **Assets**, **Cluster**, **IOCs**, **Raw event**, **Timeline**, **Notes**, **Comments** and
**Graph**. Beside them, Triage, Seen before and Activity summarise the alert.

Since `IRIS-NG-v2.49.0` a **Suggestions** chip and an *AI suggestions* block show the open suggestions and
questions [AI workflows](AI-Workflows) left on the alert that you may see, and open the same panel as the [case
header](Case-Header#suggestions)'s. Both show while one is open, or while AI workflows are in use.

The **Cluster** tab lists and counts the cluster's alerts you can see: an alert moved to another customer stays in its
cluster and shows there only to those who see that customer.

Changing an alert that nobody owns assigns it to whoever made the change. The one exception is
dragging a card on the Unassigned board.

## Escalating to a case

**Escalate to case** in the detail pane's header makes a new case from the alert - with the case template, the tags
and the indicators and assets you choose - and marks the alert *Escalated*, linked to the case. **Merge / escalate**
does the same for several selected alerts, each marked *Merged*, and *merge into a case* in the **More** menu adds
the alert to a case that exists. A [cluster](Alert-Clusters#escalate-or-merge) escalates the same way.

Since `IRIS-NG-v2.44.3`:

- the case takes the steps a case made from the form takes: the customer's sector tags when you chose none, the
  CERT-XLM tag of its classification, and a line in its activity when the customer has no sector (see
  [Dashboard Analytics](Dashboard-Analytics#sector-enforcement));
- it keeps the alert's classification, and takes the case template's when the alert has none;
- an escalation checks before it changes anything: a case template that no longer exists answers *Invalid case
  template ID*, and a selection holding an alert of a customer you cannot reach changes nothing. An alert's status
  changes only once its case exists. Before, an escalation could stop half-way and leave an alert *Escalated* or
  *Merged* with no case.

Since `IRIS-NG-v2.48.0` merging an alert into a case that exists - *merge into a case*, **Merge / escalate** onto an
existing case, a [cluster](Alert-Clusters#escalate-or-merge)'s merge - and unmerging it need full access to that case,
beside the Alerts write permission and access to the alert's customer. Before, a user denied the case, or allowed
only to read it, could merge alerts into it. The case's own header lists its linked alerts and unlinks them
([Case Header](Case-Header#linked-alerts)).

## Selecting several alerts

**Select** adds a checkbox to every row. The bar that appears offers **Select page**, **Clear**,
**Set status…**, **Assign to me**, **Assign…**, **Merge / escalate**, **Close…** and **Delete**.

## Keyboard

With no text box in focus and no dialog open:

| Key | In List and Split |
|---|---|
| `j` / `k` | Next and previous alert |
| Enter / Esc | In List, open the selected alert and close it again |
| `e` | Escalate the selected alert to a new case |
| `m` | Merge it into an existing case |
| `x` | Add it to or remove it from the selection |
| `/` | Jump to the search bar |

On the board, Enter opens the focused card and Ctrl + ← → moves it one column.

## The board

The board holds open alerts only, and your search applies to it.

| Layout | Columns | Dragging a card changes |
|---|---|---|
| **Unassigned by severity** | Alerts nobody owns, one column per severity, highest first | Its severity. The alert stays unassigned |
| **Assigned by status** | Alerts with an owner, one column per open status | Its status |

**Take** assigns a card to you. Each column shows its newest 50 alerts and says so when there are
more. Without permission to change alerts, cards cannot be dragged and there is no Take.

## New alert

**New alert** raises one by hand, for anything that did not arrive through a feed: a hotline call
or an out-of-band report. It needs a title, customer, severity, status and classification. Event
time is in UTC and defaults to now. The alert goes through the same steps as an ingested one, so
[clustering rules](Alert-Clusters) and [investigation flows](Investigation-Flows) apply.

## Links

| Address | Opens |
|---|---|
| `/alerts?alert_ids=12` | That alert, open, even if it is closed |
| `/alerts?alert_ids=12,13` | Those alerts |
| `/alerts?alert_assets=HOST` | Alerts with that exact asset name |
| `/alerts?alert_iocs=VALUE` | Alerts with that exact IOC value |
| `/alerts?q=severity:High` | A search |
| `/alerts?view=board` | A view: `list`, `split` or `board` |

## Who sees what

Every read needs the alerts-read permission and shows only the alerts of your customers; a server
administrator sees all of them. Changes need alerts-write, and deleting needs alerts-delete. Someone
without write access sees no New alert, Select, Escalate, status or Assign controls.

An alert moves to another customer only when you can see that customer too, and a request naming a related record - a
customer, a severity, a status, IOCs, assets - instead of its `*_id` field is refused (since `IRIS-NG-v2.16.9`).

Deleting an alert also deletes its IOCs and assets that no case and no other alert holds, with their links and
comments (since `IRIS-NG-v2.44.0`; before, they stayed, reached by no page); one a case holds - an escalated
alert's - stays in the case, and one another alert holds stays with that alert.

The routes are in the [API Reference](API-Reference#added-in-iris-ng-v2110).
