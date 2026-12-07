# IOC Correlation

## Overview

The correlation workspace surfaces IOCs that appear in multiple cases, groups them into
clusters, and lets analysts apply campaign tags and generate AI narratives.

> **Where it lives.** Since `IRIS-NG-v2.0.0` the workspace is its own page at
> `/correlation` (sidebar: **Intel**), and each [war room](War-Rooms) carries a
> Correlation tab running the same views over the room's attached cases. On 1.4.x it is
> the **Correlation** tab on `/dashboard`. Everything below applies to both — the
> engine and every `/api/v2/correlation/` endpoint are identical.

No new database tables — correlation is computed on-the-fly from the existing `Ioc` table
using `(ioc_value, ioc_type_id)` equality.

## How it works

1. Query `Ioc` for values present in **two or more** cases — that is what "shared" means,
   and it is fixed, not the threshold below
2. For every **pair** of cases, count how many distinct IOC values they have in common.
   A pair is linked when that count reaches the *Min shared IOCs per case pair* threshold
3. Build clusters from the surviving links via union-find; `cluster_id = MD5[:8]` of sorted case IDs
4. Compute per-cluster decay and confidence scores
5. Render cluster cards, the Shared IOCs card list with its cross-case detail panel,
   and the D3 force-directed graph

**TLP is not a correlation filter.** Every indicator participates regardless of its TLP.
The restriction applies when indicators *leave* the instance — see
[TLP handling](#tlp-handling).

> **Changed in `IRIS-NG-v1.2.2`.** Earlier releases restricted correlation to TLP:GREEN
> and TLP:CLEAR. If you have been reading this dashboard as complete, it was not: the IOC
> modal defaults new indicators to AMBER, so the default path produced indicators that
> never correlated. Expect to see overlaps that were previously invisible.

## Controls

- **Quick-range buttons** — 30d / 60d / 90d / 180d / all time
- **Custom date range** — From / To inclusive pickers
- **Min shared IOCs per case pair** — default 2; raise to focus on stronger overlaps

> **What the threshold counts.** It is the number of distinct indicators **two cases must
> have in common** before they are linked. It is *not* a minimum number of cases an
> indicator must appear in. Every IOC in the Shared IOCs table is in at least two cases by
> definition, so a value present in exactly two cases is normal — it is the smallest thing
> a shared indicator can be.
>
> A consequence worth internalising: an indicator's fate is decided by its neighbours, not
> by itself. Two indicators can each appear in exactly two cases, and raising the threshold
> drops one but keeps the other — because the pair of cases holding the first has little
> else in common, while the pair holding the second shares several more.
>
> The threshold governs **clustering**. The Shared IOCs table follows it, listing the
> indicators behind the surviving clusters, so the table and the cluster cards can never
> disagree.

## Cluster cards

Each cluster card shows:
- Case list with links
- Shared IOC chips, under the *N shared IOC(s)* count - with **N exportable** beside it when the two differ (since
  `IRIS-NG-v2.44.2`): the indicators the STIX export and the MISP push carry, those seen in no case outside the
  cluster with a TLP that permits sharing (GREEN or CLEAR)
- **Decay pill** (`● Active · 65%`, color-coded green/amber/grey) — see below
- **IOC confidence pill** (`⬡ 64% conf`) — see below
- **Tagged** badge (green) if all cases in the cluster already carry the campaign tag
- **Filter IOCs** button — filters the Shared IOCs table to this cluster
- **✨ Analyze cluster** button — generates or shows the AI cluster narrative
- **Export STIX** button — downloads a STIX 2.1 bundle for the cluster; when nothing in it may be shared the page
  shows the server's reason, and after a download a warning says what was held back (see
  [You are told what was held back](#you-are-told-what-was-held-back))
- **Push to MISP** button — publishes the cluster to MISP as a campaign event, with entity
  names redacted; see [MISP Cluster Publishing](MISP-Cluster-Publishing)

### Decay score

How fresh a cluster's indicators are, on a 0–100% scale. Exponential decay with a
half-life set by IOC type:

| Type | Half-life |
|---|---|
| `ip-dst`, `ip-src` | 14 days |
| `url`, `uri` | 30 days |
| `domain`, `hostname` | 45 days |
| `email-*` | 90 days |
| `filename`, `regkey`, `mutex` | 120 days |
| hash variants (`md5`, `sha1`, `sha256`…) | 180 days |
| anything else | 60 days |

**Tags scale the half-life, not the score.** An indicator attributed to a tracked threat
actor stays useful roughly 1.4× longer; one flagged as CDN or public-resolver noise decays
around twice as fast. Because the adjustment moves the half-life, the score cannot leave
0–100% however many tags apply.

Weights come from MISP galaxy attribution (`threat-actor`, `ransomware`, `malpedia`,
`tool`), CIRCL incident classification, CSSA sharing class, and the extractor's noise flags.
Free-text tags are matched on word boundaries as a lower-weighted fallback.

**TLP does not affect decay.** It expresses a sharing restriction, not fidelity or
longevity. A TLP:RED indicator is not less true or shorter-lived than a green one — it is
merely one you may not pass on.

> This conclusion has outlived its original reasoning. It used to be justified partly on
> the grounds that red and amber indicators never reached the scoring code anyway. Since
> `IRIS-NG-v1.2.2` they do, and they are scored normally.

**Age is measured from the most recent case containing the indicator**, not the oldest.
Re-observation is evidence that something is still live, so a campaign running across
several months does not score staler the longer it persists.

Labels: **Active** (≥ 60%) / **Aging** (≥ 25%) / **Stale**. A cluster whose cases are all
closed is capped at Aging — closed cases are not active work.

### IOC confidence

How much the overlap justifies treating the cases as related. **Not a function of the
shared-IOC count alone** — counting indicators treats a public DNS resolver and a unique
C2 hash as equal evidence, which they are not.

Each shared indicator contributes according to two things:

- **Rarity.** An indicator present in most of your cases carries almost no weight; one
  present in only the cluster's cases carries a lot. This is inverse document frequency
  over the cases in scope, so `8.8.8.8` contributes close to nothing while a bespoke
  lookalike domain dominates.
- **Credibility.** Admiralty-scale reliability and information-credibility tags raise or
  lower an indicator's weight, and the extractor's noise flags (CDN, public resolver,
  parked, sinkhole) reduce it sharply.

The weighted total is then discounted by **graph cohesion** — how close the cluster is to
fully connected. Clustering is single-linkage, so A–B plus B–C forms one cluster even when
A and C share nothing; a chain is a weaker claim than a triangle of the same size.

Each cluster also reports `cohesion`, `min_edge_weight` (the weakest link holding it
together) and `distinctive_evidence` (the rarity-and-credibility-weighted total, in units
of "effective distinctive indicators"). These appear in the confidence pill's tooltip.

> **Confidence moves with the Min shared IOCs control.** Cohesion counts only the case pairs
> that meet the threshold, so raising it can lower a cluster's confidence, or split the
> cluster.
>
> **Expect lower figures than releases before `IRIS-NG-v1.1.1`**, and markedly lower ones
> on instances with few cases — with a handful of cases, nothing is statistically
> distinctive yet. The earlier score counted indicators; this one weighs them.

## D3 force-directed graph

- Cases = nodes (coloured by cluster)
- Shared IOCs = edges (thicker = more shared)
- Click a node to navigate to the case
- Drag to pan, scroll to zoom (0.2×–4×)

The graph only appears when the Correlation tab is active — hidden tab panes have
`offsetWidth = 0`, causing D3 to draw all nodes at `(0, 0)`. The graph defers its
draw to the `shown.bs.tab` event.

D3 v7 is vendored locally at `ui/public/assets/js/plugin/d3.v7.min.js` — the
`script-src 'self'` CSP blocks CDN loads.

## Shared IOC cards and the cross-case detail panel

> Added in [`IRIS-NG-v2.0.2`](https://github.com/zach115th/iris-ng/releases/tag/IRIS-NG-v2.0.2). Earlier releases show the table + slide-in drawer that the *Table view* toggle still reaches.

The Shared IOCs section is a **two-pane master/detail**: a card list on the left (IOC
value, type chip, TLP badge, named case chips, case count) and a pinned detail panel on
the right. Selecting a card loads its per-case context into the panel:
- Case name / client / classification / severity / open-closed status
- **That case's own TLP badge** for the indicator — see [TLP handling](#tlp-handling)
- IOC tags and case-level tags (violet chips)
- IOC description (`ioc_description` on the `Ioc` row)
- Linked notes with rendered markdown snippets

A **Table view** link in the section header brings back the earlier flat table; the
cluster filter applies to both views. The [war-room Correlation tab](War-Rooms) renders
the **same cards through the same shared renderer**
(`includes/corr_ioc_shared.html`) and keeps its slide-in drawer for the detail — the
two surfaces cannot drift because there is exactly one card builder and one per-case
context renderer.

`Ioc.ioc_tags` is **comma-separated** (e.g. `persistence,lateral-movement,T1053.005`).
Split on `/[,|]/`, not `'|'` alone.

The renderers are vanilla JS (`document.createElement` construction, `fetch()` for the
API call) — jQuery (`$`) may not be loaded when inline scripts in content blocks run —
and case ids are validated and re-derived before they reach any link. A per-element
sequence guard drops stale responses, so selecting a second IOC while the first is
still loading can never show the wrong details.

Note snippets are server-rendered via `mistletoe` (`_render_md()`). When the matched line
is inside a markdown table, `_extract_snippet()` expands upward/downward to the full
contiguous table block before rendering — a mid-table snippet produces a `<table>`, not `<p>`.

## Per-IOC cross-case panel

On the edit-IOC modal (existing IOCs only), **Check other cases** → `GET /api/v2/correlation/ioc-context`
renders the same enriched per-case cards. Note references use:

1. Formal `IocNoteLink` rows (labeled *sourced from*)
2. Substring fallback (labeled *mentioned in*)

Note chips show title only (per-IOC modal). The Shared IOC detail panel shows title + snippet.

## Applying a campaign tag

**Apply campaign tag** button on a cluster card:

```
POST /api/v2/correlation/apply-campaign-tag
{
  "tag": "campaign:cluster-28a0f9e1",
  "case_ids": [3, 7, 24],
  "shared_ioc_pairs": [{"ioc_value": "...", "ioc_type_id": 5}]
}
```

- Applies the tag to all cases in the cluster
- Also appends the tag to `ioc.ioc_tags` for each matching IOC in those cases
- Response includes `cases_tagged` and `iocs_tagged` counts

The cluster card re-renders with a green **Tagged** badge. The "Untagged clusters"
summary card derives from the same per-item predicate — it counts clusters where NOT
all cases already carry the `suggested_campaign_tag`.

## AI cluster narrative

`POST /api/v2/correlation/cluster-narrative`

```json
{
  "cluster": { ... },
  "case_meta": { ... },
  "force": false
}
```

**Server-side cache** — `case_ai_artifact` anchored to `min(cluster.case_ids)`,
`kind = 'cluster_narrative:<cluster_id>'`, `input_hash = MD5(payload+prompt+model)`.
The cache invalidates naturally when cluster composition or the active model changes.
`force: true` bypasses it.

**The cases' details are read by the server** (since `IRIS-NG-v2.44.2`): each case's name,
customer, dates, classification, severity and tags. The body's `case_meta` is still required
but no longer read; before, the payload took the details from it, and the classification,
severity and tags were always empty. They are part of the input, so a narrative is made again
after a case's classification, severity or tags change (an applied campaign tag included) and,
once, after the upgrade to 2.44.2.

**Client-side cache** — `CORR._narrativeCache[cluster_id]` for toggle-without-API-call
within the page session.

Footer shows `prompt_id · model · cached · generated_at · #<djb2-hash> · Re-run`.

The `suggested_name` from the narrative is injected inline next to the cluster ID.

**Entity-name prohibition (v2 prompt, load-bearing for STIX safety):** the prompt
explicitly forbids echoing any specific organization name, client name, or case identifier
in its output. Victims are described by sector role only (e.g. "a water utility",
"two energy-sector organizations"). This makes cached narratives safe to embed in STIX
bundles shared with third parties.

When editing the prompt, bump both the `# ClusterNarrativeSystemPrompt-<N>` header in
`cluster_narrative.md` AND the `PROMPT_ID` constant in `cluster_narrative.py` — existing
v1 cache entries miss automatically on the next access (input_hash includes the full prompt
text), so no manual cache clearing is needed.

### Correcting a narrative by hand

An **✎ Edit** button in the narrative header opens the **campaign title** and the **prose**
for editing. This is for fixing a narrative that is mostly right rather than re-rolling the
model and hoping for a better result.

- Saving marks the narrative as analyst-edited (pen icon, *"edited by \<user\>"*, and an
  edited timestamp in the footer), and adds **View AI original** — a client-side toggle,
  no extra request — and **Revert to AI**.
- The corrected title also replaces the campaign name shown beside the cluster ID.
- **`confidence` is not editable.** It grades the underlying correlation data rather than
  the wording, and an analyst-authored value there is hard to interpret later. The edit
  badge carries the human-correction signal instead.
- The model's original output is never destroyed, so revert is always available.

**Re-run is guarded.** Because each generation inserts a new artifact row and reads take
the latest, re-running over an edited narrative would silently discard the corrections.
`POST /cluster-narrative` returns **HTTP 409** (`reason: manual_edit_present`) unless the
body carries `discard_edit: true`. The guard is server-side, so API clients get it too;
the UI turns it into a confirm dialog, and declining restores the panel.

Shared mechanics and how to extend this to other AI surfaces:
[AI Features → Manual override](AI-Features#manual-override).

> **Edits reach the STIX bundle** — see the note in the next section.

## TLP handling

Two different questions get confused here, and iris-ng answers them in two different
places:

| Question | Enforced by | Where |
|---|---|---|
| May this analyst *see* it? | Case access control (`_accessible_case_ids`) | Every correlation query |
| May this leave the instance? | TLP | The two outbound paths only |

Correlation is a **read** over cases the caller has already been granted. Filtering it by
TLP withheld data from people entitled to it while doing nothing about redistribution —
the thing TLP is actually for. Since `IRIS-NG-v1.2.2` the restriction sits on the two
paths where indicators leave:

- `GET /api/v2/correlation/clusters/<id>/stix`
- `POST /api/v2/correlation/clusters/<id>/misp-push`

Both filter explicitly rather than inheriting the restriction from the query feeding them,
so neither can be widened by accident.

### What is publishable

**TLP:GREEN and TLP:CLEAR only.**

**Most restrictive wins.** The same indicator value routinely carries a different TLP in
each case it appears in. If any one of those says RED, the indicator is not published —
even where another case labels it green. A value restricted in the case where it was
discovered stays restricted; a second analyst's label does not override the first.

**No TLP set is not permission.** `ioc_tlp_id` has no column default, so any API client or
n8n workflow that omits the field writes `NULL`. An unlabelled indicator has not been
cleared by anyone, so it is withheld.

### You are told what was held back

A partial export must never be indistinguishable from a complete one:

| Path | Signal |
|---|---|
| MISP push | `tlp_withheld_count` and `possible_unredacted_names` in the response body |
| STIX download | `X-IRIS-TLP-Withheld` response header; since `IRIS-NG-v2.44.2` also `X-IRIS-Redaction` (`on` / `off`), `X-IRIS-Redactions` (how many texts were changed) and `X-IRIS-Possible-Unredacted` (a percent-encoded JSON list of at most 20 names) |

The headers exist because a file download has no body to put a warning in. If every
indicator in a cluster is withheld, the STIX endpoint fails with an explanatory message
rather than handing back an empty bundle that looks like a cluster with nothing in it.
Since `IRIS-NG-v2.44.2` the page fetches the bundle before saving it, so that message is
shown (it was a failed download with no reason), and after a download or a push a warning
says how many indicators were withheld and which names may not have been redacted.

### TLP badge

Each Shared IOC card carries a **TLP** badge (as does the legacy table's TLP column) and
each per-case card in the detail panel carries its own. They deliberately show different
things:

- **Card / table row** — the most restrictive TLP across all of the indicator's
  appearances, because that is what governs publication
- **Per-case detail** — each case's own label, because seeing the disagreement is the point

A padlock marks indicators that will not be included in an export or push, so the handling
rule is visible where the analyst is acting rather than only on the IOC record itself.

## STIX 2.1 export

**Export STIX** button on each cluster card downloads a self-contained STIX 2.1 bundle:

- `identity` — iris-ng identity object
- `marking-definition` — TLP:GREEN well-known object (`34098fce-...`)
- `campaign` — cluster summary (N cases, M shared IOCs)
- `indicator` per publishable shared IOC — the full pairs list, not the 20-value display
  truncation, minus anything withheld by [TLP handling](#tlp-handling)
- `relationship` — each indicator `--indicates-->` the campaign

The bundle is marked TLP:GREEN, and the TLP filter is what makes that marking honest —
without it the bundle would claim green while carrying amber content.

**AI narrative enrichment:** if "Analyze cluster" has been run, the STIX endpoint
looks up the most recent `CaseAiArtifact` (`kind='cluster_narrative:<cluster_id>'`,
anchored to `min(cluster.case_ids)`) before building the bundle. If found:

- `suggested_name` → `campaign.name` (the machine slug moves to `campaign.aliases`)
- Narrative prose → appended to `campaign.description`

The endpoint falls through silently when no narrative is cached — the bundle is always
generated, enrichment is best-effort.

**Manual edits reach the export.** A hand-corrected narrative is stored with its name and
text, and both the STIX export and the MISP push send the corrected version. See
[AI Features → Manual override](AI-Features#manual-override).

**Entity names are redacted, as the MISP push redacts them (since `IRIS-NG-v2.44.2`).** The
campaign name and description - the narrative's title and text - pass through the
**IrisMISPCluster** module's redaction: its *Redact entity names* switch (on unless switched off,
and on when the module is not configured) and its *Additional terms to redact*, over every client
name and the names of the cluster's cases, each with its significant words; a match becomes
`[redacted]` ([MISP Cluster Publishing](MISP-Cluster-Publishing#entity-name-redaction)). Indicator
values are never changed. A war room's export does the same for the room's name and export
description. The `X-IRIS-Redaction`, `X-IRIS-Redactions` and `X-IRIS-Possible-Unredacted` headers
say what was done, and the page warns about the names that may remain - term matching cannot find
a name that is in no customer record and no case title; add it to the module's terms. Before
2.44.2 the export sent the text as written.

**Export fails with "Site wasn't available" — fixed in `IRIS-NG-v2.4.0`.** Every
release up to `IRIS-NG-v2.3.0` answers 500 for a cluster whose shared indicators include
one that TLP withholds (RED, AMBER or unset); an all-GREEN cluster exports fine. Upgrade.

**`CaseAiArtifact` field names (load-bearing):** the model text is in `.content` (not
`.artifact_content`) and the timestamp column is `.generated_at` (not `.created_at`).
Read rendered text through `.display_content`, which returns the analyst edit when one
exists and `.content` otherwise. Wrong field names cause `AttributeError` → HTTP 500 →
Chrome shows "Site wasn't available" in the download history.

```
GET /api/v2/correlation/clusters/<cluster_id>/stix
  ?min_shared=2&start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```

The same filter params as `/report` are required so the cluster is reproducible.

Two cases produce no bundle: `cluster_id` is not found under the current params, or every
one of its indicators is withheld by [TLP handling](#tlp-handling). Both return **HTTP 400**
with an explanatory `message`, and a `data` field carrying the status the endpoint intended
(`404`).

> **Do not branch on the status code alone here.** `response_api_error(message, data)`
> always emits 400 — its second argument is a response body field, not a status — so a
> caller that reads the numeric argument in the source will expect a status it never
> receives. Read `message`, and treat any non-2xx as "no bundle". This affects the whole
> correlation blueprint, not just this endpoint.

IOC type → STIX pattern mapping is in `source/app/iris_engine/stix_export.py::_ioc_pattern()`
(30+ type slugs; unknown types fall back to a valid `x-iris-ng-indicator` custom SCO).
IDs are deterministic UUID v5 (namespace `00abedb4-...`) — the same IOC always maps to
the same indicator ID across exports. `ioc_confidence` (float 0–1) maps to STIX `confidence`
(int 0–100). `valid_from` = earliest `open_date` from cluster's cases.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/correlation/report` | Full correlation report (clusters + graph data + IOC table) |
| `GET` | `/api/v2/correlation/ioc-context` | Cross-case context for a single IOC (per-IOC modal) |
| `POST` | `/api/v2/correlation/apply-campaign-tag` | Tag all cases in a cluster + their shared IOCs |
| `POST` | `/api/v2/correlation/cluster-narrative` | Generate (or return cached) AI narrative for a cluster. Returns **409** if the stored narrative was manually edited — pass `discard_edit: true` to override |
| `PUT` | `/api/v2/correlation/cluster-narrative/edit` | Save an analyst correction (body: `cluster_id`, `case_ids`, `suggested_name`, `narrative`) |
| `DELETE` | `/api/v2/correlation/cluster-narrative/edit` | Discard the correction, restore the AI original (body: `cluster_id`, `case_ids`) |
| `GET` | `/api/v2/correlation/clusters/<id>/stix` | Download STIX 2.1 bundle for a cluster (enriched with the AI narrative, or your edit, if cached; entity names redacted since `IRIS-NG-v2.44.2`). Green/clear indicators only; count of omissions in `X-IRIS-TLP-Withheld`; the redaction in `X-IRIS-Redaction`, `X-IRIS-Redactions` and `X-IRIS-Possible-Unredacted` |
| `POST` | `/api/v2/correlation/clusters/<id>/misp-push` | Publish the cluster to MISP as a campaign event. Green/clear indicators only; omissions reported as `tlp_withheld_count`. Returns **409** if already published — pass `force: true` to republish. See [MISP Cluster Publishing](MISP-Cluster-Publishing) |

Query parameters for `report` and `clusters/<id>/stix`:
- `start_date`, `end_date` — inclusive date bounds (YYYY-MM-DD)
- `min_shared` — minimum shared IOC count (default 2)
