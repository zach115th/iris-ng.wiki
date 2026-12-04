# Knowledge Map

The **Graph** tab of a case is a workspace of the case's assets and IOCs and the **relations** between them: typed
relations an analyst draws (*Executed on*, *Lateral movement*, *Resolves to*...), the IOC-asset links made on the IOC
and Assets pages, and what the timeline says - two objects on the same event are *Seen together*. Data layers add the
timeline events, evidence, notes, alerts, other cases and vulnerabilities around them.

Since `IRIS-NG-v2.41.0` the tab is drawn with [Cytoscape.js](https://js.cytoscape.org/) (MIT). Before, it drew a
vis-network map of the objects on timeline events with layer toggles; [Before 2.41.0](#before-2410) says what moved.

## Objects on the canvas

Every asset and IOC of the case can be on the graph. One is **on the canvas** when a line touches it - a relation, a
link, *Seen together*, or a line to a data layer's node - or when you added it; the others wait in **Off the canvas**
(the panel button with their count): filter them, pick *All*, *Assets* or *IOCs*, click one to add it, or add every
one listed. **Remove from canvas** (an object's details or its right-click menu) takes one off. View -> *Show assets /
IOCs without relations* draws them all, except the ones removed by hand.

A node is a circle with an icon for its type (a server, a workstation, a firewall... for an asset; a link, a globe, a
hash, a mail... for an IOC); a data layer's node is a rounded square. What a node shows depends on the
[View overlays](#view).

## Relations

| Kind | What it is | How it looks | Changed where |
|---|---|---|---|
| **Stored** | A relation drawn by an analyst, or sent through the API by a module or an import | Its type's colour and line (solid, dashed or dotted), an arrow when the type has a direction | On the graph |
| **IOC-asset link** | An IOC linked to an asset on the IOC or Assets page | *Related to* | Where it was made |
| **Seen together** | Both objects are on the same timeline event included in the graph (`event_in_graph`; *False positive* events are left out) | Dashed grey, thicker with more events | On the timeline |

Two IOCs are *Seen together* only when they are the only two objects of an event (an event naming many IOCs would join
each to each). A stored relation also has a **status**: *accepted*, *to review* (a suggestion: drawn amber and dotted,
with *Accept* and *Reject* in its details) or *rejected* (hidden unless View -> *Show rejected*; kept so it is not
suggested again). Several relations between the same two objects are drawn as **one line marked x2, x3...** while View
-> *Bundle parallel relations* is on; click it to see each.

**Rules** (the API enforces them): both ends are objects of the case and never the same one; a relation of an
undirected type is stored once, whichever way it was drawn; the same type is not repeated between the same two ends;
*Seen together* is drawn from the timeline and never stored. Reading the graph needs read access to the case;
creating, changing and deleting a relation needs full access.

**What happens around them:** deleting the asset, the IOC or the case deletes its relations (in the database itself);
merging two IOCs ([IOC deduplication](IOC-Deduplication)) moves the merged IOC's relations to the one
kept, dropping one that would repeat a relation or join the IOC to itself; the
[case export and import](Case-Export-Import) carry them (ends by an IOC's value and an asset's name, the type by its
name); every create, change and delete is a line in the case's activity log.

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

- **Add -> Relation...** or an object's **Add relation** (its details panel or its right-click menu): pick the two
  objects and the type, optionally a note; the swap button turns the two around, and the type's description says
  what it means.
- **Draw from here** (the details panel or the right-click menu): a bar asks for the other end; click it and the same
  dialog opens with both ends set. Escape cancels.
- In an object's details, each relation lists its type, the other end (click to go to it), who made it and its note;
  with full access: **Accept** / **Reject** (a relation to review), **Edit** (type and note), **Turn around** (a
  directed one), **Delete**.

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

## Panels

- **Details** - the selected object (type, compromise, criticality, TLP, flags, tags, IP, domain, when it first
  appears on the timeline, description, a link to its page) with its relations, or the selected line with every
  relation it stands for.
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
| `GET /api/v2/cases/<cid>/graph[?layers=events,evidence,notes,alerts,cases,vulnerabilities]` | `objects` (every asset and IOC with what the canvas draws), `relations` (`kind` `stored` / `link` / `derived`), `layers` (the ones asked for: `nodes`, `edges`, `truncated`, or `unavailable`), `types`, `can_edit`, `limits`. Read access |
| `POST /api/v2/cases/<cid>/graph/relations` | `{type, source: {kind, id}, target: {kind, id}, note?, status?, origin?, confidence?}` - `type` by name or id; `status` `accepted` (default) or `pending`; `origin` `analyst` (default), `module` or `import`. 201 with the relation. Full access |
| `GET` / `PUT` / `DELETE /api/v2/cases/<cid>/graph/relations/<id>` | read; change `type`, `note`, `status`, `confidence`, or `swap: true`; delete (204) |
| `GET /api/v2/cases/<cid>/graph/stix` | the STIX bundle, with the two withheld counts as headers |
| `GET /api/v2/manage/graph-relations` (`?counts=true`), `GET .../vocab` | the types in order (with `in_use_count` for those who manage them); the vocabulary (colours, line styles, statuses, layers) |
| `POST /api/v2/manage/graph-relations`, `PUT` / `DELETE .../<id>`, `POST .../reorder {ids}` | change the types: `graph_relations_manage` or Server administrator |

A refused change answers 400, 404 or 409 with `{message, data: {code}}`: `not_in_case`, `same_object`,
`derived_type`, `unknown_type`, `duplicate` (with the existing `relation_id`), `undirected`; on the types
`label_taken`, `name_taken`, `bad_name`, `bad_stix`, `builtin_name`, `builtin`, `in_use` (with `in_use_count`). A user
without access to the case gets 403, an unknown case 404. Since `IRIS-NG-v2.41.0`.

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
| Tables | `GraphRelationType`, `CaseGraphRelation` in `source/app/models/models.py`; migration `a4d8e2f6c9b1` |
| Relation types | `source/app/business/graph_relation_types.py` |
| Relations, the graph payload, STIX | `source/app/business/case_graph.py`, `source/app/datamgmt/case/case_graph_relations_db.py` |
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
