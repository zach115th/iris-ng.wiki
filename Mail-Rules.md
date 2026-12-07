# Mail Rules

Since `IRIS-NG-v2.0.0`, a mailbox can be an alert source: IRIS-NG polls IMAP on a fixed
interval and turns messages into alerts according to rules you define. Mail uses the
Python standard library only — no new dependency, no external service.

> **Validation status.** Mail ingestion has been exercised end to end against test
> messages, but had not yet been run against a live IMAP/SMTP server at release. If you
> are the first to point it at a real mailbox, start with a low-volume one and watch the
> ingest log.

## Where things live

Configuration is split across two pages, on purpose:

- **Server settings → Mail** — the IMAP and SMTP connection settings, with **Test IMAP**
  / **Test SMTP** buttons.
- **Settings → Mail rules** — the rules themselves, the ingest log and **Poll now**. Since
  `IRIS-NG-v2.39.0` it is open to `mail_rules_read` (reading the rules and the log) and `mail_rules_write`
  (also changing, testing and **Poll now**) as well as to server administrators; the connection
  settings stay a server administrator's.

**Mail passwords are write-only, end to end.** They are stored and used, but never
returned by the API and never pre-filled into the form. The page tells you whether a
password is set, not what it is; leaving the field empty on save keeps the stored value.

**The IMAP server's certificate is checked** (since `IRIS-NG-v2.37.2`). With **SSL** on, the poller and
**Test IMAP** verify the server's certificate and host name before the password is sent, as outgoing mail does; a
server with a self-signed certificate or one from a certificate authority of your own needs that authority
trusted - see [Troubleshooting](Troubleshooting#test-imap-says-certificate-verify-failed-or-mail-stops-arriving-after-iris-ng-v2372).
With **SSL** off the connection is plain IMAP (no STARTTLS), and the user name and password cross the network in
clear.

## The polling loop

The poller runs on a **fixed 60-second tick** and gates itself on the settings — if mail
is unconfigured or disabled, the tick does nothing. Only one poll runs at a time, even
with several workers, so a slow mailbox cannot pile up concurrent fetches.

Two properties keep it from ever wedging:

- **Nothing loops.** A message that cannot be parsed is recorded in the ingest log and
  marked seen, rather than being retried forever.
- **Rules fail closed.** A bad regular expression or an unknown field matches *nothing*,
  not everything. A broken rule can miss mail; it cannot flood the alert queue.

## Rules

Rules are **ordered, and first match wins**. Each rule is:

- **Conditions** — regular expressions over the subject, sender, recipient or body,
  AND-ed together. A message must satisfy all of a rule's conditions to match it.
- **An action** — *create an alert* or *ignore*. Ignore rules exist so vendor digests
  and auto-replies can be silenced explicitly, without reaching the alert queue and
  without disappearing silently — an ignored message is still logged as ignored.
- **Alert defaults** for create rules — customer, severity, classification, source, and
  a title template.

Order matters exactly the way you would expect: put narrow, specific rules above broad
ones, and ignore rules above the create rules they should shield.

## The ingest log

Every polled message gets a log entry regardless of outcome: created an alert, matched
an ignore rule, matched nothing, was a duplicate, or errored — with the rule that
matched and, where AI triage ran, what the model suggested. The log is how you tune
rules against real traffic: run **Poll now**, read what happened, adjust, repeat. The result
is shown beside the button - the queued task, the server's message, or that no answer came
(since `IRIS-NG-v2.44.2`; before, the page showed nothing). An entry's alert number opens the alert
queue filtered to that alert (since `IRIS-NG-v2.44.3`; before, the whole queue).

## AI triage (optional)

When **AI triage on ingest** is switched on (Settings → Mail server) and an AI backend is
configured ([AI Features](AI-Features)), every message a create rule turns into an alert goes
through AI triage before the alert is written — one switch for all rules. Triage may:

- refine the rule's default **severity** and **classification** — validated by name
  against your live catalogs, so the model cannot invent a category; and
- **extract indicators** from the body, at a stricter confidence bar than the
  note-extraction flow, since no analyst reviews them before they land on the alert: Settings → AI's *Confidence
  threshold*, 0.70 when it is empty (since `IRIS-NG-v2.44.3`; a fixed 0.70 before - see
  [AI Features](AI-Features#admin-ui)).

It is strictly advisory. If the backend is down, slow, or unsure, the rule's own
defaults apply and the alert is created regardless — mail flow never depends on a model.
What the model suggested (and whether it was applied) is recorded on the ingest log
entry, so every AI-touched alert is auditable after the fact.

## Notes and limits

- Alerts created from mail enter the normal pipeline: clustering rules and
  [investigation flows](Investigation-Flows) apply to them like any other alert, and
  they can be escalated, merged and clustered normally.
- Email *delivery* of notifications is a separate feature with its own switch — see
  [Notifications](Notifications). It shares the SMTP settings.
- There is no per-rule schedule; the poller is one loop over one mailbox at the fixed
  interval.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Test IMAP fails, settings look right | Wrong port/TLS combination, or the provider requires an app-specific password |
| Test IMAP says `certificate verify failed` after `IRIS-NG-v2.37.2` | The mail server's certificate is self-signed, from a certificate authority of your own, or issued for another name - see [Troubleshooting](Troubleshooting#test-imap-says-certificate-verify-failed-or-mail-stops-arriving-after-iris-ng-v2372) |
| Test SMTP says `certificate verify failed` after `IRIS-NG-v2.36.0` | The mail server's certificate authority lacks an extension Python 3.13+ requires - see [Troubleshooting](Troubleshooting#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360) |
| Messages arrive but no alerts | No create rule matched — check the ingest log's *matched nothing* entries and loosen conditions |
| A rule that should match doesn't | Regular expression error — rules fail closed, so a bad pattern matches nothing. Test the regex outside first |
| The same mail keeps being ignored | An ignore rule above it matches first — rules are ordered, first match wins |
| Alerts have the rule's default severity despite AI triage | The backend was unavailable or unsure — the log entry records what happened |
