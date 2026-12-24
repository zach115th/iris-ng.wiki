# Guest Portal

> **Since `IRIS-NG-v2.4.0`.** Upgrading to it applies four one-way migrations — back the
> database up first — and rebuilds the nginx image. The portal itself stays off until the
> tunnel agent's key is set (see *How the portal is exposed* below); an instance that
> never sets it is unchanged.

War rooms can admit **guests**: people outside your IRIS-NG instance — the affected
organisation's incident lead, a partner agency's liaison — who take part in one room and
nothing else. A guest is not a user account. They never see the login page, hold no
permissions, have no case access of their own, and cannot reach any page or API outside
the room they were invited to. Inside the room they take part at the same level as a
responder - or, since `IRIS-NG-v2.39.0`, only read as an observer when the lead invites them so - and
they see the cases the room's leads have attached, read-only. They enter
through the **guest portal**, a stripped-down view of the room, reached through a
Cloudflare tunnel that exposes only that portal.

## What a guest is

| | Member (IRIS-NG user) | Guest |
|---|---|---|
| Account | `user` row, roles, permissions, case ACL | none: a row in the room's guest list |
| Signs in at | `/login` (password, MFA, SSO) | the portal, with email + password |
| Sees | the whole product per their permissions | one war room, in the portal layout |
| Case data | per case ACL | every case attached to the room, read-only, through the room only - or none, when the lead sets the guest to the room's own content (since `IRIS-NG-v2.39.1`) |
| Stream topics | every topic | every topic, or (since `IRIS-NG-v2.39.1`) only the ones the lead lists |
| Room role | lead / responder / observer | responder or (since `IRIS-NG-v2.39.0`) observer, never lead; a team's role raises it to responder at most |
| Ends | account deactivation | expiry (14 days by default), revoke, or the room closing |

Archiving a room does not end a guest's access (since `IRIS-NG-v2.12.0`; see
[Categories and archive](War-Rooms#categories-and-archive)).

A guest is a responder unless the lead chose **Observer** at the invitation or later (**Make observer** /
**Make responder** in the members list, since `IRIS-NG-v2.39.0`); an observer guest reads the room and posts
nothing. A responder guest does what a responder does with the room's own content: read and post in the
stream (threads, pins, decisions and notes included; since `IRIS-NG-v2.10.0` also editing and
deleting its own messages, reacting, attaching files, creating topics and following threads,
each reply arriving by email), create polls and close their own,
vote, create, update and delete room tasks, create, edit and delete room notes and
folders, draft and edit SitReps (with preview and the revision trail), add room timelines
and their events, create and edit teams, seed the ICS forms and export them as PDF, and
read the operational summary and the member list. Since `IRIS-NG-v2.12.0` a guest uses the room's
[datastore](War-Rooms#datastore) like a responder - uploading, editing and moving files, creating
folders, deleting what it created - but cannot copy a file to a case. Since `IRIS-NG-v2.10.0` a guest also reads the
[Decisions](War-Rooms#decisions) and [Board](War-Rooms#the-board) tabs — the Board's figures cover
every attached case, without links into the cases or per-finding attention lines (and, since
`IRIS-NG-v2.16.10`, without each case's customer, owner or task counts) — and changes
nothing there: no proposal, no vote, no board layout (hiding, reordering or moving widgets for
oneself is kept in the browser). A guest gets no [Scope](War-Rooms#scope) tab.
The room opens on its Board.

A guest also sees **every case attached to the room**, read-only: the Cases tab lists
each with its name, state, open date and attachment note (never the customer, the owner
or task counts, and no link into the case pages); the Timelines tab shows the cases'
events; the Tasks tab lists the case tasks; the Notes tab lists the case notes and opens
them; the Stream's Activity panel carries their activity (a guest's Activity settings
stay in its browser); the message box's resource picker offers their events and tasks (since `IRIS-NG-v2.44.1`, not
IOCs or assets). **Attaching a case to a room with
guests is the sharing decision** — there is no per-case switch, so a lead attaches a
case only when its content may reach every guest in the room who reads the attached cases. Since
`IRIS-NG-v2.39.1` a lead can set a guest to the room's own content only, and to some Stream topics only - see
[What a guest reads](#what-a-guest-reads).

A guest cannot publish or delete a SitRep, delete a timeline, manage members or guests,
attach, detach or annotate cases, open a case peek, change the room's status, name, category or
settings, archive it, use correlation, STIX or MISP, or run any AI feature (SitRep draft, ICS draft,
operational summary); the Correlation and Scope tabs are not shown. A guest who seeds the ICS forms
gets the plain forms, and the AI pass waits for an analyst. The server enforces all of
this; the portal only hides what would be refused.

Guest-authored content — messages, polls, SitReps and their revisions, tasks, notes,
timelines and events, teams — is attributed as **Name (Organisation)**, with a `guest`
badge in the stream, and stays in the room after the guest is removed.

## What a guest reads

Since `IRIS-NG-v2.39.1` a lead chooses two things per guest, in the invitation or later with **Access** on the
guest's row in the Members tab:

- **Stream topics** - *All topics* (the default, what every guest read before) or *Only these topics*, ticked
  from the room's topics (at least one). For a guest limited to some topics the others do not exist: their
  messages, polls, threads, pins, files, search results and activity lines (*Created topic #...*, a pin quoting
  one of their messages) are left out, and posting, replying, reacting, voting, following or archiving there is
  refused. Nothing about them reaches the guest by email - not a mention, not a reply in a thread it followed
  earlier; whoever mentions the guest there is told under the message box (*Not emailed: @handle - they do not
  read #topic.*). A topic created later is not added to the guest's list; a topic the guest starts is its own. A
  guest without # Main posts to its first topic.
- **Attached cases** - *Shared, read-only* (the default, as before) or *Room only (no case content)*: no case
  timeline, case task or linked case note, no Cases tab, no case card or case widget on the Board, no case
  activity in the Stream and no line naming an attached case - the guest is not told which cases are attached.
  The room's own notes (the ICS forms included), tasks, timelines, SitReps and summary stay open.

Members see each guest's choice on its row (*topics: 1*, *room only*); a guest never sees another guest's. A
change reaches the guest at its next request. A /decision posted in a topic the guest does not read stays in its
Decisions register, without the link to the message. Every guest invited before `IRIS-NG-v2.39.1` reads all
topics and the shared cases until a lead changes that.

## Inviting a guest

On the room's **Members** tab, *+ Add member* → **Guest**:

- Name, organisation and email, how many days the invitation is valid (1–90, default 14),
  and an optional password. Leave the password blank for a random 16-character one
  (letters and digits); a password you type must satisfy the instance's own password
  policy from Server settings.
- *Stream topics* and *Attached cases* (since `IRIS-NG-v2.39.1`): what the guest reads beyond the room's own
  content - [What a guest reads](#what-a-guest-reads). Left as they are, the guest reads every topic and every
  attached case, read-only.
- *Invite* creates the guest and shows the **invitation link and the password once**, each
  with a Copy button, plus the room's address. When SMTP is configured on Server settings
  the same information is emailed to the guest; when it is not, relay it yourself. The
  link and the password are never displayed again — *New link* and *Reset password* on
  the Members tab issue replacements.

The Members tab lists guests under **Guests** with their status (active, expired, revoked,
closed), expiry, last sign-in and a `locked` chip after too many failed sign-ins. Leads
have per-guest actions: **+14d** extends the expiry, **Access** (since `IRIS-NG-v2.39.1`) changes the guest's
topics and case access, **New link** issues a fresh
invitation link (the old one stops working, the password stays), **Reset password** issues
a new random password (emailed and shown once; the link stays), **Revoke** ends access on
the guest's next request, **Remove** deletes the guest and the invitation. Closing the room
ends every guest's access; reopening it restores them.

## Signing in as a guest

Email and password are the credential. The invitation link opens the sign-in form with the
email filled in and the room fixed; a forwarded link admits nobody without the password. A
guest who lost the email can open the room's address directly (see *Room addresses* below)
and sign in with email and password there. Every failure shows one generic message; ten
failures lock the guest for fifteen minutes, which a password reset clears. Expired,
revoked and closed invitations show a plain explanation, never a login redirect. *Leave*
in the portal banner ends the session; the session also ends when the browser closes.

Opening an invitation in a browser that is signed in to IRIS-NG as a user signs that user
out first: a guest session never sits under a user session.

## Room addresses

Every room has a **slug**, derived from its name when the room is created and editable by a
lead in the room's *Edit* dialog (lowercase letters, digits and hyphens; blank derives it
again from the name). On the portal hostname the room lives at
`https://<portal hostname>/<slug>`, and an invitation is `https://<portal hostname>/join/<secret>`.
On the instance's own address the same pages are `/portal/r/<slug>` and
`/portal/join/<secret>`. The Members tab shows the room's current address.

## How the portal is exposed

The feature is designed for a Cloudflare tunnel, so that nothing but the portal ever
becomes reachable from outside:

- nginx serves a second, **portal-only server block** on `PORTAL_PORT` (default `8081`) on
  the Docker network only. It proxies the portal pages, the war-rooms API the portal page
  uses, and static assets. Everything else, including `/login`, answers 404. Sign-in and
  invitation paths are rate-limited.
- Requests through that block carry a marker the app recognises: a user session or an
  API key arriving through the portal is refused, so the tunnel cannot be used to reach
  IRIS-NG as an analyst even with valid credentials. The main server block strips the
  marker, so it cannot be forged from the normal origin.
- A **tunnel agent** container (`docker-compose.portal.yml`, built from `docker/tunnel/`)
  runs `cloudflared` pointed at that port, asks the instance every fifteen seconds which
  tunnel mode to run, and reports its status back. It authenticates with a shared key,
  `PORTAL_TUNNEL_AGENT_KEY` in `.env` (generate one with `openssl rand -hex 32`); without
  the key the agent endpoints are off and the Settings page says so.

```bash
# .env: PORTAL_PORT=8081 and PORTAL_TUNNEL_AGENT_KEY=<random hex>
docker compose -f docker-compose.dev.yml -f docker-compose.portal.yml up -d --build tunnel
```

Or let the update script do it: `bash scripts/update.sh --enable-portal` generates the
key into `.env`, recreates the app so it reads it, and starts the agent — also on an
install that is already up to date. Once the key is in `.env`, every later run of the
script keeps the agent rebuilt alongside the rest (see
[Getting Started](Getting-Started#upgrading-iris-ng)).

### Keeping cloudflared current

The agent copies `cloudflared` out of Cloudflare's official image at a pinned version —
2026.12.2 since `IRIS-NG-v2.53.1` (2026.12.0 from `IRIS-NG-v2.44.4`) — and Dependabot proposes newer ones; `scripts/update.sh`
rebuilds the agent on each update while the portal is enabled. Before 2.8.5 it was
built from `cloudflared:latest`, and `docker compose up --build` never re-downloads a `latest`
image it already has, so an agent kept the cloudflared it was first built with. That matters:
cloudflared releases before 2026.10.2 trust eight compromised eMudhra (emSign) intermediate
certificates (Cloudflare's notice of 2026-10-20). The version the agent runs is on Settings →
Guest Portal, in the tunnel status.

Updating to 2.8.5 or later with `scripts/update.sh` rebuilds the agent on the pinned version.
To rebuild the agent alone, from the clone:

```bash
docker compose -f docker-compose.dev.yml -f docker-compose.portal.yml build --pull tunnel
docker compose -f docker-compose.dev.yml -f docker-compose.portal.yml up -d tunnel
```

The build downloads packages from Alpine Linux: from `cdn.alpinelinux.org` since `IRIS-NG-v2.44.4` (Alpine 3.25), from
`dl-cdn.alpinelinux.org` before. On a host whose outbound traffic is filtered, allow the new name before updating, or the
agent's build fails at its `apk add` step.

Restarting the container without rebuilding keeps the old binary. The restart drops the tunnel
for a few seconds; a quick tunnel comes back with a new hostname (so existing invitation links
stop working), a named tunnel with its own. The agent reaches the portal over plain HTTP on the
Docker network, so Cloudflare's advice to check HTTPS origin certificates before upgrading does
not apply to it.

Since cloudflared 2026.12.0 (`IRIS-NG-v2.44.4`) a named tunnel that Cloudflare refuses because it is at its connection
limit ends cloudflared instead of being retried inside it; the agent starts it again and shows the reason in the tunnel
status.

Since cloudflared 2026.12.2 (`IRIS-NG-v2.53.1`) its connections to Cloudflare's edge use TLS 1.3 only, and it has a
"tunnel bootstrap" step: once Cloudflare turns it on for an account, cloudflared first fetches its settings from
`api.cftunnel.com` on port 443 (TCP) and does not connect until that succeeds - on a host whose outbound traffic is
filtered, allow that name before updating
([Troubleshooting](Troubleshooting#the-tunnel-never-connects-bootstrap-request-failed-retrying)).

A quick tunnel reaches Cloudflare's edge on port 7844 over QUIC (UDP), and falls back to HTTP/2 (TCP) when QUIC
does not get through, after about two and a half minutes. The cloudflared of 2.16.0 to 2.17.0 (2026.11.0) tried
QUIC only for a quick tunnel; see [A quick tunnel never connects](Troubleshooting#a-quick-tunnel-never-connects).

The Helm chart does not carry this: it has no nginx pod, so the portal server block and the
tunnel overlay are Docker Compose features.

## Settings → Guest portal

A page of the sidebar's Settings menu, in its War rooms group (server administrators):

- **Tunnel mode.** *Quick tunnel* (testing only): an anonymous `trycloudflare.com` tunnel
  with no account. Its hostname is random and changes whenever the agent restarts, so
  invitation links stop working after a restart, and nothing can be put in front of it.
  *Named tunnel*: a tunnel from your own Cloudflare account, with a fixed hostname that
  can sit behind Cloudflare Access. The agent switches within about fifteen seconds of a
  save.
- **Public URL.** The base address guests use. Required for a named tunnel; leave it
  empty for a quick tunnel and the agent's reported hostname is used. Invitation links and
  room addresses are built from it, in this order: this field, then a connected agent's
  report, then the instance's own address.
- **Tunnel token.** Write-only. Blank keeps the stored token; typing `clear` removes it. A
  named tunnel cannot be saved without one.
- **Tunnel status.** The agent's last report: reporting or silent, the mode it runs, whether
  the tunnel is connected, the hostname, the `cloudflared` version and the last error.

### Setting up a named tunnel

1. In Cloudflare Zero Trust: **Networks → Tunnels → Create a tunnel → Cloudflared**, name
   it, and copy the token from the install command (the long string after `--token`).
2. On the tunnel's **Public Hostname** tab add your hostname, for example
   `rooms.example.com`, with service `HTTP` → `nginx:8081` (the portal server block).
3. Paste the token and `https://rooms.example.com` into Settings → Guest portal, select
   *Named tunnel*, save. The status card confirms the connection.
4. Recommended: **Access → Applications**, a self-hosted application on that hostname with
   a one-time-PIN policy for the domains you invite. Guests then confirm their email with
   Cloudflare before the portal even loads. IRIS-NG does not yet verify the Access token
   itself; that binding is planned.

Switching modes changes the hostname, so existing invitation links stop working; use *New
link* on each room afterwards.

## What to know before relying on it

- Invitation secrets and passwords are stored hashed; both are shown exactly once.
- The tunnel exposes the portal to the internet. Use a named tunnel with Cloudflare Access
  for anything beyond a test, keep the shared agent key out of version control (`.env` is
  ignored), and treat the quick tunnel as a demo.
- A guest's messages reach every room member through the normal notification events; a
  guest receives no notifications, only the invitation and password emails.
- Granular per-guest permissions and a per-case "share with guests" switch are not part
  of this version; AI features are never offered to guests.
- The tunnel does not watch the rooms: with no room, every room closed or every room
  deleted it stays up and the hostname keeps answering (room addresses 404 or 410, the
  sign-in paths stay reachable, rate limited). Stop the tunnel container, or switch to a
  named tunnel behind Cloudflare Access, when nothing is open. An explicit off mode is
  under consideration.

## Troubleshooting

**The invitation link uses the instance's own address.** No public URL is set and no
connected tunnel report exists. Either start the tunnel agent (its hostname is used
automatically in quick mode) or set the public URL on Settings → Guest portal.

**The status card says the agent is silent.** The tunnel container is not running, cannot
reach the app, or has a different `PORTAL_TUNNEL_AGENT_KEY` than the app. Check
`docker logs iriswebapp_tunnel`; the app reads the key from `.env` at container start, so
a changed key needs `app` recreated as well.

**Named tunnel: not connected, "Provided Tunnel token is not valid."** The token was
copied incompletely or belongs to a deleted tunnel. Paste it again; the agent retries every
fifteen seconds.

**A guest gets 503 on the invitation link.** The join and sign-in paths are rate-limited
(ten per minute per client). Wait a minute.

**A guest sees "Sign-in failed" with the right password.** Ten failures lock the guest for
fifteen minutes; the Members tab shows `locked`. A password reset clears it immediately.

**A guest can see a case they should not.** The case is attached to the room: attaching
shares a case with every guest in that room. Detach it, or move the guests to a room
that only carries the cases they may see.
