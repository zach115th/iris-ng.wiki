# IOC Correlation

## Overview

The **Correlation** tab on `/dashboard` surfaces IOCs that appear in multiple cases,
groups them into clusters, and lets analysts apply campaign tags and generate AI narratives.

No new database tables — correlation is computed on-the-fly from the existing `Ioc` table
using `(ioc_value, ioc_type_id)` equality.

## How it works

1. Query `Ioc` for values appearing in ≥ N cases (`HAVING COUNT(DISTINCT case_id) >= min_shared`)
2. Build clusters via union-find; `cluster_id = MD5[:8]` of sorted case IDs
3. Compute per-cluster decay score and IOC confidence score
4. Render cluster cards + D3 force-directed graph

**TLP filter:** only TLP:GREEN (id=3) and TLP:CLEAR (id=4) IOCs participate in correlation
surfaces. TLP:RED / AMBER / AMBER+STRICT IOCs are excluded to prevent cross-case information
leakage on the shared dashboard.

## Controls

- **Quick-range buttons** — 30d / 60d / 90d / 180d / all time
- **Custom date range** — From / To inclusive pickers
- **Min shared IOCs** — default 2; raise to focus on stronger overlaps

## Cluster cards

Each cluster card shows:
- Case list with links
- Shared IOC chips
- **Decay pill** (`● Active · 65%`, color-coded green/amber/grey) — see below
- **IOC confidence pill** (`⬡ 64% conf`) — see below
- **Tagged** badge (green) if all cases in the cluster already carry the campaign tag
- **Filter IOCs** button — filters the Shared IOCs table to this cluster
- **✨ Analyze cluster** button — generates or shows the AI cluster narrative

### Decay score

Exponential half-life per IOC type:

| Type | Half-life |
|---|---|
| `ip-dst` | 14 days |
| `domain` | 45 days |
| `hash` variants | 180 days |
| default | 60 days |

Multiplied by tag weights (admiralty-scale reliability/credibility, CIRCL incident
classification, MISP galaxy threat-actor/ransomware/malpedia/tool, TLP, noise flags).
Age is anchored to `Cases.open_date`.

Labels: **Active** (high score) / **Aging** / **Stale**. All-closed clusters are capped at Aging.

### IOC confidence

`1 - 1/(1 + log2(count/min_shared + 1))`

| Shared IOC count | Approximate confidence |
|---|---|
| = min_shared (2) | ~40% |
| 5 | ~64% |
| 10 | ~80% |
| 36 | ~95% |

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

## Shared IOC click-through drawer

Clicking any row in the Shared IOCs table opens a slide-in drawer with per-case context:
- Case name / client / classification / severity / open-closed status
- IOC tags and case-level tags (violet chips)
- IOC description (`ioc_description` on the `Ioc` row)
- Linked notes with rendered markdown snippets

`Ioc.ioc_tags` is **comma-separated** (e.g. `persistence,lateral-movement,T1053.005`).
Split on `/[,|]/`, not `'|'` alone.

The drawer is implemented in vanilla JS (`document.createElement` for escaping, `fetch()`
for the API call) — jQuery (`$`) may not be loaded when inline scripts in content blocks run.

Note snippets are server-rendered via `mistletoe` (`_render_md()`). When the matched line
is inside a markdown table, `_extract_snippet()` expands upward/downward to the full
contiguous table block before rendering — a mid-table snippet produces a `<table>`, not `<p>`.

## Per-IOC cross-case panel

On the edit-IOC modal (existing IOCs only), **Check other cases** → `GET /api/v2/correlation/ioc-context`
renders the same enriched per-case cards. Note references use:

1. Formal `IocNoteLink` rows (labeled *sourced from*)
2. Substring fallback (labeled *mentioned in*)

Note chips show title only (per-IOC modal). The Shared IOC drawer shows title + snippet.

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

**Client-side cache** — `CORR._narrativeCache[cluster_id]` for toggle-without-API-call
within the page session.

Footer shows `prompt_id · model · cached · generated_at · #<djb2-hash> · Re-run`.

The `suggested_name` from the narrative is injected inline next to the cluster ID.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/correlation/report` | Full correlation report (clusters + graph data + IOC table) |
| `GET` | `/api/v2/correlation/ioc-context` | Cross-case context for a single IOC (per-IOC modal) |
| `POST` | `/api/v2/correlation/apply-campaign-tag` | Tag all cases in a cluster + their shared IOCs |
| `POST` | `/api/v2/correlation/cluster-narrative` | Generate (or return cached) AI narrative for a cluster |

Query parameters for `report`:
- `start_date`, `end_date` — inclusive date bounds (YYYY-MM-DD)
- `min_shared` — minimum shared IOC count (default 2)
