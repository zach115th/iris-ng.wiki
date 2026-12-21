# API Reference

All new IRIS-NG features are exposed under `/api/v2/`. The legacy API (`/case/...`,
`/manage/...`) remains for backwards compatibility with existing n8n workflows and clients.

**Response shape:** `/api/v2/` returns the payload **directly as the JSON body** — no
`{status, message, data}` wrapper. Read it as-is.

**Authentication:** API key via `Authorization: Bearer <key>`, or session cookie.

**CSRF:** API-key clients need nothing — a request carrying `Authorization` is exempt
from CSRF validation entirely. Browser/session-cookie `POST`s must carry `csrf_token`
**in the request body** (a JSON field, or a form field for `multipart/form-data`), read
from `<input id="csrf_token">`. The `X-CSRFToken` *header* is never read by any code
path — sending only the header fails with `400 Invalid CSRF token`.

**Not signed in:** since `IRIS-NG-v2.15.5` a request without a valid session or API key gets
`401 Authentication required` before anything reads its body. Before, a POST carrying a session
cookie got `400 Invalid CSRF token`, and most legacy `/case/...` and `/datastore/...` routes
answered `403 Permission denied`.

**Body size:** since `IRIS-NG-v2.15.5` a body over 32 MB gets `413` with the message `The request
is too large: this route accepts at most 32 MB`, except on the routes that take files or whole
imports. `IRIS_MAX_REQUEST_MB` changes the limit - see
[Security](Security#request-size-limit-iris_max_request_mb).

---

## New endpoint families in `IRIS-NG-v2.0.0`

All additive; nothing existing changed shape. Each family is documented on its feature
page:

| Family | Prefix | Feature page |
|---|---|---|
| Alert clusters + clustering rules | `/api/v2/alert-clusters`, `/api/v2/alert-clustering-rules` | [Alert Clusters](Alert-Clusters) |
| Investigation flows | `/api/v2/investigation-flows`, `/api/v2/flow-attachments` | [Investigation Flows](Investigation-Flows) |
| Customer asset registry | `/api/v2/customer-assets` | [Customer Asset Registry](Customer-Asset-Registry) |
| Mail rules, ingest log, mail connection tests | `/api/v2/mail-rules`, `/api/v2/mail` | [Mail Rules](Mail-Rules) |
| Notifications, preferences, following | `/api/v2/notifications`, `/api/v2/follow` | [Notifications](Notifications) |
| War rooms (stream, tasks, notes, SitReps, teams, correlation) | `/api/v2/war-rooms` | [War Rooms](War-Rooms) |
| War-room ICS forms — seed + AI pass (since `IRIS-NG-v2.1.1`); filled FEMA PDF per note (since `IRIS-NG-v2.2.0`) | `/api/v2/war-rooms/<id>/notes/ics`, `/notes/room/<note_id>/ics-pdf` | [ICS Forms](ICS-Forms) |
| Case header / peek (read-scoped case summaries for the new UI) | `/api/v2/cases/<id>/header`, `/api/v2/cases/<id>/peek`, `/api/v2/cases/<id>/linked-alerts` | [Case Header](Case-Header) |

`/api/v2/correlation/` is **unchanged** — see [IOC Correlation](IOC-Correlation).

## Added in IRIS-NG-v2.4.0

All additive.

| Family | Endpoints | Feature page |
|---|---|---|
| War-room timeline events (since `IRIS-NG-v2.4.4`) | `POST/PUT /api/v2/war-rooms/<id>/timelines/<tid>/events[/<eid>]` take `event_date` (ISO; an aware value — `Z` or `+HH:MM` — wins its own offset, a plain value is read in `event_tz`, else as UTC) and optional `event_tz` (`+HH:MM`; a bad offset is a 400); PUT with `event_tz` alone keeps the typed wall-clock and moves the instant. Rows and `GET …/timeline` carry `event_date` (UTC, `Z`), `event_tz` and `event_date_wtz` (the wall-clock in that offset, no suffix); linked-case rows carry the case event's own `event_tz` / `event_date_wtz` | [War Rooms](War-Rooms#tasks-timelines-notes) |
| War-room operational summary | `GET/PUT /api/v2/war-rooms/<id>/summary`, `POST …/summary/ai/generate` (202 + `task_id`; `?sync=true`; **409** `manual_edit_present` over an analyst edit unless `discard_edit`), `POST …/summary/revert` | [AI Features](AI-Features#war-room-operational-summary) |
| War-room guests (lead) | `GET/POST /api/v2/war-rooms/<id>/guests` (POST: `display_name`, `organisation`, `email`, `days`, optional `password`, `send_email` → the link and password **once**), `POST …/guests/<gid>/rotate`, `…/reset-password`, `…/extend`, `…/revoke`, `DELETE …/guests/<gid>`; room objects gain `slug`, `portal_room_url`, `portal_room_short`, `guests[]`; `PUT /api/v2/war-rooms/<id>` accepts `slug` | [Guest Portal](Guest-Portal) |
| Guest portal pages | `GET /portal/join/<secret>`, `POST /portal/login`, `GET /portal/r/<slug>`, `GET /portal/rooms/<id>`, `GET /portal/leave` — a portal session is accepted by the war-rooms API only for its own room and only on the routes that admit guests: the stream, messages, pins, polls (create, vote, close own), room tasks, room notes and folders, SitReps (create, edit, preview, revisions), room timelines and events, teams, ICS state / seed / PDF, the read-only tabs and `GET …/cases`. Membership, room settings, publish, timeline delete, case attach / detach / note / peek, correlation, STIX, MISP push and every AI route answer 403 | [Guest Portal](Guest-Portal) |
| Tunnel agent + settings | `GET /api/v2/portal/tunnel/config`, `POST …/tunnel/status` (header `X-IRIS-Portal-Agent-Key`); admin `GET/POST /api/v2/portal/tunnel` (token write-only) | [Guest Portal](Guest-Portal#settings--guest-portal) |

Guest-authored rows carry `guest_id` / `is_guest` and a `user_name` of the form
`Name (Organisation)`; `user_id` is null on them. For a guest viewer the room's `cases[]`
(and `GET …/cases`) carry a reduced shape — `case_id`, `case_name`, `state_name`, `closed`,
`open_date`, `note`, `accessible: true`, `guest_view: true` — and the timeline, tasks, notes
and stream payloads include every attached case's rows.

## Added in IRIS-NG-v2.53.0

No migration. New entries and fields; the row marked **Changed** lists what answers differently.

| Family | Notes | Page |
|---|---|---|
| Item menus | `GET /dim/hooks/options/<type>/list` lists the switched-on AI workflows whose trigger ticks that menu, each with `module_name` `aiwf:<id>` - for `asset`, `ioc`, `note`, `task`, `evidence` and `event` too (`case` and `alert` only before); `POST /dim/hooks/call?cid=<case>` runs such an entry on the case the request names, the item as the run's trigger (`trigger.object_type`, `object_id`, `object_name`, `data`), and refuses an item of another case in the reply. Full access to the case, as for every entry. Webhook deliveries sent by hand are unchanged | [AI Workflows](AI-Workflows#run-menus) |
| AI workflows | A trigger's `manual_menus`: a list of `case`, `alert`, `asset`, `ioc`, `note`, `task`, `evidence` and `event`. A trigger without it keeps `case` and `alert`; a value that is not a list or an unknown name is refused; *Run by hand* with an empty list leaves the workflow incomplete (it cannot be switched on). `GET /api/v2/manage/ai-workflows/vocab` gains `menus` and `menus_default` | [AI Workflows](AI-Workflows#run-menus) |
| AI workflows by hand | **Changed:** `GET /api/v2/ai-workflows/manual?entity_type=&entity_id=` lists a workflow only when its trigger ticks the menu `entity_type` names, `case` or `alert` (every workflow saved before has both) | [AI Workflows](AI-Workflows#starting-a-run) |

## Added in IRIS-NG-v2.51.0

One migration, `e4c7b1d9f3a8`. New routes and one new field; every existing call answers as before.

| Family | Notes | Page |
|---|---|---|
| AI keystore | `GET` / `POST /api/v2/manage/ai-keystore`: the entries the caller may see, with `can_share`, `groups` and `limits` / a new entry (`201`) `{name, value, is_secret, description, scope, every_workflow, groups, allowed_hosts}`; `GET`, `PUT` and `DELETE /api/v2/manage/ai-keystore/<id>`. *AI workflows manage* or server administrator; a shared entry (`scope` `shared`, with `every_workflow` and `groups`) is a server administrator's (`403` for anybody else), an entry the caller may not see answers `404`, a name taken `409`. A secret's `value` is never in a reply (`null`, with `value_set`); a `PUT` without a value keeps it, and `name` and `scope` stay as made | [AI Workflows](AI-Workflows#the-keystore) |
| AI workflows: sharing | The reply of `PUT /api/v2/manage/ai-workflows/<id>/sharing` carries `switched_off`: `true` when a change of owner switched off a workflow that reads the keystore. A `PUT .../<id>` by anybody but the owner that adds a `key()` reference, sends a request that reads one to another scheme or host, or stops it checking the receiver's certificate answers `403` (no workflow could read the keystore before) | [AI Workflows](AI-Workflows#the-keystore) |

## Added in IRIS-NG-v2.50.1

No migration. One new field; the row marked **Changed** lists what answers differently.

| Family | Notes | Page |
|---|---|---|
| AI suggestions | Every suggestion in the replies of `GET /api/v2/ai-suggestions`, `GET .../<id>` and `POST .../<id>/accept`, `.../dismiss` and `.../answer` carries `run_open`: `true` when the caller may open the run that made it (they build workflows and may open its workflow). **Changed:** for somebody who is not a server administrator, `status=test` and `status=review` leave out the dry runs of workflows they may not open (they may open their own, those open to every builder and those shared with one of their groups), and `GET .../<id>` and `POST .../<id>/answer` answer `404` for such a dry run | [AI Workflows](AI-Workflows#the-api) |

## Added in IRIS-NG-v2.50.0

One migration, `a6d3f9c2e7b5`. New routes and fields; the two rows marked **Changed** list what answers differently.

| Family | Notes | Page |
|---|---|---|
| AI workflows: runs | `GET /api/v2/manage/ai-workflows/runs?workflow_id=&status=&entity_type=&entity_id=&before=&limit=`: every run of the workflows the caller may open, newest first | [AI Workflows](AI-Workflows#runs) |
| AI workflows: sharing | `GET` / `PUT /api/v2/manage/ai-workflows/<id>/sharing {owner_id, builders, groups}` - `builders` is `none`, `view` or `edit`, `groups` at most 50 `{id, can_edit}`, `owner_id` a server administrator's to change, to an active user who builds workflows: the workflow's owner or a server administrator | [AI Workflows](AI-Workflows#who-may-do-what) |
| AI workflows: categories | `GET` / `POST .../categories {name}`, `PUT` / `DELETE .../categories/<id>`: any builder; `PUT .../<id>/category {category_id}` (`null` = uncategorised): the owner or a server administrator | [AI Workflows](AI-Workflows#categories) |
| AI workflows: the library | `GET .../library`, `GET .../library/<id>` (an entry's file, without HTTP secrets): any builder; `POST .../<id>/publish {name, description, category}` (`201`, or `200` when it replaces the workflow's entry): the owner or a server administrator; `DELETE .../library/<id>`: the entry's publisher or a server administrator | [AI Workflows](AI-Workflows#the-library) |
| AI workflows: fields and access | A workflow in a reply carries `owner_id`, `owner`, `builders_access`, `shares`, `category_id`, `published_id` and the caller's `access` (`view`, `edit` or `manage`); `GET /api/v2/manage/ai-workflows` also carries `categories`. **Changed:** for somebody who is not a server administrator, a workflow they may not open is left out of the lists and answers `404`, and a change their level does not allow - an owner-only field (`is_enabled`, `category_id`, `runs_per_hour`, `tokens_per_run`, `dedup_minutes`, `skip_while_active`), switching, deleting, publishing or sharing - answers `403` naming it | [AI Workflows](AI-Workflows#the-api) |
| AI suggestions | `status` takes several values separated by commas, and `review` (the open ones and, for somebody who builds workflows, the dry runs); new filters `about` (`case` or `alert`), `workflow_id`, `severity` and `mine=1`; the list's reply carries `manager`; `GET .../<id>` answers a dry run's suggestion to somebody who builds workflows and can open what it is about and cites; `POST .../<id>/accept {edits, skip}` - `skip`, the places of the actions to leave out (0 = the first; at least one left), each `skipped` in the results and in the `ai_suggestion.accepted` webhook body. **Changed:** `status=test` answers `403` to anybody who does not build workflows (`400` before), and a wrong `about`, `workflow_id`, `severity` or `mine` answers `400` | [AI Workflows](AI-Workflows#the-api) |

## Added in IRIS-NG-v2.49.0

One migration, `f2c7a9e4b6d1`. New routes and fields only: every existing call answers as before.

| Family | Notes | Page |
|---|---|---|
| AI workflows | `GET` / `POST /api/v2/manage/ai-workflows`, `GET` / `PUT` / `DELETE .../<id>`, `PUT .../<id>/switch {is_enabled}`, `GET .../<id>/versions`, `GET .../<id>/versions/<n>`, `POST .../<id>/versions/<n>/restore`, `POST .../<id>/test {entity_type, entity_id, allow_http, allow_notify}`, `GET .../<id>/runs`, `GET .../runs/<run>`, `POST .../runs/<run>/cancel`, `POST .../check {graph, workflow_id}` (the graph's problems, nothing saved), `GET .../vocab`, `GET .../templates`, `GET .../targets`, `GET .../users`, `GET` / `PUT .../settings {enabled, daily_tokens}`: *AI workflows manage* or server administrator (`PUT .../settings` server administrators only) | [AI Workflows](AI-Workflows#the-api) |
| AI workflows by hand | `GET /api/v2/ai-workflows/manual?entity_type=&entity_id=` (the workflows that run by hand there), `POST /api/v2/ai-workflows/<id>/run {entity_type, entity_id}`: anybody who can open the case or alert | [AI Workflows](AI-Workflows#starting-a-run) |
| AI suggestions | `GET /api/v2/ai-suggestions?entity_type=&entity_id=&status=&kind=&before=&limit=`, `GET .../count?entity_type=&entity_id=`, `GET .../<id>`, `POST .../<id>/accept {edits}`, `POST .../<id>/dismiss {reason}`, `POST .../<id>/answer {answer}`: anybody signed in, each seeing the suggestions of the cases and alerts they can open; a suggestion decided already answers `409` | [AI Workflows](AI-Workflows#the-api) |
| Case header | `GET /api/v2/cases/<id>/header` gains `suggestions_open` (the open suggestions and questions the caller sees on the case; `null` when they could not be counted) and `ai_workflows_active` | [Case Header](Case-Header#suggestions) |
| Conditions | `gt`, `gte`, `lt` and `lte` compare numbers, in cluster rules, investigation flows, webhook conditions and AI workflows | [Webhooks](Webhooks#conditions) |
| Permissions | A new name in a group's `group_permissions`: `ai_workflows_manage` (`0x8000000`). The Administrators group gets it at the next start; no other group until granted | [AI Workflows](AI-Workflows#before-you-start) |
| Webhooks | Five events in a new group, AI workflows: `ai_suggestion.created`, `ai_suggestion.accepted`, `ai_suggestion.dismissed`, `ai_suggestion.answered`, `ai_workflow_run.failed`; 161 in all | [Webhooks](Webhooks#events) |

## Added in IRIS-NG-v2.48.0

No migration. Every existing call answers as before, apart from the refusals below.

| Family | Notes | Page |
|---|---|---|
| Case header | `GET /api/v2/cases/<id>/header` gains `status_id` and `outcome_name` (the case's outcome), `outcomes` (the six as `{id, name}`), `can_edit` (full access to the case), `my_tasks` (`{count, tasks}`: the caller's tasks on the case that are not Done or Canceled, the first 10 as `{id, title}`) and `war_rooms` (`{total, hidden, rooms}`: every room the case is attached to counted, the rooms the caller can open listed as `{id, name, status, severity, archived}`) | [Case Header](Case-Header#the-api) |
| Case header | `GET /api/v2/cases/<id>/linked-alerts`: read access to the case and the `alerts_read` permission (`403` without it) - `{total, shown_max, visible, hidden, alerts, can_unlink}`, the newest 20 linked alerts of customers the caller can open as `{alert_id, title, source, status, severity, created}`; `can_unlink` = full access to the case and `alerts_write` | [Case Header](Case-Header#the-api) |
| Search | `GET /search/quick?q=&case_id=`: the top bar's Search box, under `search_across_cases` (legacy envelope). `q` 2 to 200 characters; `case_id` (optional) one case number. `data` = `{q, case_id, per_kind, kinds}`, `kinds` the eight kinds in a fixed order, each `{kind, label, rows, more, failed}` with at most 5 rows of `{id, title, sub, case_id, case_name, href}`; `failed` = that kind ran out of its time. Each call writes an activity line | [Search](Search#the-api) |
| Cases | A case update (`PUT /api/v2/cases/<id>`, `POST /manage/cases/update/<id>`, the GraphQL case update) refuses a `status_id` (the outcome) that is not one of the six: `400` with a message. Before, any number was stored | [Case Header](Case-Header#outcome) |
| Access | Now `403` where it was accepted: `PUT /api/v2/cases/<case>/tasks/<task>` with read-only access to the case; `POST /alerts/merge/<id>`, `POST /alerts/unmerge/<id>` and `POST /alerts/batch/merge` without full access to the target case (`POST /api/v2/alert-clusters/<id>/escalate` with `"mode": "merge"` answers `400`, as for its other refusals); and any route that needs full access, for a user whose only access to the case is read-only access to its customer | [Security](Security#security-review-history) |

## Added in IRIS-NG-v2.47.0

No migration. Every existing call answers as before, apart from the refusals below.

| Family | Notes | Page |
|---|---|---|
| Search | `POST /search` takes an optional `case_ids`: a list of case numbers, at most 200 (duplicates dropped), that narrows the search to those cases; absent, `null` or `[]` searches every case. A `case_ids` that is not such a list answers `400` with a message, and so does, from an API key, a body that is not a JSON object; no search is logged then. A narrowed search's activity line names its cases | [Search](Search#the-api) |
| Search | `GET /search/cases?q=`: the cases the Search page's picker offers, under the same permission (`search_across_cases`; legacy envelope) - at most 100 rows of `case_id`, `name`, `customer_name` and `closed`. `q` matches a case's name, SOC ID or customer (`%` and `_` are plain characters there) or its number (`30` or `#30`); that case comes first, then open cases before closed ones, newest first | [Search](Search#the-api) |

## Added in IRIS-NG-v2.46.0

One migration, `d5b9e3f7a1c4`. Every existing call answers as before, apart from `POST /dim/hooks/call` below.

| Family | Notes | Page |
|---|---|---|
| Webhooks | `/api/v2/manage/webhooks` and the routes under it: webhooks, their deliveries and *Resend*, the preview, *Send test*, *Import* and *Switch over* from the IrisWebHooks module; server administrators only | [Webhooks](Webhooks#api) |
| Server settings | `instance_url`, IRIS's own address, read and set through `GET` / `PUT /api/v2/manage/webhooks/settings` and Server settings → General | [Webhooks](Webhooks#before-you-start-iriss-address) |
| `POST /dim/hooks/call` | An IOC or an asset is taken only when it belongs to the request's case (`?cid=`) or to an alert the caller can open, and an alert only when the caller can open it (`alerts_read` and access to its customer); any other item is reported as `Object ID <n> not found` in a `400` reply, beside the items that were queued. A `module_name` of `webhook:<id>` sends the items to that webhook's menu entry | [Webhooks](Webhooks#item-menus) |
| Module hooks | `on_postload_global_task_delete` carries the deleted task's id (it carried the request's body) | [Architecture](Architecture#module-hooks-fired) |

## Added in IRIS-NG-v2.45.0

No migration. Every existing call answers as before, apart from the 404s below.

| Family | Notes | Page |
|---|---|---|
| Case details payloads | `total_minutes`, the minutes logged on the case (0 when none), read-only: module hook bodies, `GET /case/meta?cid=`, the case lists, the JSON export and a report template's data (`case.total_minutes`) | [Analyst Time Tracking](Analyst-Time-Tracking#logged-time-in-webhooks) |
| Module hooks | `on_postload_case_time_update` fires when a time entry is added, changed or deleted; its data is the case | [Analyst Time Tracking](Analyst-Time-Tracking#logged-time-in-webhooks) |
| Time entries | `PUT` / `DELETE` on an entry that does not exist, and `POST` on a case that does not exist, answer `404` (before: `500`) | [Time tracking](#time-tracking) |

## Changed in IRIS-NG-v2.44.3

No migration. Nine calls answer differently - the three escalations among them - and one route is gone. Every other
call answers as before.

| Family | Notes | Page |
|---|---|---|
| Escalation | `POST /alerts/escalate/<id>`, `POST /alerts/batch/escalate` and `POST /api/v2/alert-clusters/<id>/escalate`: `case_tags`, `iocs_import_list` and `assets_import_list` may be left out (`case_tags` may also be a list); a `case_template_id` that names no template answers `400` *Invalid case template ID* before anything changes (before: the case was made, then the call failed; an id that is not a number answered the database's error text); a batch holding an alert of a customer the caller cannot reach changes nothing (before: the alerts ahead of it were left *Merged*); an alert's status changes only once its case exists. The case takes the customer's sector tags when it has none, the CERT-XLM tag of its classification and the missing-sector activity line, and the case template's classification when the alert has none | [Alerts](Alerts#escalating-to-a-case) |
| Working timeline | `GET /api/v2/cases/<id>/working-timeline/events`: `offset` and `order` (`asc`, the default, or `desc`; by event date, then id) are read, and the reply adds `total` (the count of the filtered list), `offset` and `order`; a `limit` below 1 reads as 500 | [Dual Timeline](Dual-Timeline#reviewing-events) |
| EZ Tools import | `POST /api/v2/cases/<id>/working-timeline/import/eztools`: the date window is applied before the 25,000-event cap (before: after the file's first 25,000 rows); the reply adds `truncated`, `cap` and `rows_read` | [Dual Timeline](Dual-Timeline#ez-tools--kape-csv-11-sub-formats) |
| Team suggestions | `GET /api/v2/cases/<id>/team/suggest`: inactive and service accounts are left out; each suggestion adds `has_access` (whether that person can open the case); a `max` that is not a number reads as 5 (before: it answered `500`), and `max` is kept from 1 to 20 | [Analyst Skills and Teams](Analyst-Skills-and-Teams#suggest-greedy-set-cover) |
| Report templates | `POST /manage/templates/add`: a `.doc` file is refused - *File is invalid: a report template must be a .docx, .md or .html file* (before: stored). `GET /case/report/generate-investigation/<id>` and `GET /case/report/generate-activities/<id>` answer `400` for a `.doc` template uploaded before: *This report template is a .doc file, which IRIS-NG cannot fill: re-save it as .docx in Word and upload it again (Manage > Templates).* (before: *Report error Unknown report format.*) | [Troubleshooting](Troubleshooting#a-doc-report-template-says-to-re-save-it-as-docx) |
| Server updates | `GET /manage/server/check-updates/modal` is gone (`404`); the daily release check and `GET /api/v2/updates/latest` stay | - |

## Changed in IRIS-NG-v2.44.2

No migration. Two STIX exports redact entity names and report it in three new headers, and eight calls answer
differently. Every other call answers as before.

| Family | Notes | Page |
|---|---|---|
| Correlation STIX | `GET /api/v2/correlation/clusters/<id>/stix`: the campaign name and description taken from the cluster's stored narrative are redacted as `POST .../misp-push` redacts them - the IrisMISPCluster module's `misp_cluster_redact_enabled` (on when unset) and `misp_cluster_redact_terms`, over every client name and the names of the cluster's cases, a match becoming `[redacted]`; indicator values are never changed (before: sent as stored). New response headers: `X-IRIS-Redaction` (`on` \| `off`), `X-IRIS-Redactions` (how many texts were changed) and, when some remain, `X-IRIS-Possible-Unredacted` (the names that look like an organisation's and were left, a percent-encoded JSON list of at most 20) | [IOC Correlation](IOC-Correlation#stix-21-export) |
| War-room STIX | `GET /api/v2/war-rooms/<id>/stix`: the room's name and export description are redacted the same way, over the names of the room's attached cases; the same three headers | [War Rooms](War-Rooms#correlation-in-the-room) |
| Cluster narrative | `POST /api/v2/correlation/cluster-narrative`: each case's name, customer, dates, classification, severity and tags are read by the server; the body's `case_meta` is still required and no longer read (the payload took the details from it, and the classification, severity and tags were always empty). They are part of the stored narrative's input: a narrative stored before 2.44.2 is not reused, and the call makes a new one (`409` `manual_edit_present` for one corrected by hand, as before) | [Troubleshooting](Troubleshooting#a-cluster-narrative-is-made-again-at-the-next-analyze-cluster-after-iris-ng-v2442) |
| Timeline filter | `GET /case/timeline/advanced-filter?cid=<id>`: `ioc_id` in `q` keeps the events linked to any of its IOCs, as `ioc` does by value (before: no event was left out, and each event's `iocs` listed only the named ones); `asset_id` and `ioc_id` no longer narrow an event's `assets` / `iocs` lists. An id that is not a number answers `400` *Invalid asset id* / *Invalid IOC id* (before: `500`) | - |
| Assets CSV import | `POST /case/assets/upload?cid=<id>`: a row naming an asset the case already holds (the same name in any letter case, and the same type), or one an earlier row of the file named, is skipped and listed in the message - *<name> (<type>) already exists in this case for row N* - after *Data is imported but we got errors with the following rows:* (before: added). A row missing columns no longer shifts the numbers of the rows after it | - |
| Datastore | `POST /datastore/file/add/<id>?cid=<id>` and `POST /datastore/file/update/<id>?cid=<id>` with `file_is_evidence`: the evidence is registered in the request's case when the same file is evidence in another case (before: skipped, silently) | - |
| Groups | `POST /manage/groups/delete/<id>`: each member's effective case access is recomputed at once (before: kept what the group gave until *Refresh access*) | - |
| Customers | `GET /manage/customers/<id>/cases`: `average_case_duration` is the average, in days, over the closed cases that carry both dates, to one decimal (before: with no open case, the sum of their durations) | - |
| Users | `POST /manage/users/delete/<id>`: a delete the database refuses answers *Cannot delete user ID <id>: cases, events or other records still refer to it. Keep the account deactivated instead.*, any other failure *Cannot delete user ID <id>: the deletion failed (see the server log)* (before: *Cannot delete active user*); the activity line says the same | - |

## Changed in IRIS-NG-v2.44.1

No migration. The Pinecone API key is write-only, and six calls answer differently. Every other call answers as
before.

| Family | Notes | Page |
|---|---|---|
| Server settings | `POST /manage/settings/update`'s reply carries `pinecone_api_key_set` (`true` when a key is stored) instead of `pinecone_api_key`, and the Settings page no longer writes the key into its field. An update with `pinecone_api_key` empty, null or `********` keeps the stored key (before: stored as sent); a key is replaced, not removed - turn RAG grounding off to stop using Pinecone. A changed key no longer reaches the activity log | [Troubleshooting](Troubleshooting#a-pinecone-api-key-saved-before-iris-ng-v2441-is-in-the-activity-log) |
| Search | `POST /search` with `search_type` `ioc` also returns IOCs with no TLP (an API client writes none unless it sends `ioc_tlp_id`), their `tlp_name` and `tlp_bscolor` null; they were in no result | - |
| War-room polls | A poll carries `mine`: whether the viewer - a user or a guest - started it. Closing a poll stays its creator's or a lead's | [War Rooms](War-Rooms#the-stream) |
| War-room tasks | `POST /api/v2/war-rooms/<id>/room-tasks` and `PUT /api/v2/war-rooms/<id>/room-tasks/<task_id>` answer `400` *Invalid assignee (not a member of this room)* for an `assignee_id` who is not a member of the room; any active user was accepted, and notified. `assignee_guest_id` still takes an active guest of the room only. An update keeps the task's current assignee even when they are no longer in the room | [Troubleshooting](Troubleshooting#invalid-assignee-not-a-member-of-this-room-after-iris-ng-v2441) |
| Drives | `PUT /api/v2/dashboard/inventory/drives/<id>`: `case_id` null clears the drive's case and its `date_assigned` (before: ignored); a different case sets the status `in_use` and `date_assigned` unless the request changes the status (before: only when it sent no status); a `case_id` that names no case answers `400` *Invalid case ID* (before: `400` with the database's text). A body without `case_id` keeps the drive's case | [Evidence Inventory](Evidence-Inventory#editing-a-drive) |
| Working timeline | `POST /api/v2/cases/<cid>/working-timeline/events/<eid>/promote` for a row imported from a master-timeline CSV: the event's `event_source` is the row's `event_source` (before: `master-csv`), and no host asset is made of it - rows staged before 2.44.1 included | [Dual Timeline](Dual-Timeline#master-timeline-csv--working-timeline) |

## Changed in IRIS-NG-v2.44.0

No migration. Deleting a case or an alert deletes what it holds, in one transaction. Every other call answers as
before.

| Family | Notes | Page |
|---|---|---|
| Deleting a case | `DELETE /api/v2/cases/<id>` and `POST /manage/cases/delete/<id>` delete the case's IOCs and assets, each with its links and comments, except an IOC or an asset an alert holds, which goes back to that alert (its `case_id` cleared); every comment written in the case goes too. Before, once any alert held an asset, every asset of the case was kept with its `case_id` cleared, and a case with a comment answered `400` (*Cannot delete the case*). A delete that fails changes nothing; the case's datastore files leave the disk once it has committed | [Troubleshooting](Troubleshooting#deleting-a-case-fails-with-violates-foreign-key-constraint-ioc_comments_comment_ioc_id_fkey) |
| Deleting an alert | `POST /alerts/delete/<id>` and `POST /alerts/batch/delete` delete, with the alerts, their IOCs and assets that no case and no other alert holds, with their links, comments and MISP attribute links. Before, the single delete kept them, in no case and no alert, and the batch delete kept the IOCs and deleted an asset in no case that another alert still held. `POST /alerts/delete/<id>` answers `400` as before when the delete fails, and changes nothing now | [Troubleshooting](Troubleshooting#an-alerts-iocs-and-assets-are-deleted-with-it-after-iris-ng-v2440) |

## Changed in IRIS-NG-v2.43.3

No migration. A case id that names no case is an error, and three legacy routes answer where they failed. Every
other call answers as before.

| Family | Notes | Page |
|---|---|---|
| A case that does not exist | A legacy route that takes a case, given `?cid=` or a JSON body's `cid` that names no case - a deleted case, an id never used - answers `404` with `{"status": "error", "message": "Invalid case ID"}`. Before, an administrator's session was answered from the default case, and a write landed there (`POST /case/tasks/add?cid=<id>` naming a deleted case added the task to the default case). A user without access to the id still gets `403`, and so does an administrator's API key; a request that names no case still uses the session's current case, then the default case; a page still redirects | [Troubleshooting](Troubleshooting#invalid-case-id-on-a-page-left-open-on-a-deleted-case-after-iris-ng-v2433) |
| Timeline lists | `GET /case/timeline/events/list?cid=<id>` and `GET /case/timeline/advanced-filter?cid=<id>` answer every event, a missing date as `null` (`event_date` and `event_date_wtz`; the advanced filter's `event_added` too); one event without a date answered `500` for the whole case | - |
| Modules | `POST /manage/modules/remove/<id>` for an id that names no module answers `400` *Invalid module ID*, as `POST /manage/modules/enable/<id>` does; it answered `200` *Deleted* | - |
| Datastore | `POST /datastore/file/add/<id>?cid=<id>` saves a file's row once the file is stored: no file, or a file without a name, answers `400` (a file without a name answered `500`) and leaves no row, and a store that fails leaves none either. A store that fails in `POST /datastore/file/update/<id>?cid=<id>` leaves the file's details as they were | - |

## Changed in IRIS-NG-v2.43.2

No migration. Requests that answered `500` give the reply of a missing object, and the alert lists' `like`
conditions work on every column. Every other call answers as before.

| Family | Notes | Page |
|---|---|---|
| A number too large for its column | A value PostgreSQL cannot store in its column - past 2,147,483,647 on an integer column, past 9,223,372,036,854,775,807 on a bigint one - in the path, in `?cid=` or in a JSON body answers `404`, as an id that names nothing does: an empty `404` under `/api/v2/`, `404` with `{"status": "error", "message": "Resource not found"}` on the other JSON routes, the 404 page for a page. It answered `500`; a note's creation, update and revisions (list, read, delete), a saved filter's read, update and delete (`/filters/...`), `POST /manage/customers/update/<id>` and `POST /manage/modules/remove/<id>` answered `400` with the database's error message, which quoted the SQL statement. A route that answers such a value with a message of its own keeps it (`/api/v2/alert-queue`'s custom conditions: `400`); any other database error answers as before | - |
| An id that names nothing | These answer `400` with a message where they answered `500`: `GET /case/details/<id>` and `GET /manage/cases/details/<id>` (*Unknown case*), `GET /global/tasks/update/<id>/modal` (*Invalid global task ID*), `GET /manage/access-control/recompute-effective-user-ac/<id>` and `GET /manage/access-control/reset-mfa/<id>` (*User with id N is not found*; refused before anything is recomputed), `GET /manage/customers/<id>` (*Invalid Customer ID N*), `GET /manage/modules/export-config/<id>`, `GET /manage/modules/update/<id>/modal` and `POST /manage/modules/import-config/<id>` (*Module ID N not found*), `GET /manage/modules/get-parameter/<name>` and `POST /manage/modules/set-parameter/<name>` for a module or a parameter that does not exist (*Invalid parameter*). A global task whose last editor is not recorded opens, the editor shown as *unknown* | - |
| Custom conditions | `custom_conditions` (`/alerts/filter`, `/api/v2/alerts`, `/api/v2/alert-queue`): `like` on a column that does not hold text - an id, a date, JSON, `owner.id` - compares the column's text (`alert_id like 12` matches 12, 112 and 120); it answered `400` (*Filtering error*; the queue: *The custom conditions cannot be applied to these values.*). The other operators still refuse a value the column cannot hold | [Alerts](Alerts#the-filter-panel) |
| Dates | A 10- or 13-character date written with words, such as `05 March 2026`, is read as a date: `creation_start_date`, `creation_end_date`, `source_start_date` and `source_end_date` of `/alerts/filter` and `/api/v2/alerts` (`/alerts/filter` answered `400`, *invalid literal for int()*), `startDate` / `endDate` in the `q` of `GET /case/timeline/advanced-filter` (the date was ignored) and `POST /case/timeline/events/convert-date` `{"date_value"}` (it answered `500`). Only digits are read as a Unix timestamp; a text no format matches, such as `1 Jan 2026`, reads as no date (`convert-date`: `400` *Unable to find a matching date format*) | - |
| List order | `GET /manage/cases/list` by open date, then case id; `GET /manage/users/list` and `GET /manage/users/restricted/list` by user id; a group's case access (`GET /manage/groups/<id>`) and a user's (`GET /manage/users/<id>`) by case id. They came in the table's order, which changes as rows are updated | - |

## Added in IRIS-NG-v2.43.0

Migration `c3f8a1d6e9b2` (the tables `case_graph_node` and `case_graph_view`; `case_graph_relation` gains
`source_node_id` and `target_node_id`). Every existing call answers as before.

| Family | Notes | Page |
|---|---|---|
| Free nodes | A relation end may be `{"kind": "node", "id": <id>}` besides an asset or an IOC. `POST /api/v2/cases/<cid>/graph/nodes` `{kind, label, note}` (full access; 201), `GET` / `PUT` / `DELETE .../graph/nodes/<nid>` (read access to read, full access to change; deleting one deletes its relations); 409 `duplicate_node`. In `GET .../graph` the objects include the free nodes (`kind: "node"`, `node_kind`) and the reply gains `node_kinds`; `GET /api/v2/manage/graph-relations/vocab` gains `node_kinds` and `node_label_max`. | [Knowledge Map](Knowledge-Map#free-nodes) |
| Saved views | `GET` / `POST .../graph/views`, `GET` / `PUT` / `DELETE .../graph/views/<vid>` (read access; 403 `not_yours`, 403 `default_needs_full_access`, 409 `duplicate_view`). `GET .../graph` gains `views` and `default_view`. | [Knowledge Map](Knowledge-Map#saved-views) |
| Changed since | A stored relation and a free node carry a `stamp`; a `PUT` with `expect` in its body, or a `DELETE` with `?expect=`, answers 409 `changed` (with the current `stamp`) when it changed since. | [Knowledge Map](Knowledge-Map#undo-and-redo) |
| The undo of a delete | A `DELETE` of a relation or a free node with `?restore=true` answers `{restore: <a signed snapshot>}`; `POST .../graph/restore` `{restore}` (full access) brings it back as new rows within 12 hours (400 `bad_restore`, 409 `restore_expired`). | [Knowledge Map](Knowledge-Map#undo-and-redo) |
| Insights | `GET .../graph/gaps` (read access); `POST .../graph/ai/suggestions` (full access; 202 and a `task_id` to poll at `GET /api/v2/ai/jobs/<task_id>`, `?sync=true` inline). | [Knowledge Map](Knowledge-Map#insights) |
| Case export | The `.iris-case` payload gains `graph_nodes`, and a relation's end may name a free node (by its kind and label); an older import ignores them. | [Case Export / Import](Case-Export-Import) |

## Added in IRIS-NG-v2.41.1

Migration `e9c4b2a7d5f1` (the table `case_graph_relation_event`: a stored relation's supporting timeline events).
Every existing call answers as before.

| Family | Notes | Page |
|---|---|---|
| Supporting events | `POST /api/v2/cases/<cid>/graph/relations` and `PUT .../relations/<id>` take `events`, the case's timeline event ids (at most 100; on `PUT` it replaces them, `[]` clears them); an event of another case answers 404 `event_not_in_case`. `GET .../graph/events?q=` (read access): `{events: [{id, title, date, tz, category}], truncated}` - the events whose title holds every word, or `#<id>`, newest first, at most 25. | [Knowledge Map](Knowledge-Map#supporting-events) |
| The graph payload | `GET /api/v2/cases/<cid>/graph`: a stored relation gains `events` (a count), `event_ids`, `first_seen` and `last_seen`; an object `last_seen`, `events` and `event_ids`; a *Seen together* pair `first_seen` and `last_seen`; the reply an `events` map (id -> `title`, `date`, `tz`, `category`) and more `limits`. A materialised pair is sent as its stored relation. | [Knowledge Map](Knowledge-Map#api) |
| Materialise | `POST .../graph/relations/materialise` `{source, target, note}` (full access): 201 with the stored *Seen together* relation and its events; 404 `not_derived` when the timeline draws no such pair, 409 `duplicate`. | [Knowledge Map](Knowledge-Map#materialise) |
| Tags | `POST .../graph/tags` `{objects: ["asset:<id>", "ioc:<id>", ...], tag}` (full access; at most 500 objects, a tag of at most 64 characters with no comma): `{tag, changed, unchanged}`. | [Knowledge Map](Knowledge-Map#selection) |
| Paste indicators | `POST .../graph/paste-indicators` (full access): with `text` and `dry_run: true`, the indicators found and what each would become, nothing written; with `items: [{value, type_id}]`, `tlp_id`, `relation_type` and `direction`, the IOCs created and related and each item's result. | [Knowledge Map](Knowledge-Map#paste-indicators) |
| Case export | Each `graph_relations` entry gains `events` (positions in the export's timeline); an import restores them, and imports a *Seen together* relation too. | [Case Export / Import](Case-Export-Import) |

## Added in IRIS-NG-v2.41.0

Migration `a4d8e2f6c9b1` (the tables `graph_relation_type`, with the fifteen built-in types, and `case_graph_relation`). `GET /case/graph/getdata` is unchanged.

| Family | Notes | Page |
|---|---|---|
| The case graph | `GET /api/v2/cases/<cid>/graph[?layers=events,evidence,notes,alerts,cases,vulnerabilities]` (read access): every asset and IOC (`objects`), the relations (`kind` `stored`, `link` or `derived`), the layers asked for, the relation types and `can_edit`. `GET .../graph/stix`: a STIX 2.1 bundle of the GREEN and CLEAR IOCs and the accepted relations between them, with `X-IRIS-TLP-Withheld` and `X-IRIS-Relations-Withheld`. | [Knowledge Map](Knowledge-Map#api) |
| Relations | `POST /api/v2/cases/<cid>/graph/relations` `{type, source: {kind, id}, target: {kind, id}, note, status, origin, confidence}`, `GET` / `PUT` (`type`, `note`, `status`, `confidence`, `swap`) / `DELETE .../relations/<id>` (full access to change). Refusals carry `data.code`: `not_in_case`, `same_object`, `derived_type`, `unknown_type`, `duplicate`, `undirected`. | [Knowledge Map](Knowledge-Map#relations) |
| Relation types | `GET /api/v2/manage/graph-relations` (every user; `?counts=true` adds `in_use_count` for those who manage them), `GET .../vocab`, `POST`, `PUT` / `DELETE .../<id>`, `POST .../reorder {ids}` (`graph_relations_manage` or Server administrator). | [Knowledge Map](Knowledge-Map#relation-types) |
| Permissions | A new name in a group's `group_permissions`: `graph_relations_manage` (`0x4000000`). The Administrators group gets it at the next start; no other group until granted. | [Security](Security#secure-by-default) |
| Case export | The `.iris-case` payload gains `graph_relations` (ends by an IOC's value and an asset's name, the type by its name); an import recreates them, an older one ignores the list. | [Case Export / Import](Case-Export-Import) |

## Added in IRIS-NG-v2.40.0

Migration `c7f2e9a4d1b3` (the tables `ai_prompt` and `ai_prompt_version`). Every AI feature's system prompt can be
customized; with none customized every surface sends what it sent before.

| Family | Notes | Page |
|---|---|---|
| AI prompts | `GET /manage/ai-prompts/list` (every feature with its prompts' state), `GET /manage/ai-prompts/prompt/<key>` (the shipped default, the text in use, the reply keys, the newest 50 versions), `GET .../versions/<version_id>` (a version's text), `POST .../save` `{content, accept_missing}`, `POST .../revert`, `POST .../versions/<version_id>/restore` `{accept_missing}`. The legacy envelope, `csrf_token` in the JSON body; `ai_prompts_manage` or server administrator. An unknown key, or a version of another prompt, answers 404; an empty or over-long text, a revert of the shipped prompt or a restore of a revert answers 400, its `code` naming which. | [AI Features](AI-Features#custom-prompts) |
| The reply-format check | A text that no longer mentions a key or marker the surface reads from the reply answers **409** with `code: missing_reply_format` and `missing: [...]`; sent again with `accept_missing: true` it is saved and its version records the list. | [AI Features](AI-Features#custom-prompts) |
| Permissions | A new name in a group's `group_permissions`: `ai_prompts_manage` (`0x2000000`). The Administrators group gets it at the next start; no other group until granted. | [Security](Security#secure-by-default) |
| Prompt ids | A stored or returned `prompt_id` (AI artifacts, the executive summary's audit steps, the mail triage) ends in `+custom.<sha8>` when a customized prompt produced it. | [AI Features](AI-Features#custom-prompts) |

## Changed in IRIS-NG-v2.39.1

Migration `e6c2a9f4b8d3`. A lead chooses, per war-room guest, the Stream topics the guest reads and whether the guest reads the attached cases; a poll belongs to the topic it was started in. Every existing guest keeps all topics and the shared cases.

| Family | Notes | Page |
|---|---|---|
| Guest access | New `PUT /api/v2/war-rooms/<id>/guests/<guest_id>/access` `{topic_scope: all \| listed, topics: [names], case_access: shared \| room}` (a lead; a part left out stays as it is; `listed` without a topic, a name that is no topic of the room, a bad value or nothing to change is a 400). `POST /api/v2/war-rooms/<id>/guests` takes the same three fields (all topics and the shared cases when left out). | [Guest Portal](Guest-Portal#what-a-guest-reads) |
| Guest payloads | A guest carries `topic_scope`, `topics` (`null` for all) and `case_access` in the room (`GET /api/v2/war-rooms/<id>`'s `guests`, for members), in the lead's `GET .../guests` and in the guest's own `viewer_guest` - never in another guest's view of the room. | [Guest Portal](Guest-Portal#what-a-guest-reads) |
| A guest limited to some topics | The stream, `GET .../topics`, `.../threads`, `.../stream/index`, `.../files/<id>`, the plain `GET .../messages`, the datastore's Stream folder and a decision's `chat_message_id` leave the other topics out; a message, thread, file or topic of theirs asked for by id answers 404, a reply, pin or vote 400. Posting to one of them is a 400 (`You cannot post in #<topic>`); posting to a new topic adds it to the guest's topics. | [War Rooms](War-Rooms#the-stream) |
| A room-only guest | `GET .../cases` and the room's `cases` are empty; `.../timeline`, `.../tasks` and `.../notes` carry no case content (`case_notes: []`) and a case note asked for by id is a 400; the stream has no case activity and no line naming an attached case; `GET .../board` carries no case card and `cases_shared: false` (`true` for everyone else). | [Guest Portal](Guest-Portal#what-a-guest-reads) |
| Polls | `POST .../polls` takes `topic` (`main` when left out) and a poll carries it in the stream; a stream read with `?topics=` keeps the polls of those topics and the older ones without a topic. A vote on a poll of an archived topic is a 400. | [War Rooms](War-Rooms#the-stream) |
| Messages | The reply to `POST .../messages` carries `not_notified`: the handles of the @mentioned guests (a team's included) who got no email because they do not read the message's topic. | [War Rooms](War-Rooms#the-stream) |

## Changed in IRIS-NG-v2.39.0

Migration `d8a3f5c1e7b2`. Group permissions of their own for the newer features, and war-room roles carried by teams and guests (GitHub issue #196). `server_administrator` still passes every check below; a `*_write` permission also reads.

| Family | Notes | Page |
|---|---|---|
| Permissions | Thirteen new names in a group's `group_permissions` (`0x1000` - `0x1000000`): `war_rooms_create`, `war_rooms_read_all`, `mail_rules_read`, `mail_rules_write`, `clustering_rules_read`, `clustering_rules_write`, `investigation_flows_read`, `investigation_flows_write`, `vulnerabilities_delete`, `customer_assets_manage`, `asset_flags_manage`, `tutorials_manage`, `banners_manage`. A route without its permission answers 403 | [Security](Security#secure-by-default) |
| War rooms | `POST /api/v2/war-rooms` and `POST /api/v2/war-rooms/promote-cluster` need `war_rooms_create`. With `war_rooms_read_all`, `GET /api/v2/war-rooms` lists every room (`can_manage` false where the caller is no lead) and a room the caller is not in opens as for an observer, `reads_only: true`; any other method there is a 403 | [War Rooms](War-Rooms#membership-roles-statuses) |
| Room roles | A member row carries `role` (their own), `team_role` (the highest role their teams carry), `team_role_from` (those teams' names) and `effective_role` (the one they act with; also the room's `my_role`). A team carries `role`; `PUT /api/v2/war-rooms/<id>/teams/<team_id>/role` `{role: lead \| responder \| observer \| null}` (a lead). A team that carries a role refuses a change of its members or guests, or its deletion, from anyone but a lead (400) | [War Rooms](War-Rooms#membership-roles-statuses) |
| Guests | A guest carries `role` (`observer` or `responder`) and `effective_role` (raised by a team, never above responder). `POST /api/v2/war-rooms/<id>/guests` takes `role` (responder when left out; anything else is a 400); `PUT /api/v2/war-rooms/<id>/guests/<guest_id>/role` `{role}` (a lead). An observer guest's change is a 400 (Insufficient room role) | [Guest Portal](Guest-Portal#what-a-guest-is) |
| Feature routes | Mail rules, the ingest log and Poll now (`mail_rules_*`; the IMAP / SMTP test stays a server administrator's), clustering rules and backfill (`clustering_rules_*`), investigation flows, test and deploy (`investigation_flows_*`), vulnerability merge and delete (`vulnerabilities_delete`; the catalogue vocab's `can_merge`), the registry's delete, import and scan (`customer_assets_manage`), asset-flag management and `?counts=true` (`asset_flags_manage`; the vocab's `can_manage`), `/api/v2/manage/tutorials*` (`tutorials_manage`), `/manage/banners/*` (`banners_manage`) | [Security](Security#secure-by-default) |

## Changed in IRIS-NG-v2.38.1

No migration. A room member's `/decision` message enters the decision register as it is posted (GitHub issue #208):

| Family | Notes | Page |
|---|---|---|
| War-room messages | `POST /api/v2/war-rooms/<rid>/messages` with `kind` `decision` from a responder or lead (not a guest) also creates a **proposed** decision linked to the message (its `chat_message_id`): the first line the title, cut on a word at 256 characters, the whole message the `rationale` when it says more. The reply gains `decision` = `{decision_id, ref, status}`, or `decision_note` when the register refuses it (an administrator who is not a member of the room: the message is posted either way). Stream items of `kind` `decision` gain `decision` (`null` when the message is not in the register: a guest's, or one posted before 2.38.1). `GET …/decisions/chat-candidates` no longer offers a member's new messages, and `POST …/decisions` naming such a message as `chat_message_id` answers 409 | [War Rooms](War-Rooms#decisions) |

## Changed in IRIS-NG-v2.21.0

No migration. The graphs move to vis-network 10, which shows a tooltip as text:

| Family | Notes | Page |
|---|---|---|
| Graph tooltips | In `GET /case/graph/getdata` and `GET /alerts/similarities/<alert_id>`, a node's or an edge's `title` is the stored text with `\n` line breaks (escaped HTML with `<br>` from `IRIS-NG-v2.16.2` to 2.20.0, as before 2.16.2); an alert graph's icon object has no `weight`. The visual timeline's replies are unchanged | [Knowledge Map](Knowledge-Map#api) |

## Changed in IRIS-NG-v2.17.0

No migration. marshmallow 4 under every schema; replies and refusals are unchanged except:

| Family | Notes | Page |
|---|---|---|
| Date input | A date-time field (an alert's times, an evidence's acquisition, start and end dates, a task's or a note's dates, among 33) takes a date alone (`2026-11-24`, read as midnight), a date and an hour (`2026-11-24T10`), the basic format (`20261124T100000`) and an ISO week date (`2026-W48-2`); a case's `open_date` / `close_date` take `20261124` and `2026-W48-2`. Each was a 400 before. A timeline event's `event_date` / `event_date_wtz` are unchanged | [Troubleshooting](Troubleshooting#a-date-sent-without-a-time-is-now-stored-as-midnight) |

## Added in IRIS-NG-v2.13.0

Migration `e4b9c2a7f5d1`, additive. No new permission. A browser `POST` carries `csrf_token` in the body, as everywhere.
`<ref>` is `builtin-<key>` or `team-<id>`.

| Family | Notes | Page |
|---|---|---|
| Tutorials (any signed-in user) | `GET /api/v2/tutorials` → `{tutorials, admin}`: the published tutorials meant for the caller, each with `ref`, `title`, `summary`, `duration`, `audience`, `steps` (a count) and the caller's `status` (`completed`, `completed_at`, `running`, `paused_step`). `POST …/<ref>/start` (from the first step) and `POST …/<ref>/resume` (where it was stopped) → the run; starting one stops any other. `GET /api/v2/tutorials/run` → `{run}` (`null` when none runs). `POST …/run/step` `{run, step, vars}`, `POST …/run/minimize` `{run, minimized}`, `POST …/run/stop` `{run}`, `POST …/run/finish` `{run}` (on the last step) and `POST …/run/cleanup` `{run, kind}` (deletes the case, war room, catalogue entry or - since `IRIS-NG-v2.52.0` - AI workflow the run captured, only one the caller created after the run started and may delete, else **403**; a case also needs `standard_user` since `IRIS-NG-v2.16.10`, an AI workflow *AI workflows manage* or server administrator and its owner or a server administrator as the caller). A run carries `run`, an id that changes on every start and continue: a report naming another is a **409**. A tutorial that is hidden, unpublished or meant for administrators is a **404** to whoever may not run it | [Tutorials](Tutorials) |
| Tutorials (server administrators) | `GET` / `POST /api/v2/manage/tutorials` (`{content, published}` → **201**, a team tutorial); `GET …/vocab`; `POST …/validate` `{content}` → `{valid, issues, content}`; `POST …/try` `{content}` → a preview run, never completed; `POST …/import` `{file}` (the file's JSON text) → **201**, a draft; `GET …/<ref>`; `POST …/<ref>/save` `{content, published}` (for a built-in, this server's version of it); `POST …/<ref>/delete` (for a built-in, back to the shipped version); `GET …/<ref>/export` (the file). A problem is a **400** listing every issue in `data.issues` | [Tutorials](Tutorials#settings--tutorials) |

## Changed in IRIS-NG-v2.12.1

No migration.

| Family | Notes | Page |
|---|---|---|
| Vulnerability tags | `POST /api/v2/manage/vulnerabilities` and `PUT …/<id>` take `tags` as comma-separated text or a list (a list element holding a comma is split). Commas and line breaks separate tags; a `\|` belongs to the tag (it separated tags before). A tag runs up to 512 characters (64 before) and an entry holds at most 30; more is a 400. Each tag of a saved entry joins the server's tag list, the one `GET /manage/tags/suggest` completes from, as case-object tags do | [Vulnerabilities](Vulnerabilities#the-catalogue) |
| Custom dashboards | `GET /api/v2/custom-dashboards/<key>/data`, `POST /api/v2/custom-dashboards/preview` and the dashboard pages leave out the cases of the IrisInitialClient customer, what those cases hold and its alerts; `GET /api/v2/custom-dashboards/schema` and a dashboard's filter bar no longer offer that customer or its cases. Since `IRIS-NG-v2.16.10` an alerts widget answers `ok: false` with the error *Needs the alerts-read permission.* to a viewer without alerts read (`…/data`, `…/preview`), and `…/schema` carries `unavailable_sources` (`["alerts"]` for that viewer, else `[]`) | [Custom Dashboards](Custom-Dashboards#sharing-and-access) |

## Added in IRIS-NG-v2.12.0

Migration `b7e2c9f4a1d6`, additive. A browser `POST` carries `csrf_token` in the body, as everywhere.

| Family | Notes | Page |
|---|---|---|
| War-room rows | Every room object gains `closed_at` (when it was closed), `archived`, `archived_at`, `archived_by_name`, `category_id` and `category_name`. **`archived_at` changed meaning**: it was the close time and is now the archive time; read `closed_at` for the close time. `GET /api/v2/war-rooms` lists archived rooms too (`archived: true`) unless `?archived=0` (leave them out) or `?archived=1` (only them), and each row carries `can_manage`. `POST /api/v2/war-rooms` takes an optional `category_id` | [War Rooms](War-Rooms#categories-and-archive) |
| Archive and categories | `POST /api/v2/war-rooms/<id>/archive` and `DELETE …/archive` (a lead; archiving an archived room, or restoring one that is not, is a 400) → the room; `PUT …/<id>/category` `{category_id}` (a lead; `null` un-files the room; the key is required) → the room. `GET /api/v2/war-rooms/categories` → `{categories, viewer_id, is_admin}`, each `{id, name, created_by, created_by_name}`; `POST` `{name}` and `PUT …/categories/<cid>` `{name}` (any signed-in user; 1 to 64 characters; a name already taken in any letter case is a **409**; 200 categories at most); `DELETE …/categories/<cid>` (its creator or a server administrator, else **403**; its rooms become uncategorised). Guests reach none of these | [War Rooms](War-Rooms#categories-and-archive) |
| War-room datastore | `GET /api/v2/war-rooms/<id>/datastore` → `{folders, root_count, stream_count, can, closed, limits}` (each folder `{id, name, parent_id, file_count, can_delete, …}`; `can` = `write`, `lead`, `copy_to_case`). `GET …/datastore/files?folder=<id \| root \| stream>&q=` (`q` searches the names, descriptions and tags of every folder; `stream` lists the Stream attachments; 500 files at most); `POST …/datastore/files` (multipart `file`, one or more, 20 at most, 100 MB each; `folder_id`, `description`, `tags`) → `{files, errors}` (a file refused while others are saved is listed in `errors`; when none is saved the first refusal is the answer, **413** for a file over the limit); `GET` / `PUT` `{filename, description, tags}` / `DELETE …/files/<fid>`; `GET …/files/<fid>/content` (a download; `?inline=1` shows a picture recognised by its first bytes; `nosniff`, a `sandbox` Content-Security-Policy, `Cache-Control: private, no-store`); `POST …/files/<fid>/replace` (multipart `file`), `POST …/files/<fid>/move` `{folder_id}` (`null` or `root` = the top level); `POST …/files/<fid>/copy-to-case` and `POST …/datastore/stream/<fid>/copy-to-case` `{case_id}` → `{case_id, file_id, filename, folder}` (a case attached to the room, with full access to it, else **403**; a guest gets 403). Folders: `POST …/datastore/folders` `{name, parent_id}`, `PUT …/folders/<id>` `{name}`, `POST …/folders/<id>/move` `{parent_id}`, `DELETE …/folders/<id>` → `{deleted, moved_folders, moved_files}` (what it held moves up). Observers read; responders, leads and guests write; deleting is for the creator or a lead (else **403**); a folder name taken in its parent is a **409**; a closed room's datastore refuses every change | [War Rooms](War-Rooms#datastore) |
| Case graph | `GET /case/graph/getdata?cid=` adds `vulnerability` nodes (`id` `v<entry id>`, `shape` `ellipse`, `severity`) with `direct` edges to the assets they are open on, and asset nodes with `only_with: "vulnerability"` for affected assets on no timeline event | [Knowledge Map](Knowledge-Map#the-vulnerabilities-layer) |

## Added in IRIS-NG-v2.11.0

Migrations `b2d7f4a9c1e6` and `d4c8e1f7a3b9`. Both are additive and existing clients keep working
unchanged; `GET /alerts/filter` and `GET /overview/filter` answer as before. A browser `POST` carries
`csrf_token` in the body, as everywhere.

| Family | Notes | Page |
|---|---|---|
| Alert queue (read-only) | `GET /api/v2/alert-queue` takes `q` (the search language), `order_by`, `sort`, `page`, `per_page`, `group=0` and the Filter panel's `/alerts/filter` field names; `GET …/board` adds `board` = `severity` or `status`; `GET …/clusters/<id>/alerts` adds `offset` and `limit`; `GET …/alerts/<id>`; `GET …/state`. All need alerts read and apply the customer rule. A bad search is a 400 with its position in `data.query_error`, and an alert you cannot see is a 404. Changes go through the existing `/alerts/*` routes | [Alerts](Alerts) |
| Case queue (read-only) | `GET /api/v2/case-queue`, `GET …/state`, `GET …/cases/<id>` (404 for a missing case and for one you cannot open). Saved filters are the existing `/filters` routes with type `cases` | [Case Queue](Case-Queue) |
| Custom dashboards | `GET` / `POST /api/v2/custom-dashboards`; `GET …/schema`, `GET …/presets`; `POST …/validate`, `POST …/preview`; `GET` / `PUT` / `DELETE …/<key>`; `POST …/<key>/clone`; `GET …/<key>/data`. A shared dashboard is read-only to everyone but its owner and server administrators | [Custom Dashboards](Custom-Dashboards) |

`/dashboard` is a page, not an API route, and now redirects to Home.

## Added in IRIS-NG-v2.10.0

Migrations `58207f87c9e2`, `b6d1e4f8a2c7`, `c5e9a2f7d4b8`, `e1d7b4a9c3f6` and `f3b8d6a1c9e4`. All
additive; existing clients keep working unchanged, except that a war room's `…/stream` no longer
carries thread replies (they come with their thread). A browser `POST` carries `csrf_token` in
the body, as everywhere.

| Family | Notes | Page |
|---|---|---|
| Vulnerability catalogue | `GET /api/v2/manage/vulnerabilities` → `{total, data, case, current_page, last_page, next_page}`; filters `search`, `severity` and `kind` (comma lists), `vendor`, `product`, `kev` and `private` (`true` \| `false`), `affected=true` (an open finding the caller can see), `case_id` (only entries recorded on that case's assets, each row gaining `case_counts`; a case the caller cannot open is a 404, like one that does not exist), `order_by`, `sort_dir`, `page`, `per_page` (at most 100). `POST` creates an entry (a private one gets its `IRIS-VULN-<year>-<n>` identifier from the server); `GET` / `PUT` `…/<id>`; `DELETE …/<id>` and `POST …/<id>/merge` `{target_id}` are for server administrators; `GET …/<id>/exposure`; `GET …/vocab` (every closed value list, `cve_lookup_enabled`, `can_merge`), `…/technologies` (vendor / product pairs), `…/cases` (the cases the Case filter offers), `…/lookup?identifier=` (by identifier or alias; 404 when none), `…/resolve?values=a,b` (vulnerability IOC values → entries) | [Vulnerabilities](Vulnerabilities) |
| cve.org | `GET /api/v2/manage/vulnerabilities/cve-lookup?identifier=CVE-…` → the fields read from the CVE record (nothing stored); `POST …/<id>/sync` `{force}` → the entry with `updated_fields` and `kept_fields`. A failure carries `data.reason`: `disabled` 409 (Server settings → System), `invalid` 400, `not_found` 404, `unavailable` 502 | [Vulnerabilities](Vulnerabilities#filling-an-entry-from-cveorg) |
| Findings | `GET` / `POST /api/v2/cases/<cid>/vulnerabilities` (read / full access; filters `asset_id`, `status` = `open` \| `fixed` \| `dismissed`, `vulnerability_id`, `search`; a `POST` names `asset_id` and either `vulnerability_id` or `quick: {identifier, title}`, which reuses the entry holding that identifier or alias or creates a public one), `GET` / `PUT` / `DELETE …/<fid>`, `GET …/<fid>/history`, `GET …/assets` (`{assets: {"<asset_id>": {findings, open, top_severity}}}`), `GET …/pickers` (the case's assets, events and IOCs), `GET …/decisions?asset_id=` (the approved war-room decisions a finding on that asset may cite - the asset-flag rule; 404 without an asset of the case). A case finding's `POST` / `PUT` take `decision_id` (one of those; `null` clears it; the decision already cited stays valid on a save) and its row carries `decision` `{decision_id, ref, title, status, room_id}`; a registry finding cites none (400). The same under `/api/v2/customer-assets/<id>/vulnerabilities` for registry entries (customer access) | [Vulnerabilities](Vulnerabilities#findings) |
| War-room tracking | `GET` / `POST /api/v2/war-rooms/<rid>/vulnerabilities` (members read, responders and leads write; `POST` `{vulnerability_id, note}`), `PATCH` / `DELETE …/<vid>`, `GET /api/v2/war-rooms/<rid>/scope/vulnerabilities` (the matrix over the attached cases the caller can open). A guest gets 403 | [Vulnerabilities](Vulnerabilities#in-war-rooms) |
| Asset flags | `GET /api/v2/manage/asset-flags` (any signed-in user; `?counts=true` adds how many assets carry each, `in_use_count` - since `IRIS-NG-v2.16.10` for server administrators only), `GET …/vocab` (colours, icons, kinds, presets, `can_manage`). Server administrators (anyone else 403): `POST` `{name, description, color, icon, kind: status \| done \| exception, requires_reason, requires_decision}` (409 with `existing_id` for a name already taken, ignoring case), `PUT` / `DELETE …/<flag_id>` (a delete removes the flag from every asset), `POST …/reorder` `{ids}` (every flag exactly once), `POST …/presets/<incident \| vulnerability>` (adds the flags whose name is free) | [Asset Flags](Asset-Flags#defining-the-flags) |
| Flags on an asset | `GET /api/v2/cases/<cid>/assets/<aid>/flags` (read access); `PUT …/flags/<flag_id>` `{reason, decision_id}` (full access) → `{flag, action, flags}` with `action` = `set` \| `updated` \| `null` (nothing changed); `DELETE …/flags/<flag_id>` `{reason}` (or `?reason=`); `GET …/flag-history`; `GET …/flag-decisions` (the approved decisions this asset's flags may cite). A missing reason, a missing decision or a decision that does not qualify is a 400. The Assets page's `/case/assets/filter` rows carry `flags` and `flag_changes` | [Asset Flags](Asset-Flags#flags-on-the-assets-page) |
| War-room decisions | `GET /api/v2/war-rooms/<rid>/decisions` (members and guests; `status` = `open` \| `overdue` \| `proposed` \| `approved` \| `rejected` \| `superseded` \| `implemented`, `case_id`, `q` over the D-number, title and owner) → `{decisions, counts, can_propose}` - `counts` per status chip (`all`, `open`, `overdue`, `implemented`, `proposed`, `approved`, `rejected`, `superseded`) under the case and search filters; each decision carries `ref` (`D-<n>`), `status`, `owner_*`, `target_at`, `approvers` (with `verdict`), `cases` / `assets` (`restricted` where the caller cannot open them), `whole_room`, `is_open`, `is_overdue`, `supersedes`, `superseded_by`, `cited_by_flags`, `cited_by_findings` and `can` (`edit`, `vote`, `set_status`, `implement`, `supersede`, `delete`); `GET …/<did>` adds `rationale`, `rationale_html` and the `trail`. `POST` (responders and leads) `{title, rationale, owner_id, target_at, approver_ids, case_ids, asset_ids, supersedes_id, chat_message_id, status}` - `status` is `proposed` (the default) or `approved`, which records a call already made: only without approvers (else 400) and by a lead or the owner (else 403); any other value is a 400; `PATCH …/<did>` (a lead, the owner or the proposer; `status` = `approved` \| `rejected` only on a proposed decision without approvers, by a lead or the owner); `POST …/<did>/vote` `{verdict: approved \| rejected}` (a named approver); `POST …/<did>/implemented` and `…/reopen` (a lead or the owner); `DELETE …/<did>` (a lead; 409 while an asset flag or a vulnerability finding cites it, `data` = `{cited_by, cited_by_flags, cited_by_findings}`); `GET …/chat-candidates` (`/decision` messages not registered yet; since `IRIS-NG-v2.16.10` a deleted one is left out, and refused as `chat_message_id` with 400), `GET …/assets?q=` (the assets *Applies to* offers). A guest reads; every write answers 403 | [War Rooms](War-Rooms#decisions) |
| War-room Board | `GET /api/v2/war-rooms/<rid>/board` (members and guests) → `{widgets, is_default, widget_types, can_edit, scope, data, notes, generated_at}`; `widget_types` give each type's `zone` (`tile` \| `panel`), default `column` and `wide`. `data` covers the attached cases the caller can open: `kpis` (`compromised`, `unflagged`, `decisions_open`, `decisions_overdue`, `decisions_due_24h`, `exceptions`, `tasks_open`, `tasks_in_progress`, `tasks_overdue`, `assets`, `done`), `flags` (`assets`, `done`, `exceptions`, `none`, `by_flag`), `vulnerabilities`, `attention` (at most 50, `attention_total` counts them all; each `{type, severity, label, case_id, asset_id, decision_id, task_id, finding_id, link, action}`, `severity` = `high` \| `medium` \| `low`), `cases` (an attached case the caller cannot open is `{case_id, accessible: false, case_name}`), `decisions` (with `due_soon`, `pending_approvers`, `awaiting_me`), `tasks`, `teams`, `case_count`, `cases_total`. A guest gets every attached case without links into the cases or finding lines, and `scope: false`; since `IRIS-NG-v2.16.10` a guest's case cards carry `customer_name`, `owner_name`, `tasks_open` and `tasks_in_progress` as `null`. `PUT …/board/widgets` `{widgets: [...] \| null}` (a lead; `null` restores the default; each widget `{id, type, column, title, options}`: the tiles `kpi_compromised`, `kpi_decisions`, `kpi_exceptions`, `kpi_tasks`, `flags`, `vuln_open`, `vuln_exploited`, `vuln_overdue`, `vuln_kev`, `vuln_assets` take no column; the panels `cases`, `decisions`, `attention`, `tasks` (options `team_ids`, `in_progress_only`) and `note` (`text`) take `main` or `side`; at most 40; refused on a closed room) | [War Rooms](War-Rooms#the-board) |
| War-room Stream | `GET /api/v2/war-rooms/<rid>/stream` (members and guests) → `{stream, next_cursor, topics}`, newest first; `kinds` (a comma list of `message`, `poll`, `priority`, `note`, `pin`, `decision`, `sitrep_published`, `case_attached`, `case_detached`, `case_activity`, `war_room_activity`, `task_assigned`, `task_completed`, `system`; an unknown kind is a 400), `before` (the previous page's `next_cursor`: items sharing a timestamp are never skipped or repeated), `limit` (50 by default, at most 300), `topics` (a comma list), `q` (searched on the server). Replies are not chat items: `GET …/messages/<mid>/thread` → `{root, replies, following}`, `GET …/threads`, `PUT …/messages/<mid>/thread-title` `{title}` (its author or a lead), `POST …/messages/<mid>/follow` `{following}`. `GET …/stream/vocab` (kinds, lanes and their default routes, activity families, case-activity types, limits), `GET …/stream/index` (the Decisions & Pins list). `GET` / `PUT /api/v2/war-rooms/stream-preferences` `{prefs}`: the caller's Activity settings, used in every room (a guest gets 403). Topics: `GET` / `POST …/topics` `{name}` (1 to 64 characters, no line break), `POST …/topics/<tid>/archive` and `…/restore` (a lead or the topic's creator; `# Main` stays). Messages: `PUT …/messages/<mid>` `{content}` (the author; marked edited), `DELETE …/messages/<mid>` (the author or a lead; hidden, kept in the database - since `IRIS-NG-v2.16.10` left out of `GET …/messages` and of everything the room reads, an activity line quoting it carries *Pinned a message* or *Unpinned a message* and no search matches it, and a file only deleted messages carry answers 404 at `GET …/files/<fid>` and 400 when attached again), `POST …/messages/<mid>/reactions` `{emoji}` (toggles the caller's reaction, observers included; 20 different emoji per message at most; since `IRIS-NG-v2.16.10` an archived topic answers 400 to it and to `thread-title`). Files: `POST …/files` (responders; multipart `file`, 25 MB at most) → the file and a `token` (`#[file:<id>\|<name>]`) to put in the message, ten per message at most; `GET …/files/<fid>` serves a PNG, JPEG, GIF or WebP picture inline (recognised by its first bytes; `?download=1` downloads it) and every other file as `application/octet-stream`, with `nosniff` and a `sandbox` Content-Security-Policy. Every change to the room's own objects is logged and returned as `war_room_activity` (and the task, case-link, note, pin, SitRep, priority and system kinds) with the actor | [War Rooms](War-Rooms#the-stream) |
| War-room Scope | Members read; guests get 403. A change needs a responder or lead of an open room and full access to each case it touches, and answers one result per asset (or per case, flag or target case) with `status` and `error`, plus `counts` per status. `GET /api/v2/war-rooms/<rid>/scope/assets` → `{assets, total, page, per_page, filters, summary, flags, cases, customers, identifiers, analysis_statuses, compromise_statuses, case_count, cases_restricted}` over the attached cases the caller can open; filters `q` (name, IP, domain, type, tags), `case_id`, `customer_id`, `compromised=1`, `flag` (a flag id \| `none`), `kind` (`status` \| `done` \| `exception`), `vulnerable` (`open` \| `exploited` \| `kev` \| `overdue` \| `none`), `vuln` (an identifier, any letter case), `sort` (`case` \| `name` \| `findings` \| `compromise` \| `updated`), `dir` (`asc` \| `desc`), `page`, `per_page` (at most 500); a malformed value is a 400. `POST …/scope/assets` `{asset, case_ids, flag_ids, reason, decision_id}` creates one asset in several attached cases; `POST …/scope/assets/flags` `{asset_ids, flag_ids, action: set \| remove, reason, decision_id}`; `…/assets/status` `{asset_ids, compromise, analysis_status_id}`; `…/assets/push` `{asset_ids, case_ids}`; `…/assets/vulnerability` `{asset_ids, vulnerability_id \| quick: {identifier, title}, …the finding's fields}` (at most 500 assets and 50 target cases). `GET` / `POST …/scope/iocs` (`POST` `{ioc: {ioc_value, ioc_type_id, ioc_tlp_id, …}, case_ids}`), `POST …/scope/iocs/push` `{ioc_ids, case_ids}`, `GET …/scope/iocs/export?format=txt \| csv \| stix` (`include_red=1` keeps TLP:RED in txt / CSV; STIX takes TLP:GREEN and CLEAR only; `X-IRIS-TLP-Withheld` counts what was left out; nothing left is a 400 with `data.total` / `data.withheld`). `GET …/scope/customers`, `…/scope/counts` (each sub-tab's count), `…/scope/vocab`. Staging: `GET` / `POST …/scope/staging` `{kind: asset \| ioc, payload, target_case_ids, note}` (500 per room at most), `PATCH` / `DELETE …/scope/staging/<sid>`, `POST …/scope/staging/<sid>/push` `{case_ids}` (`removed` is true, and the row goes, once every target case holds the object - since `IRIS-NG-v2.16.10` only when the caller can open every target case). Registry: `GET` / `POST …/scope/registry-assets` `{customer_asset_ids, case_id, note}` (100 at once at most; the listing counts the attachments of customers the caller cannot see), `PATCH` / `DELETE …/scope/registry-assets/<lid>`, `POST …/<lid>/push` `{case_ids}`. A copy that spans several customers (the cases it reads and writes, and a registry entry's own customer) is a **409** with `data` = `{code: cross_customer, customers: [names]}` until the body carries `confirm_cross_customer: true` | [War Rooms](War-Rooms#scope) |
| Notifications | New events `decision_approval_requested` (linking to `/war-rooms/<id>?pane=decisions&d=<decision id>`) and `war_room_thread_reply` (a reply in a thread the user follows, while still a room member; linking to `?pane=stream&thread=<root id>`; guest followers by email), both in-app by default, email off; the room's mention, chat-message, task and SitRep notifications now link to `?pane=stream`, `?pane=tasks` and `?pane=sitreps` (a room opens on its Board) | [Notifications](Notifications#the-event-catalog) |
| Settings → Server settings → System | `enable_cve_lookup` (boolean; `null` reads as on) in the settings payload and on `POST /manage/settings/update` | [Vulnerabilities](Vulnerabilities#filling-an-entry-from-cveorg) |

## Added in IRIS-NG-v2.9.0

All additive; existing clients keep working unchanged.

| Family | Notes | Page |
|---|---|---|
| Help values | `GET /api/v2/help/values/<source>` → `{"source", "values": [{"id", "name", "label", "description"}]}`: the rows of one lookup table as this server stores them — `severity` (ranked Unspecified → Critical), `alert_status`, `alert_resolution`, `case_state`, `task_status` (seeded order), `case_classification` (`label` = the expanded name), `ioc_type`, `asset_type`, `evidence_type` (by name). Any signed-in user; an unknown source is a 404 | [Help Icons](Help-Icons#what-a-chosen-value-means) |
| Help icons switch | `POST /user/help-tips/set/<true\|false>` (CSRF token in the body, legacy envelope) stores the caller's *Show help icons* choice | [Help Icons](Help-Icons#hiding-the-icons) |

## Added in IRIS-NG-v2.8.2

All additive; existing clients keep working unchanged.

| Family | Notes | Page |
|---|---|---|
| Working-timeline imports | `POST /api/v2/cases/<cid>/working-timeline/import/{hayabusa,eztools,master-csv}` accept a gzip-compressed multipart `file`, recognised by its first two bytes (the file name and content type are not consulted); a damaged or truncated gzip is a 400 whose message says so, an empty file a 400 *No CSV provided*. The master-csv import refuses more than 512 MB once decompressed (400). All three take optional `begin_time` / `end_time` (`HH:MM` or `HH:MM:SS`, UTC) beside `begin_date` / `end_date`: the start begins at that time, the end runs through the whole minute (or second) it names; a time without its date, a malformed time and a start after the end are 400s. A datetime sent in `begin_date` / `end_date` still counts as its date only. The Hayabusa reply gains `truncated_at`: the newest imported event (UTC, `Z`-suffixed) when the 25,000-event cap stopped the import, `null` otherwise | [Dual Timeline](Dual-Timeline#large-files) |

## Added in IRIS-NG-v2.8.0

All additive; `summary_status` is `draft` for every summary generated before this release.

| Family | Notes | Page |
|---|---|---|
| Executive summary verification | `GET /api/v2/cases/<id>/ai/summary` (and the result of a `POST …/ai/summary` job) carries `summary_status` (`draft` \| `verified` — draft while a review question is open), `summary_questions_open` and `verification` (`{run_id, pass_no, pass_kind: draft \| revise \| answers, verifier_status: verified \| verifier_failed \| verifier_unavailable \| disabled \| carried, previous_run_id}`; `null` on a pre-2.8.0 summary). `GET …/ai/summary/verification` (read access) → `{summary_status, questions_open, artifact_id, legacy, apply: {can_apply, reason}, run, claims, flags, steps, previous_pass, passes}`; `claims` carry `id`, `section`, `text`, `tier` (`confirmed` \| `suspected` \| `unverified` \| `third_party_reported`) and `source_refs` resolved to `{type, id, label, url}`; each flag carries `code`, `severity` (`high` \| `medium` \| `low`), `source` (`checks` \| `verifier` \| `pipeline`), `message`, `detail`, `claim_id` (null = the whole document), `question`, `options` (`[{id, action: rewrite \| retier \| drop \| keep \| other, label, text?, tier?}]`), `status` (`open` \| `answered`), `answer`, `answered_by`, `answered_at`; each step carries `step`, `provider`, `backend_id`, `backend_label`, `model`, `prompt_id`, `artifact_id`, `cached`, `outcome`, `error`, `usage`, `started_at`, `finished_at`. `null` lists mean no run yet, `[]` a run with none. `POST …/ai/summary/flags/<flag_id>/answer` `{option_id, text?}` (`text` required for `other`) → the answered flag; **404** `flag_not_found` for another case's question, **409** `flag_not_open` when already answered, **400** `bad_answer` for an unknown option or an empty `other`. `POST …/ai/summary/apply-answers` → `202 {task_id}` (job feature `case_summary_apply`); `?sync=true` returns the new artifact inline or **409** `apply_refused` while a question is unanswered or when every answer keeps the text. Full access for the POSTs; CSRF in the body from a browser session | [AI Features](AI-Features#executive-case-summary) |
| Case details payloads | `summary_status` and `summary_questions_open` beside `executive_summary` (module hook bodies, `GET /case/meta?cid=`); `draft` / `0` when the case has no summary or one made before 2.8.0 | [AI Features](AI-Features#executive-case-summary) |
| Settings → AI backends (administrators) | `ai_summary_verify` (boolean; `null` reads as on) in the settings payload and on `POST /manage/settings/update`; the per-feature override table accepts `case_summary_verifier` (the verifier and the review-question builder; `case_summary` stays the writer) | [AI Features](AI-Features#backend-configuration) |

Indicator values, host names, accounts, file names and hashes may now appear in the summary text
when a cited source carries them; `unverified` and `third_party_reported` claims carry an italic
marker (` *(unverified)*`, ` *(third-party reported)*`) that a consumer rendering the Markdown will
show.

## Added in IRIS-NG-v2.7.0

| Family | Notes | Page |
|---|---|---|
| AI backends (administrators) | Any number of backends, each an `ai_backend` row. `GET /manage/settings/ai/backends/list` → `{active_id, backends: [{id, label, provider, url, model, api_key_set, model_catalog, position, is_active}]}` (never a key). `POST …/backends/add` `{label, provider?, url?, model?, api_key?}` (label required and unique case-insensitively, provider `openai` \| `openai_api` \| `bedrock`; a clash or an unknown provider is a 400 *Data error*; the first backend added while none is active becomes active). `POST …/backends/update/<id>` with any subset of those fields (an `api_key` submitted empty or as `********` keeps the stored one). `POST …/backends/delete/<id>` → `{deleted, overrides_cleared: [feature keys]}`; the active backend is refused with a 400. `POST …/backends/<id>/catalog` `{region?, api_key?}` lists the Bedrock inference profiles (typed values win over the stored ones, never returned) and caches them on the row — replaces `POST /manage/settings/ai/bedrock/catalog`. The settings payload keeps only the pointers: `ai_backend_active_id` and `ai_feature_overrides` (values are backend ids; an id that does not exist is a 400 naming the field or feature, `''` and `null` mean "none" / "follow the active backend"). The retired slot keys (`ai_backend_url` / `_model` / `_provider` / `_label` / `_api_key_set` / `_model_catalog`, the whole `ai_backend_alt_*` set, `ai_backend_active_slot`) are gone from the payload; a submission naming them is ignored. Legacy envelope, session or API key, CSRF in the body for the POSTs | [AI Features](AI-Features#backend-configuration) |

## Added in IRIS-NG-v2.6.0

| Family | Notes | Page |
|---|---|---|
| AI backend provider `openai_api` (administrators) | `POST /manage/settings/update` accepts `openai_api` as a third value for `ai_backend_provider` / `ai_backend_alt_provider` (*OpenAI (api.openai.com)*: the slot's client sends `max_completion_tokens` instead of `max_tokens`). `openai` keeps its meaning (OpenAI-compatible); anything else stays a 400 *Data error*. No new endpoint, no payload change beyond the accepted value. Legacy envelope, session or API key | [AI Features](AI-Features#openai-apiopenaicom) |

## Added in IRIS-NG-v2.5.0

All additive; one behaviour change on the settings payload (the two AI API keys are no
longer returned).

| Family | Endpoints | Feature page |
|---|---|---|
| AI backend provider + Bedrock catalog (administrators) | **Replaced in `IRIS-NG-v2.7.0`** by the per-backend routes above (the slot keys are gone from the settings payload and `POST /manage/settings/ai/bedrock/catalog` is retired). On 2.5.0–2.6.0: `POST /manage/settings/update` accepts `ai_backend_provider` / `ai_backend_alt_provider` (`openai` \| `bedrock`; anything else is a 400 *Data error*; null reads as `openai`). The settings payload (`GET`/update reply) carries those two keys, `ai_backend_api_key_set` / `ai_backend_alt_api_key_set` booleans and the read-only `ai_backend_model_catalog` / `ai_backend_alt_model_catalog` lists, and **no longer carries `ai_backend_api_key` / `ai_backend_alt_api_key`**; submitting either key empty (or as `********`) keeps the stored value, non-empty replaces it. `POST /manage/settings/ai/bedrock/catalog` with `{slot: "primary"\|"alt", region, api_key?}` lists the slot's inference profiles (`api_key` in the body wins, else the stored key; never returned), caches them on the slot and replies `{count, application, catalog: [{id, name, type, model}]}` — `id` is the ARN for `APPLICATION` profiles and the profile id for `SYSTEM_DEFINED`. A Bedrock error is a 400 whose message starts *Bedrock listing failed* and quotes AWS; a missing `bedrock:ListInferenceProfiles` permission gets an explicit hint. Legacy envelope, session or API key | [AI Features](AI-Features#aws-bedrock) |
| War-room notes (#137) | `POST /api/v2/war-rooms/<id>/notes/room` accepts an optional `content` beside `title` / `folder_id` (the `/note` command sends both); `PUT …/notes/room/<note_id>` with `folder_id` moves a note (the Notes rail's *Move to…*). The room page opens `?note=<id>` on the Notes tab | [War Rooms](War-Rooms#tasks-timelines-notes) |

---

## Cases

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v2/cases/<cid>/export` | Export case as AES-256-GCM encrypted `.iris-case` (password in body) |
| `POST` | `/api/v2/cases/import` | Import encrypted `.iris-case` (multipart: `file` + `password`) |

**Graph and visual-timeline replies:** the `title` of every node and edge in
`GET /case/graph/getdata?cid=` is the stored text with `\n` for a line break (since `IRIS-NG-v2.21.0`;
escaped HTML with `<br>` from `IRIS-NG-v2.16.2` to 2.20.0). The `title`, `content` and `group` of every
item in `GET /case/timeline/visualize/data/by-asset?cid=` and `/by-category?cid=` are escaped HTML
(`&lt;`, `&amp;`, ...) with `<br>` for a line break (since `IRIS-NG-v2.16.2`; the visual timeline
reads them as HTML). A timeline item whose `event_color` is not a hex colour comes without `style`.
See [Knowledge Map](Knowledge-Map#api).

### Closing a case — the reviewer requirement is NOT enforced here

The interface refuses to close a case that has no reviewer assigned (see
[Case Lifecycle](Case-Lifecycle)). **The API does not.** Both of these still close a case
with `reviewer_id` unset, and that is deliberate, so existing automation keeps working:

| Method | Path | Notes |
|---|---|---|
| `POST` | `/manage/cases/close/<id>` | Closes directly |
| `PUT` | `/api/v2/cases/<id>` | Closes as a side effect when `state_id` changes to the *Closed* state |

Two consequences for API clients:

- **Do not treat "closed" as implying "reviewed".** A case closed by a script or an n8n
  workflow may have no reviewer at all, so a report that assumes otherwise will be wrong.
- Resolve the *Closed* state by **name** from the case-states list rather than hardcoding
  its ID — state IDs are assigned per deployment.

### AI surfaces (cases)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v2/cases/<cid>/ai/summary` | Executive case summary (async, returns 202 + task_id). A completed generation that stores a new summary fires `on_postload_case_update`; a cached result fires nothing *(since `IRIS-NG-v2.4.6`)*. Since `IRIS-NG-v2.8.0` the result carries `summary_status`, `summary_questions_open` and `verification` — see [Added in IRIS-NG-v2.8.0](#added-in-iris-ng-v280) |
| `POST` | `/api/v2/cases/<cid>/ai/ask` | Case-scoped chat (async, returns 202 + task_id). The result also carries `followups` (up to three suggested next questions) and `truncated` (since `IRIS-NG-v2.2.1`) |
| `POST` | `/api/v2/cases/<cid>/ai/timeline-analysis` | Running timeline narrative |
| `POST` | `/api/v2/cases/<cid>/ai/timeline/events/<eid>/analysis` | Per-event analysis drawer |
| `POST` | `/api/v2/cases/<cid>/ai/ioc-extraction` | Extract IOCs from note text. Each item carries `already_in_case` and, since `IRIS-NG-v2.3.0`, `existing_ioc_id` (the case's row for that value, `null` when it is not in the case) |
| `POST` | `/api/v2/cases/<cid>/ai/attack-suggestion` | MITRE ATT&CK + UKC suggestion |
| `POST` | `/api/v2/cases/<cid>/ai/tag-suggestion` | Tag suggestion (MISP taxonomies + galaxies). Body `{object_type, object_id}`; `object_type` is `ioc`, `asset`, `task`, `case`, `event` or, *(since `IRIS-NG-v2.3.0`)*, `note` — for a note the model may also return a tag already used in the case, flagged `kind: "case"` |
| `POST` | `/api/v2/cases/<cid>/ai/evidence-type-suggestion` | Evidence type suggestion |
| `GET` | `/api/v2/cases/<cid>/ai/task-suggestions` | Newest stored task-suggester run, assignees ranked live; **404** when it never ran (since `IRIS-NG-v2.2.1`) — see [AI Task Suggester](AI-Task-Suggester) |
| `POST` | `/api/v2/cases/<cid>/ai/task-suggestions` | Propose next tasks — `202 {task_id}`, poll the job for `result.suggestions`; `?sync=true` inline, `?force=true` bypasses the cache. Creates nothing (since `IRIS-NG-v2.2.1`) |
| `POST` | `/api/v2/cases/<cid>/ai/task-suggestions/accept` | Create tasks + `depends_on` links from accepted suggestions (body: `tasks: [{ref, title, description, assignee_id, depends_on}]`); per-item `created` / `failed` / `links_dropped` (since `IRIS-NG-v2.2.1`) |
| `PUT` | `/api/v2/cases/<cid>/ai/summary/edit` | Save an analyst correction to the summary (body: `content`). Fires `on_postload_case_update` when the displayed text changed *(since `IRIS-NG-v2.4.6`)* |
| `DELETE` | `/api/v2/cases/<cid>/ai/summary/edit` | Discard the correction, restore the AI original. Fires `on_postload_case_update` when that changes the displayed text *(since `IRIS-NG-v2.4.6`)* |
| `GET` | `/api/v2/cases/<cid>/ai/summary/verification` | Claims, review questions with their options, steps and passes behind the newest summary *(since `IRIS-NG-v2.8.0`)* |
| `POST` | `/api/v2/cases/<cid>/ai/summary/flags/<flag_id>/answer` | Answer one review question (body: `option_id`, `text`); **404** / **409** / **400** as above *(since `IRIS-NG-v2.8.0`)* |
| `POST` | `/api/v2/cases/<cid>/ai/summary/apply-answers` | Build the next pass from the answers (async, 202 + task_id; `?sync=true` inline; **409** `apply_refused`) *(since `IRIS-NG-v2.8.0`)* |

`POST .../ai/summary` returns **409** (`reason: manual_edit_present`) when the stored
summary has been manually edited; pass `?discard_edit=true` to regenerate anyway. See
[AI Features → Manual override](AI-Features#manual-override).

Since `IRIS-NG-v2.4.6` every **case details** payload — the body the webhooks module sends on a
case hook and `GET /case/meta?cid=<id>` — carries a read-only `executive_summary` key: the
Executive Case Summary as the card displays it (an analyst's correction over the model text),
`null` when the case never had one. Additive; existing clients are unaffected ([#138](https://github.com/zach115th/iris-ng/issues/138)). Since `IRIS-NG-v2.8.0` the same payloads carry `summary_status` and `summary_questions_open`, and since
`IRIS-NG-v2.45.0` `total_minutes`, the minutes logged on the case.

### Notifications

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/cases/<cid>/notifications` | Unread activity for this case, plus counts and watermark |
| `GET` | `/api/v2/cases/<cid>/notifications/count` | Badge number only |
| `POST` | `/api/v2/cases/<cid>/notifications/ack` | Move the read watermark (body: `up_to`) |

Scoped to the case in the URL and to the calling user. Read access is sufficient
to acknowledge. Pass `up_to` as the `latest_at` returned by the list call so
activity arriving mid-read is not swallowed; a malformed timestamp returns 400.
See [Case Notifications](Case-Notifications).

### AI job queue

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/ai/jobs/<task_id>` | Poll job status |
| `DELETE` | `/api/v2/ai/jobs/<task_id>` | Cancel queued job |
| `GET` | `/api/v2/ai/jobs` | List jobs (query: `case_id`, `state`) |

### Task linking

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/cases/<cid>/tasks/<tid>/links` | Get links for a task |
| `POST` | `/api/v2/cases/<cid>/tasks/<tid>/links` | Create a link (body: `target_task_id`, `link_type` = `blocks` \| `depends_on`, `direction` = `forward` \| `inverse`) |
| `DELETE` | `/api/v2/cases/<cid>/tasks/<tid>/links/<link_id>` | Remove a link |
| `GET` | `/api/v2/cases/<cid>/tasks/links` | Bulk — all links for a case (one round-trip) |

Link types: `blocks` / `depends_on`. Direction: `forward` or `inverse` (stored in canonical forward form; inverse views computed at read time).

### IOC ↔ Note provenance

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/cases/<cid>/iocs/<iid>/source-notes` | List notes linked to an IOC |
| `POST` | `/api/v2/cases/<cid>/iocs/<iid>/source-notes` | Link a note to an IOC (body `{note_id, source?}`; idempotent per pair). `source` is `ai_extractor` by default; the notes page writes `note_link` when it links mentions without an extraction (since `IRIS-NG-v2.3.0`) |

### IOC deduplication (since `IRIS-NG-v2.2.0`)

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v2/cases/<cid>/iocs/dedup/scan` | Exact groups + near candidates; read-only |
| `POST` | `/api/v2/cases/<cid>/iocs/dedup/auto-exact` | Fold every exact group onto its first entry (links transferred, fields unioned) |
| `POST` | `/api/v2/cases/<cid>/iocs/dedup/resolve` | Body `{"action": "keep"\|"merge", "keep_id", "delete_ids": [...]}` — both transfer links; `merge` also unions fields |
| `POST` | `/api/v2/cases/<cid>/iocs/dedup/ai-scan` | Advisory AI pass — `202 {task_id}`, poll `/api/v2/ai/jobs/<task_id>` for `result.pairs`; `?sync=true` inline |

Scan and AI pass need read access; auto-exact and resolve need full access. Details on
[IOC Deduplication](IOC-Deduplication).

### IOC creator field — behaviour change

An IOC's `user_id` used to be **reassigned to the caller on every update**. It is now left
alone, so it holds the creator, matching assets and timeline events. No request or
response shape changes.

Available from `IRIS-NG-v1.4.0`.

If you have a client, script or n8n workflow that reads this field as *last modified by*,
it will stop changing on edit — use the `created`/`ioc updated` entries in
`modification_history` for that instead. Rows written before the change still hold
whoever last edited them, so the value is not retroactively correct; see
[Object History](Object-History) for how the UI resolves a creator without it.

### Working timeline

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v2/cases/<cid>/working-timeline/import/hayabusa` | Import a Hayabusa CSV timeline (`levels` filter; 25,000-event cap) |
| `POST` | `/api/v2/cases/<cid>/working-timeline/import/eztools` | Import EZ Tools/KAPE CSV (window, then the 25,000-event cap; `truncated` / `cap` / `rows_read`) |
| `POST` | `/api/v2/cases/<cid>/working-timeline/import/master-csv` | Import master-timeline CSV |
| `GET` | `/api/v2/cases/<cid>/working-timeline/events` | List working events (`limit`, `offset`, `order=asc\|desc`; `total`) |
| `POST` | `/api/v2/cases/<cid>/working-timeline/events/<eid>/promote` | Promote to master timeline |
| `POST` | `/api/v2/cases/<cid>/working-timeline/events/<eid>/reject` | Reject event |
| `POST` | `/api/v2/cases/<cid>/working-timeline/events/<eid>/reset` | Reset to pending |
| `GET` | `/api/v2/cases/<cid>/working-timeline/events/<eid>/explain` | Cached AI explanation (404 when none) |
| `POST` | `/api/v2/cases/<cid>/working-timeline/events/<eid>/explain` | Generate the AI explanation (`?force=true` bypasses the cache) |
| `DELETE` | `/api/v2/cases/<cid>/working-timeline/events/<eid>` | Delete one working event (a promoted master event stays) |
| `DELETE` | `/api/v2/cases/<cid>/working-timeline/imports/<batch_id>` | Delete an import batch's pending events (`?force=true` also deletes reviewed ones; promoted master events stay) |

All import endpoints take a multipart `file` (since `IRIS-NG-v2.8.2` it may be
gzip-compressed) or a JSON body `{"csv": "<text>"}`, and optional `begin_date` / `end_date` (`YYYY-MM-DD`), plus `begin_time` /
`end_time` (`HH:MM`, UTC) since `IRIS-NG-v2.8.2` — see
[Dual Timeline → Date and time window](Dual-Timeline#date-and-time-window).

### Time tracking

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/cases/<cid>/time-entries` | List time entries for a case |
| `POST` | `/api/v2/cases/<cid>/time-entries` | Log time (body: `minutes`, a multiple of 15; optional `activity_date` (`YYYY-MM-DD`, today when left out), `task_id`, `note`) |
| `PUT` | `/api/v2/cases/<cid>/time-entries/<eid>` | Update your own entry (the same fields; the case must be open) |
| `DELETE` | `/api/v2/cases/<cid>/time-entries/<eid>` | Delete your own entry (the case must be open) |
| `GET` | `/api/v2/cases/time-nudge` | "You haven't logged time" nudge check |

Since `IRIS-NG-v2.45.0` the three writes fire the module hook `on_postload_case_time_update` - see
[Analyst Time Tracking](Analyst-Time-Tracking#logged-time-in-webhooks).

### Per-case team

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/cases/<cid>/team` | Get assigned analysts + lead |
| `PUT` | `/api/v2/cases/<cid>/team` | Set assigned analysts |
| `GET` | `/api/v2/cases/<cid>/team/skills` | Get required skills for the case |
| `PUT` | `/api/v2/cases/<cid>/team/skills` | Set required skills |
| `GET` | `/api/v2/cases/<cid>/team/suggest` | Greedy set-cover analyst suggestion (active people only; `has_access`) |
| `GET` | `/api/v2/cases/<cid>/team/skills/derive` | Auto-derive required skills from classification + tags |

---

## Alerts

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v2/alerts/<alert_id>/ai/case-template-suggestion` | Suggest case template for an alert |
| `POST` | `/alerts/add` | Creates an alert (alerts write; the customer must be one of yours). IOCs and assets come as `alert_iocs` / `alert_assets`. Since `IRIS-NG-v2.16.9` a body naming a related record - `customer`, `owner`, `severity`, `status`, `classification`, `resolution_status`, `iocs`, `assets`, `cases`, `comments` - is refused with `400` (such an object created the record): send the `*_id` fields |
| `POST` | `/alerts/update/<alert_id>` | Changes an alert's fields (alerts write; the alert's customer one of yours). Since `IRIS-NG-v2.16.9` an `alert_customer_id` must name a customer that exists (`400` *Customer #N not found*) and that you can access (`403`), the related-record keys above answer `400`, and an `alert_id` other than the URL's answers `400` |
| `POST` | `/alerts/batch/update` | `{"alert_ids": [...], "updates": {...}}` - the same rules for `updates`, checked once before any alert changes; `updates` take no `alert_id` |
| `GET` | `/alerts/filter`, `/api/v2/alerts`, `/api/v2/alert-queue` | Take `custom_conditions`, a JSON list of `{"field", "operator", "value"}`. Since `IRIS-NG-v2.16.9` a `cases.<field>` condition matches only cases you can read, and an `owner.<field>` condition other than `id`, `user`, `name` or `email` is skipped. Since `IRIS-NG-v2.43.2` `like` on a column that does not hold text (an id, a date, JSON) compares the column's text; it answered `400` |

**The Relationships graph** (since `IRIS-NG-v2.16.2`): `GET /alerts/similarities/<alert_id>` lists only
the cases the caller can open (read-only access is enough), with their edges; before, it listed every
case of the alert's customer that shared an asset or an IOC with the alert. Each node's `title` is
the stored text with `\n` for a line break (since `IRIS-NG-v2.21.0`; escaped HTML with `<br>` from
`IRIS-NG-v2.16.2` to 2.20.0), and an icon node carries no `icon.weight`.

---

## Correlation

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/correlation/report` | Full correlation report (query: `start_date`, `end_date`, `min_shared`) |
| `GET` | `/api/v2/correlation/ioc-context` | Cross-case context for a single IOC (query: `ioc_value`, `ioc_type_id`) |
| `POST` | `/api/v2/correlation/apply-campaign-tag` | Apply campaign tag to cluster cases + IOCs |
| `POST` | `/api/v2/correlation/cluster-narrative` | AI cluster narrative (body: `cluster`, `case_meta`, `force`, `discard_edit`). Returns **409** if manually edited |
| `PUT` | `/api/v2/correlation/cluster-narrative/edit` | Save an analyst correction (body: `cluster_id`, `case_ids`, `suggested_name`, `narrative`) |
| `DELETE` | `/api/v2/correlation/cluster-narrative/edit` | Discard the correction, restore the AI original |
| `GET` | `/api/v2/correlation/clusters/<id>/stix` | Download a STIX 2.1 bundle for the cluster (query: same `min_shared` / `start_date` / `end_date` as `/report`). Response is a file, not JSON |
| `POST` | `/api/v2/correlation/clusters/<id>/misp-push` | Publish a cluster to MISP as a campaign event (body: `min_shared`, `start_date`, `end_date`, `force`). Returns **409** if already published |

The three cluster-narrative routes answer only for a cluster whose cases the caller can all
open (read-only access is enough) and only under the `cluster_id` those cases give; anything
else is a **404** (since `IRIS-NG-v2.15.3`).

**Both outbound paths publish TLP:GREEN and TLP:CLEAR indicators only**, on a
most-restrictive-wins rule across the indicator's appearances, and an indicator with no TLP
set is treated as not cleared. Omissions are reported — `tlp_withheld_count` in the MISP
push body, `X-IRIS-TLP-Withheld` on the STIX download — so a partial result is
distinguishable from a complete one. The correlation *report* is not filtered by TLP; it is
scoped by case access instead. See
[IOC Correlation → TLP handling](IOC-Correlation#tlp-handling).

> **STIX export fixed in `IRIS-NG-v2.4.0`:** every release up to `IRIS-NG-v2.3.0`
> answers **500** on `GET /clusters/<id>/stix` for any cluster with at least one shared
> indicator that TLP withholds (RED, AMBER or unset) — an undefined name in the withheld
> branch. All-GREEN clusters export fine. The browser shows the download as "Site wasn't
> available".

> **Error status caveat, whole blueprint.** `response_api_error(message, data)` always
> returns **HTTP 400**; its second argument is a body field, not a status. Several handlers
> here pass `404`, `500` or `503` there, so those numbers appear in `data` while the status
> stays 400. The genuine **409** responses are built separately and are real. Branch on
> `message` and on 2xx-vs-not, not on the code you see in the source.

---

## Dashboard

### Metrics

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/dashboard/metrics` | Metrics summary (query: `start`, `end`, `ci_year`, `tag_year`) |
| `GET` | `/api/v2/dashboard/metrics/bar-data` | Multi-year grouped bar data (query: `section`, `years`) |

### Inventory (evidence drives)

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/dashboard/inventory/drives` | List drives |
| `POST` | `/api/v2/dashboard/inventory/drives` | Create drive |
| `PUT` | `/api/v2/dashboard/inventory/drives/<id>` | Update drive (sparse — only fields in body are touched) |
| `DELETE` | `/api/v2/dashboard/inventory/drives/<id>` | Delete drive |
| `POST` | `/api/v2/dashboard/inventory/drives/<id>/wipe` | Wipe drive (unlinks evidence, keeps rows) |
| `GET` | `/api/v2/dashboard/inventory/lookup` | Lookup drive by barcode (query: `barcode`) |

---

## Teams

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/teams/analyst-skills` | All active non-service-account users + their skill IDs (read-only) |

---

## MISP tags

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v2/misp-tags` | Search the bundled MISP taxonomy and galaxy catalog: `q` (free text; empty lists the first entries), `limit` (1–100, default 20), `kinds` (`taxonomy`, `galaxy` or both, comma-separated) → `{query, limit, kinds, total_in_catalog, matches}` |

---

## Auth / context

| Method | Path | Description |
|---|---|---|
| `GET` / `POST` | `/login` | The sign-in page and form (`username`, `password` and the page's `csrf_token`); scripts and n8n send an API key instead (`Authorization: Bearer <key>`, above) |
| `GET` | `/logout` | Ends the session |
| `GET` | `/user/whoami` | The caller's profile (legacy envelope) |
| `POST` | `/user/update` | Changes the caller's own password: `{"user_password": "..."}` (a browser adds `csrf_token`). Since `IRIS-NG-v2.16.5` a body naming any other field is refused (`400`); an administrator changes a user's name, login or email with `POST /manage/users/update/<id>` |
| `POST` | `/user/tasks/status/update` | Sets a case task's status - Home's task list uses it: `{"case_id": N, "task_id": N, "task_status_id": N}` with `?cid=` the same case. Since `IRIS-NG-v2.16.8` the caller needs full access to that case, otherwise `400` *Invalid case task ID … for case …* - the answer for an unknown task. The case page's `POST /case/tasks/status/update/<id>` has always needed full access |
| `GET` | `/context/search-cases?q=` | Cases the caller can open, for the case switcher (100 at most; legacy envelope) |
| `POST` | `/context/set` | Makes `ctx` (a case id) the session's current case; a case the caller cannot open is a 404 |

There is no `/api/v2/auth/` or `/api/v2/context/` route: sign-in and the case context stay on the legacy paths above.

**User replies** (since `IRIS-NG-v2.16.0`): `/user/whoami`, `POST /user/update` and the administrator's `/manage/users/...` routes that return a user (the filter, a user's details, add, update, deactivate / activate, API-key renewal) no longer return `mfa_secrets`, `webauthn_credentials` or `user_password`, nor `mfa_failed_attempts`, `mfa_locked_until` or `mfa_last_timestep`, and ignore the MFA fields when they are sent. A password is still set through `user_password`; MFA is set up only through `/auth/mfa-setup` and cleared with *Reset MFA* (`GET /manage/access-control/reset-mfa/<id>`).

---

## Legacy API (backwards-compatible, not recommended for new clients)

The legacy API is documented in the upstream [DFIR-IRIS API reference](https://docs.dfir-iris.org/operations/api/).
Key endpoints used by n8n workflows and the upstream documentation:

| Path | Notes |
|---|---|
| `GET /manage/cases/list` | Case list (used by n8n); ordered by open date, then case id *(since `IRIS-NG-v2.43.2`)* |
| `GET /case/export?cid=<id>` | Full case JSON export (LLM input) |
| `POST /case/summary/update?cid=<id>` | Update case summary (JSON body `{"case_description": "..."}`; returns the CRC32 of the stored text). Fires `on_postload_case_update` when the text changed *(since `IRIS-NG-v2.4.1`)*; an unchanged save fires nothing |
| `GET /case/timeline/advanced-filter?cid=<id>` | Master timeline list (feeds `current_timeline` in the UI) |
| `GET /case/timeline/events/flag/<id>?cid=<id>` | Toggle an event's flag, recorded in the event's history (legacy API only; a `GET`, so it carries no CSRF token; full access to the case) |
| `GET /manage/war-room-teams/list`, `POST …/add`, `…/update/<id>`, `…/delete/<id>`, `…/reorder` | Default war-room teams (administrators; since `IRIS-NG-v2.2.0`) — legacy envelope, no `/api/v2/` surface yet |
| `POST /case/notes/add?cid=<id>`, `POST /case/notes/update/<note_id>?cid=<id>`, `GET /case/notes/<note_id>?cid=<id>`, `GET /case/notes/search?search_input=…&cid=<id>`, `GET /case/notes/directories/filter?cid=<id>` | Case notes. *(since `IRIS-NG-v2.3.0`)*: the add/update bodies accept `note_tags` (a comma-separated string or a list; absent = unchanged, `""` = cleared), the note and search payloads carry `note_tags`, the search matches tags, and the directory tree lists `tags` per note |

**Note:** the `cid` parameter is always a **query-string parameter** in the legacy API,
not a body field. Putting it in the body silently fails ACL checks.

### Timeline event fields

Events carry `event_verdict`: `to_be_determined`, `true_positive` or `false_positive`.

| | |
|---|---|
| Omitted on create | defaults to `to_be_determined` — existing clients are unaffected |
| Unrecognised value | coerced to the default rather than rejected |
| Present but invalid type/shape | `400` from schema validation |

`event_in_summary` and `event_in_graph` still exist and still mean what they meant, but
they are now **derived** from the verdict — sending them alongside one has no effect, and
sending them without one leaves the event at its current verdict's values. Colour is
derived too, so `event_color` is likewise not settable independently.

Full behaviour, including what the verdict does and does not filter, is on
[Event Triage](Event-Triage).

**Creator fields.** `GET /case/timeline/advanced-filter` returns `user` (the creator's
login), `creator_name` (their display name, added in `IRIS-NG-v1.3.0`) and `event_added`
(when the event was logged, naive UTC). These describe the **creator**, not the last
editor — editing an event never reassigns them.
