# Knowledge Map

The **Graph** tab of a case is a workspace of the case's assets and IOCs and the **relations** between them: typed
relations an analyst draws (*Executed on*, *Lateral movement*, *Resolves to*...), the IOC-asset links made on the IOC
and Assets pages, and what the timeline says - two objects on the same event are *Seen together*. Data layers add the
timeline events, evidence, notes, alerts, other cases and vulnerabilities around them.

Since `IRIS-NG-v2.41.0` the tab is drawn with [Cytoscape.js](https://js.cytoscape.org/) (MIT). Before, it drew a
vis-network map of the objects on timeline events with layer toggles; [Before 2.41.0](#before-2410) says what moved.
`IRIS-NG-v2.41.1` added [selection](#selection) and the panels' actions, the
[timeline events behind a relation](#supporting-events), [Materialise](#materialise) and
[Paste indicators](#paste-indicators).

## Objects on the canvas

Every asset and IOC of the case can be on the graph. One is **on the canvas** when a line touches it - a relation, a
link, *Seen together*, or a line to a data layer's node - or when you added it; the others wait in **Off the canvas**
(the panel button with their count): filter them, pick *All*, *Assets* or *IOCs*, click one to add it, or add every
one listed. **Hide** (an object's details, its right-click menu, or several [selected](#selection)) takes objects
off; **Expand** (an object's details or right-click menu) brings back the objects related to it that were hidden, and
unfolds its IOCs. View -> *Show assets / IOCs without relations* draws them all, except the ones hidden by hand.

A node is a circle with an icon for its type (a server, a workstation, a firewall... for an asset; a link, a globe, a
hash, a mail... for an IOC); a data layer's node is a rounded square. What a node shows depends on the
[View overlays](#view).

## Relations

| Kind | What it is | How it looks | Changed where |
|---|---|---|---|
| **Stored** | A relation drawn by an analyst, or sent through the API by a module or an import | Its type's colour and line (solid, dashed or dotted), an arrow when the type has a direction | On the graph |
| **IOC-asset link** | An IOC linked to an asset on the IOC or Assets page | *Related to* | Where it was made |
| **Seen together** | Both objects are on the same timeline event included in the graph (`event_in_graph`; *False positive* events are left out) | Dashed grey, thicker with more events | On the timeline; [Materialise](#materialise) stores it |

Two IOCs are *Seen together* only when they are the only two objects of an event (an event naming many IOCs would join
each to each). A stored relation also has a **status**: *accepted*, *to review* (a suggestion: drawn amber and dotted,
with *Accept* and *Reject* in its details) or *rejected* (hidden unless View -> *Show rejected*; kept so it is not
suggested again). Several relations between the same two objects are drawn as **one line marked x2, x3...** while View
-> *Bundle parallel relations* is on; click it to see each.

**Rules** (the API enforces them): both ends are objects of the case and never the same one; a relation of an
undirected type is stored once, whichever way it was drawn; the same type is not repeated between the same two ends;
*Seen together* is drawn from the timeline, and only [Materialise](#materialise) stores one - no relation is drawn
or retyped as *Seen together*. Reading the graph needs read access to the case; creating, changing and deleting a
relation needs full access.

**What happens around them:** deleting the asset, the IOC or the case deletes its relations (in the database itself);
merging two IOCs ([IOC deduplication](IOC-Deduplication)) moves the merged IOC's relations to the one
kept, dropping one that would repeat a relation or join the IOC to itself (since `IRIS-NG-v2.41.1` a dropped
repeat's [supporting events](#supporting-events) go to the relation it repeats); the
[case export and import](Case-Export-Import) carry them (ends by an IOC's value and an asset's name, the type by its
name, since 2.41.1 the supporting events by their place in the exported timeline); every create, change and delete is
a line in the case's activity log.

### Relation types

**Settings -> Graph relations** (the Cases group of the Settings menu) lists the types in the order the pickers show
them: drag one, or use the arrows, to move it. Each has a **label**, a **name** (lower case letters, digits and
underscores - the identifier of the API, the exports and the imports), a **direction** or none, a **colour**, a **line
style** and the **STIX relationship** it exports as. *Add relation type* appends one at the end; its name follows the
label until you change it. The page needs the permission **`graph_relations_manage`** (Manage -> Groups) or Server
administrator; everyone reads the types.

The fifteen built-ins can be edited and reordered but keep their name and cannot be deleted; a type a relation uses
cannot be deleted (change or delete those relations first). A built-in deleted by hand in the database comes back, at
the end of the list, at the next start.

| Label | Name | Direction | STIX relationship |
|---|---|---|---|
| Related to | `related_to` | none | `related-to` |
| Seen together | `co_occurs` | none (from the timeline only) | `related-to` |
| Connected to | `connected_to` | source -> target | `communicates-with` |
| Authenticated to | `authenticated_to` | source -> target | `authenticated-to` |
| Lateral movement | `lateral_movement` | source -> target | `lateral-movement-to` |
| Executed on | `executed_on` | source -> target | `executed-on` |
| Dropped | `dropped` | source -> target | `drops` |
| Downloaded from | `downloaded_from` | source -> target | `downloaded-from` |
| Resolves to | `resolves_to` | source -> target | `resolves-to` |
| Beacons to | `beacons_to` | source -> target | `beacons-to` |
| Exfiltrated to | `exfiltrated_to` | source -> target | `exfiltrates-to` |
| Owns account | `owns_account` | source -> target | `owns` |
| Same as | `same_as` | none | `duplicate-of` |
| Parent of | `parent_of` | source -> target | `parent-of` |
| Involved in | `involved_in` | source -> target | `involved-in` |

### Drawing a relation

- **Add -> Relation...**, **Relation** in an object's details or **Add relation...** in its right-click menu: pick
  the two objects and the type, optionally a note and the [supporting events](#supporting-events); the swap button
  turns the two around, and the type's description says what it means.
- **Connect** (the details panel or the right-click menu): a bar asks for the other end; click it and the same dialog
  opens with both ends set. Escape cancels.
- In an object's details, each relation lists its type, the other end (click to go to it), who made it, how many
  events support it with a link to them on the timeline, and its note; with full access: **Accept** / **Reject** (a
  relation to review), **Edit** (type, note and events), **Reverse** (a directed one), **Delete**, and on a *Seen
  together* line **Materialise**.

### Supporting events

*(Since `IRIS-NG-v2.41.1`.)* A stored relation keeps the timeline events that support it, at most 100. **Add
relation** and **Edit** list the events either object is on (events included in the graph) to tick, and **Find**
searches the whole case timeline by the words of a title (every word, ignoring case) or by `#id`, newest first, 25 at
a time; an event ticked in the results joins the list. A relation's **first and last seen** are the dates of its
earliest and latest events; an object's come from the events that name it, a *Seen together* line's from the events
the two share. An event deleted from the timeline leaves every relation it supported; one later marked out of the
graph stays.

Wherever events are listed - an object's details, a relation's card, several selected - **Open the N events in the
timeline** opens the case timeline on exactly those (one through `?shared=`, several through the timeline's search),
and each event links to itself.

### Materialise

*(Since `IRIS-NG-v2.41.1`.)* A *Seen together* line follows the timeline: change the events and it changes or goes.
**Materialise** (on its card, full access) stores it as a *Seen together* relation - accepted, by an analyst, with the
events the two share (the first 100 in time order) - which stays whatever the timeline does afterwards; the graph
then draws the stored relation in place of the line. **Edit** lists its type with the others: saved as it is, it stays
*Seen together*; given another type, it becomes an ordinary relation. A pair the timeline no longer draws answers 404
`not_derived`.

## The toolbar

### Search

Type words or terms; matches are highlighted and the rest dimmed, **Enter** zooms to them, and the count also says how
many objects off the canvas match.

| Term | Matches |
|---|---|
| a word | the name, type, description, IP or domain |
| `kind:` | `asset`, `ioc`, `event`, `evidence`, `note`, `alert`, `case`, `vulnerability` (plurals and `cve` work too) |
| `type:` | the asset or IOC type (part of it: `type:server`) |
| `tag:` | a tag |
| `flag:` | an asset flag (part of its name: `flag:isolated`) |
| `tlp:` | an IOC's TLP (`tlp:amber`) |
| `status:` | an asset's compromise status (`status:compromised`) |
| `criticality:` | the criticality of the asset's [Customer Assets](Customer-Asset-Registry) entry |
| `analysis:` | the analysis status |

A leading minus excludes (`-kind:ioc`, `-flag:restored`); "double quotes" keep spaces (`"web server"`).

### Data

Assets and IOCs are always shown. Each layer adds one kind of node, joined to the assets and IOCs it concerns, and
brings those objects onto the canvas:

| Layer | Nodes | Joined to |
|---|---|---|
| **Timeline events** | the events included in the graph | the assets and IOCs they name |
| **Evidence** | evidence items linked to an asset | that asset |
| **Notes** | notes recorded as a source of an IOC | that IOC |
| **Alerts** | the alerts attached to the case | the case objects they carry: the same row, or one with the same type and value (an IOC) / type and name (an asset). Needs `alerts_read` and access to the alert's customer; otherwise the menu says it is unavailable |
| **Other cases** | the other cases **you can open** holding the same IOC (type and value) or asset (type and name) | that IOC or asset |
| **Vulnerabilities** | catalogue entries with an open finding on a case asset | the assets ([below](#the-vulnerabilities-layer)) |

A layer is fetched when you turn it on; each lists at most 500 nodes.

### Layout

**Force-directed**, **Hierarchical** (from the objects no directed relation points at), **Chronological** (left to
right by when each object first appears on the timeline, one lane per kind, undated ones at the end), **Radial**
(around the selected object, or the most connected one), **Grid**, and **Grouped by** kind, type, compromise status,
TLP or first tag (a box per group). **Re-run the layout** lays the canvas out again. The **lock** button fixes every
position; **Pin** (an object's details or right-click menu) keeps one object where it is through every layout.

### View

- **Overlays:** *Compromise* (an asset's ring: red compromised, green not compromised, grey to be determined),
  *Flags* (up to three dots at the top right, then a count), *Criticality* (an outer ring from the Customer Assets
  registry: low, medium, high, critical), *Analysis status* (a dot at the bottom left), *TLP* (an IOC's ring), and
  *Cross-case* (a badge with the number of other cases you can open that hold the same object).
- **Relations:** *Bundle parallel relations*, *Show the ones to review*, *Show rejected*.
- **Objects:** *Show assets / IOCs without relations*; **Fold IOC fan-outs above** a number (default 8): an object
  joined to more IOCs than that, each touching nothing else, shows them as one node with their count - click it to
  unfold.
- *Minimap*, and **Reset the view** (back to the defaults).

The layers, the layout, the overlays and toggles, the objects added or removed and the pinned positions are remembered
per case in the browser (`localStorage`, key `irisCaseGraph:<case id>`).

### Add

**Existing asset / IOC...** opens the list off the canvas. With full access: **New asset...** (name, type, compromise
status, IP, description) and **New IOC...** (value, type, TLP, description) - each can be related at once to the
selected object - and **Relation...**.

### Export

**Image (PNG)** of the whole graph, **Graph as shown (JSON)**, **Relations (CSV)** (every relation, with its kind,
origin, status and note), and **STIX 2.1 bundle** ([below](#stix)).

## Selection

*(Since `IRIS-NG-v2.41.1`.)* A click on an object or a line selects it alone and opens its **Details**. **Shift**,
**Ctrl** or **Cmd** and a click adds it to the selection or takes it out; **Shift** and a drag selects what a box
holds. A click on the background clears the selection; a right-click inside it keeps it. A selection holds at most 500
elements.

- **One object:** its type, compromise, criticality, TLP, flags, tags, IP, domain, first and last seen, description,
  a link to its page; **Focus** (everything but it and what touches it dimmed, a bar to clear it - Escape clears it
  too), **Expand**, **Pin** / **Unpin**, **Hide**, **Paths** (the path finder from it), and with full access
  **Connect**, **Relation** and, on an asset, [**Paste indicators linked to it**](#paste-indicators); then the
  timeline events naming it and its relations.
- **One line:** a card for each relation it stands for - the two ends, the type, a status where someone reviews it (a
  stored relation), where it comes from, who added and reviewed it and when, first and last seen, the note, its
  actions and its [events](#supporting-events).
- **Several:** how many assets, IOCs and relations, then **Zoom to**, **Pin** / **Unpin**, **Hide**, **Clear**, the
  events of them all and the **Selected** list (click one to keep it alone, or its x to take it out). With full
  access, **Act on them**:
  - **Create a task about N objects** - its title and description written for you (the objects listed), a status
    and an assignee to pick;
  - **Add a tag to N objects** - one tag (no comma, at most 64 characters) added to every asset and IOC that lacks
    it, with a history line and the update hooks, as an edit on its page would;
  - **Flag N assets** - an [asset flag](Asset-Flags) set on each, with the reason or the approved decision the flag
    asks for (a decision that covers every selected asset);
  - **Delete N stored relations** - *Seen together* lines and IOC-asset links are never touched.

## Paste indicators

*(Since `IRIS-NG-v2.41.1`.)* **Paste indicators linked to it** (an asset's details or its right-click menu, full
access) turns pasted text - a report, an e-mail, a log, a list - into IOCs related to that asset. Nothing is added
before you check the list.

1. Paste the text (at most 200,000 characters) and **Find the indicators**. IP addresses (v4 and v6), domains, URLs,
   e-mail addresses and MD5, SHA-1, SHA-256 and SHA-512 hashes are found, defanged spellings too (`hxxp`, `[.]`,
   `[at]`), each once, in the order they appear; a URL is kept whole, and a file name such as `invoice.pdf` is not
   taken for a domain.
2. The list (at most 200) shows each with its IOC type - the first of these the server has: `ip-dst`, `ip-any` or
   `ip-src` for an IP address, `url` or `uri`, `email`, `email-src` or `email-dst`, `domain` or `hostname`, and each
   hash's own - and whether the case has that IOC already (it is then related, not created again: the same type and
   value as [IOC deduplication](IOC-Deduplication) compares them) or it is related to the asset already. One related
   already, or with no type, comes unchecked. Uncheck what should not be added, change a type where needed, then
   choose the **TLP of the new IOCs** (Amber by default) and the **relation to the asset**: *Related to* (the default)
   makes each an IOC-asset link, the one the IOC and Assets pages show; any other type a stored relation, the asset its
   source - or, for a directed type with *The IOC -> the asset*, its target.
3. **Add**: a new IOC is created as on the IOC page (validation, module hooks, history, activity), then related. The
   result counts the IOCs created, the ones newly related and the ones related already; an indicator refused is
   listed with the reason while the others still land. Pasting the same text again creates and relates nothing more.

## Panels

- **Details** - what is [selected](#selection): one object with its actions, events and relations, a card for each
  relation a line stands for, or several with what can be done to them all.
- **Paths** - the path finder: the chains of lines between two objects on the canvas, shortest first (at most 20, at
  most the hops set, 8 by default); *Follow directions* walks a directed relation only from its source to its target
  (undirected relations and *Seen together* go both ways). Click a path to highlight it.
- **Legend** - the kinds of line, the types in use and the overlays.
- **Minimap** - the whole graph with the visible part framed; click or drag in it to move there.
- **Full screen** - the workspace alone. The chip at the bottom left counts the objects and relations drawn.

`?focus=asset:<id>` (or `ioc:<id>`) in the tab's address opens it on that object, selected, added to the canvas if it
was off.

## The Vulnerabilities layer

*(Since `IRIS-NG-v2.12.0`; a Data layer since `IRIS-NG-v2.41.0`.)* Every [catalogue entry](Vulnerabilities) - a CVE or
any other kind (advisory, misconfiguration, weak credentials, exposed service, ...) - with an **open** finding on an
asset of this case is one node labelled with its identifier. Open means *Under analysis*, *Affected* or *Mitigated*:
an entry whose findings in this case are all patched, verified, not affected, risk accepted or false positives is not
drawn, and neither are registry findings (they sit on a registry entry, not on a case asset).

- **Colour** follows the entry's severity: critical red, high orange, medium yellow, low blue, none or unknown grey.
  A line joins the entry to each asset it is open on, which brings that asset onto the canvas.
- **Details:** the identifier, the severity, the CVSS score and the title (as text, whatever it holds).

Findings are recorded on the Assets page (each asset's **Vulnerabilities** tab) or from a war room's
[Scope](War-Rooms#assets).

## Populating the layers

The layers show what the case already records:

- **IOC <-> Note** - created automatically when the AI IOC extractor's `+ add` flow promotes a suggestion from a note.
  For cases predating that feature, run
  [`backfill_ioc_note_links.py`](Scripts-Reference#backfill_ioc_note_linkspy), which refangs defanged values before
  matching.
- **Evidence <-> Asset** - set via the *Related Evidence* picker on the asset modal, or the inverse chips on the
  edit-evidence modal.
- **IOC <-> Asset** (drawn as *Related to*) - created by "push IOCs to assets" and by working-timeline promotion.
- **Vulnerability <-> Asset** - a finding recorded on a case asset (see
  [Vulnerabilities](Vulnerabilities#on-a-cases-assets)); it leaves the graph once it is patched or dismissed.
- **Timeline events** - the assets and IOCs an event names; an event marked out of the graph (`event_in_graph`, set
  by its [verdict](Event-Triage)) adds neither the layer's node nor a *Seen together*.

## STIX

**Export -> STIX 2.1 bundle** (`GET /api/v2/cases/<cid>/graph/stix`) holds the IOCs whose TLP allows sharing - GREEN
and CLEAR - as indicators, and the **accepted** relations (stored, links, *Seen together*) between two of them, each
with its type's STIX relationship. Every indicator and relationship is marked TLP:GREEN. Assets carry no TLP and stay out, with every
relation touching one; relations to review and rejected ones are never exported. The reply says what was left out:
`X-IRIS-TLP-Withheld` counts the IOCs, `X-IRIS-Relations-Withheld` the relations.

## API

| Request | Answer |
|---|---|
| `GET /api/v2/cases/<cid>/graph[?layers=events,evidence,notes,alerts,cases,vulnerabilities]` | `objects` (every asset and IOC with what the canvas draws, and its `first_seen`, `last_seen`, `events` count and `event_ids`), `relations` (`kind` `stored` / `link` / `derived`; a stored or derived one with its `events` count, `event_ids`, `first_seen` and `last_seen`; a materialised pair only as its stored relation), `events` (the events those name: id -> `title`, `date`, `tz`, `category`), `layers` (the ones asked for: `nodes`, `edges`, `truncated`, or `unavailable`), `types`, `can_edit`, `limits`. Read access |
| `POST /api/v2/cases/<cid>/graph/relations` | `{type, source: {kind, id}, target: {kind, id}, note?, status?, origin?, confidence?, events?}` - `type` by name or id; `status` `accepted` (default) or `pending`; `origin` `analyst` (default), `module` or `import`; `events` the case's timeline event ids (at most 100). 201 with the relation. Full access |
| `GET` / `PUT` / `DELETE /api/v2/cases/<cid>/graph/relations/<id>` | read; change `type`, `note`, `status`, `confidence`, `events` (replaces them; `[]` clears them), or `swap: true`; delete (204) |
| `GET /api/v2/cases/<cid>/graph/events?q=` | `{events: [{id, title, date, tz, category}], truncated}`: the case's timeline events whose title holds every word (ignoring case), or `#<id>`; newest first, at most 25. Read access |
| `POST /api/v2/cases/<cid>/graph/relations/materialise` | `{source, target, note?}`: the *Seen together* pair stored with its events; 201 with the relation. Full access |
| `POST /api/v2/cases/<cid>/graph/tags` | `{objects: ["asset:<id>", "ioc:<id>", ...], tag}` (at most 500 objects): `{tag, changed, unchanged}` - `changed` the objects that got it. Full access |
| `POST /api/v2/cases/<cid>/graph/paste-indicators` | `{asset: "asset:<id>", text, dry_run: true}`: `{asset, items: [{kind, value, type_id, type_name, existing_ioc_id, linked}], found, truncated}`, nothing written. `{asset, items: [{value, type_id}], tlp_id, relation_type?, direction?}` (`related_to` by default; `direction` `from_asset` or `to_asset`; at most 200 items): `{asset, relation_type, results: [{value, type_id, ioc_id, created, link, error}], created, linked, failed}`, `link` `new`, `exists` or null. Full access |
| `GET /api/v2/cases/<cid>/graph/stix` | the STIX bundle, with the two withheld counts as headers |
| `GET /api/v2/manage/graph-relations` (`?counts=true`), `GET .../vocab` | the types in order (with `in_use_count` for those who manage them); the vocabulary (colours, line styles, statuses, layers) |
| `POST /api/v2/manage/graph-relations`, `PUT` / `DELETE .../<id>`, `POST .../reorder {ids}` | change the types: `graph_relations_manage` or Server administrator |

A refused change answers 400, 404 or 409 with `{message, data: {code}}`: `not_in_case`, `same_object`,
`derived_type`, `unknown_type`, `duplicate` (with the existing `relation_id`), `undirected`, `event_not_in_case`,
`not_derived` (Materialise: the timeline draws no such pair); on the types `label_taken`, `name_taken`, `bad_name`,
`bad_stix`, `builtin_name`, `builtin`, `in_use` (with `in_use_count`). A user without access to the case gets 403, an
unknown case 404. Since `IRIS-NG-v2.41.0`; the events, Materialise, the tags and Paste indicators since
`IRIS-NG-v2.41.1`.

### The legacy endpoint

`GET /case/graph/getdata?cid=<case_id>` is unchanged by 2.41.0 (the Graph tab no longer reads it). It returns the legacy
envelope (`{status, message, data}`) with `data.nodes`, `data.edges` and `data.dates`: the assets and IOCs on timeline
events included in the graph, linked notes and evidence, open vulnerabilities, and `event` / `direct` edges.

```jsonc
{
  "nodes": [
    { "id": "a14", "layer": "asset",    "label": "WE-WKS-4471", "shape": "image", ... },
    { "id": "b25", "layer": "ioc",      "label": "203.0.113.47", ... },
    { "id": "n7",  "layer": "note",     "label": "Initial summary", "shape": "box", ... },
    { "id": "e3",  "layer": "evidence", "label": "MS Sentinel logs", "shape": "box", ... },
    { "id": "v9",  "layer": "vulnerability", "label": "CVE-2021-44228", "shape": "ellipse", "severity": "critical", ... },
    { "id": "a31", "layer": "asset", "label": "WE-SRV-0012", "shape": "image", "only_with": "vulnerability", ... }
  ],
  "edges": [
    { "from": "a14", "to": "b26", "kind": "event"  },
    { "from": "n7",  "to": "b25", "kind": "direct" },
    { "from": "v9",  "to": "a31", "kind": "direct" }
  ]
}
```

Node id prefixes: `a` asset, `b` IOC, `n` note, `e` evidence, `v` vulnerability (the catalogue entry's id). An asset
node carrying `"only_with": "vulnerability"` is on no timeline event. Every node's and edge's `title` is the stored text
with `\n` for a line break (since `IRIS-NG-v2.21.0`): show it as text.

## Implementation

| Concern | Location |
|---|---|
| Vocabulary (built-ins, colours, statuses, layers) | `source/app/models/graph_relation_vocab.py` |
| Tables | `GraphRelationType`, `CaseGraphRelation`, `CaseGraphRelationEvent` in `source/app/models/models.py`; migrations `a4d8e2f6c9b1`, `e9c4b2a7d5f1` |
| Relation types | `source/app/business/graph_relation_types.py` |
| Relations, the graph payload, STIX, Materialise, tags, the event search | `source/app/business/case_graph.py`, `source/app/datamgmt/case/case_graph_relations_db.py` |
| Paste indicators | `source/app/business/indicator_paste.py` |
| REST | `source/app/blueprints/rest/v2/case_graph/__init__.py` |
| The page | `source/app/blueprints/pages/case/templates/case_graph.html`, `ui/public/assets/js/iris/case.graph.js`, `ui/public/assets/css/case_graph.css` |
| The page's logic without a page (search, bundling, folding, paths, layouts) | `ui/public/assets/js/iris/graph_core.js` |
| Settings -> Graph relations | `manage_graph_relations.html`, `ui/public/assets/js/iris/graph_relations_admin.js` |
| Legacy `getdata` | `source/app/blueprints/rest/case/case_graphs_routes.py`, `source/app/datamgmt/case/case_graph_db.py` |

Cytoscape comes from npm (`cytoscape` in `ui/package.json`), copied by the UI build to
`static/assets/js/plugin/cytoscape/cytoscape.min.js`; it evaluates no code, so the page keeps the Content Security
Policy without `'unsafe-eval'`. The page scripts have no `import` statements, so they live in `ui/public/` - see
[Development Guide -> Import-free JS belongs in `ui/public/`](Development-Guide#import-free-js-belongs-in-uipublic-not-uisrcpages).

## Before 2.41.0

Up to `IRIS-NG-v2.40.1` the tab drew a vis-network map of the assets and IOCs on timeline events, with layer toggles
for notes, evidence and vulnerabilities and `event` / `direct` edges (the shape `getdata` still returns). There were no
stored relations. The old layer choice in the browser (`irisGraphLayers`) is no longer read.
