# Security

What is hardened by default, what you must change before exposing an instance, and the
security-relevant configuration. For the developer-facing patterns (CSRF placement, output
escaping, injection sinks) see [Development Guide](Development-Guide).

---

## Before you expose an instance

IRIS-NG holds incident data — indicators, evidence custody, client names. Treat an
internet-reachable instance as something to plan for, not something to arrive at by
accident.

| Do this | Why |
|---|---|
| Change the database credentials in `.env` | `POSTGRES_PASSWORD` and `POSTGRES_ADMIN_PASSWORD` ship as literal `__MUST_BE_CHANGED__` placeholders |
| Use a real TLS certificate | The default is self-signed. See [TLS Certificates](TLS-Certificates) |
| Set `SERVER_NAME` to the real hostname | A mismatch warns in the browser even with a valid certificate |
| Rotate the initial admin password | `IRIS_ADM_PASSWORD` is commented out by default, so the password is **generated and printed to the container log** on first boot — and container logs are rarely treated as secret. Setting it in `.env` instead just moves the secret into a file |
| Enable MFA | Per user, plus an instance-wide `enforce_mfa` toggle on Server settings. Since `IRIS-NG-v1.4.1` the built-in administrator is **exempt**; see [Known trade-offs](#known-trade-offs) and [Multi-Factor Authentication](Multi-Factor-Authentication) |
| Review case access grants | Default is `deny_all` — new users see nothing until granted, so grants are the thing that accumulates |
| Restrict who can reach port 443 | A VPN or allowlist in front of the instance is worth more than any single setting below |
| Expose only the guest portal, never port 443, through a tunnel | The [Guest Portal](Guest-Portal) has its own nginx server block that serves nothing but the portal, refuses user sessions and API keys, and rate-limits sign-in. Point a Cloudflare tunnel at that port, use a named tunnel with Cloudflare Access for anything beyond a test, and keep `PORTAL_TUNNEL_AGENT_KEY` in `.env`. Every case attached to a room is shared read-only with that room's guests, so attach a case to a guest room only when its content may reach every guest there |

`IRIS_SECRET_KEY` is **not** on that list, because it now handles itself — see below.

---

## Secure by default

You do not need to configure these. They are listed so you can verify them, and so you do
not weaken one by accident.

**The Flask `SECRET_KEY` self-heals.** It signs the session cookie, and a known key means
forgeable sessions. If the shipped placeholder is still in place, a unique key is generated
on first boot and persisted in the `runtime_secret` table, so every replica agrees on it
and it survives restarts. A key you set explicitly always wins and is never touched. The
swap is logged at WARNING, and existing sessions are invalidated once when it happens.

**Session cookies** are `Secure`, `HttpOnly`, `SameSite=Lax`.

**Webhooks send only what a server administrator sets up** (since `IRIS-NG-v2.46.0`). Only server administrators
see and change [webhooks](Webhooks). Their passwords, tokens, secret headers and signing secrets are stored encrypted
with a key derived from `SECRET_KEY` and never returned by the API; the preview and the delivery log mask them, and the
activity log names a webhook, never its address or its settings. A request follows no redirect, and link-local
addresses, where cloud providers keep their metadata service, are refused. A webhook's body carries what its events
describe whatever their TLP, as the IrisWebHooks module's did: a condition on `tlp` keeps, for example, IOC events to
GREEN and CLEAR. Where IRIS generated `SECRET_KEY` itself, the key is in the database too, so a full database dump holds
the encrypted secrets and their key.

**War-room attachments never run in the page** (since `IRIS-NG-v2.10.0`). A file attached to a
stream message is shown inline only when its first bytes are a PNG, JPEG, GIF or WebP
picture — never by its name or the type the browser sent, so an SVG or an HTML file
downloads; everything else downloads as `application/octet-stream`. Both are served only to
the room's members and guests, with `X-Content-Type-Options: nosniff`, a `sandbox`
Content-Security-Policy and `Cache-Control: private, no-store`. Since `IRIS-NG-v2.12.0` the files
of a room's [datastore](War-Rooms#datastore) are served the same way, as downloads with the same
headers and to the same people; a picture recognised by its first bytes is shown inline only when
asked for (`?inline=1`).

**Markdown is filtered wherever it is drawn.** On the case pages the browser's shared Markdown
converter filters its own output with one list of elements and attributes (since `IRIS-NG-v2.16.3`):
in a note, a description or an event's content an element the list does not allow shows as text, an
attribute it does not allow is dropped, and nothing on the list runs script. The Markdown the server
renders (the Alerts queue, war rooms, the correlation workspace) is sanitised on the server: raw HTML
shows as text, and since `IRIS-NG-v2.37.1` an image's address is written as one escaped attribute value.
Either way a link keeps only a safe address - see [A link shows as plain text](Troubleshooting#a-link-shows-as-plain-text)
and [A link in a note or a description reloads the page](Troubleshooting#a-link-in-a-note-or-a-description-reloads-the-page).

**CORS is off.** No cross-origin headers are sent at all, and the websocket accepts
same-origin connections only: IRIS's own address, taken from the `Host` header and the proxy's scheme. Since
`IRIS-NG-v2.53.2` an address a request names in `X-Forwarded-Host` is not accepted (python-engineio 4.16.0,
pinned; 2.53.1's published images, with 4.15.3, accepted it).

**Sign-in comes before the request body** (since `IRIS-NG-v2.15.5`). A request that is not
signed in is answered `401 Authentication required` before anything reads its body - the
CSRF check, which parses the body, and the lookup of a case id in a JSON body both run only
after sign-in. A caller without an account cannot make the server parse what it sends.

**The second factor is limited and used once** (since `IRIS-NG-v2.16.0`). Ten wrong codes lock an
account's second factor for 15 minutes, a code is accepted once, and an account with MFA set up
replaces its authenticator only from a session that has passed the second factor - so a password
alone cannot enrol a new one. The user routes never return or accept the MFA secrets, nor return
the password hash. See [Multi-Factor Authentication](Multi-Factor-Authentication#codes-are-limited-used-once-and-an-authenticator-is-replaced-only-when-signed-in).

**Request bodies are capped** (since `IRIS-NG-v2.15.5`): 32 MB by default, a `413` above it.
The routes that take files or whole imports keep nginx's limits instead - see
[Request size limit](#request-size-limit-iris_max_request_mb).

**A `.docx` report prints case content as text** (since `IRIS-NG-v2.37.3`). A report is rendered a second time
while the result still holds anything that looks like a template tag; that pass used to run the case's own text as
template code, so a tag in a case field - or in an email that reached a case through a mail rule and an escalation -
could merge a file from the server's disk into the report, run a loop or make the report fail. Every value a report
prints now has an invisible zero-width space after the `{` of anything that looks like a tag. An image the case's
Markdown names is added only when it is stored in the report's own case's datastore: for it the report fetches no
web address and reads no other file ([Troubleshooting](Troubleshooting#a-report-leaves-an-image-out-or-copied-text-holds-an-invisible-character-after-iris-ng-v2373)).
Since `IRIS-NG-v2.42.0` every text the report prints from Markdown is escaped, a link's text included - before, a
link's text could carry Word markup into the document. `scripts/scan_report_links.py` (since `IRIS-NG-v2.43.1`)
lists the stored content a report from an earlier release printed that way
([Scripts Reference](Scripts-Reference#scan_report_linkspy)).

**Mail servers are checked** (the IMAP poller since `IRIS-NG-v2.37.2`). With SSL on, the mail poller and **Test
IMAP** verify the mail server's certificate and host name before the mailbox password is sent, as outgoing mail
with TLS or STARTTLS does; there is no switch to skip it. A mail server with a certificate authority of your own
needs that authority trusted ([Troubleshooting](Troubleshooting#test-imap-says-certificate-verify-failed-or-mail-stops-arriving-after-iris-ng-v2372)).
With SSL off, IMAP is plain (no STARTTLS) and the user name and password cross the network in clear.

**New permissions start with no one** (since `IRIS-NG-v2.39.0`). The group permissions added for the newer
features - reading every war room, the mail, clustering and investigation-flow rules, merging and deleting
vulnerabilities, the customer asset registry's delete, import and scan, asset flags, tutorials and banners -
are granted to no group: what they open stays with server administrators until you grant it in Manage ->
Groups. The one exception, `war_rooms_create`, went to every existing group, since every signed-in user
could create a war room before. In a war room, only a lead changes a team that carries a room role, and a
guest is never raised above responder.

**A guest reads what the lead chooses** (since `IRIS-NG-v2.39.1`). Per guest, a lead can limit the Stream to
some topics and the room to its own content (no attached case). The server applies it to every read and every
write - the stream, threads, pins, files and their tokens, search, activity lines, the plain message list, the
datastore's Stream folder, decisions' message links, and the emails a mention or a followed thread would send -
and a message, file or topic asked for by id answers as if it did not exist. Guests invited before keep reading
every topic and every attached case until a lead changes that.

**Who may change what the AI is told** (since `IRIS-NG-v2.40.0`). The system prompts in Settings -> AI prompts shape
the AI output every analyst reads, on every case. Editing them takes `ai_prompts_manage`, which only the
Administrators group has until you grant it. Every save, restore and revert is kept with who made it and written to
the activity log, and AI output made with a customized prompt carries `+custom.<sha8>` in its prompt id, so it can be
traced to the text that produced it.

**AI workflows suggest; an analyst decides** (since `IRIS-NG-v2.49.0`). A workflow reads a case or an alert and may
send what it read to the AI backend chosen for AI workflows, but it changes nothing by itself: a suggestion is done
only when someone accepts it, each action with that person's own access, through the same code as the page the action
belongs to. An edited value is checked again, and a case, an asset or a war room named in an action must be one the
suggestion cites. A suggestion is seen only by those who can open its case or alert and everything it cites, and never
by a guest. The data reaches the model marked as untrusted input, so an instruction hidden in an alert or a note can at
most shape a suggestion that an analyst reviews. Building workflows takes `ai_workflows_manage`, which only the
Administrators group has until you grant it; an HTTP step's secrets are stored sealed and never shown, exported,
copied or published. Since `IRIS-NG-v2.50.0` each workflow has an owner: another builder opens it only when it is
shared with every builder or with one of their groups, to view and test or to edit, and switching it, its limits,
its sharing, publishing and deleting it stay its owner's or a server administrator's; a workflow published to the
library can be read by every builder ([AI Workflows](AI-Workflows#who-may-do-what)).
Since `IRIS-NG-v2.51.0` the [keystore](AI-Workflows#the-keystore) holds the values workflows and webhooks read as
`{{ key('NAME') }}`: a secret is stored encrypted and never shown again, fills in only an HTTP request, goes only to
the hosts its entry allows and is masked in run steps and the delivery log. A workflow reads its owner's entries
only, and nobody but its owner adds a reference to it, sends a request that reads one to another address or stops
it checking the receiver's certificate. A server administrator can change a shared entry's allowed hosts, so that
role decides where shared secrets may go.

**The case graph keeps the case's access and the TLP gates** (since `IRIS-NG-v2.41.0`; its actions since `IRIS-NG-v2.41.1`; free nodes, saved views, undo and Insights since `IRIS-NG-v2.43.0`). Reading a case's graph, and searching its timeline events, needs read access to the case, and a relation is drawn, changed, materialised or deleted only with full access; its two ends and its supporting events are always of that case. The actions on a selection (a task, a tag, an asset flag) and Paste indicators need full access too and go through the checks of the objects' own pages: a pasted IOC is created by the IOC page's path, a flag asks for its reason or decision. A free node, the undo of a delete and *Suggest relations* need full access too. A deleted relation or free node is brought back only from the snapshot its delete answered - signed by the server, refused for another case and after 12 hours - and a change made from a page that is out of date is refused (409 `changed`) rather than written over someone else's. A saved view is read and saved by every reader of the case but changed only by its author or someone with full access, and only full access chooses the case's default view. Relations the AI suggests are stored to review and never accepted without an analyst. The *Other cases* layer and the *seen in other cases* counts list only the cases the viewer may open, and the *Alerts* layer needs `alerts_read` and access to the alert's customer. Defining the relation types takes `graph_relations_manage`, which only the Administrators group has until you grant it. The graph's STIX export carries only the IOCs whose TLP allows sharing (GREEN, CLEAR) and the accepted relations between two of them; assets and free nodes carry no TLP and never leave in it.

**No outbound telemetry.** Analytics are opt-in and empty by default. Two components
contact the internet on their own, both read-only GET requests to GitHub carrying
nothing about your instance beyond the running version string in the User-Agent: the
Sponsor tab on Server settings (reads the project's `FUNDING.yml` when you open that
tab) and the release check behind the update banner (reads the newest release, cached
for six hours; turn it off under Server settings → System → Updates
for air-gapped deployments). Both honour the configured proxy and fail silently.
Since `IRIS-NG-v2.10.0` a third reaches the internet only when a user asks: *Fill from cve.org* and
*Sync from cve.org* in the [vulnerability catalogue](Vulnerabilities#filling-an-entry-from-cveorg)
send one GET carrying the CVE id to cve.org's CVE Services API, through the same proxy;
Server settings → System → *Look up CVEs on cve.org* turns it off.
[Webhooks](Webhooks) (since `IRIS-NG-v2.46.0`) reach only the addresses a server administrator sets, with the
events chosen there.
An [AI workflow](AI-Workflows)'s HTTP request step (since `IRIS-NG-v2.49.0`) reaches only the address written in the
workflow by someone who builds workflows, through the webhooks' sender: no redirect is followed, link-local
addresses and cloud metadata services are refused, and it waits 30 seconds at most.

**Passwords** use bcrypt, which generates a per-password salt. As in every bcrypt
implementation, only the first 72 bytes of a password count (a character outside plain ASCII
takes two or more); before `IRIS-NG-v2.13.3` a longer password could not be set and could not be
used to log in. `.iris-case` exports use
AES-256-GCM with PBKDF2-HMAC-SHA256 at 600,000 iterations, and the iteration count carried
in the file is range-checked on import so a crafted file cannot force either a weak key or
a CPU exhaustion.

**Security headers** are sent on every response, including error responses:

```
Content-Security-Policy      (see below)
X-Frame-Options              DENY
X-Content-Type-Options       nosniff
X-XSS-Protection             1; mode=block
Strict-Transport-Security    max-age=31536000
```

> The `always` keyword on those directives is load-bearing. Without it nginx applies
> `add_header` only to 2xx/3xx responses, so error pages ship bare. That was a real defect
> — fixed in `IRIS-NG-v1.2.0`.

---

## Security-relevant configuration

All of these live in `.env` and are empty or safe by default. Change them only for a
specific reason.

### Cross-origin access (`IRIS_CORS_ALLOWED_ORIGINS`)

Empty by default: no CORS headers, websocket same-origin only.

**Most deployments never need this.** CORS is a *browser* policy. The IRIS-NG UI calls
same-origin `/api/v2/` paths, and API clients, n8n workflows and LLM backends are all
server-side HTTP, where CORS does not apply at all. If an integration is not a browser,
CORS is not what is blocking it.

Set it only when a browser application served from **another origin** must call this
instance's API:

```bash
IRIS_CORS_ALLOWED_ORIGINS=https://soc.example.com,https://tools.example.com
```

Scheme and host must match exactly. A matching origin is echoed back verbatim; the wildcard
`*` is never sent, because a browser refuses to attach credentials to a wildcard response —
which is why the wildcard this replaced never worked for authenticated calls in the first
place.

### Request size limit (`IRIS_MAX_REQUEST_MB`)

Unset by default, which means **32 MB** (since `IRIS-NG-v2.15.5`): the largest request body an
ordinary route reads. A larger one is refused with `413` and the message `The request is too
large: this route accepts at most 32 MB`.

The routes that take files or whole imports are not limited by it and keep nginx's limits:
report templates, case files, asset-type icons, the datastore, war-room datastore and stream
files, case and customer-asset imports, the working-timeline imports and the IOC, asset and
timeline CSV imports.

Raise it only when an API client needs more on an ordinary route - an n8n workflow posting
alerts with very large content, for example:

```bash
IRIS_MAX_REQUEST_MB=64
```

Under Docker Compose, nginx's own 100 MB limit on the ordinary routes still applies in front of
it. A value that is not a whole number falls back to 32. The Helm chart does not set the
variable.

### Analytics (`IRIS_ANALYTICS_SCRIPT_URL`, `IRIS_ANALYTICS_SITE_ID`, `ANALYTICS_ORIGIN`)

All three empty by default: nothing is loaded and nothing is contacted. The tag shape is
Plausible/Umami compatible.

**All three must agree on the host.** The first two render the `<script>` tag; the third is
what nginx allowlists in the Content-Security-Policy. Set the script but not the origin and
your own policy blocks your own analytics.

> **Worth thinking about for a DFIR deployment.** Most analytics report the page *path*.
> IRIS-NG case ids travel as query parameters (`?cid=42`), which are usually not sent — so
> paths tend to leak which *features* are used rather than which *cases*. Verify that for
> your vendor rather than assuming it.

### TLS (`CERT_DIR`, `CERT_FILENAME`, `KEY_FILENAME`)

See [TLS Certificates](TLS-Certificates).

---

## Known trade-offs

**The CSP allows `unsafe-inline`.**

```
default-src 'self'; script-src 'self' 'unsafe-inline';
style-src 'self' 'unsafe-inline'; img-src 'self' data:; worker-src blob:;
```

`unsafe-inline` is required because the application renders a great deal of inline
JavaScript from Jinja templates. Since `IRIS-NG-v2.21.0` the policy no longer allows
`unsafe-eval`, so the browser refuses `eval` and `new Function` on every page. It was there
for vis.js 4.21, whose only use of it - a fallback inside a `try` - did not need it either;
vis-network 10 and vis-timeline 8, which replaced it, make no such call.

The practical consequence: **the CSP will not save you from an XSS bug**, so output
escaping has to be right on its own. It still constrains where scripts, images and styles
may be loaded from, which is worth having. Removing `unsafe-inline` would mean moving the
inline JavaScript out of the templates — a large change, not currently planned.

**`worker-src blob:`** is needed by the ACE editor, which spawns its syntax-checking worker
from a blob URL.

**The built-in administrator is exempt from MFA enforcement** — since `IRIS-NG-v1.4.1`;
on `IRIS-NG-v1.4.0` and earlier that account is subject to enforcement like any other.

This is a deliberate break-glass decision, and the cost is direct: **whoever holds that
one password bypasses multi-factor authentication entirely on the most privileged account
in the system.** With enforcement on, an attacker who obtains the administrator password
needs nothing else, while every analyst needs a second factor. There are no recovery codes
in IRIS-NG, so the exemption is what guarantees you can always get back in — that is the
benefit being bought.

Two things reduce the exposure:

- The exemption is keyed to **user #1 specifically**, not to the `server_administrator`
  permission. Every administrator account created later is subject to enforcement.
- So **create a second administrator account for day-to-day work** and reserve user #1
  for recovery. That way routine administration carries a second factor, and the exempt
  account is one whose password can be long, stored offline, and rarely used.

Service accounts are also exempt, but that is not a trade-off — they cannot log in
interactively at all and authenticate by API key, which has no MFA step. **Their API keys
are therefore single-factor credentials**; treat them accordingly and rotate them.

**Closing a case does not mean it was reviewed.** The reviewer requirement is enforced in
the interface only — `POST /manage/cases/close/<id>` and `PUT /api/v2/cases/<id>` still
close a case with no reviewer, so existing automation keeps working. Do not treat a closed
case as evidence of review when querying the database. See [Case Lifecycle](Case-Lifecycle).

---

## Security review history

The tree had never had a security pass before August 2026. It has had one since, plus an
external scan.

| When | What | Released in |
|---|---|---|
| 2026-08-05 | First internal review — 10 findings, all fixed | `IRIS-NG-v1.2.0` |
| 2026-08-10 | External scanner — 3 further defects, all inherited from upstream | `IRIS-NG-v1.2.0` |
| 2026-08/09 | Defects found during v2 development: a zero-access account could read the whole organisation's correlation data (and tag arbitrary cases), and a crafted `cid` URL parameter executed script (DOM XSS) on two pages | `IRIS-NG-v2.0.0` |
| 2026-10/11 | Cross-case access through the legacy case routes: with their own case in `?cid=`, a user could read, comment on, update or delete the objects of cases they cannot open; an asset or task update could move it into another case; the GraphQL `iocUpdate` mutation updated any case's IOC. All inherited | `IRIS-NG-v2.15.2` |
| 2026-10/11 | The correlation cluster-narrative routes checked no case access: any signed-in user could read, replace or revert the narrative of any cluster, which the STIX export and the MISP push publish | `IRIS-NG-v2.15.3` |
| 2026-10/11 | Links that kept unsafe addresses: in the case pages' AI panels a quote in a link's address ended the attribute and any scheme was kept; in server-rendered Markdown a `javascript:` link spelled with HTML entities passed the check and came out live | `IRIS-NG-v2.15.4` |
| 2026-10/11 | The CSRF check, and on most case routes the lookup of a case id, read the request body before sign-in was checked, so a caller without an account could make the server parse bodies up to nginx's limit (none on the upload paths), and the application capped no body; a page opened with another case's id put that case's name and customer in the page and the session cookie of a user who could not open it | `IRIS-NG-v2.15.5` |
| 2026-10/11 | MFA: right after the password, the setup page let that password alone replace an account's authenticator; second-factor codes could be tried without limit and reused; the user routes returned every account's MFA secret (and accepted one), and returned the password hash | `IRIS-NG-v2.16.0` |
| 2026-10/11 | Stored text written into HTML attributes through `sanitizeHTML` / `filterXSS`, which escape neither quote, could close the attribute and add its own - a display name, another case's name and customer, an IOC description, and an event colour or time zone from a crafted case import; some avatar tooltips were not escaped at all | `IRIS-NG-v2.16.1` |
| 2026-10/11 | The alert Relationships graph, the case Graph tab and the visual timeline put stored text into the page as HTML - descriptions, an event's title and content, asset, note, evidence file and event category names - so markup in it ran in the page of whoever hovered it or opened the view; the Relationships graph also showed the description of cases the viewer could not open | `IRIS-NG-v2.16.2` |
| 2026-10/11 | The browser's shared Markdown converter returned unfiltered HTML: a note read on the IOC page's Notes tab ran its markup as soon as it was opened, and a Markdown link to a `javascript:` URL in an event's content stayed live in the timeline's compact view | `IRIS-NG-v2.16.3` |
| 2026-10/11 | A user's display name ran as markup in the alert owner list, and any user sets their own; values inside inline click handlers - an asset name in the asset editor's Minimize button, a DIM task id, a module's hook and parameter names - broke out of the handler's string at a quote | `IRIS-NG-v2.16.4` |
| 2026-10/11 | Tables wrote stored text into the page as HTML - a customer's users, assets and cases lists, the case templates and attributes lists; and any user could change their own display name, login and email and mark themselves a service account through `POST /user/update` | `IRIS-NG-v2.16.5` |
| 2026-10/11 | The timeline's IOC highlighting wrote into the rendered HTML of each event - links, images, entities and attribute names (fixed markup; no script) | `IRIS-NG-v2.16.7` |
| 2026-10/11 | Any signed-in user could set the status of any case's task through Home's status route; custom attribute fields drawn as HTML took their value from requests; an asset's name broke out of the assets table's alerts popover; the Notes *Move item* dialog drew folder names as HTML; smaller - the cluster page's `cid`, the access modals' script strings, Home's links | `IRIS-NG-v2.16.8` |
| 2026-11 | A review of the alert routes and of the code added since the last review: an alert update moved alerts into customers the caller cannot access; nested objects in alert requests created customers, severities, alert statuses, IOCs and assets; the alert list's custom conditions answered questions about cases and users the caller cannot see; the alert queue's cluster summary listed alerts of other customers | `IRIS-NG-v2.16.9` |
| 2026-11 | The rest of that review: the war-room Scope's staging push answered whether a case the caller cannot open holds an asset or IOC; a guest's Board showed each attached case's customer, owner and task counts; deleted Stream messages stayed readable through the message list, their files, the decision register's chat candidates and the AI inputs; custom dashboards drew alerts for users without the alerts-read permission; asset-flag in-use counts counted every case for any caller; the tutorial clean-up deleted a case without the permission the case delete routes need | `IRIS-NG-v2.16.10` |
| 2026-11 | Found while moving to celery 5.7: opening a task's details in DIM Tasks unpickled its stored result in the web process, so write access to the task results database meant code running there; celery 5.7 itself still unpickles a stored result that looks like a pickle | `IRIS-NG-v2.18.0` |
| 2026-11 | Found while moving to vis-network 10: the Content-Security-Policy allowed `eval` and `new Function` on every page, though nothing IRIS served needed them; removed | `IRIS-NG-v2.21.0` |
| 2026-11 | Found while moving OpenID Connect sign-in to Authlib: an ID token without a signature (`alg: none`) was accepted and its nonce was not compared with the one IRIS sent (IRIS takes the token from the provider's token endpoint over TLS, so making use of either needed control of that reply); the authorization request now carries PKCE | `IRIS-NG-v2.27.0` |
| 2026-12 | Found while surveying the report generator's dependencies: in server-rendered Markdown an image's address was written as typed, so a double quote in it ended the `src` attribute and could add an event handler, which ran on the pages that show that Markdown (shown in a browser on the alert detail pane and the Overview queue); an alert's description can come from an email, through a mail rule. `scripts/scan_markdown_images.py` lists stored Markdown that holds such an image | `IRIS-NG-v2.37.1` |
| 2026-12 | Found while moving to Python 3.14: the IMAP mail poller and **Test IMAP** connected over SSL without checking the mail server's certificate or host name, so the mailbox user name and password reached whoever answered on the server's address (outgoing mail was checked) | `IRIS-NG-v2.37.2` |
| 2026-12 | Found when starting to move the report generator into the tree: a `.docx` report's second rendering pass ran the case content the first pass had printed as template code - a tag in a case field printed its result, merged a `.docx` file from the server's disk into the report, ran a loop or made the report fail, and an email reaches a case through a mail rule and an escalation; a report's Markdown images were fetched from any web address, read from any path on the server or copied from any case's datastore; the case page's Safe Mode buttons sent a parameter the report routes do not read | `IRIS-NG-v2.37.3` |
| 2026-12 | Found while moving the report's Markdown renderer to mistletoe 1.6.0: it wrote a link's text into the .docx document without escaping it, so a link's text in case content could carry Word markup into a report; an `&` or a `<` in a link's text also broke the document and lost characters elsewhere in it. `scripts/scan_report_links.py` (since `IRIS-NG-v2.43.1`) lists stored case content a report printed that way | `IRIS-NG-v2.42.0` |
| 2026-12 | Found while building IRIS's own webhooks: the item menus' module entries (`POST /dim/hooks/call`) loaded an IOC or an alert by its number and checked only access to the case named in the request, so full access to one case let a user run a module on another case's IOC, or on an alert they cannot open | `IRIS-NG-v2.46.0` |
| 2026-12 | Found after a code scanning alert in the webhooks: rendering Markdown on the server took a time growing with the square of the text for a long line of `![` in a text that holds ` =` anywhere (as an image size does) or for many sized images, about 34 seconds for 256 KiB - and an alert's description, which a mail rule fills from an incoming email, is such Markdown | `IRIS-NG-v2.46.2` |
| 2026-12 | Found while reading the case routes' access checks: `PUT /api/v2/cases/<case>/tasks/<task>` took read-only access to the case for an update; alert merge, unmerge, batch merge and a cluster's merge into an existing case checked only the case's customer, so a user denied the case, or allowed only to read it, could merge alerts into it - adding their IOCs and assets - or unmerge them; and a user with no stored access entry for a case passed any check, a full-access one included, through read-only access to the case's customer | `IRIS-NG-v2.48.0` |
| 2026-11 | Found while replacing bootstrap-notify: the error toast of the Processing pipelines dialog inserted the server's message and the reply's details as HTML, so markup in them ran; they are shown as text | `IRIS-NG-v2.31.0` |

> **The 2026-08/09 findings are fixed only in `IRIS-NG-v2.0.0` — every released 1.4.x
> image still carries the correlation access-control defect.** (The DOM-XSS pages are
> v2-only surfaces; 1.4.x validates its equivalent parameters.) If you stay on 1.4.x,
> weigh that against granting any account zero case access on a shared instance.

The two that mattered most, both from the internal review:

- **Stored XSS in the correlation drawer.** Analyst note Markdown was rendered into the DOM
  raw. The renderer follows CommonMark, which passes HTML through verbatim, so note content
  became script — and the audience for the cross-case correlation dashboard is typically
  someone with *broader* case access than the note's author.
- **A publicly known default `IRIS_SECRET_KEY`**, shipped in every deployment path and
  therefore identical across every install that never changed it.

From the external scan: a CORS wildcard sent alongside `Allow-Credentials`; security
headers missing `always`, so error pages carried none of them; and a login CSRF guard whose
inverted condition meant the token was never validated.

> **Upgrade rather than rebuilding from an older tag.** `IRIS-NG-v1.1.1` and everything
> before it predate all of the above, so no image published under those tags contains any
> of these fixes.

### Scope of the review

It was driven by trust boundaries — authentication, authorization, deserialization,
injection sinks, secrets and deployment posture — not a line-by-line audit of every file.
Areas explicitly *not* covered include the working-timeline parsers (which read
attacker-supplied forensic files) and alert ingestion. Absence of findings there means
absence of review, not absence of bugs.

---

## Reporting a vulnerability

**Please do not open a public issue for a security vulnerability.** A public report is a
public disclosure, and this project is deployed by people who cannot patch on your
timetable.

Use GitHub's private vulnerability reporting on the repository if it is available to you;
otherwise contact the maintainer directly and ask for a private channel before sending
details. Fixed issues are described in the [Changelog](Changelog) once a release carrying
the fix exists.

If you are reporting something you found by scanning a deployed instance, please include
whether the scan was authenticated — it changes the interpretation substantially, and
unauthenticated scanners routinely report one finding many times, once per URL.
