# Notifications

Since `IRIS-NG-v2.0.0`, IRIS-NG has a real notification system: an event catalog, a
global bell, per-user preferences over org defaults, optional email delivery, and
@mentions everywhere comments exist. It answers "what was addressed to *me*" — the
existing per-case bell ([Case Notifications](Case-Notifications)) keeps answering "what
changed in *this case*", and the two coexist in the header.

## The event catalog

Eighteen events, each individually configurable (the leadership SitRep event since
`IRIS-NG-v2.2.1`; war-room decision approvals and thread replies since `IRIS-NG-v2.10.0`; a failing
webhook since `IRIS-NG-v2.46.0`; the two AI workflow events since `IRIS-NG-v2.49.0`):

| Event | Fires when |
|---|---|
| Mention | Someone @mentions you in any comment surface or war-room chat |
| Task assigned | You are newly added to a case task's assignees, or a war-room task |
| Case assigned | A case becomes yours |
| Case updated | A case you own is updated by someone else |
| Alert assigned | An alert becomes yours |
| Alert escalated | An alert you own is escalated |
| Cluster assigned | An [alert cluster](Alert-Clusters) becomes yours |
| Review requested | You are named reviewer on a case |
| War-room membership | You are added to a [war room](War-Rooms) |
| War-room message | A message is posted in a room you belong to — **off by default** (it fires per message; opt in per room-heavy workflows) |
| SitRep published | A situation report is published in your room (in-app teaser) |
| SitRep published (leadership team / room lead) | *(since `IRIS-NG-v2.2.1`)* You are on the room's `@leadership` team — or a room lead when the room has no such team — and a SitRep is published: the **full report**, **in-app and by email by default** |
| A war-room decision awaits your approval | *(since `IRIS-NG-v2.10.0`)* You are named an approver of a [war-room decision](War-Rooms#decisions), when it is proposed or when you are added; the link opens it on the room's Decisions tab |
| A reply in a war-room thread you follow | *(since `IRIS-NG-v2.10.0`)* Someone replies in a [war-room thread](War-Rooms#the-stream) you follow — you wrote its first message, replied in it, or chose *Follow* — while you are still a member of the room; the link opens the thread. A guest who follows gets the reply by email |
| A webhook starts failing or works again | *(since `IRIS-NG-v2.46.0`, server administrators)* One of IRIS's own [webhooks](Webhooks#when-a-webhook-starts-failing) fails three deliveries in a row, or one for good, and again when it works again; **in-app and by email by default** |
| An AI workflow suggests something or asks you | *(since `IRIS-NG-v2.49.0`)* An [AI workflow](AI-Workflows)'s Suggest or Ask an analyst step leaves a suggestion or a question on a case or an alert you can open, and the step is set to tell its owner - you - or its owner and assigned analysts; the link opens the Suggestions panel |
| A message from an AI workflow | *(since `IRIS-NG-v2.49.0`)* An AI workflow's Notify step names you - as the owner, an assigned analyst or by name - about a case or an alert you can open; it changes no record |
| Module notification | An installed module emits a notification addressed to you |

A few deliberate semantics:

- **Assignment events fire on the transition**, not on every save of an already-assigned
  object.
- **Your own actions do not notify you** — with three exceptions where the action is an
  explicit address rather than incidental self-activity: **@mentioning yourself**,
  **requesting a review from yourself**, and **assigning a task to yourself**. On a
  small or single-operator instance, dropping those would make the events permanently
  silent.
- **Plain alert ingest emits nothing.** Notification is about ownership and address,
  not traffic.

## Channels: your preferences over org defaults

Each event can be delivered **in-app** (the bell) and/or by **email**. Resolution is
per event: your own setting wins; anything you have not overridden inherits the **org
default**; and where the org has set nothing, the code default is *in-app on, email
off*.

- **Your matrix** lives on your profile page under *Notifications*.
- **Org defaults** live at **Settings → Notifications** (administrators).
- **Links in notification emails** are full links since `IRIS-NG-v2.46.0`, once a server administrator has set
  IRIS's address under Server settings → General; until then they carry a path.
- **Email delivery is off by default** and requires the SMTP settings from
  [Mail Rules](Mail-Rules)' Server settings → Mail tab. Turning email off also stops
  queued-but-unsent messages — the switch is checked at send time, not at queue time.
- **Exception, since `IRIS-NG-v2.2.0`: the *Mention* event ships with an org default of
  in-app and email.** An @mention is an explicit address, so it reaches the mailbox
  as soon as email delivery is enabled. An upgraded install gains that default on its
  next boot unless an administrator has already saved the matrix — a saved choice is
  never overwritten — and a personal override still wins.
- **Same shape for the leadership SitRep event** (since `IRIS-NG-v2.2.1`): its code default is
  in-app and email, so the `@leadership` team gets the report by mail as soon as email
  delivery is enabled; the org matrix row and a personal override still win.

## Mentioning someone

A mention is `@` followed by the person's **login** (not their display name — a typed
display name notifies nobody). Every comment box — assets, IOCs, evidence, tasks, notes,
timeline events, alerts, alert clusters — and the war-room composer opens a completion
palette when you type `@` *(the comment boxes since `IRIS-NG-v2.2.0`)*: it lists the users who
can see the object (case access for case objects, deny-all rows excluded; the users you
can see for alerts and clusters), login first with the display name beside it. Arrow keys
move, Tab or Enter complete, Escape dismisses, and while the palette is open Enter
completes instead of posting. Rendered comments highlight the mentions that resolved, so
a plain `@name` in a saved comment means exactly what it meant on the server: nobody was
notified.

## The bell

The global bell shows unread notifications with per-item read state and *Mark all
read*. It appears in both headers (Home/manage pages and case pages).

## Following and Home

**Following** is the pull side of the same coin: a star on cases and alerts.

- The **Home** page (`/home`, the default landing after login) lists your open alerts,
  pending tasks, recent case activity — and the **objects you follow**, so a starred
  case is one click away regardless of activity.
- The case header shows a follower count. **Counts never leak existence**: an object
  you cannot see reports nothing, not even a number.

## Notes

- Notification writes never break the action that triggered them — a comment posts even
  if notification delivery hiccups, and the failure is logged rather than surfaced as a
  comment error.
- Everything is additive under `/api/v2/` ([API Reference](API-Reference)); no schema
  or permission changes affect existing clients.
