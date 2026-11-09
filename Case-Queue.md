# Case Queue

Since `IRIS-NG-v2.11.0`, the **Overview** page (`/overview`) is a case queue. Search, filtering,
sorting and paging run on the server, and the search, filter, sort, page and selected case stay in
the address, so a link opens the same view.

## The queue

The list shows the cases you can open: any access level except deny-all. Cases with no owner are
included. **Show closed** adds the closed ones, and the search box matches the title, case ID, SOC
ID, a tag or the customer.

Each row shows severity, title, SOC ID, customer, the first tags, a seven-step stage bar, owner,
age and idle time.

- **Age** is the number of days since the case was opened.
- **Idle** is the number of days since the newest entry in the case's activity log, or since its
  open date if it has none. It turns orange after seven days.

Click **Case**, **Stage**, **Owner**, **Age** or **Idle** to sort. Pages hold 10, 25, 50 or 100 rows.

**Import** brings in an [`.iris-case` file](Case-Export-Import) and **Open a case** creates one.

## Quick filters

Four chips count the open cases you can open, whatever filter is applied. Click one to show exactly
those cases.

| Chip | Counts |
|---|---|
| **Open** | Every open case. This one also clears the search and the filter |
| **Critical** | Open cases of Critical severity |
| **Opened > 7d** | Open cases opened more than seven days ago |
| **Assigned to me** | Open cases you own |

## Filters

**Filters** builds conditions on title, case ID, SOC ID, description, customer, severity, stage,
classification, outcome, owner, opened by, reviewer, review status, tags, open date, close date
and closing note. Each field offers the operators that make sense for it.

Match all of the conditions or any of them. A sub-group has its own choice, up to two levels deep,
so "severity is High and (owner is me or unassigned)" can be written. A filter holds at most 40
conditions.

**Save filter** keeps the current filter, the search and Show closed under a name. A private filter
is visible only to you, and a public one to every user.

## The side panel

Selecting a row shows the case on the right: its stage track, details, task counts and executive
summary (or description), plus the closing note of a closed case. **Open workspace** opens the case.
On a narrow screen the panel replaces the list.

The stage track runs Open, Containment, Eradication, Recovery, Post-Incident, Reporting, Closed.
With full access to the case, click a stage to move it there; you are asked to confirm. Closing
needs a reviewer on the case and asks for the closing note, as described in
[Case Lifecycle](Case-Lifecycle), and moving a closed case to another stage reopens it.

The routes are in the [API Reference](API-Reference#added-in-iris-ng-v2110).
