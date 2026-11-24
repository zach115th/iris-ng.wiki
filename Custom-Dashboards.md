# Custom Dashboards

Since `IRIS-NG-v2.11.0`, **Dashboards** in the sidebar (`/dashboards`) lists the built-in
**Statistics** dashboard, your own dashboards and every shared one. A dashboard is a set of sections
holding widgets, a filter bar and the date range it opens with. [Metrics](Dashboard-Analytics) is a
separate page and is unchanged.

## Viewing a dashboard

Pick one of nine ranges (Last 24 hours, 7 days, 30 days, 90 days, 6 months, year, 2 years, 5 years,
or All time), or enter a start and end in UTC. The filter bar can offer Customer, Case, Severity and
Owner. A value picked there filters every widget whose source has that field, and a widget whose
source does not have it says so under its figure. The address reproduces the view.

## What a widget counts

**Sources:** cases, alerts, IOCs, assets, tasks, timeline events, evidence, notes and time entries.
The date range applies to each source's own date; a widget set to All time ignores it.

**Measures:** Count, Count distinct, Sum, Average, Median, Minimum, Maximum, Share matching a filter,
and List rows.

**Group by** gives one bar, slice or point per value of a field. A date field groups by hour, day,
week, month, quarter or year, or Automatic from the range. Rows without a value form a "(none)"
group, and groups past the limit can be summed as "Other". Bar and line charts can also **split**
into one series per value of a second field. A row with several tags or assignees counts once in
each.

**Charts:** Number, Donut, Pie, Bar, Horizontal bar, Line and Table, in full, half, third or quarter
width. A number can change colour at thresholds you set.

**Filters** on a widget are a tree of conditions on the source's fields. A user field can be "me",
which means whoever is looking at the dashboard.

## Sharing and access

A dashboard is private until its owner shares it. A shared one is listed for every user, read-only:
only its owner and server administrators can edit or delete it, and anyone can clone it to change a
copy.

Sharing shares the layout, never the data. A widget counts only what the viewer can open: cases they
have access to and what those cases hold, and alerts of their customers (every alert for a server
administrator). The same dashboard can therefore show different figures to different people.
Since `IRIS-NG-v2.16.10` an alerts widget also needs the alerts-read permission, as the Alerts page does:
without it the widget says *Needs the alerts-read permission.*, the dashboard's other widgets still draw,
and the editor does not offer the alerts source.

Since `IRIS-NG-v2.12.1` the IrisInitialClient customer - the bootstrap customer kept for testing - counts for
nobody: its cases, what they hold and its alerts are left out of every widget, as on [Metrics](Dashboard-Analytics#metrics),
and the Customer filter and the editor's customer and case lists do not offer it.

No permission was added for this. Any user can create dashboards.

## The editor

**New dashboard** and Edit open the same editor, with **Visual** and **JSON** modes. The server
validates both and lists what is wrong. Sections and widgets move by drag and drop or with keyboard
buttons, and a live preview follows your changes, computed over what you can see.

A widget can be built from its dialog (Data, Filters, Visualization, Advanced) or started from one of
29 presets, which use this deployment's own statuses and severities.

| Limit | Value |
|---|---|
| Sections | 20 |
| Widgets | 60 |
| Groups in a chart | 50 (10 by default) |
| Series in a split | 8 |
| Rows in a list | 100 |
| Thresholds on a number | 5 |

## Statistics

The built-in dashboard has 13 widgets in four sections: Key indicators, Triage quality, Distributions
and Trends. Nobody can edit it, and **Clone** makes a private copy you can change.

The routes are in the [API Reference](API-Reference#added-in-iris-ng-v2110).
