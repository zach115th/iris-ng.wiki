# Help Icons

Since `IRIS-NG-v2.9.0` an **(i)** sits beside the fields, columns, settings and section
headings that need explaining, on every page with a navigation bar — the case tabs and
their forms, alerts and clusters, war rooms, correlation, the dashboards, and every
Settings and Manage page. Each one opens a short definition: what the thing is, and what
changes when you set it.

## Reading a definition

- **Hover** the (i) to preview the definition; move the pointer into it to keep reading.
- **Click** it — or tab to it and press **Enter** or **Space** — to keep it open. A pinned
  definition has a close button and its links: **Learn more** opens the matching section of
  this wiki in a new tab, **All terms** opens the Glossary at that term.
- **Esc**, the close button or a click anywhere else closes it. In a form window the first
  Esc closes the definition and the next one the window.

Clicking an (i) never triggers what it sits in: a column header does not re-sort, a
collapsible section does not fold, a menu stays open.

Since `IRIS-NG-v2.51.2` **Learn more** is also on the definitions of [AI workflows](AI-Workflows) and their
[keystore](AI-Workflows#the-keystore), [webhooks](Webhooks), [vulnerabilities](Vulnerabilities),
[asset flags](Asset-Flags), [tutorials](Tutorials), war-room [decisions](War-Rooms#decisions) and
[scope](War-Rooms#scope), the [alert queue](Alerts), the [case queue](Case-Queue),
[dashboards](Custom-Dashboards) and [search](Search). The same release adds an (i) to each field of the
keystore's entry dialog, to the Suggestions page's tabs and *Addressed to me*, beside **Import** and on
**Versions** on the workflows page, and on a webhook's **Deliveries** tab.

## What a chosen value means

Where a field takes its value from a list kept in the database — severity, alert status,
resolution, case state, classification, IOC type, asset type, evidence type, task status —
the definition also shows **what the chosen value means on this server**, and follows the
field as you change it. A short list is shown whole with the chosen value marked; a long
one (the IOC types, for example) names only the chosen value.

These meanings are the descriptions stored with each value. Administrators edit the
descriptions of IOC types, asset types, evidence types, case classifications and case
states under **Settings → Case objects** (**Manage** before `IRIS-NG-v2.41.0`), and the definitions show the change at once. The severity,
alert-status and task-status descriptions come with IRIS-NG: since `IRIS-NG-v2.9.0` they
describe each value instead of repeating its name (a description an administrator had
already changed is kept).

## The Glossary

**Glossary** in the user menu (under your name, top of the sidebar) lists every definition
on one page, grouped by area, with this server's values under each list-backed field. The
search box matches a term's name, its definition, its other names and its values — "tlp",
"deny_all" and "Medium" all find their entries.

## Hiding the icons

**My settings → Show help icons → Hidden** removes the icons from every page for you; the
Glossary page stays. The setting is per user, and the icons are shown until you change it.

## Guests

War-room guests see the icons on the guest portal, limited to the definitions of what they
can use in the room (the stream, room tasks, notes, timelines, SitRep drafts, ICS forms).
Definitions of settings, AI features and anything a guest cannot reach are not shown to
them, and the portal has no Glossary page.

## For developers

The definitions live in `source/app/resources/help_glossary/` — see
[Development Guide → Help icons](Development-Guide#help-icons).
