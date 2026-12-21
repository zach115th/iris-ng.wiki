# Webhooks

Since `IRIS-NG-v2.46.0`, IRIS sends its events to other systems itself: **Settings → Integrations → Webhooks**
(`/manage/webhooks`). A webhook is an address IRIS calls when something happens - a message in a chat channel, a
comment on a ticket, the start of an automation in n8n - with a record of every delivery, retries and signing. Only
server administrators see and change webhooks.

The IrisWebHooks module (Settings → Modules) works as before. [Import](#moving-from-the-iriswebhooks-module) copies
its webhooks to this page and *Switch over* moves from one to the other. Use one of the two for a receiver, or it gets
every event twice.

## Before you start: IRIS's address

Set **IRIS's address** under Settings → Server settings → General, for example `https://iris.example.org`. A webhook
body's links (`url`, `case.url`, `war_room.url`, `iris.url`) are built from it, and they are `null` until it is set.
Notification emails carry full links once it is set (before `IRIS-NG-v2.46.0` they carried a path).

## The editor

| Tab | What you set |
|---|---|
| General | Name, description, how long to keep trying when the receiver does not answer (not at all, 1 hour, **24 hours** - the default -, 3 days), how long to wait for an answer (1 to 30 seconds, 15 by default) |
| Events | The events that send it, the conditions that narrow them, and the [item menus](#item-menus) it appears in |
| Request | Method (`POST`, `PUT`, `PATCH`, `GET`, `DELETE`), address, query values, headers, sign-in (none, basic, bearer), a [signing secret](#signing), the certificate check, the server settings' proxy |
| Body | The [IRIS event](#the-event-body) as JSON, a [template](#templates) of your own, or no body; *Start from* fills in a ready-made body for Slack, Microsoft Teams, Discord, Mattermost, a Jira comment or plain text |
| Deliveries | Every attempt with its request, reply and error, kept 30 days; *Resend* |

Beside the form, a **preview** shows the request this webhook would make, with what is in the editor now, saved or not.
It is built from the newest real object of the event's kind, or from an invented one when there is none; nothing is
sent and secrets are masked. **Send test** makes the request once, for real, and shows the reply: the body then
carries `"test": true`, the conditions are not asked, and a failed test does not count as an outage.

A webhook is created switched off; the list switches it on and off, duplicates and deletes it, and shows its last
delivery and what was delivered and failed in the last 24 hours.

## Events

161 events in all (156 before `IRIS-NG-v2.49.0`): the 56 that the module hooks fire, and 105 more for IRIS-NG's own features.

| Group | Events |
|---|---|
| Cases | `case.created`, `case.updated`, `case.deleted`, `case.time_updated` |
| Alerts | `alert.created`, `.updated`, `.deleted`, `.status_updated`, `.resolution_updated`, `.escalated`, `.merged`, `.unmerged`, `.commented`, `.comment_updated`, `.comment_deleted` |
| IOCs, notes, timeline events, evidence | `<object>.created`, `.updated`, `.deleted`, `.commented`, `.comment_updated`, `.comment_deleted` (`ioc`, `note`, `timeline_event`, `evidence`) |
| Assets | the six above for `asset`, and `asset.flag_set`, `asset.flag_cleared` ([Asset Flags](Asset-Flags)) |
| Tasks | the six above for `task`; `global_task.created`, `.updated`, `.deleted` |
| Reports | `report.created`, `activities_report.created` |
| Alert clusters | `alert_cluster.created`, `.updated`, `.escalated`, `.closed`, `.alert_added`, `.alert_removed`, `.commented` |
| Case files | `case_file.created`, `.updated`, `.moved`, `.deleted` |
| Vulnerabilities | `vulnerability.created`, `.updated`, `.deleted`; `vulnerability_finding.created`, `.updated`, `.deleted` |
| War rooms | 73 events: the room, its members, guests, teams, topics, pinned messages, notes, tasks, timelines, SitReps, attached cases, tracked vulnerabilities, files and chat messages |
| War-room decisions | `war_room_decision.proposed`, `.edited`, `.voted`, `.approved`, `.rejected`, `.implemented`, `.status_changed`, `.deleted` |
| AI workflows | `ai_suggestion.created`, `.accepted`, `.dismissed`, `.answered`; `ai_workflow_run.failed` (since `IRIS-NG-v2.49.0`, [AI Workflows](AI-Workflows)) |

The editor lists every event by name with its label. A few rules:

- **An event is sent after its change is saved, once per change.** A change that fails or is rolled back sends nothing.
- **One action can be two events:** escalating an alert also creates or changes a case. Deleting a case sends one event
  for the case, not one for everything in it.
- **The 105 new events are not module hooks**: modules do not receive them, and the IrisWebHooks module cannot send
  them.
- **Events added by a later release are never chosen for you**, even on a webhook that has every event of today.
- **The AI workflows' events never start an [AI workflow](AI-Workflows)**, and a test run's suggestions and failures send none.
- **`case.time_updated`** is the time entries' event, the hook `on_postload_case_time_update` ([Analyst Time
  Tracking](Analyst-Time-Tracking#logged-time-in-webhooks)).

### Conditions

*Only when* narrows the chosen events - only one customer, only high severity, only TLP green. Without conditions every
chosen event is sent. A condition reads a value of the [event body](#the-event-body) (`customer.name`, `severity`,
`tlp`, `actor.login`, `case.id`), or with `data.` a field of the object itself; the operators are `eq`, `not`, `in`,
`not_in`, `like`, `regex` and `exists`, and since `IRIS-NG-v2.49.0` `gt`, `gte`, `lt` and `lte`, which compare a number with the value (a text holding a number counts; anything else never matches); capitals do not matter to `eq` and `not`. The preview lists every value
and says whether the conditions hold.

**A receiver that writes back into IRIS** (an n8n flow updating the case it was told about) makes events of its own.
A condition on `actor.login` that leaves its account out stops the two from calling each other forever.

The events carry no TLP filter by default, as with the module: a condition on `tlp` keeps, for example, IOC events
to TLP GREEN and CLEAR.

### Item menus

A webhook can add an entry to the menus of cases, alerts, IOCs, assets, notes, timeline events, tasks, evidence and
global tasks, beside the modules' entries, so an analyst can send one item by hand. Since `IRIS-NG-v2.53.0` a
case's and its items' entries are in the [Run menus](AI-Workflows#run-menus) - the lightning bolt in the case
header, beside **Edit** on an asset, IOC, task or evidence item, in a note's toolbar -, while a timeline event's
stay in its dialog's menu. It goes out as the event `manual.<kind>` (`manual.ioc`, `manual.event` for a timeline
event) and shows in the log as sent by hand. The entry shows while the webhook is on; sending an item of a case
needs full access to the case, and conditions are not asked. *Menu text* names the entry (the webhook's name when
empty).

## The event body

With **Body → IRIS event** the body is the event as JSON. For an IOC created on a case:

```json
{
  "event": "ioc.created",
  "event_label": "IOC created",
  "action": "created",
  "object_type": "ioc",
  "object_id": 42,
  "object_name": "198.51.100.7",
  "timestamp": "2026-12-15T09:30:00Z",
  "title": "IOC created: 198.51.100.7",
  "summary": "Jane Doe created IOC 198.51.100.7 on case #12 - Example case",
  "url": "https://iris.example.org/case/ioc?cid=12&shared=42",
  "case": {"id": 12, "name": "#12 - Example case", "url": "https://iris.example.org/case?cid=12"},
  "customer": {"id": 3, "name": "Example Organisation"},
  "war_room": null,
  "severity": null,
  "tlp": "amber",
  "actor": {"id": 7, "login": "jane.doe", "name": "Jane Doe", "kind": "user"},
  "comment": null,
  "data": {"ioc_id": 42, "ioc_value": "198.51.100.7", "...": "..."},
  "iris": {"url": "https://iris.example.org", "version": "IRIS-NG-v2.46.2"},
  "test": false,
  "delivery_id": "6f1c2b9e-3d4a-4f8e-9b7a-2c5d8e1f0a37"
}
```

- **`data`** is the object as the module hooks describe it - the same fields, so a field path that worked with the
  module (`ioc_value`, `case_name`, `total_minutes`) reads the same value here.
- **`actor.kind`** is `user`, `service` (a service account), `guest` (a war-room guest, with no id or login) or `system`
  (IRIS itself, `"name": "IRIS"`).
- **`comment`** is `{id, text, author}` on a comment event; **`war_room`** is `{id, name, url}` on a war-room event.
- An object that cannot be read any more (a deleted one) still sends its event, with what is known of it.
- An event over 1 MiB goes out smaller, never not at all: its largest `data` fields are set to `null` and named in
  `data_left_out`.

### Templates

With **Body → Template** you write the text to send, with the event's values in double braces: `{{ title }}`,
`{{ case.name }}`, `{{ data.ioc_value }}`. A value that does not exist leaves nothing. Templates run in a Jinja sandbox:
`if`, `for` and filters work.

- **With a JSON content type the template is JSON**, and the values go inside its quotes: `"text": "{{ summary }}"`.
  IRIS puts each value in so that quotes and line breaks cannot break the document. To send a list, a number or an
  object as it is, write `{{ data.ioc_tags | tojson }}` without quotes.
- `summary_markdown`, `summary_slack` and `summary_html` are the summary with the object and the case linked, written
  for those formats; the ready-made bodies use them.
- The address's path (never its host), the query values and the headers take values too, so a Jira webhook can name
  the case's ticket in its path.
- **A template that gives broken JSON is never sent**: the delivery fails and the log says what is wrong.

## The request

Every request carries `User-Agent: IRIS-NG-Webhooks/<version>` and:

| Header | Value |
|---|---|
| `X-IRIS-Event` | The event, `ioc.created` |
| `X-IRIS-Delivery` | The delivery's id - the same on every retry, so a receiver can drop one it already has |
| `X-IRIS-Timestamp` | When the request was made, in seconds since 1970 (UTC) |
| `X-IRIS-Signature` | With a signing secret: `sha256=` and the signature, below |

**Redirects are not followed**: the log shows where one pointed. Addresses inside your network are allowed;
link-local addresses, where cloud providers keep their metadata service, are refused. The list shows only the
address's host, because many services put their key in the address, and the log masks what reads like a key in its
path or query.

### Signing

With a signing secret, `X-IRIS-Signature` holds `sha256=` and the HMAC-SHA256, in hexadecimal, of the
`X-IRIS-Timestamp` value, a full stop and the body, keyed with the secret. The receiver computes the same and compares;
refusing an old timestamp stops a copied request from being used again. In Python:

```python
import hashlib, hmac, time

def is_from_iris(secret: bytes, headers, body: bytes, max_age=300):
    stamp = headers["X-IRIS-Timestamp"]
    expected = "sha256=" + hmac.new(secret, stamp.encode() + b"." + body, hashlib.sha256).hexdigest()
    return (hmac.compare_digest(expected, headers.get("X-IRIS-Signature", ""))
            and abs(time.time() - int(stamp)) <= max_age)
```

### Secrets

A password, a token, a header ticked *Secret* and the signing secret are stored encrypted, with a key derived from
`SECRET_KEY`, and shown to nobody again: the API never returns them, and the preview and the log mask them. Leave a
secret's field empty to keep what is stored, or type to replace it. If `SECRET_KEY` changes, IRIS cannot read the stored
secrets any more and the page asks for them again. Where IRIS generated `SECRET_KEY` itself (see
[Security](Security#secure-by-default)), the key is in the database too, so a full database dump holds both.

Since `IRIS-NG-v2.51.0` a secret field - the password or token, a header or query value ticked *Secret*, the
signing secret - may hold `{{ key('NAME') }}` instead: a shared entry of the [keystore](AI-Workflows#the-keystore),
read when each request is made and shown in the editor as written. The address's path, the query values, the
headers and the body may use `{{ key('NAME') }}` too. A webhook reads shared entries only (a server
administrator's), and each must allow the webhook's host: saving refuses a missing entry or a host the entry does
not allow, and the preview and the log mask the value. A delivery whose entry is missing, unreadable or no longer
allowed for its host waits and is tried again, as one whose own secret cannot be read does.

## Deliveries and retries

An event is stored first and sent by the background worker, so saving a case never waits for a receiver.

- **Tried again** on no connection, a timeout, `408`, `425`, `429` or a `5xx`: after 1, 5 and 15 minutes, then 1, 3, 6
  and 12 hours, until it arrives or the webhook's *keep trying* time is over. A `429`'s `Retry-After` is honoured (up
  to 12 hours).
- **Any other reply** - a `400`, a `404` - fails at once: the same request would fail again. Correct the webhook, then
  *Resend* the delivery from the log.
- **While a receiver is down its webhook waits**: later events of that webhook wait too, in their order, and go out once
  a retry succeeds. *Try now* sends what waits without waiting for its time.
- **Retries are kept in the database**, so a restart or a stopped worker loses none; a delivery a stopped worker left
  half-sent is taken up again.
- The log keeps each attempt for 30 days: the request as sent (secrets masked), the reply's status, headers and first
  16 KiB, and the error. Deleting a case deletes its finished deliveries.

### When a webhook starts failing

When three deliveries in a row fail, or one fails for good, server administrators get the notification **A webhook
starts failing or works again** - in the bell and by email, both on by default - and once more when it works again. A
webhook that fails again within six hours of that notice stays quiet. See [Notifications](Notifications#the-event-catalog).

## Moving from the IrisWebHooks module

1. Set [IRIS's address](#before-you-start-iriss-address).
2. On Settings → Webhooks, **Import**. Each of the module's webhooks is copied here, **switched off**: its address,
   headers (tokens and passwords become secrets), body, menu names and certificate check. The module is not changed and
   goes on sending.
3. Check each copy with its **preview** and **Send test**. The import's result, and each copy under *Copied from the
   IrisWebHooks module*, say what differs: the title and description are worded a little differently, and a copy also
   sends the comment and deletion events the module fails on. A module webhook on `all` becomes the module's 56 events
   by name, so a copy does not start sending war-room events.
4. **Switch over** turns the module off and the copies of its active webhooks on, in one step.

To go back, switch the copies off and enable the module again under Settings → Modules. While both are on, the page
warns that their events go out twice.

## API

Server administrators only; the bodies are JSON, and a session's `POST` carries `csrf_token` in the body ([API
Reference](API-Reference#added-in-iris-ng-v2460)).

| Method | Path | |
|---|---|---|
| `GET` / `POST` | `/api/v2/manage/webhooks` | List, create |
| `GET` / `PUT` / `DELETE` | `/api/v2/manage/webhooks/<id>` | Read, change, delete |
| `PUT` | `/api/v2/manage/webhooks/<id>/switch` | `{"is_enabled": true}` |
| `POST` | `/api/v2/manage/webhooks/<id>/duplicate` | A copy, switched off |
| `POST` | `/api/v2/manage/webhooks/<id>/test` | *Send test*; `{"event": "<name>"}` |
| `POST` | `/api/v2/manage/webhooks/<id>/retry` | *Try now* |
| `GET` | `/api/v2/manage/webhooks/<id>/deliveries` | The log; `?status=`, `?before=<delivery id>`, `?limit=` (50) |
| `GET` | `/api/v2/manage/webhooks/deliveries/<id>` | One delivery |
| `POST` | `/api/v2/manage/webhooks/deliveries/<id>/resend` | Send it again |
| `POST` | `/api/v2/manage/webhooks/preview` | The preview: `{"webhook": {...}, "id": <id>, "event": "<name>"}` |
| `GET` | `/api/v2/manage/webhooks/vocab` | Events, presets, limits |
| `GET` / `PUT` | `/api/v2/manage/webhooks/settings` | `{"instance_url": "..."}` |
| `GET` | `/api/v2/manage/webhooks/module` | The IrisWebHooks module's state |
| `POST` | `/api/v2/manage/webhooks/module/import` | *Import* |
| `POST` | `/api/v2/manage/webhooks/module/switch-over` | *Switch over* |

Every change is in the activity log, which names the webhook only - never its address or its settings.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| The receiver gets every event twice | The IrisWebHooks module and its copy here are both on - *Switch over* ([Troubleshooting](Troubleshooting#a-receiver-gets-every-event-twice)) |
| The body's links are `null` | IRIS's address is not set (Server settings → General) |
| A webhook asks for its secrets again | `SECRET_KEY` changed; type them again |
| Nothing arrives and the log says *redirect* | The address answers with a redirect, which is not followed: use the address it points to |
| A delivery *failed* at once with a `4xx` | The receiver refused the request; it is not tried again - correct the webhook and *Resend* |
| An event sends nothing | The event is not chosen, a condition leaves it out, or the webhook is off; the preview says whether the conditions hold |
| Several deliveries wait | The receiver is down and the webhook waits for it; *Try now* sends them at once |
| Saving says *No shared keystore entry NAME* | The webhook names an entry the keystore does not hold, or a personal one: webhooks read shared entries only ([Secrets](#secrets)) |
| Saving or a delivery says an entry *may not be sent to* the host | The keystore entry's allowed hosts leave the webhook's host out: a server administrator adds it to the entry |
