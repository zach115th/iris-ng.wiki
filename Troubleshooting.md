# Troubleshooting

Symptom first. Each entry states what the message actually means, because several of the
most common ones name the wrong thing.

Two scoped guides live elsewhere:
[post-migration login failure](Getting-Started#troubleshooting--post-migration-login-failure)
and [nginx cannot read the certificate key](Getting-Started#troubleshooting--nginx-cannot-load-certificate-key--permission-denied).

## The first move, for almost everything

```bash
docker logs --tail 40 iriswebapp_app
```

A surprising share of "the UI is broken" reports are a Python traceback that the browser
could only render as a generic failure. Read the server log before touching client code —
the browser-side message is usually a symptom of an HTML error page arriving where JSON was
expected, and it names nothing useful.

---

## Building the images

### A build on Windows stops with "additional privileges requested"

On Windows, `docker compose -f docker-compose.dev.yml build` (or `up -d --build`) stops at
once, before anything is built:

```
additional privileges requested: pass "--allow=fs.read=docker\\webApp\\Dockerfile" to grant requested privileges
```

The other images name `docker\\db\\Dockerfile`, `docker\\nginx\\Dockerfile` or
`docker\\tunnel\\Dockerfile`. Nothing is wrong with the clone or the Dockerfiles. Compose
builds through Buildx Bake, and when the command starts in a folder whose drive letter is
lower case (`c:\iris-ng` rather than `C:\iris-ng`), Compose writes the build context with the
lower-case letter and the Dockerfile with the upper-case one. Bake compares the two letter by
letter, decides the Dockerfile lies outside the folder, and asks for permission to read it.
Seen with Docker Compose v5.6.1 and Buildx v0.38.1 on Docker Desktop; `COMPOSE_BAKE=false`
does not change it. Linux hosts have no drive letters and are not affected (a clone reached
through a symlinked folder builds too).

Run the command from the folder with its drive letter in upper case:

```powershell
cd C:\iris-ng    # PowerShell writes the drive letter in upper case, whatever you type
docker compose -f docker-compose.dev.yml build app worker ai_worker
```

In Git Bash, `cd /c/iris-ng` first. A script or task runner that starts the command with a
lower-case drive letter in its working directory hits this from the right folder too; compare
the two paths Compose hands to Bake - their drive letters must match:

```powershell
docker compose -f docker-compose.dev.yml build --print app | Select-String '"(context|dockerfile)"'
```

Or leave Compose's build out: `docker buildx build` makes the same images one at a time -
[Building the images without Compose](Getting-Started#building-the-images-without-compose).
Since `IRIS-NG-v2.16.2` `scripts/iris_helper.sh` and the `import` of
`scripts/import_vanilla_db.sh` change into the clone root themselves, so they build from any
starting folder; `scripts/update.sh` always has. Setting `BUILDX_BAKE_ENTITLEMENTS_FS=0` for
the one command also lets the build through, but it switches off Bake's check that a build
reads only the files it is allowed to - prefer the `cd` or the direct builds. More Windows
notes: [Getting Started](Getting-Started#on-windows).

---

## Upgrading

### Live updates stop after IRIS-NG-v2.53.2 behind a proxy that rewrites `Host`

After the update to `IRIS-NG-v2.53.2` the Alerts page's *new alerts* badge no longer rises when an alert arrives,
and the browser's developer tools show `400` answers for `/socket.io/?EIO=4&transport=polling...` (the reply's
text: *Not an accepted origin.*). A proxy in front of IRIS - a load balancer before IRIS's nginx, or an Ingress -
sends IRIS a `Host` header other than the address in the browser, and names that address in `X-Forwarded-Host`.
The socket.io layer accepts a connection only from IRIS's own address, built from the `Host` header and the
proxy's `X-Forwarded-Proto`; since 2.53.2 (python-engineio 4.16.0, pinned) it no longer takes the address from
`X-Forwarded-Host`, which 2.53.1's published images still did. Make the proxy pass the browser's own `Host` header
on to IRIS; IRIS's own nginx passes it unchanged. An install built from 2.53.1's source behaves the same already.
The pages keep working without the connection: Refresh still shows new alerts.

### Live updates stop behind an HTTPS proxy: `/socket.io/` answers 400

The Alerts page's *new alerts* badge no longer rises when an alert arrives, and the browser's developer tools show
`400` answers for `/socket.io/?EIO=4&transport=polling...` (the reply's text: *Not an accepted origin.*). The app
image was built from source on or after 2026-12-24 - `scripts/update.sh` builds one - with a version before
`IRIS-NG-v2.53.1`. Such a build takes python-engineio 4.16.0, which those versions do not pin: it no longer reads
`X-Forwarded-Proto` by itself, and before 2.53.1 IRIS applied the proxy's headers only after the socket.io layer, so
the browser's https address was compared with the plain http between nginx (or an Ingress) and the app and refused.
Update to `IRIS-NG-v2.53.1` or later (`scripts/update.sh --ref IRIS-NG-v2.53.2`), or run its published images; the
published 2.53.0 images carry python-engineio 4.15.3 and are not affected. 2.53.2 pins python-engineio 4.16.0. The pages keep working without the
connection: Refresh still shows new alerts.

### Processors, a note's menu or an AI workflow moved after IRIS-NG-v2.53.0

Since `IRIS-NG-v2.53.0` what runs by hand on a case and its items is in the **Run** menus, a lightning bolt
([AI Workflows](AI-Workflows#run-menus)): the modules' case actions (*Processors*) left the case's *Case actions*
menu, and a note's three-dot menu is gone. **Run** sits in the case header, beside **Edit** on an asset, IOC, task
or evidence item, and in a note's toolbar; a timeline event's entries stay in its dialog's menu. Its entries are
greyed out without full access to the case, which running them needs. An AI workflow shows in the menus its
trigger ticks (*Run menus*): one saved before the update shows in the case's and the alert's, as before - tick
more in its trigger. An alert's IOC menu on the Alerts page offers no AI workflow any more.

### Dry runs or workflows are missing from the Suggestions page after IRIS-NG-v2.50.1

Since `IRIS-NG-v2.50.1` the [Suggestions page](AI-Workflows#suggestions-and-questions) follows workflow sharing:
somebody who builds workflows sees the dry runs and the **Why?** links of the workflows they may open only - their
own, those open to every builder and those shared with one of their groups - and the Workflow filter offers them
those workflows besides the workflows of the suggestions listed. Before, every builder saw all of these for every
workflow. The workflow's owner or a server administrator shares it
(**Share** on the Workflows page; [Who may do what](AI-Workflows#who-may-do-what)), and a server administrator sees
every one. Open suggestions are unchanged, their workflow's name included. Through the API such a dry run answers
`404`.

### A workflow can no longer be switched, filed or deleted, or answers 403 or 404, after IRIS-NG-v2.50.0

Since `IRIS-NG-v2.50.0` every [AI workflow](AI-Workflows#who-may-do-what) has an owner. The update made each
workflow's maker its owner and left it open to every builder to view, test and edit as before; switching it on or
off, filing it under a category, changing its limits, sharing, publishing and deleting it are now its owner's or a
server administrator's (a server administrator's alone when its maker's account is gone). For anybody else the page
offers none of these, and the API answers `403` naming what only the owner changes. The owner shares a workflow with
every builder or with groups, to view or to edit, and a server administrator can hand it to another builder
(**Share**). A workflow made since is its owner's alone: another builder does not see it, and the API answers `404`
for it, until it is shared. The switch for every workflow and the daily AI token budget are no longer on the
Workflows page: they are the *Workflows* card of **Settings → AI backends**.

### "give a date as YYYY-MM-DD", or a date filter answers 400, after IRIS-NG-v2.49.1

Python 3.14.11 (`IRIS-NG-v2.49.1`) refuses two date forms that earlier releases read as other dates: eight digits
followed by more digits (`2026112410`, read as 2026-11-24) and day 0 at 24:00 (`2020-01-00T24:00`). The case
queue's and a custom dashboard's date filters answer `400` *... give a date as YYYY-MM-DD.*, the alert search `400`
*A date is YYYY-MM-DD or YYYY-MM-DDTHH:MM (UTC).*, and the API's date and date-time fields refuse them as not
valid. A saved filter, a link or an API client sending such a date needs it written out (`2026-11-24`); correct
dates read as before.

### AI workflows is not in the Settings menu, or its API answers 403, after IRIS-NG-v2.49.0

[AI workflows](AI-Workflows) (since `IRIS-NG-v2.49.0`) are built by server administrators and the groups given **AI
workflows manage** (`ai_workflows_manage`). The Administrators group has it; any other group only once you grant it in
Manage → Groups. Without it Settings → AI has no *AI workflows* entry (*Workflows* since `IRIS-NG-v2.50.0`) and
`/api/v2/manage/ai-workflows` answers `403`. The **AI Suggestions** page (*Suggestions* since `IRIS-NG-v2.50.0`) and
the *Suggestions* chips need no permission: each person sees the suggestions of the cases and alerts they can open.

### "User not entitled to merge alerts for the case", or a task update answers 403, after IRIS-NG-v2.48.0

Since `IRIS-NG-v2.48.0` merging an alert into a case that exists, unmerging it (the case header's **Unlink**
included), a batch merge onto an existing case and a cluster's merge need full access to the target case, and
`PUT /api/v2/cases/<case>/tasks/<task>` needs full access to the task's case ([Security](Security#security-review-history)).
An account with read-only access to that case, or none, is now refused: `403` with *User not entitled to merge alerts
for the case*, *User not entitled to unmerge alerts for the case* or *Permission denied*, and `400` with *User not
entitled to merge into this case* from a cluster. Give the account full access to the case, directly or through its
group, or have someone who holds it do the merge.

A user whose only access to a case came through its customer, with no access entry of their own for the case, now
gets what that customer access says: read-only customer access reads the case and no longer changes it.

### An escalated case carries sector and CERT-XLM tags after IRIS-NG-v2.44.3

Since `IRIS-NG-v2.44.3` a case made by escalating an alert, several alerts or a cluster takes the steps a case made
from the form takes: the customer's sector tags when none were given, the CERT-XLM tag of its classification, and a
line in its activity when the customer has no sector; it also takes the case template's classification when the
alert has none ([Alerts](Alerts#escalating-to-a-case)). Before, an escalated case had none of these. Expect more
cases in the Metrics page's sector counts ([Dashboard Analytics](Dashboard-Analytics#sectors-card)), and check
anything outside IRIS-NG that reads a case's tags or classification - a MISP sync, an n8n workflow - for the new
tags. Cases escalated before the update keep the tags they have.

### A .doc report template says to re-save it as .docx

IRIS-NG fills `.docx`, Markdown and HTML report templates. Before `IRIS-NG-v2.44.3` a `.doc` file (Word 97-2003)
could be uploaded under Manage → Templates, and generating a report from it failed with *Report error Unknown report
format.* Since then the upload is refused, and a `.doc` template uploaded before answers *This report template is a
.doc file, which IRIS-NG cannot fill: re-save it as .docx in Word and upload it again (Manage > Templates).* Open it
in Word, save it as a Word Document (`.docx`), upload that and delete the `.doc` one.

### The AI confidence threshold takes effect after IRIS-NG-v2.44.3

Settings → AI's *Confidence threshold* was saved but read by nothing before `IRIS-NG-v2.44.3`: IOCs a model found
were added without review at a fixed 0.70. Since then it sets that floor for mail triage's IOCs and the IOCs
extracted when a working-timeline event is promoted ([AI Features](AI-Features#admin-ui)). A value saved there
before the update now applies: a low one adds more AI-found IOCs without review, a high one fewer. Clear the field
to keep 0.70.

### A cluster narrative is made again at the next Analyze cluster after IRIS-NG-v2.44.2

Since `IRIS-NG-v2.44.2` a correlation cluster's narrative is made from each case's classification, severity and
tags as well, read by the server (they were empty). A stored narrative is reused only while its input is the same,
so the first *Analyze cluster* on a cluster after the upgrade - and after a case's classification, severity or tags
change, an applied campaign tag included - calls the AI backend for a new one, which may carry another title. A
narrative corrected by hand still asks before it is replaced (`409` `manual_edit_present` through the API).
*Export STIX* and *Push to MISP* send the newest stored narrative and make none: run *Analyze cluster* first when
they should carry the new text ([IOC Correlation](IOC-Correlation#ai-cluster-narrative)).

### A STIX export's campaign name or description reads [redacted] after IRIS-NG-v2.44.2

Since `IRIS-NG-v2.44.2` the STIX export of a correlation cluster and of a war room removes client names and the
names of the cluster's (or the room's) cases from the campaign name and description, as the MISP push of the same
text does, writing `[redacted]` in their place; before, the export sent the narrative - or the room's name and
export description - as written. The rule is the **IrisMISPCluster** module's (`/manage/modules`): *Redact entity
names*, on unless switched off and on when the module is not configured, and *Additional terms to redact*. Each
name is matched with its significant words, so `Wayne Enterprises` also removes `WayneTech`
([MISP Cluster Publishing](MISP-Cluster-Publishing#terms-are-derived-on-every-push)). Indicator values are never
changed. Switching *Redact entity names* off sends the text as written - from the MISP push too. The download
reports what was done in `X-IRIS-Redaction`, `X-IRIS-Redactions` and `X-IRIS-Possible-Unredacted`
([API Reference](API-Reference#changed-in-iris-ng-v2442)).

### A Pinecone API key saved before IRIS-NG-v2.44.1 is in the activity log

Before `IRIS-NG-v2.44.1`, saving Settings → AI with a Pinecone API key typed in - set for the first time or changed -
wrote a *Server settings updated* line into the activity log holding the key and the one it replaced. The Activities
page shows that line to every user who reads activities (the Analysts group does), and the app's log carries the same
text. The update's reply and the Settings page carried the key too. Since 2.44.1 the key is
write-only and a new key no longer reaches the log, but this release does not remove the lines already written. If a
key was saved before it: create a new key in Pinecone, type it into Settings → AI and save, then delete the old key
in Pinecone ([AI Features](AI-Features#admin-ui)).

### "Invalid assignee (not a member of this room)" after IRIS-NG-v2.44.1

Since `IRIS-NG-v2.44.1` a room task is assigned only to a member of the room or an active guest of it. Before, any
active user was accepted and was then notified about a room they could not open. `/task @login ...` and
`/assign @login ...` answer *@login is not a member or guest of this room*, and an integration that creates or updates
room tasks with another user's `assignee_id` gets `400` *Invalid assignee (not a member of this room)*: add the user
to the room first (Members tab), or assign a member. A task assigned before the upgrade keeps its assignee, shown in
the task form as *Name (not in this room)* ([API Reference](API-Reference#changed-in-iris-ng-v2441)).

### An alert's IOCs and assets are deleted with it, after IRIS-NG-v2.44.0

Since `IRIS-NG-v2.44.0`, deleting an alert - from the Alerts page, `POST /alerts/delete/<id>` or
`POST /alerts/batch/delete` - also deletes its IOCs and assets that no case and no other alert holds, with their links
and comments. Before, they stayed in the database, reached by no page. An IOC or an asset a case holds (an escalated
alert's) stays in the case, and one another alert holds stays with that alert. An integration that read such a row by
its id after deleting the alert finds nothing now: read it before the delete. The rows earlier deletes left are listed
by `scripts/scan_orphaned_rows.py` ([Scripts Reference](Scripts-Reference#scan_orphaned_rowspy)).

### "Invalid case ID" on a page left open on a deleted case, after IRIS-NG-v2.43.3

Since `IRIS-NG-v2.43.3` a request that names a case that does not exist - `?cid=` or a JSON body's `cid` - answers
`404` with *Invalid case ID*. A case page left open while someone deleted its case shows that error when it loads
or saves something. Before, an administrator's page was answered from the default case instead, and what it saved
went there: a task added to a deleted case landed in the default case. Open the case from the case list again. If
an administrator worked in such a page before the upgrade, look in their default case for tasks, notes or IOCs that
belong to another case. Other users were refused (`403`), as they still are ([API
Reference](API-Reference#changed-in-iris-ng-v2433)).

### An alert condition with `like` on an ID matches more alerts after IRIS-NG-v2.43.2

Since `IRIS-NG-v2.43.2` a custom condition `like` on a field that does not hold text - an alert ID, a date, JSON,
`owner.id` - compares the field's text, where it was refused (`400`, *Filtering error*). `like` matches a field
that contains the value, so `alert_id like 12` matches alerts 12, 112 and 120: a saved filter or a workflow of your
own that sends `like` with one ID now gets every alert whose ID holds those digits. Send `eq` for one ID, or `in`
for a list ([Alerts](Alerts#the-filter-panel)).

### A report from a template of your own looks different after IRIS-NG-v2.42.0

Since `IRIS-NG-v2.42.0` the .docx reports read the case's Markdown with mistletoe 1.6.0, as CommonMark reads it, and
print it where the old renderer went wrong. Generate a report from each template of your own after the update and
compare it with one generated before. What changes:

- **"None" is gone** before inline code and headings: a style the template does not define now gives the text no
  formatting, where the word "None" was printed (the bundled investigation template printed it before each).
- **Formatting inside formatting** (bold inside italic) is one run, bold and italic, where the inner run's Word
  markup was printed as text; a line break inside bold or italic is a line break.
- **Links:** a link with bold or code in its text is printed whole (it made the whole report fail); an `&` or a `<`
  in a link's text prints, where it broke the document and lost characters elsewhere; an autolink
  (`<https://example.org>`) shows and links its address, and an e-mail address links as `mailto:`; `%20` in an
  address stays `%20` (it was written `%2520`). `scripts/scan_report_links.py` (since `IRIS-NG-v2.43.1`)
  lists the stored link texts that printed wrongly before, with their cases
  ([Scripts Reference](Scripts-Reference#scan_report_linkspy)).
- **Text:** entities (`&amp;`, `&copy;`) print their character; a carriage return stored with the text (Windows line
  ends) reads as a line end.
- **Blocks:** every paragraph of a quote is printed (only the first was), a list inside a quote too, and an empty
  quote no longer fails the report; a list numbered from 0 is an ordered list; a table whose line under the header
  has fewer than three dashes per column (`|-|-|`) is a table, and an escaped `\|` stays in its cell.
- **Images:** an image inside a link is added (it failed the whole report). An image written with a size after its
  address (`![name](address =100%x40%)`, as pasting and the datastore's copy link wrote it) is an image: a datastore
  image of the report's own case is added at its natural size, capped at the page width (the next entry lists what
  is left out); inside code the size stays text.
- **Each template keeps its own styles:** a report could take styles from another template rendered before it.

The pages that show server-rendered Markdown (the Alerts queue, the Overview queue, war rooms, the correlation
workspace) follow the same table, address and emphasis rules, and every page draws a sized image at its usual size.
Markdown and HTML report templates are not rendered by this engine.

### A user can no longer create a war room, or a Settings page is refused, after IRIS-NG-v2.39.0

Since `IRIS-NG-v2.39.0` creating a war room needs the `war_rooms_create` permission, and the mail, clustering
and investigation-flow rules, asset flags, tutorials, banners, vulnerability merge / delete and the registry's
delete, import and scan have permissions of their own. The update gave `war_rooms_create` to every group that
existed; a user in no group holds no permission, and a group created afterwards has only what is ticked. Grant
the permission in **Manage -> Groups**; the user sees it at their next sign-in, or after **Refresh access** in
**My settings**. Server administrators are not affected.

### A report leaves an image out, or copied text holds an invisible character, after IRIS-NG-v2.37.3

Since `IRIS-NG-v2.37.3` a `.docx` report adds an image from the case's Markdown only when the image is stored in the
report's own case's datastore and the Markdown names it by the datastore's link - absolute
(`https://<IRIS>/datastore/file/view/<id>?cid=<case>`) or relative (`/datastore/file/view/<id>?cid=<case>`). Before, the
server fetched any web address, read any path on its own disk and copied any case's datastore file. Any other image is
left out, and a one-line note takes its place:

- `only an image stored in this case's datastore is added to a report` - a web address (it is not fetched), a path on
  the server, or a link that is no datastore link;
- `the image is stored in another case's datastore` - the link names another case;
- `the image is not in this case's datastore` - the file is not one of this case's files;
- `the image's file is missing on the server`;
- `the image could not be read` - the file is no image the report can add; before 2.37.3 this made the whole report
  fail.

**The fix** is to upload the image to the case's datastore and name it by its link. The app's log has a `Report image
not included` line for each image left out, with its address. Before `IRIS-NG-v2.42.0` the datastore's *Markdown link*
put a size after the address (`=60%x40%`), which the report's Markdown did not read as an image - the line showed as
text; since 2.42.0 the size is read (the image is added at its natural size, capped at the page width) and the link
writes none. **Generate in Safe Mode** leaves every image out; before 2.37.3 the button sent a
parameter the report routes do not read, so it generated the same report as **Generate**.

**An invisible character before a `{`.** Since 2.37.3 a report prints case content as text: a zero-width space (U+200B)
follows the `{` of anything that looks like a template tag (`{{`, `{%`, `{#`), so a `{{AI_PROMPT: ...}}` placeholder
or a `{{ 7*7 }}` reads as written instead of being run - or, for the placeholder, making the report fail. Text copied
out of the report keeps that character. The template's own tags are untouched.

### Test IMAP says `certificate verify failed`, or mail stops arriving, after IRIS-NG-v2.37.2

Since `IRIS-NG-v2.37.2` the IMAP connection - the mail poller and **Server settings → Mail → Test IMAP** - checks
the mail server's certificate and host name, as outgoing mail does; before, it sent the mailbox password to whatever
answered on the server's address. A server is refused, before the password is sent, when:

- its certificate comes from a certificate authority the app image does not trust, such as one of your own -
  `certificate verify failed: self-signed certificate in certificate chain`; a self-signed server certificate is
  refused the same way;
- its certificate was issued for a name other than the **IMAP host** field -
  `certificate verify failed: Hostname mismatch, certificate is not valid for '<host>'`;
- its authority's certificates lack an extension Python 3.13 and later require - the entry below.

**Where the reason shows.** **Test IMAP** prints it beside the button. The poller runs on the worker and logs
`mail poll cycle failed` followed by the error, which ends with the reason:

```bash
docker logs iriswebapp_worker 2>&1 | grep -A20 "mail poll cycle failed"
```

**To check a server before updating,** ask from the running app container, with the server's name (and its port,
if not 993). No output means the certificate is trusted; an error ends with the reason:

```bash
docker exec iriswebapp_app python -c "import socket, ssl; h = 'mail.example.org';
ssl.create_default_context().wrap_socket(socket.create_connection((h, 993)), server_hostname=h)"
```

**The fix** is a certificate from a public authority, issued for the name in the **IMAP host** field, or trusting
your own authority:

- **Docker Compose:** append the authority's certificate (PEM) to `certificates/rootCA/irisRootCACert.pem` in the
  clone - the file `scripts/generate_dev_certs.sh` made, which the compose files mount into the app, worker and AI
  worker containers as `/etc/irisRootCACert.pem` - add `SSL_CERT_FILE=/etc/irisRootCACert.pem` to `.env`, and
  recreate the three: `docker compose up -d --force-recreate app worker ai_worker`.
- **Kubernetes:** place the file under `charts/certificates/` with `certificates.enabled: true`
  ([Kubernetes](Kubernetes#tls-material)) and, since chart `1.38.0`, name it in `irisapp.extraEnv` and
  `irisworker.extraEnv` ([Kubernetes](Kubernetes#extra-environment-variables)):

  ```yaml
  irisapp:
    extraEnv:
      - name: SSL_CERT_FILE
        value: /etc/irisRootCACert.pem
  irisworker:
    extraEnv:
      - name: SSL_CERT_FILE
        value: /etc/irisRootCACert.pem
  ```

  With an earlier chart, set it on the app and worker Deployments (add `-n` with your namespace), and check it is
  still there after a `helm upgrade`:

  ```bash
  kubectl set env deployment/iriswebapp-app SSL_CERT_FILE=/etc/irisRootCACert.pem
  kubectl set env deployment/iriswebapp-worker SSL_CERT_FILE=/etc/irisRootCACert.pem
  ```

`SSL_CERT_FILE` replaces only the image's default certificate file: the image's directory of public authorities is
still read, so servers with public certificates stay trusted. It reaches the connections Python's own `ssl` module
makes with its default check - the IMAP poller and outgoing mail. There is no switch that skips the check. With
**SSL** off the poller connects as before, over plain IMAP, and the user name and password cross the network in
clear.

### `certificate verify failed` from a mail server, MISP, an identity provider or an AI backend after IRIS-NG-v2.36.0

Since `IRIS-NG-v2.36.0` IRIS runs on Python 3.14 ([Dependency Policy](Dependency-Policy#python)), and Python 3.13
and later check a server's certificate against more of RFC 5280. A connection IRIS verifies is refused when the
server's certificate chain has:

- a certificate authority without a key usage extension - `CA cert does not include key usage extension`;
- a certificate authority without a subject key identifier - `Missing Subject Key Identifier`;
- a certificate authority whose basic constraints are not marked critical - `Basic Constraints of CA cert not
  marked critical`;
- a server certificate without an authority key identifier - `Missing Authority Key Identifier`.

This reaches outgoing mail (SMTP with TLS or STARTTLS), the IMAP poller since `IRIS-NG-v2.37.2` (the entry
above), and every connection IRIS makes with verification on: MISP (with **Verify TLS** checked), OpenID
Connect, the AI backends, the CVE lookup and the update check.
Certificates from public authorities such as Let's Encrypt carry these extensions, and a self-signed server
certificate (one certificate and no authority, as `openssl req -x509` makes it) is accepted as before. LDAP
sign-in is not affected: IRIS gives ldap3 a TLS version, and ldap3 then builds its own check.

**Where the reason shows.** **Server settings → Mail → Test SMTP** prints it (**Test IMAP** too, since
`IRIS-NG-v2.37.2`). A refused OpenID Connect sign-in was
logged as `OIDC sign-in refused: discovery failed: SSLError`, without the reason, up to `IRIS-NG-v2.43.2`; since
`IRIS-NG-v2.43.3` the line carries the error's text too, at most 240 characters of it - its start, which names the
server, and its end, which names the reason. The app container makes the connections, so ask from there - with the
address of the server in question:

```bash
docker exec iriswebapp_app python -c "import requests; requests.get('https://idp.example.org/')"
```

The error ends with the reason (for example `certificate verify failed: Missing Authority Key Identifier`).

**The fix** is new certificates from that authority, with the extensions: on the authority's own certificate
`basicConstraints = critical, CA:true`, `keyUsage = critical, keyCertSign, cRLSign` and
`subjectKeyIdentifier = hash`; on the server's certificate `authorityKeyIdentifier = keyid` (OpenSSL's
configuration names). For a lab MISP, unchecking **Verify TLS** still works, and skips the check altogether.
2.36.0 has no migration, so going back to 2.35.1 restores 3.12's check while the certificates are reissued.

### A module of your own fails with `No module named 'cgi'` after IRIS-NG-v2.36.0

Since `IRIS-NG-v2.36.0` IRIS runs on Python 3.14. Python 3.13 removed old modules from the standard library
(PEP 594): `aifc`, `audioop`, `cgi`, `cgitb`, `chunk`, `crypt`, `imghdr`, `mailcap`, `nntplib`, `ossaudiodev`,
`pipes`, `sndhdr`, `spwd`, `sunau`, `telnetlib`, `uu` and `xdrlib`, and `lib2to3`; Python 3.14 removed, among others,
`ast.Num` / `ast.Str`, `pkgutil.find_loader()` and `urllib.request.URLopener`. A module of your own that uses one
fails to load (`ModuleNotFoundError`) or raises `AttributeError`. Python's *What's New in Python 3.13* and *3.14*
name the replacements, and a package you install into the image yourself needs a build for Python 3.14.

### `$.trim is not a function`, or a size or attribute of your own changed, after IRIS-NG-v2.35.0

Since `IRIS-NG-v2.35.0` jQuery is 4.1 ([Development Guide](Development-Guide#jquery-is-41-what-it-removed-and-what-it-changes)).
A page, template or module of your own can meet these differences:

- **`$.trim is not a function`** in the browser console (or `$.isNumeric`, `$.isArray`, `$.parseJSON`, `$.type`,
  `$.isFunction`, ..., or `.sort is not a function` on a jQuery object) - jQuery 4 removed these helpers. Replace
  them: `String(x ?? '').trim()`, `Array.isArray()`, `JSON.parse()`, `typeof`; sort elements as an array,
  `$($x.get().sort(cmp))`.
- **A size set from script no longer applies** - `.css('font-size', 12)` sets nothing: jQuery 4 adds `px` to a bare
  number only for `width` / `height` and their min / max, margins, paddings, border widths and `top` / `right` /
  `bottom` / `left`. Give the unit: `.css('font-size', '12px')`.
- **An attribute you set to `false` is gone** - `.attr(name, false)` removes it (jQuery 3 wrote `"false"`): write
  `.attr(name, 'false')`.
- **A focus handler runs in another order** - jQuery 4 follows the browser: blur, focusout, focus, focusin. Code that
  relied on focusin running before focus, or focusout before blur, sees the other order.

To find every removed call at once, load jQuery Migrate 4 (the unminified `jquery-migrate.js`) after jQuery on the
page while you test: it restores what jQuery 4 removed and warns in the console at each call. The
[CHANGELOG](../blob/main/CHANGELOG.md)'s 2.35.0 entry lists the removed helpers.

### A page of your own lost its spacing or badge colours, or a 404 for `dataTables.bootstrap4.min.js`, after IRIS-NG-v2.34.0

Since `IRIS-NG-v2.34.0` Bootstrap's stylesheet is Bootstrap 5.3 too, and IRIS's own pages use Bootstrap 5's class
names ([Development Guide](Development-Guide#bootstraps-stylesheet-is-53-drawn-as-413-drew-it)). A page, template or
module of your own can meet these differences:

- **Spacing, alignment, badge colours or a checkbox's look gone** - Bootstrap 4's class names that Bootstrap 5
  dropped no longer exist, and nothing aliases them. Rename them: `ml-*` / `mr-*` / `pl-*` / `pr-*` to `ms-*` /
  `me-*` / `ps-*` / `pe-*`; `float-left` / `-right` and `text-left` / `-right` to `-start` / `-end`;
  `badge-<colour>` to `text-bg-<colour>` and `badge-pill` to `rounded-pill`; `custom-select` to `form-select`;
  `font-weight-*` to `fw-*`; `text-monospace` to `font-monospace`; `sr-only` to `visually-hidden`; `btn-block` to
  `d-block w-100`; `form-row` to `row gx-2`; `dropdown-menu-right` to `dropdown-menu-end`. A checkbox or switch drawn
  as IRIS draws its own, in place of `custom-control custom-checkbox` / `custom-switch`:
  `<div class="iris-check"><input type="checkbox" class="form-check-input" id="x"><label class="form-check-label" for="x">...</label></div>`
  (add `form-switch` to the `div` for a switch).
- **A button or text inside an input group sits apart from its field** - `.input-group-prepend` and
  `.input-group-append` are gone: put the button or the `.input-group-text` in the `.input-group` itself, which joins
  its children.
- **Bold text a little bolder** - `.fw-bold` is Bootstrap 5's 700; IRIS's theme drew it at 600, which is
  `fw-semibold` now.
- **A 404 for `js/plugin/datatables/dataTables.bootstrap4.min.js` or `css/buttons.bootstrap4.min.css`** - IRIS's
  layouts load `dataTables.bootstrap5.min.js`, and the pages with export buttons `css/buttons.bootstrap5.min.css`:
  remove the old links, or load the new names on a page that uses no layout. A table's container class is
  `dt-bootstrap5`, so a rule of yours on `.dt-bootstrap4` no longer matches.
- **A tab or nav link of yours changed colour** - Bootstrap 5 colours `.nav-link` itself, and IRIS restates the nav
  colours for it, so a `.nav-link` (a `<button class="nav-link">` too) inside a block whose links you colour with a
  rule such as `.my-panel a { color: ... }` takes the nav colours: add `.my-panel .nav-link` to the rule.
- **A Bootstrap 5 class IRIS does not use draws as Bootstrap 5.3 draws it** (`.btn-close`, `.form-floating`,
  `.form-range`, ...). Kept as IRIS's own: `.close`, `.form-group` and `.placeholder` (Bootstrap 5's loading
  placeholder of that name is undone). A `.form-check-input` keeps the browser's own checkbox, and Bootstrap 5's
  gutter classes have no effect: rows keep the 30 px gutter (`gx-2` is IRIS's 10 px form row).

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.34.0 entry lists every rename.

### A 404 for `bootstrap.min.js`, or a dialog, menu or tooltip of your own stopped working, after IRIS-NG-v2.33.0

Since `IRIS-NG-v2.33.0` Bootstrap's script is Bootstrap 5.3 ([Development Guide](Development-Guide#bootstraps-script-is-53-bootstrap_defaultsjs));
its stylesheet was still 4.6.2 (5.3 since `IRIS-NG-v2.34.0`, above). A page, template or module of your own can meet
these differences:

- **A 404 for `js/core/bootstrap.min.js` or `js/core/popper.min.js`** - the files are gone, and `window.Popper`
  with them. IRIS's layouts load `js/core/bootstrap.bundle.min.js` (Popper 2 inside) and then
  `js/iris/bootstrap_defaults.js`; a page that does not use a layout links both, the bundle first.
- **A toggle, close button, tooltip or popover of yours does nothing** - Bootstrap 5 reads `data-bs-*` attributes
  only. Rename `data-toggle`, `data-target`, `data-dismiss`, `data-backdrop`, `data-content`, `data-placement`,
  `data-trigger`, `data-html` and `data-keyboard` to `data-bs-toggle`, `data-bs-target`, and so on.
- **A dialog of yours no longer opens** - `.modal({show: true})` and `.modal()` open nothing: call `.modal('show')`.
  An options object such as `{backdrop: 'static'}` applies only when the instance is made, so pass it on the first
  call, or set `data-bs-backdrop` on the dialog.
- **`$(...).modal is not a function`** (or `tab`, `tooltip`, `popover`, `dropdown`, `collapse`) - Bootstrap 5 adds
  its jQuery plugins at DOMContentLoaded, so a call in an inline script that runs while the page is still parsing
  finds none. Wait for `DOMContentLoaded`, or call Bootstrap's own API, which is there as soon as the bundle has
  run: `bootstrap.Tab.getOrCreateInstance(el).show()`.
- **`$(el).data('bs.modal')` is undefined** - Bootstrap 5 keeps its instances itself:
  `bootstrap.Modal.getInstance(el)` (and `Tooltip`, `Popover`, `Dropdown`, ...).
- **Escape in a menu inside a dialog of yours leaves the dialog open, the arrow keys move between tabs, and
  closing a dialog over another keeps the page behind them from scrolling** - Bootstrap 5.3's own behaviour.
- **A check on `$.fn.tooltip.Constructor.VERSION`** reads `5.3.9`.

### A 404 for `bootstrap-select.min.js`, or a picker of your own changed, after IRIS-NG-v2.32.0

Since `IRIS-NG-v2.32.0` the select pickers are drawn by Tom Select behind `js/iris/picker_compat.js`
([Development Guide](Development-Guide#pickers-are-tom-select-behind-the-plugins-api-picker_compatjs)). A page, template
or module of your own can meet these differences:

- **A 404 for `js/plugin/select/bootstrap-select.min.js`, `js/plugin/select/ajax-bootstrap-picker.js`,
  `css/bootstrap-select.min.css`, `js/plugin/select/bootstrap-multiselect.min.js` or
  `css/bootstrap-multiselect.min.css`** - the files are gone. IRIS's layouts load
  `js/plugin/tom-select/tom-select.complete.min.js`, `js/iris/picker_compat.js` and `css/picker_compat.css`, which
  keep `$.fn.selectpicker`, `$.fn.ajaxSelectPicker` and `$.fn.multiselect`; a page that does not use a layout links
  them after jQuery, Tom Select first, and a page with a multiselect also links `css/multiselect_compat.css`.
- **A rule or script of your own on `.bootstrap-select button.dropdown-toggle` or `button.multiselect` no longer
  reaches the control** - the control is a `<div>` now. Write `.bootstrap-select > .dropdown-toggle` or
  `.multiselect.dropdown-toggle`.
- **`Unknown method: <name>`**, or an option of a picker of yours that does nothing - `picker_compat.js` gives the
  three plugins the options and methods IRIS uses. A picker without a search box was not compared, and
  bootstrap-select's `data-content` and `data-icon` are not drawn.
- **Names in an ajax search of yours show `&lt;`, `&gt;` or `&amp;`** - the entries `preprocessData` returns are
  written as text now: return the names as they are, unescaped.
- **A check on `$.fn.selectpicker.Constructor.VERSION`** reads `1.13.18-iris`.

### A 404 for `bootstrap-notify.min.js`, or a toast of your own lost its formatting, after IRIS-NG-v2.31.0

Since `IRIS-NG-v2.31.0` the toasts are IRIS's own
([Development Guide](Development-Guide#toasts-are-iriss-own-iristoast-and-notify)). A page, template or module of your
own can meet these differences:

- **A 404 for `js/plugin/bootstrap-notify/bootstrap-notify.min.js`** - the file is gone. IRIS's layouts load
  `js/iris/toast.js`, which keeps `$.notify`; a page that does not use them links `js/iris/toast.js` after jQuery
  instead.
- **Bold text, links or other markup in a `$.notify` title or message show as plain text** - `$.notify` shows markup
  as its text (a `<p>` stays a paragraph).
- **`url`, `target`, an image icon or the progress bar no longer work** - `$.notify` does not support them, nor
  `newest_on_top`.
- **A rule of your own on `.alert[data-notify]` no longer reaches a toast** - a toast is `.iris-toast` now
  (`.iris-toast-success`, `.iris-toast-danger`, ...).
- **A toast stays on the screen while the mouse is over it** - new in `IRIS-NG-v2.31.0`: the countdown stops while the
  mouse or keyboard focus is on a toast, and goes on when they leave.

### A 404 for `atlantis.css`, or a page of your own lost its look, after IRIS-NG-v2.30.0

Since `IRIS-NG-v2.30.0` the theme is IRIS's own ([Development Guide](Development-Guide#the-theme-is-iriss-own-cssiris-themecss-and-jsiristhemejs)).
A page, template or module of your own can meet these differences:

- **A 404 for `css/atlantis.css`, `js/atlantis.min.js` or `js/plugin/jquery-scrollbar/jquery.scrollbar.min.js`** -
  the files are gone. Link `css/iris-theme.css` and `js/iris/theme.js` instead. A page that called `.scrollbar()`
  gets `scrollbar is not a function`: drop the call - an element with `overflow: auto` scrolls natively.
- **An element of your own lost its style** - `iris-theme.css` keeps only the Atlantis rules that can style what IRIS
  renders, so a class of the theme's that IRIS never used (its pricing cards, mail and kanban widgets, `avatar-xxl`,
  colour variants such as `card-primary`, animate.css effects such as `bounceIn`) has no rule any more. Copy the rule
  from 2.29.0's `atlantis.css` into a stylesheet of your own.
- **A ring around a button or a link after pressing Tab** is the keyboard focus ring, new in `IRIS-NG-v2.30.0`; a
  mouse click shows none.

### A module or script of your own fails after IRIS-NG-v2.29.0

Since `IRIS-NG-v2.29.0` IRIS talks to PostgreSQL through psycopg 3 instead of psycopg2. IRIS itself, its bundled
modules and its API behave as before; code of your own that runs inside the app or worker containers (a module, a
script run with `docker exec`) can meet these differences:

- **`ModuleNotFoundError: No module named 'psycopg2'`** - psycopg2 is no longer installed. Use IRIS's database
  session (`from app import db`), or import psycopg 3 (`import psycopg`).
- **`operator does not exist: boolean = character varying`** - a text value compared with a boolean column
  (`ServerSettings.enforce_mfa == "false"`). Compare it with `True` / `False`. Text compared with an integer, numeric
  or date / time column still works: IRIS gives such text the column's type.
- **`could not determine data type of parameter $1`** - a raw SQL parameter where PostgreSQL cannot tell its type
  from where it stands, such as the argument of a function that takes any type (`pg_typeof(:v)`). Cast it:
  `CAST(:v AS text)`.
- A raw SQL query (`db.session.execute(text(...))`) returns a `bytea` column as `bytes` (it was a `memoryview`) and
  an `inet` column as an `ipaddress` address (it was a `str`). IRIS's own tables hold no `inet` column.

### A file downloaded from the datastore will not open after IRIS-NG-v2.28.0

A datastore file marked as an IOC (password `infected` when none was given) or given a password downloads as
`<name>.zip`. Since `IRIS-NG-v2.28.0` a file stored from then on is encrypted with AES-256 (WinZip AES) instead of
ZipCrypto: open it with 7-Zip, or another tool that reads WinZip AES (by their documentation WinRAR and PeaZip do).
Info-ZIP `unzip` stops with `unsupported compression method 99` and Python's `zipfile` with `That compression method
is not supported`; by their documentation Windows Explorer's built-in zip folders and macOS Archive Utility cannot
open it either. The archive holds one file named by its SHA-256 - rename it after extracting. Files stored before the
update keep ZipCrypto and open as before.

### A field marked invalid shows a red circle, or its text stops short, on IRIS-NG-v2.26.0

On `IRIS-NG-v2.26.0` a field marked invalid - the fields a rejected save names, My settings → Change password's password
field when the two passwords differ - or valid took Bootstrap 4.6.2's validation style: a red circle in a text area's
corner, and a wider right padding, so the text ended 17 to 40 px sooner. `IRIS-NG-v2.26.1` draws it as before: only the
border turns red or green. Update with `scripts/update.sh --ref IRIS-NG-v2.26.1`; a browser picks up the stylesheet on
its next page load.

A field of your own whose right padding comes from a stylesheet of yours takes the padding `bootstrap_compat.css`
gives its kind while it is marked (Bootstrap 4.6 sets it with `!important`): restate yours as the
[Development Guide](Development-Guide#bootstraps-stylesheet-is-53-drawn-as-413-drew-it) describes.

### A page or style of your own looks different, or a button's cursor changed, after IRIS-NG-v2.26.0

`IRIS-NG-v2.26.0` moved Bootstrap's stylesheet from 4.1.3 to 4.6.2 (`css/bootstrap.min.css`, the same name), with
`css/bootstrap_compat.css` keeping 4.1.3's look for what IRIS uses. What a page or a module of your own may meet:

- **A Bootstrap class IRIS does not use draws as 4.6.2 draws it** (`.custom-range`, `.custom-file`,
  `.progress-bar`, input groups with `.has-validation`, ...). Restyle it in a stylesheet of your own, loaded after `bootstrap_compat.css`.
- **A cursor of your own on a button no longer shows** (the hand instead): Bootstrap 4.6 sets `cursor: pointer` on
  every enabled `<button>` and `[type="button"]` at a higher specificity than one class. Write the rule as
  `button.my-class, [type="button"].my-class`
  ([Development Guide](Development-Guide#bootstraps-stylesheet-is-53-drawn-as-413-drew-it)).
- **The browser's developer tools report `bootstrap.min.css.map` as missing:** the copied stylesheet names its source
  map, which IRIS does not serve - as for the other libraries copied from npm. Nothing on the page needs it.
- **`modal-dialog-scrollable`, `spinner-border` or `custom-switch` in a page of yours** now works as Bootstrap 4.6
  documents it; 4.1.3 had no rule for them.

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.26.0 entry lists every change.

### A 404 for `jquery.3.2.1.min.js`, or `sortable is not a function`, after IRIS-NG-v2.25.0

`IRIS-NG-v2.25.0` installs the select widgets, jQuery UI and the PNG export's library from npm (select2 4.1.0,
bootstrap-select 1.13.18, ajax-bootstrap-select 1.4.5, jQuery UI 1.14.2, html2canvas-pro 2.6.4). What a page or a
module of your own may meet:

- **A 404** for `/static/assets/js/core/jquery.3.2.1.min.js`: every page layout loads jQuery as
  `js/core/jquery.min.js` (the same jQuery 3.8.0 - the old name held whichever 3.x was installed) - remove the
  `<script>`, or load the new name on a page that uses no layout. The same for
  `js/plugin/jquery-ui-1.12.1.custom/jquery-ui.min.js` (now `js/plugin/jquery-ui/jquery-ui.js`, in every layout) and
  `js/plugin/html2canvas/html2canvas.min.js` (now `js/plugin/html2canvas-pro/html2canvas-pro.min.js`, which defines
  the same `html2canvas()`).
- **`$(...).sortable is not a function`** (or `droppable`, `selectable`, `slider`): the jQuery UI that IRIS builds
  holds draggable and resizable and the modules they need. Add the widget to `entries` of `jqueryUiJoinPlugin` in
  `ui/vite.config.js` (for example `'widgets/sortable'`) and rebuild the app image; the build adds the modules it
  needs ([Development Guide](Development-Guide#jquery-ui-is-iriss-build-of-the-widgets-it-calls)).
- **A select2 of yours that changed:** from 4.1.0-beta.1 to 4.1.0, select2 searches a multiple select in a text area,
  picks the highlighted option on Tab instead of only closing the list, and highlights a typed tag first in the
  results (its 4.1.0-rc.0 release notes). The options 4.1 removed or renamed (`containerCss`, `dropdownCss`,
  `initSelection`, `query`, `containerCssClass`) went in 4.1.0-beta.0, before the copy IRIS had.
- **`Cannot set properties of undefined (setting 'selected')`** in the console while an ajax picker of yours searches:
  its `preprocessData` changes the `<select>` (rebuilds it, or calls `selectpicker('refresh')` / `('val')`), which
  bootstrap-select 1.13.18 rejects in the middle of the picker's own update. Return the options instead
  ([Development Guide](Development-Guide#an-ajax-pickers-preprocessdata-returns-the-options-it-never-touches-the-select)).

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.25.0 entry lists every change.

### A 404 for `datatables.min.js`, or a table of your own changed, after IRIS-NG-v2.24.0

`IRIS-NG-v2.24.0` moved every table from DataTables 1.10.16 to DataTables 3.1.6 (with Buttons 4, Responsive 4, Select
4 and RowGroup 2), behind `js/iris/datatables_compat.js`, which keeps 1.10.16's look and behaviour. What a page or a
module of your own may meet:

- **A 404** for `/static/assets/js/plugin/datatables/datatables.min.js`: every page layout but the guest portal's
  already loads DataTables 3 (`dataTables.min.js`, `dataTables.bootstrap4.min.js` - `dataTables.bootstrap5.min.js`
  since `IRIS-NG-v2.34.0` - and the compatibility layer) -
  remove the `<script>`. The same for `buttons.html5.min.js` and `buttons.colVis.min.js` (the copy, CSV and
  column-visibility buttons are part of `dataTables.buttons.min.js` now), `dataTables.group.min.js` (RowGroup is
  `dataTables.rowGroup.min.js`) and `dataTables.cellEdit.js`, and for the stylesheets `css/dataTables.buttons.min.css`
  (then `css/buttons.bootstrap4.min.css`, `css/buttons.bootstrap5.min.css` since `IRIS-NG-v2.34.0`),
  `css/dataTables.select.min.css`, `css/dataTables.responsive.css` and
  `css/dataTables.group.min.css` (now `css/datatables_compat.select.css`, `.responsive.css` and `.rowgroup.css`).
- **`MakeCellsEditable is not a function`:** CellEdit is gone. A select with Confirm / Cancel in a cell is
  `IrisCellEdit.attach(table, {...})` from `js/iris/dt_cell_edit.js`
  ([Development Guide](Development-Guide#tables-are-datatables-3-drawn-as-datatables-11016-drew-them)).
- **A handler on `error.dt` that never runs:** DataTables 3 names the event `dt-error` - listen on `dt-error.dt`.
- **An export that starts some values with `'`:** a CSV button that sets no `exportOptions` of its own puts a `'`
  before a value that is not a number and starts with `=`, `+`, `-`, `@`, a tab or a carriage return, so a
  spreadsheet shows it as text instead of running it as a formula (Buttons 4's default). Set `exportOptions:
  {escapeExcelFormula: false}` on the button to export such values as they are.
- **A table of yours that looks or orders differently:** the compatibility layer gives every table 1.10.16's
  defaults, and an option the table sets itself wins over them.

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.24.0 entry lists every change.

### A 404 for `crypto.core.js`, or "Could not read the file" on the Process button, after IRIS-NG-v2.23.0

`IRIS-NG-v2.23.0` moved the in-browser MD5 of the Add Evidence and Edit evidence dialogs (their **Process** button)
from CryptoJS 3.1.2 to spark-md5 3.0.2. What you may meet:

- **A 404** for `/static/assets/js/core/crypto.core.js` or `crypto.md5.js`: both are gone, and `CryptoJS` is no
  longer defined on the Evidence page. On that page, `getMD5(blob[, progress])` works as before; elsewhere, load
  `/static/assets/js/plugin/spark-md5/spark-md5.min.js` (`SparkMD5`). A page that needs CryptoJS itself adds its own
  copy under `ui/public/assets/` and rebuilds the app image.
- **The button says "Could not read the file":** the file was removed, moved or changed after it was selected - a file
  on a removable drive or a network share that went away, or one still being written. Nothing is filled in; select the
  file again. Before 2.23.0 a removed file was recorded as an empty file, with size 0 and the MD5
  `d41d8cd98f00b204e9800998ecf8427e`, and no error: an evidence record holding that size and hash may be one - hash
  the file again.
- **The button went back to Process** while a file was hashing: another file was selected, Process was pressed again,
  or the dialog was closed. The earlier hash stopped and filled in nothing.

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.23.0 entry lists every change.

### A 404 for `sweetalert.min.js`, or a dialog of your own changed, after IRIS-NG-v2.22.0

`IRIS-NG-v2.22.0` replaced sweetalert 2.1.2 with sweetalert2 11 for every dialog, behind `js/iris/swal_compat.js`,
which keeps `swal()` working as it did. What a page or a module of your own may meet:

- **A 404** for `/static/assets/js/plugin/sweetalert/sweetalert.min.js`: remove the `<script>` - every page already
  has `swal` (and sweetalert2's `Swal`).
- **A dialog of yours that changed:** a call that passes `confirmButtonText`, `cancelButtonText` or
  `allowOutsideClick` now gets them (2.1.2 ignored them) - its button reads your label, and with
  `allowOutsideClick: false` a click outside no longer closes it. Remove the option to get the old behaviour. A
  dialog with more than three buttons shows the first and the last two (sweetalert2 has three places), with a
  warning in the console.
- **A style of yours that no longer applies:** the dialog keeps 2.1.2's class names for its parts (`.swal-modal`,
  `.swal-title`, `.swal-text`, `.swal-footer`, `.swal-button`, `.swal-button--confirm` / `--cancel` / `--danger`,
  `.swal-content__input`), but the backdrop is sweetalert2's `.swal2-container` (not `.swal-overlay`) and the icons
  are sweetalert2's (`.swal2-icon`).
- **An automated test that clicks a dialog's button and now and then cancels it instead:** wait for the dialog to be
  shown (`.swal2-popup.swal2-show`) before clicking. sweetalert2 lays a new dialog out invisibly for 10 ms before it
  animates in, and a click aimed in that moment can land on the backdrop, which dismisses the dialog.

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.22.0 entry lists every change.

### A 404 for a vis stylesheet or `moments.min.js`, or `eval` refused, after IRIS-NG-v2.21.0

`IRIS-NG-v2.21.0` replaced vis 4.21 with vis-network 10 (the case Graph tab, the alert graph) and vis-timeline 8
(the visual timeline), and dropped `'unsafe-eval'` from the Content-Security-Policy. What a page, a module or a
client of your own may meet:

- **A 404** for `/static/assets/css/vis.min.css`, `css/vis.graph.css`, an image in `css/img/network/` or
  `js/core/moments.min.js`: the new builds carry their own styles and images - remove the link. `window.moment` is
  no longer defined on any page; on the visual timeline vis-timeline's own is `vis.moment`, and a page of yours that
  needs moment adds its own copy under `ui/public/assets/` and rebuilds the app image.
- **An `EvalError`** - in Chrome *Evaluating a string as JavaScript violates the following Content Security Policy
  directive because 'unsafe-eval' is not an allowed source of script* - from a script of yours that calls `eval` or
  `new Function`. Rewrite it. If you cannot, add `'unsafe-eval'` back to `script-src` in `docker/nginx/nginx.conf`
  (and `nginx-newui.conf`) and rebuild the nginx image - every page then allows it again.
- **A graph tooltip or `title` that looks wrong:** `GET /case/graph/getdata` and `GET /alerts/similarities/<alert_id>`
  send each `title` as the stored text with `\n` line breaks, no longer escaped HTML with `<br>`. Show it as text
  (`textContent`); a client that put it into `innerHTML` must escape it first. A vis-network graph of your own shows
  a string `title` as text: pass an element to show markup.

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.21.0 entry lists every change.

### A 404 for a static file, or `WebFont is not defined`, after IRIS-NG-v2.20.0

`IRIS-NG-v2.20.0` removed 46 files under `/static/assets/` that nothing in IRIS loaded, and the script tags of
libraries no page called. A template or module of your own that still loads one of them gets a 404 in the browser
console, and code that calls one stops with a `ReferenceError`:

- **`WebFont`** (`js/plugin/webfont/webfont.min.js`, webfontloader): nothing needs it - each layout links
  `/static/assets/css/fonts.css` in its `<head>`, which declares every font. The `wf-*` classes it set on `<html>`
  are gone too.
- **`TL`** (TimelineJS3: `js/timeline.js`, `css/timeline.css`), **`Sortable`** (`js/plugin/sortable/sortable.js`),
  the bootstrap datepicker's **`$.fn.datepicker`** (`js/core/bootstrap-datetimepicker.min.js`) and DataTables'
  **`print`** button type (`js/plugin/datatables/buttons.print.min.js`): no longer served.
- **`CryptoJS`** was then loaded only on a case's Evidence page, and `/static/assets/js/core/crypto.core.js` and
  `crypto.md5.js` were still served for a page of your own; `IRIS-NG-v2.23.0` removed both
  ([above](#a-404-for-cryptocorejs-or-could-not-read-the-file-on-the-process-button-after-iris-ng-v2230)).
- **`js/plugin/vis/vis.min.js`**, the full vis bundle, is gone: a network graph loads `vis-network.min.js`, a
  timeline `vis.graph.js` (both in `js/plugin/vis/`).

The [CHANGELOG](../blob/main/CHANGELOG.md)'s 2.20.0 entry lists every removed path. If a page of yours needs one of
these files, add your own copy under `ui/public/assets/` and rebuild the app image.

### A chart of your own stops drawing, or looks different, after IRIS-NG-v2.19.0

`/static/assets/js/core/charts.js` is Chart.js 4 since `IRIS-NG-v2.19.0` (2.9.4 before). A template or module of your
own that draws with it on Chart.js 2's options either fails - `"horizontalBar" is not a registered controller.` in
the browser console - or draws with Chart.js 4's defaults, because 2.x option names (`xAxes` / `yAxes`, a top-level
`legend` or `tooltips`, `cutoutPercentage`, `gridLines`, `fontColor`) are ignored without an error. Port the
options (see the [Development Guide](Development-Guide#charts-are-chartjs-4-drawn-as-chartjs-294-drew-them)) and load
`/static/assets/js/iris/chart_defaults.js` after `charts.js` for the 2.9.4 look.
`/static/assets/js/core/Chart.PieceLabel.min.js` is gone: a page that still loads it gets a 404.

### A task's details in DIM Tasks say it ran before IRIS-NG-v2.18.0

Expected for a task that ran before the update to `IRIS-NG-v2.18.0`. Until then celery stored each task's
result as a pickle; since then results are stored as JSON, and IRIS never unpickles a stored result (see the
[Development Guide](Development-Guide#celery-stores-task-results-as-json)). The DIM Tasks list still shows such a task's state, and its details show
the task id, when it finished and its state, with the note *This task ran before IRIS-NG-v2.18.0* in place of the
module's verdict and logs. celery's clean-up removes results more than a day old every day at 04:00 UTC, so these
tasks leave the list within two days of the update; tasks that run after it show their details as before. The same
note appears for a stored result that cannot be read at all.

### `Failed to add missing column` at the first start of IRIS-NG-v2.18.0

At its first start celery 5.7 adds two empty columns, `children` and `stamps`, to its own table `celery_taskmeta`
in the `iris_tasks` database. The app and both workers start together, so a process can find a column another one
has just added and log a warning such as `Failed to add missing column 'children' to table 'celery_taskmeta'. To
enable storing task children, execute: ALTER TABLE ... Error: ... already exists`. When the error says *already
exists* there is nothing to run: the column is there. Any other error means the column was not added - run the
statement the warning names against the `iris_tasks` database.

### After going back to 2.17.x, a task's details in DIM Tasks fail to open

celery 5.6, which 2.17.x and earlier run, cannot read the results 2.18.0 stored as JSON, so opening the details of
a task that ran on 2.18.0 fails. The DIM Tasks list still loads and the workers keep working; the daily clean-up
removes those results within two days, and updating to 2.18.0 again opens them.

### A date sent without a time is now stored as midnight

Since `IRIS-NG-v2.17.0` (marshmallow 4) a date-time field also accepts a date alone and reads it as midnight
(`2026-11-24` becomes `2026-11-24T00:00:00`), a date and an hour (`2026-11-24T10`), the basic format
(`20261124T100000`) and an ISO week date (`2026-W48-2`); a case's open and close dates also take `20261124` and
`2026-W48-2`. Before, each was refused with *Not a valid datetime.* or *Not a valid date.*. An API client or a
workflow that relied on that refusal to catch a missing time now stores midnight: send the full date and time. A
timeline event's date keeps the format it had.

### Boot fails with `Can't locate revision <hex>`

You are running 1.4.x code against a database that version 2 has already migrated. The
v2 migrations are one-way — the choices are completing the upgrade, or restoring the
pre-upgrade database backup. Full procedure and rollback commands:
[Upgrading to Version 2](Upgrading-to-Version-2).

The same error appears when a version 2 install goes back to an earlier release after an update that ran a
migration - for example `IRIS-NG-v2.48.0` on a database that `IRIS-NG-v2.49.0` moved to `f2c7a9e4b6d1`: the earlier
code does not know the newer revision. Restore the dump taken before the update (`scripts/update.sh` writes one
into `backups/`) and start the earlier release, or update to the newer release again.

### `git pull` fails with `Need to specify how to reconcile divergent branches`

`main` is published as a sanitized snapshot whose history can be replaced, so a clone's
history diverges from it. Update with:

```bash
git fetch --all
git reset --hard origin/main
```

This discards local edits to tracked files; `.env`, certificates and the database live
outside the tracked tree and are untouched. `scripts/update.sh` (since `IRIS-NG-v2.4.0`)
does the same with a backup first — see [Getting Started](Getting-Started#upgrading-iris-ng).

### `scripts/update.sh` stops with "the working tree has local edits to tracked files"

Something tracked by git was changed in place — usually a compose file or an nginx
conf edited by hand. The reset would silently throw that away, so the script refuses.
Move the change into an override file (`IRIS_COMPOSE_EXTRA="-f my.override.yml"`),
commit or stash it, or pass `--discard-local` when you mean to drop it. Untracked files
(`.env`, `backups/`, certificates) never trigger this, and since `IRIS-NG-v2.14.0` neither
does the script's own file, so fetching a newer `scripts/update.sh` over the old one before
running it (see [Getting Started](Getting-Started#upgrading-iris-ng)) is fine.

### `scripts/update.sh` stops with "the app did not report ready"

The containers were rebuilt but the app never logged its ready line within the wait
(ten minutes by default; `IRIS_READY_TIMEOUT=1200` for slow hosts). The script prints
`docker compose ps` and the app's last log lines: a failed migration shows there. The
checkout is already on the new version; fix the cause and run
`docker compose -f docker-compose.dev.yml up -d --force-recreate app worker ai_worker`,
or go back by restoring the dump the script wrote to `backups/` (the restore command is
in its output) and resetting the checkout to the previous commit named in the dump's
file name.

### Workers restart in a loop after an update: `transient_nonexcl_queues` is deprecated

The worker and AI worker logs repeat
``Queue.declare: (541) INTERNAL_ERROR - Feature `transient_nonexcl_queues` is deprecated``
and stop with `RestartFreqExceeded`; the broker's log says the feature "is not permitted
anymore". Pages load, but no module hook, import, AI job or mail poll runs.

**Cause:** an app image older than `IRIS-NG-v2.14.0` against RabbitMQ 4, the broker of the
compose files and the Helm chart since `IRIS-NG-v2.14.0`. RabbitMQ 4 refuses the temporary
queues those workers declare for remote control and events; `IRIS-NG-v2.14.0` declares them
exclusive. It happens when an older image is pinned with the newer compose files or chart
(`APP_IMAGE_TAG` in `.env`, or `irisapp.tag` / `irisworker.tag` / `irisaiworker.tag` on Helm).

**Fix:** run the app image of the same release as the compose files or chart — remove the
pin. Going back to an earlier release means its compose files too, which name RabbitMQ 3.13.

### After an upgrade, background tasks fail but the app looks fine

Typical shape: a module hook or a case-create task fails with a SQLAlchemy
`NotImplementedError` somewhere inside `_indexes_for_keys`, *before* any module code runs.
Pages load, the API answers, only background work breaks.

**Cause:** `worker` and `ai_worker` are still running the previous image while `app` was
recreated. Each worker caches its Python imports independently, so a stale worker holds an
ORM mapper state that no longer matches the new `app`.

**Fix — `--build` alone is not enough:**

```bash
docker compose -f docker-compose.dev.yml up -d --build --force-recreate
```

Confirm by comparing container IDs before and after, not by reading logs. A container that
was not recreated will happily log nothing unusual.

**Three-way discriminator** when a hook task fails:

| Message | Cause |
|---|---|
| `NotImplementedError` in `_indexes_for_keys`, before the module runs | app/worker code skew — recreate |
| `PGRES_TUPLES_OK and no message from the libpq` on a commit, under load | Celery fork-safety — fixed since `IRIS-NG-v1.0.0` |
| `PendingRollbackError` at `task_hook_wrapper`'s `db.session.commit()` | A module hit a database error and did not roll back — see below |
| The app's own list pages also return 500 | Schema skew, not a worker problem |

### AI jobs stay queued and module hooks never run, though every container is Up

The AI panels sit on *Queued — position #N*, webhooks and MISP sync stop, and the scheduled
tasks (the mail poller included) do nothing - while `docker ps` lists every container *Up*.
Ask the broker who consumes:

```bash
docker exec iriswebapp_rabbitmq rabbitmqctl list_queues name messages_ready consumers
```

`0` consumers on `celery` or `ai_queue` means that worker's process is gone. Up to
`IRIS-NG-v2.16.0`, a worker that started before the database - after a host or Docker restart,
which starts every container at once - tried it three times within the same second, logged
`Failed to connect to database after 3 attempts.` and exited, and its container stayed *Up*.
Restart both workers; the work queued meanwhile then runs in order:

```bash
docker restart iriswebapp_worker iriswebapp_ai_worker
```

Since `IRIS-NG-v2.16.1` the app and the workers wait for the database at start
(`DB_RETRY_COUNT` tries, `DB_RETRY_DELAY` seconds apart: 30 and 2 by default, so at least a
minute), and a process that exits stops its container, which the restart policy starts again.

**AI jobs that can never run.** A job whose queue message is gone (its worker was down, or the
broker was recreated with messages on it) stays `queued` in the database. Once both queues
have a consumer and `ai_queue` shows no messages, cancel what is left - a cancelled job's
message, should one still arrive, is skipped:

```bash
docker exec iriswebapp_db psql -U postgres -d iris_db -c \
  "update ai_job set state='cancelled', finished_at=now() where state='queued' and submitted_at < now() - interval '1 hour';"
```

Since `IRIS-NG-v2.16.1` such rows no longer push new jobs back: the queue position counts only
the jobs submitted in the last 24 hours.

### `PendingRollbackError`, with the original error quoted inside it

The traceback names `task_hook_wrapper`, so it reads like a core failure. It is not. A
module hit a database error, caught it, and left the shared session in a failed-flush
state; core then commits that same session immediately after the hook returns, and *that*
is the commit you see in the traceback.

**The real error is the one quoted as "Original exception was:" further down.** Read that,
not the top frame.

Consequence to be aware of when triaging: because the session is shared, a single object
that could not sync fails the *whole* hook task, not just itself.

Fixed for the bundled MISP modules in `IRIS-NG-v1.3.0`, which rolls back per item. (The
fix was written for `IRIS-NG-v1.2.3`, but that version was never tagged and no image was
ever built for it, so `IRIS-NG-v1.3.0` is the first release that carries it.) If you
see this from a third-party or custom module, that module needs a `db.session.rollback()`
on its failure path.

### `ImagePullBackOff` after installing the Helm chart from a clone

The chart derives its image tags from `appVersion`. If you cloned `main` at a moment when
its declared version had not been tagged, Kubernetes is asking for images that were never
built — the version exists in the files and nowhere else.

**Fix:** install from a release asset rather than a working tree.

```bash
helm install iris-ng https://github.com/zach115th/iris-ng/releases/download/<TAG>/iris-web-<ver>.tgz
```

Every published release attaches a chart whose image tags match its own images. See
[Kubernetes](Kubernetes).

### Every page answers 404 through the Helm chart's Ingress

Charts before `1.14.0` route `/(.*)`, an ingress-nginx regular expression that other
controllers read literally — on Traefik nothing matches. Chart `1.14.0` routes `/` with
`pathType: Prefix` for any controller. Upgrade the chart and copy its `ingress` section into
your values file; see [Kubernetes](Kubernetes#upgrading-the-chart).

---

## Browser-side messages that mean something else

### `Unexpected token '<', "<!doctype"... is not valid JSON`

**This is never a JavaScript parsing bug.** The server returned an HTML error page and the
client tried to parse it as JSON. Something threw on the server.

```bash
docker logs --tail 30 iriswebapp_app
```

### `DataTables warning: table id=... - Ajax error`

Same class of problem — the endpoint behind the table returned 500. The warning names the
table, which is never where the fault is. Check the log. Since `IRIS-NG-v2.24.0` (DataTables 3)
the same failure reads `... - Invalid JSON response` when the error reply is not JSON - an HTML
error page, for instance.

On `/manage/modules` specifically, this has one recurring cause: a module configuration
entry missing required keys, which raises `KeyError` while listing modules. Hand-editing
`iris_module.module_config` in the database is the usual way to produce one — an entry needs
every field (`param_name`, `param_human_name`, `type`, `default`, `mandatory`, `section`),
not just a name and a value.

### Every task in the DIM Tasks list shows a red ✗

**Fixed in `IRIS-NG-v1.3.0`.** (The fix was written for `IRIS-NG-v1.2.3`, which was never
tagged and produced no image, so v1.3.0 is the first release carrying it.) Before that, the
list showed the failure icon on *every*
task, successful ones included — the state it compared against was a raw result blob rather
than the task's status, so it never matched. The list was not reporting a problem; it could
not report anything else.

**Trust the task modal, not the list icon**, on any version. Click the task: *Task state*
is celery's view, and *Success* is what the module itself reported. (A task that ran before
`IRIS-NG-v2.18.0` shows a note instead: see [that entry](Troubleshooting#a-tasks-details-in-dim-tasks-say-it-ran-before-iris-ng-v2180).)

Those two are genuinely different, which is worth knowing even after the fix. **The list
icon reflects the task, not the module inside it** — a task can complete normally while the
module it ran reports a failure, so a green check plus `Success: Failure` in the modal is a
coherent combination, not a contradiction. The module's verdict is only available in the
modal.

### A list page is blank and permanently shows "Updates available"

A JavaScript exception during rendering aborted before the code that clears the banner ran,
so the banner is stuck as a side effect rather than a real state mismatch. Open the browser
console: the first error is the actual fault. Typically a renderer assuming a nested object
exists on a row where it is `NULL`.

### `400 Invalid CSRF token` on a POST that looks correct

The validator reads the token as a **form or JSON body field** and never looks at the
`X-CSRFToken` header. Sending only the header fails. Details and the correct pattern for
both JSON and multipart bodies:
[Development Guide → CSRF](Development-Guide#csrf-on-multipart-requests).

Since `IRIS-NG-v2.15.5` a request that is not signed in gets `401 Authentication required`
before the CSRF check runs, so `400 Invalid CSRF token` always means a signed-in session
whose request lacks the token or carries a stale one (reload the page). An expired session
used to get the CSRF error and now gets `401`.

---

### `414 URI Too Long` for a very long link or API request

The app server refuses a request line - the method, the path and the query string together -
longer than 4094 bytes. Since `IRIS-NG-v2.14.1` (gunicorn 27) it answers `414 URI Too Long`;
before, the same request answered `400 Bad Request` with "Request Line is too large". Nothing
that worked before is refused now. Send long values in a POST body instead of the query
string, or shorten the filter or search the link carries.

---

### `413` "The request is too large: this route accepts at most 32 MB"

Since `IRIS-NG-v2.15.5` the app refuses a request body over 32 MB on every route that does
not take files or an import. The usual cause is an API client - an n8n workflow posting an
alert with very large content, say. Set `IRIS_MAX_REQUEST_MB` in `.env` to a larger whole
number of MB and recreate the app and both workers (`docker restart` does not re-read
`.env`); see [Security → Request size limit](Security#request-size-limit-iris_max_request_mb).
A `413 Request Entity Too Large` page from nginx instead is nginx's own 100 MB limit, which
the variable does not change.

## Assets

### A changed Compromise Status reverts after *Save Changes* on the Assets page

On `IRIS-NG-v2.4.1` and earlier, the Assets page's inline editor saved every field except
the Compromise Status of an asset that already had one: the save helper wrote the asset's
existing status back over the form's value, the request succeeded, and the list re-read the
old status from the server. Fixed in `IRIS-NG-v2.4.2` (an image rebuild, since the page
script is baked). On an older version, the **Full editor** link under the form opens the
legacy asset modal, whose save carries the status you pick.

## Vulnerabilities, asset flags and decisions

### *Fill from cve.org* or *Sync* fails

The message names the cause (the API's `data.reason`):

- **"cve.org lookups are turned off"** (409) — Server settings → System → *Look up CVEs on
  cve.org* is off; turn it on, or fill the entry by hand.
- **"cve.org could not be reached"**, **"answered HTTP …"** (502) — the instance cannot
  reach `cveawg.mitre.org`. Set the proxy on Server settings → General; the request gives
  up after 15 seconds.
- **"cve.org has no record for …"** (404) — the id is not a published CVE record (a typo,
  or an id reserved but not published yet).
- **"cve.org lookups take a CVE id"** (400) — only CVE ids are looked up; GHSA and vendor
  advisories are filled by hand.

### "Choose the case asset this vulnerability is on."

Every case finding names its asset; record the vulnerability on the Vulnerabilities tab
of the asset it was found on (create the asset first if the case has none). To see the
whole case, use the catalogue's Case filter.

### There is no *+ Record vulnerability* button, or no *+ Flag*

Recording or changing a finding, and setting or removing a flag, need **full access** to
the case; with read access the tabs are read-only.

### An API client's flag list has no in-use counts

Since `IRIS-NG-v2.16.10` `GET /api/v2/manage/asset-flags?counts=true` adds `in_use_count` for server
administrators only: the counts span every case, those the caller cannot open included. Settings → Asset flags,
which shows them, is an administrator's page.

### A flag that requires a decision offers no decision

The form lists only **approved** decisions of a war room that the case is attached to and
**you belong to**, deciding for the whole room, for that case or for that asset. A
proposed decision does not count until it is approved, and a decision scoped to another
case or asset does not apply. Record one on the room's Decisions tab.

### Deleting a decision fails with "is cited by …"

A decision cited by an asset flag or a vulnerability finding cannot be deleted; the
message counts both. Clear those flags and findings' decision, or supersede the decision
with a new one.

### *Approved* cannot be chosen when proposing a decision

The *Status* field locks on *Pending* as soon as an approver is ticked: with approvers,
their votes decide. Untick them to record a call already made as approved.

### Recording a decision as approved answers "Only a lead or the owner can record a decision as approved."

Only a lead, or the decision's owner, may record it approved. The proposer is the owner
by default; naming another member as owner while proposing hands that right to them.

### *From chat* no longer lists a `/decision` message, or `/decision` answers with a note instead of a D-number

Since `IRIS-NG-v2.38.1` a responder's or lead's `/decision` is added to the register as it is posted, so *From
chat* lists only the ones not registered yet: a guest's, and those posted before the update. Look for it on the
Decisions tab, or follow the message's *decision D-n* chip. When the message box says *Posted to the chat; not added
to the Decisions tab:* and a reason, the message was posted and the register refused it - for an administrator who
is not a member of the room, *The owner must be a member of the war room.*: join the room, or have a member register
it with *From chat*. An integration that registered its own `/decision` messages with `POST …/decisions` and
`chat_message_id` now gets 409 on that call: the decision exists already, and the message's reply names it
([API Reference](API-Reference#changed-in-iris-ng-v2381)).

### The Board shows fewer cases, assets or vulnerabilities than the room holds

The Board's figures cover the attached cases **you** can open; room membership grants no
case access. A colleague with access to more cases sees larger figures on the same board.
The Scope tab lists the same assets and counts the cases it leaves out.

### Needs attention does not list an asset I expected

The panel lists what nobody has acted on yet. A compromised asset leaves it as soon as it
carries any flag — a status flag such as *Isolated* is enough — and an exception flag stays
only while it cites no decision. The [Scope](War-Rooms#scope) tab's *Compromised* chip lists
every compromised asset, flagged or not; combine it with the flag picker to find the ones
not done yet.

## War rooms

### "Only a lead can change a team that carries a room role."

Since `IRIS-NG-v2.39.0` a lead can give a team a room role, and its members act with it when it is higher than
their own - so only a lead may change who is in such a team, delete it or change its role. A team without a
role keeps the old rule: responders and guests manage it.

### A guest sees only some topics, or no Cases tab

Since `IRIS-NG-v2.39.1` a lead chooses what each guest reads: *Only these topics* hides every other Stream topic
from that guest, and *Room only* hides the attached cases (the Cases tab and the linked case timelines, tasks and
notes). A lead changes it with **Access** on the guest's row in the Members tab; the guest's next request reads
the new choice ([Guest Portal](Guest-Portal#what-a-guest-reads)).

### "You cannot post in #..."

The guest reads only some topics (since `IRIS-NG-v2.39.1`), and that one is not among them - the same answer
whether the topic is live or archived. A lead adds the topic with **Access**; a topic the guest starts itself is
its own.

### "Not emailed: @... - they do not read #..."

You mentioned a guest (or a team with a guest in it) in a topic that guest does not read (since
`IRIS-NG-v2.39.1`): the message is posted, and that guest is not emailed about it. Members are notified as usual.

### A poll is missing from a topic, or a vote is refused: "Topic #... is archived"

Since `IRIS-NG-v2.39.1` a poll belongs to the topic it was started in: it shows when that topic shows and is
hidden with it, and once the topic is archived its polls are read-only like its messages. Polls from before
2.39.1 have no topic and show in every topic.

### A guest cannot post: "Insufficient room role"

The guest is an observer (since `IRIS-NG-v2.39.0`): the lead chose **Observer** at the invitation or with **Make
observer**. A lead makes them a responder with **Make responder** in the members list, or puts them in a team
that carries the responder role.

### "You can read this room but are not a member of it: a lead can add you."

The user reads the room through the `war_rooms_read_all` permission (since `IRIS-NG-v2.39.0`), which opens every
room for reading and changes nothing in any of them. To take part they need to be a member: a lead adds them.

### A copy from the Scope tab asks you to confirm that it "spans N customers"

The assets or IOCs, the target cases, or a registry entry's own customer belong to more
than one customer, and the server refuses such a copy until it is confirmed (a 409 naming
the customers). *Share across customers* in the dialog sends it again. Confirm only when the data may be
shared between those customers — the same call as attaching their cases to one room.

### Part of a Scope selection comes back "You cannot change case #N"

Every [Scope](War-Rooms#scope) change needs full access to the case it touches; the room
role is not enough (membership is not case access). The rest of the selection was applied.
Ask for access to that case, or have someone who holds it make the change.

### The Scope export left IOCs out, or says "Nothing to export"

The count after the download says how many were left out. The blocklist and the CSV leave
out TLP:RED unless *Include TLP:RED* is ticked; STIX 2.1 takes only TLP:GREEN and
TLP:CLEAR, whatever is ticked, so an IOC with no TLP stays out of it. *Nothing to export*
means every IOC you can see was left out.

### A file will not attach: "A file can be 25 MB at most"

A stream message takes ten files of 25 MB each at most. Since `IRIS-NG-v2.12.0`, put a larger
file (up to 100 MB) in the room's [Datastore](War-Rooms#datastore) and paste its *Copy as Markdown
link* into the message; otherwise keep it in a case's datastore and link the case.

### The Activity panel does not show events I expected

*Activity settings* decide where each lane goes: a lane set to *Chat* shows in the
conversation, one set to *Off* nowhere. *Quiet mode* hides case "updated" lines, and the
bell on a line may have muted that kind of event, that case or that lane — the settings
list every mute. Case activity covers only the attached cases you can open. The settings
follow your profile into every room.

### No notification arrives for replies in a thread

You follow a thread when you wrote its first message or replied in it, or chose *Follow*;
*Unfollow* stops it. The event is *A reply in a war-room thread you follow* (in-app by
default, email off, under your notification preferences), and someone who has left the room
is no longer told.

### A staged object stays in Staging after *Push*

Since `IRIS-NG-v2.16.10` a push removes the row only when every case it targets holds the object and is one you
can open. A target case you cannot open keeps the row, for a member who can push it there: the push no longer
tells you whether that case already holds the object. Push it into your own cases and leave the row, or ask
someone with access to the other case. See [Staging](War-Rooms#staging).

### A file of a deleted Stream message answers 404 or will not attach again

Since `IRIS-NG-v2.16.10` a file that only deleted messages carry goes with them: its address
(`GET /api/v2/war-rooms/<id>/files/<file_id>`) answers 404, and a message naming it is refused with *An attachment
is not a file of this room*. The deleted message is kept for the record and read by nobody - the message list, the
decision register's *From chat*, the AI room summary and SitRep drafts leave it out too. Upload the file again to
share it. A file another message still carries is unchanged.

### A reaction or a thread rename answers "Topic #... is archived - it is read-only"

Since `IRIS-NG-v2.16.10` an archived topic refuses reactions and thread renames, as it refused new messages and
edits. A lead or the topic's creator restores it from *Archived*; deleting a message there is still allowed.

### A room is missing from the War Rooms list

The sidebar's category is remembered in your browser: pick *All*. The status chips and the search
box filter too. An archived room waits in the *Archived* section at the bottom of the page, which
follows the same category and chip; a lead brings it back with *Restore*. A room you are not a
member of is not listed (a server administrator sees every room).

### Copy to a case: "You need full access to case #N to add files to it"

Copying a datastore file or a Stream attachment into a case needs full access to that case, and the
case must be attached to the room ("Case #N is not attached to this room"); read-only access is not
enough. The dialog lists only the attached cases you can open, and observers and guests have no
*Copy to a case*.

### A datastore upload fails: "A file can be 100 MB at most"

The room's datastore takes files of 100 MB at most, 20 at a time.

### "Only the person who created this folder, or a lead, can delete it"

A datastore file or folder is deleted by whoever created it or by one of the room's leads. Deleting a
folder never deletes its files: they move up one level.

## Working timeline

### A large import sits on "Uploading + parsing…" for minutes

The server reads the whole file before it starts parsing, and the severity and date filters
apply only after that, so on an instance you reach over a network a full-host Hayabusa run
(hundreds of MB) spends most of its time uploading. On `IRIS-NG-v2.8.1` and earlier the
modal shows that one line for the whole import. Since `IRIS-NG-v2.8.2` the modal compresses
the file in the browser first (about 40× for Hayabusa output — 963 MB goes over as 24 MB)
and names each phase: *Compressing…*, *Uploading N / M MB (%)*, *Parsing on the server… N s*.
If it still says *Uploading* for long, the link is slow; if it says *Parsing*, the file is
on the server. See [Dual Timeline → Large files](Dual-Timeline#large-files).

### An import fails with "The compressed upload is damaged or incomplete"

The file starts like gzip but does not decompress to the end — usually a `.gz` that was cut
short while copying. `gzip -t <file>.gz` confirms it; compress the CSV again, or pick the
`.csv` itself (the modal compresses it for you since `IRIS-NG-v2.8.2`).

### The import stopped at the 25,000-event cap

Not an error: the working timeline is a review surface and each import keeps at most
25,000 events. The message counts what the levels and the window skipped and, since
`IRIS-NG-v2.8.2`, how far it got (*reached 2026-10-14 08:41:07 UTC*); Hayabusa writes its CSV
in time order, so the batch holds the matching events up to that time. For the rest,
narrow the levels or split the day with the optional From / To times — for example
`00:00`–`11:59` and `12:00`–`23:59` — choosing windows that do not overlap a batch you keep.
Starting the next window at the reached minute repeats that minute's events; the working
timeline's duplicate finder (the clone icon on the panel header) folds those exact
duplicates — see [Dual Timeline → Deduplication](Dual-Timeline#deduplication).

An EZ Tools import says so too since `IRIS-NG-v2.44.3` (before, it stopped without a word, and its window was
applied after the first 25,000 rows, so a window past them imported nothing). Its rows are read in the file's order,
which is not time order, so it gives no time reached: narrow the date window, or split it, and import again.

## Indicators and comments

### A CSV import of IOCs reports "Skipped N duplicate(s)"

Not an error. Since `IRIS-NG-v2.2.0` the case keeps
its **first** entry for an indicator: a row whose type and normalised value (trimmed,
refanged, case-folded) match one the case already holds is reported with the existing
indicator's id and not added again. The other rows of the file were imported. To fold
duplicates that are already in the case, use *Find duplicates* on the IOC page —
[IOC Deduplication](IOC-Deduplication).

### An @mention in a comment notified nobody

Mentions resolve against the person's **login**, never their display name — `@Jane Doe`
finds nobody, `@jdoe` does. Type `@` in the comment box and pick the person from the
completion palette *(on comment boxes since `IRIS-NG-v2.2.0`; war-room chat has had it
since `IRIS-NG-v2.0.0`)*; a rendered comment highlights the mentions that resolved,
so a plain `@name` in a saved comment means exactly that nobody was notified. Whether the
notification also went by e-mail depends on the Mention event's channels —
[Notifications](Notifications#channels-your-preferences-over-org-defaults).

### Deleting a case fails with `violates foreign key constraint "ioc_comments_comment_ioc_id_fkey"`

Before `IRIS-NG-v2.44.0`, deleting a case deleted none of its comments, and the database refuses to delete what a
comment names: the delete answered *Cannot delete the case*, and the app's log named the constraint - this one for a
comment on an indicator, another `*_comments_*` one for a comment on anything else of the case, such as
`task_comments_comment_task_id_fkey` for a task's. Depending on what the comment was written on, the delete stopped
before changing anything, or after it had already removed the case's IOCs and datastore files - and, later still, its
assets. Since 2.44.0 every comment written in the case is deleted with it, and
the delete is one transaction: one that fails leaves the case whole. Update, then delete the case again.

What a failed delete left - IOCs or assets in no case - is listed by `scripts/scan_orphaned_rows.py`; a row a comment
of that case still names is reported KEPT ([Scripts Reference](Scripts-Reference#scan_orphaned_rowspy)).

### `Cannot delete a referenced asset type` (or IOC type) though no case uses it

Settings > Case objects refuses to delete an asset type while any asset row uses it - *Cannot delete a referenced
asset type. Please delete any assets of this type first.* - and an IOC type while any IOC row does (*Cannot delete a
referenced ioc type*), rows no page shows included. Before `IRIS-NG-v2.44.0`, deleting a case kept its assets once
any alert held an asset, and deleting an alert kept its IOCs (the single delete its assets too), each in no case and
no alert. `scripts/scan_orphaned_rows.py` lists them; with `--delete` (2.44.0 or later) it removes them with every row
naming them ([Scripts Reference](Scripts-Reference#scan_orphaned_rowspy)). Take a database dump first.

### An IOC's linked assets, or an asset's linked IOCs, are gone

Before `IRIS-NG-v2.15.1`, deleting any case that had at least one asset deleted every link
between an IOC and an asset in the database, in every case: the step meant to select the
deleted case's links selected all of them. The IOCs and assets themselves stayed; only their
links went. 2.15.1 deletes only the deleted case's own links.

Updating does not bring lost links back - they are only in a database dump taken before that
deletion (`scripts/update.sh` keeps its dumps in `backups/`). The activity log dates each
deletion (`Case <id> deleted successfully`), and with it the loss.

### A case API call rejects an object id that exists

Since `IRIS-NG-v2.15.2` the legacy case routes - `/case/ioc/...`, `/case/assets/...`,
`/case/tasks/...` and the comment routes of evidence, notes and timeline events - find an
object only in the case named by `?cid=`. A request that names an object of another case gets
the reply an unknown id gets: status 400, `"status": "error"` and a message such as
`Invalid ioc ID` or `Invalid asset ID for this case`. Before 2.15.2 these routes found the
object in any case, which let a user reach the objects of cases they cannot open.

Pass the object's own case as `?cid=` - for a module hook or a webhook, the case id its
payload carries. An asset or task update also ignores a `case_id` / `task_case_id` in its
body now: it no longer moves the object into another case.

### A cluster narrative request gets 404 Cluster not found

Since `IRIS-NG-v2.15.3` the cluster-narrative routes - `POST /api/v2/correlation/cluster-narrative`
and `PUT` / `DELETE /api/v2/correlation/cluster-narrative/edit` - answer only when the caller can
open every case the request lists (read-only access is enough) and the cluster id is the one
those cases give. Anything else gets status 404 and the message
`Cluster not found among the cases you can access`, whether or not the cases or a narrative
exist.

The Correlation page sends each cluster as the report gave it, so on the page the message means
the report is older than a change to your case access: reload the page. An API client sends the
`cluster` (or `cluster_id` and `case_ids`) of its own `GET /api/v2/correlation/report`,
unchanged.

### A link shows as plain text

Since `IRIS-NG-v2.15.4` a link keeps its address only when it is a safe one; any other link
shows its text and nothing else.

- **The case pages' AI panels** (the case summary panel, case chat and the timeline's
  per-event analysis) keep a link to an `http` or `https` URL or to a path on the same site
  (one leading `/`, such as `/case?cid=12`). A `mailto:` address, a relative path without a
  leading `/`, a `//host` address and every other scheme show as text. A bare URL in an AI
  reply, one not written as a Markdown link, has never been a link, and the indicator and
  asset profiles on the IOCs and Assets pages make no links at all.
- **Markdown the server renders** (alert descriptions and notes in the Alerts queue, case
  descriptions and summaries in the Overview queue and the case preview, war-room notes,
  SitReps, decision rationales, Board notes, the room's operational summary, the note
  excerpts in the correlation workspace, the update banner's release notes) keeps `http`,
  `https` and `mailto` links and links with no scheme (a relative path, a `?query` or a
  `#fragment`). A link with any other scheme - `ftp:`, `file:`, `tel:`, an application's own
  scheme - shows as text. The scheme is read after character references are decoded (since
  `IRIS-NG-v2.42.0` as CommonMark reads them: each ends with `;`), so `&#104;ttps://...` is still an `https` link.

There is nothing to configure: copy such an address from the text.

### A link in a note or a description reloads the page

Markdown drawn in the browser on the case pages - notes, the case summary, the descriptions of
assets, IOCs, evidence, tasks and events, comments, an event's content on the timeline, and a
linked note read on the IOC page's Notes tab - keeps a link's address only when it is `http`,
`https`, `mailto`, `tel` or `ftp`, an image `data:` URL, or a path starting with `/`, `./`, `../`
or `#`. Any other link keeps its text but loses its address: it still looks like a link, and
clicking it reloads the page. That covers `javascript:`, `file:` and every other scheme, and also a
relative address such as `page.html` or `?cid=2` - write it as `./page.html` or `/case?cid=2`.

Since `IRIS-NG-v2.16.3` this holds wherever the case pages draw Markdown; before, the IOC page's
Notes tab and the timeline's compact view kept every address as written.

### A table lost its column alignment

Since `IRIS-NG-v2.16.4` a Markdown table keeps the column alignment written under its header
(`:--`, `:-:`, `--:`) wherever the case pages draw Markdown: the Notes page, the case summary,
descriptions, comments, the IOC page's Notes tab and both timeline views. A cell's alignment can
only be left, center or right; any other value - in raw HTML, for example - is dropped.

`IRIS-NG-v2.16.3` dropped it everywhere, and before that the Notes page and the descriptions never
showed it. On 2.16.4, a table that still shows every column on the left lacks the colons in the
line under its header, or its page was open during the update - reload the page.


### An IOC is not highlighted on the timeline, or no longer inside a longer value

Since `IRIS-NG-v2.16.7` the timeline highlights an IOC only as a whole token - no letter, digit or underscore
directly before or after it - and only in an event's text, never inside a link's address or an image's alt text.
So `10.0.0.1` is no longer highlighted inside `10.0.0.15`, nor `evil.com` inside `notevil.com`; letter case no
longer matters, and long IOCs (URLs, SHA-512 hashes) are highlighted too ([IOC
highlighting](Dual-Timeline#ioc-highlighting)). The compact view highlights event titles only, as before - switch
to the expanded view to see highlights in the content. A page that was open during the update keeps the old
highlighting until it is reloaded.

### Changing a task's status from Home answers "Invalid case task ID"

Since `IRIS-NG-v2.16.8` the status menu of Home's task list - `POST /user/tasks/status/update` - needs full access to
the task's case, as the case page's own Tasks tab always did; before, it checked no case access at all. A task in a
case you can only read, or cannot open, gets that answer and keeps its status. Ask an administrator for full access to
the case (**Settings → Access control**), or have someone who has it change the status. An API client that sets
statuses this way needs the same access for its key's user.

### A custom attribute of type `html` or `raw` keeps its value when a request sends one

Since `IRIS-NG-v2.16.8` fields of these two types are written by modules only - the attribute tabs draw an `html`
field as HTML. A create or update request's value for one is ignored; the other types (`input_string`,
`input_textfield`, `input_checkbox`, `input_select`, `input_date`, `input_datetime`) take the request's value as
before, and the IOC page's intel panel shows a `raw` value as text. To let users type into a field, give it one of
those types in **Settings → Custom attributes**.

### Every push fails with `SSLCertVerificationError: self-signed certificate`

Reaching this error is good news: it means the request got as far as the MISP API call, so
configuration and connectivity are correct and TLS trust is the only blocker.

**Options, least to most secure:**

1. Uncheck **Verify TLS** in the module configuration under `/manage/modules`. Read
   per-call, so no restart is needed. Skips MITM protection — reasonable on an internal
   lab MISP, not on anything crossing a network you do not control.
2. Add the MISP CA to the `app` and `worker` container trust stores. Since `IRIS-NG-v2.36.0` that authority's
   certificates must also carry RFC 5280's extensions
   ([above](#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360)).

### Export STIX fails and the browser says "Site wasn't available"

Chrome's wording for any 5xx on a download. The app log shows `NameError: _app` at the
TLP-withheld branch of the export: every release up to `IRIS-NG-v2.3.0` fails on a cluster
with at least one shared indicator that TLP withholds (RED, AMBER or unset), while an
all-GREEN cluster exports. Fixed in `IRIS-NG-v2.4.0`.

### A tag never appears on a synced attribute

MISP's `GET /tags/search/<term>` returns an empty list for any tag name containing a colon
— which is every taxonomy tag, `tlp:green` included. Use `POST /tags/index` with
`searchall`. The bundled client already does; this matters if you are writing your own.

### The MISP event has fewer indicators than the cluster card showed

Expected, and reported rather than silent. The correlation dashboard displays indicators at
every TLP, while the push publishes TLP:GREEN and TLP:CLEAR only. Check
`tlp_withheld_count` on the push response. Full rule:
[IOC Correlation → TLP handling](IOC-Correlation#tlp-handling).

### A case's MISP event holds one attribute with the newest IOC's value and every IOC's tags

The MISP sync's attribute lookup before `IRIS-NG-v2.8.6`, on MISP 2.5.32 or earlier: each new
IOC was linked to the event's first attribute and overwrote its value and comment, adding its
own tags, while the module's task in DIM Tasks reported success. Turn off **Trigger on IOC
create** and **Trigger on IOC update** in the IrisMISPSync configuration until you have updated
to `IRIS-NG-v2.8.6` or later, then run `scripts/misp_sync_repair.py`: the report first, then
`--apply --sync-missing`. Explanation and commands:
[MISP Integration → How an IOC finds its attribute](MISP-Integration#how-an-ioc-finds-its-attribute)
and [Repairing overwritten attributes](MISP-Integration#repairing-overwritten-attributes).

### An IOC never reaches the case's MISP event, and MISP's log shows `Attribute dropped due to validation`

MISP refused the value for its MISP type. The log line names the category and type, then the
reason: `Hostname has an invalid format. Please double check the value or select type 'other'.`,
`Port numbers have to be integers between 1 and 65535.`, `Composite type found but the value not
in the composite (value1|value2) format.`, or `Value must not contain new line character.`.
Before `IRIS-NG-v2.8.7` the sync sent each IOC's value exactly as typed; from 2.8.7 it sends a
workstation name as `other`, a bare hash as its hash type, `tcp/8070` as `8070` and a line break
as a space. Update, then run `scripts/misp_sync_repair.py --apply --sync-missing` to add the IOCs
MISP refused.

`IP address has an invalid format.` on an `ip-dst` attribute, or the composite error on a value
with no hash in it, means the IOC has the wrong type (a URL typed `ip-dst`, a bare filename typed
`filename|sha256`): change its type in IRIS to `url`, `domain` or `filename` and save it. Details:
[MISP Integration → Values MISP refuses](MISP-Integration#values-misp-refuses).

### IOC sync fails with `duplicate key value violates unique constraint "misp_attribute_link_misp_attribute_id_key"`

**Fixed in `IRIS-NG-v1.3.0`** (Alembic `d1a7c93f5e64`; written for the never-tagged
`IRIS-NG-v1.2.3`, so v1.3.0 is the first release that carries it) — upgrade, and the migration applies
itself on the next start.

The cause is worth knowing because it explains which of your IOCs are affected. The link
table treated a MISP attribute as belonging to exactly one IRIS IOC. MISP deduplicates
attributes within an event by *(type, value, category)*, so it hands back the **same**
attribute for two IOCs that share a value and type in one case — and for an IOC you deleted
and recreated, since that mints a new internal id while MISP still holds the original
attribute.

On MISP 2.5.32 and earlier the error had a second, more frequent cause: the sync's attribute
lookup returned the event's first attribute for every new IOC
([details](MISP-Integration#how-an-ioc-finds-its-attribute)), so every IOC after the first in an
event failed here. `IRIS-NG-v1.3.0` stopped the error but not the lookup, so from v1.3.0 until
`IRIS-NG-v2.8.6` those IOCs overwrote that attribute instead (the entry above).

To see which case it is, on the affected instance:

```sql
-- who already owns the attribute named in the error?
SELECT l.ioc_id, l.date_created, i.ioc_value, i.ioc_type_id, i.case_id
FROM misp_attribute_link l JOIN ioc i ON i.ioc_id = l.ioc_id
WHERE l.misp_attribute_id = <the id from the error>;

-- every duplicate waiting to hit the same thing
SELECT case_id, ioc_value, ioc_type_id, count(*), array_agg(ioc_id)
FROM ioc GROUP BY 1,2,3 HAVING count(*) > 1;
```

Several IRIS IOCs that share a type and value legitimately point at one MISP attribute, which is
what MISP models. Several IOCs with *different* values on one attribute are the lookup defect:
update to `IRIS-NG-v2.8.6` or later and run
[the repair script](MISP-Integration#repairing-overwritten-attributes).

---

## Alerts

### An alert update answers "These fields name related records and cannot be set here"

Since `IRIS-NG-v2.16.9` `POST /alerts/add`, `POST /alerts/update/<id>` and `POST /alerts/batch/update` take an
alert's own fields only. A body naming a related record - `customer`, `owner`, `severity`, `status`,
`classification`, `resolution_status`, `iocs`, `assets`, `cases` or `comments` - is refused whole: such an object
created that record (a new customer, a new severity). Send the matching `*_id` field instead (`alert_customer_id`,
`alert_owner_id`, `alert_severity_id`, `alert_status_id`, `alert_classification_id`, `alert_resolution_status_id`);
the IOCs and assets of a new alert go in `alert_iocs` and `alert_assets`. The alert pages always sent the `*_id`
fields.

### Moving an alert to another customer answers 403 or "Customer #N not found"

Since `IRIS-NG-v2.16.9` an update's `alert_customer_id` must name a customer that exists and one you can access - the
rule that already held for the alert's own customer; before, any customer id was taken, so an alert could be moved
where its sender could no longer see it. Ask an administrator for access to that customer, or have someone who sees
both customers move the alert.

### A custom condition on a linked case or the alert's owner no longer filters

Since `IRIS-NG-v2.16.9` a custom condition on `cases.<field>` matches only cases you can open - an alert merged into a
case you cannot open no longer matches through it - and a condition on `owner.<field>` takes only `id`, `user`, `name`
and `email`. Any other owner field (the hourly rate, for instance) is skipped and does not narrow the list. Before,
those conditions answered questions about cases and users you cannot see.

## Modules and webhooks

### A receiver gets every event twice

The IrisWebHooks module (Settings → Modules) and a webhook on Settings → Webhooks both send to it - after *Import* the
module goes on sending until you switch over, and the webhooks page says so while both are on. *Switch over* turns the
module off and its copies on in one step; or switch one of the two off ([Webhooks](Webhooks#moving-from-the-iriswebhooks-module)).

### A webhook body's links are null

`url`, `case.url` and `iris.url` are built from IRIS's address, which is empty until a server administrator sets it
under Settings → Server settings → General. Notification emails carry a path instead of a link for the same reason.

### A webhook asks for its secrets again

Its passwords, tokens, secret headers and signing secret are encrypted with a key derived from `SECRET_KEY`. After
`SECRET_KEY` changed (set in the configuration, or a database restored on another install) IRIS cannot read them: type
them again in the webhook's editor ([Webhooks](Webhooks#secrets)).

### A webhook (or any module) did not run when a case Summary was edited

In every release up to and including `IRIS-NG-v2.4.0` the summary route saves the text and
returns without calling the module layer, so a webhook registered on
`on_postload_case_update` sees the new summary only when something else fires that hook
later — a rename, a close or a reopen — which is why an n8n flow syncing to Jira seemed to
pick the change up "one edit late". No webhook or n8n configuration can change this: the
module layer runs only when the core calls the hook ([#128](https://github.com/zach115th/iris-ng/issues/128)).
Fixed in `IRIS-NG-v2.4.1`: the hook fires after the commit, and only when the stored text
actually changed, so the editor's autosave and an API client writing the same summary back do
not re-fire it. On `IRIS-NG-v2.4.0` and earlier, any case edit (for example re-saving the case
with no change through *Edit case*) pushes the current summary through the hook.

### A webhook did not run when the Executive Case Summary was edited

The Summary tab has two cards. The right-hand *Case Summary* is the case description and is
covered above. The left-hand *Executive Case Summary* is the AI-generated card: a stored
artifact with its own save path, which in every release up to and including `IRIS-NG-v2.4.5`
never called the module layer — an analyst's correction, a revert or a fresh generation reached
a webhook only when something else fired `on_postload_case_update` later ([#138](https://github.com/zach115th/iris-ng/issues/138)).
Fixed in `IRIS-NG-v2.4.6`: all three fire the hook after the commit, only when the text the
card displays actually changed (saving identical text, or a generation served from cache, fires
nothing), and the case payload now carries the summary itself as `executive_summary`, so the
consumer does not need a second call. Two things to know when it still seems silent:

- **A hook fired from a worker is attributed to `system`.** Before `IRIS-NG-v2.4.6` the
  dispatcher read the signed-in user's name unconditionally, which does not exist inside a
  worker — a hook fired while the AI worker finished a summary raised before it reached the
  module, and nothing was logged at the default log level. If the Modules Tasks page shows a
  `system` task after a generation, that is this path working.
- **The webhook body's `executive_summary` is the displayed text**: the analyst's correction
  when one exists, otherwise the model's output, `null` when the case never had a summary.

## Authentication

### OIDC sign-in says "The identity provider is not available. Try again later."

Since `IRIS-NG-v2.27.0` IRIS reads the provider's discovery document
(`<OIDC_ISSUER_URL>/.well-known/openid-configuration`) at the first sign-in, and again at each
sign-in until it has read it. The message means the app could not read it, or that it names an
issuer other than `OIDC_ISSUER_URL`. The app's log says which, as `OIDC sign-in refused:
discovery failed: <error>` (since `IRIS-NG-v2.43.3` the error's text as well as its class) or `OIDC sign-in
refused: discovery names the issuer '...', not '...'`:

```bash
docker logs iriswebapp_app 2>&1 | grep "OIDC sign-in refused"
```

The request comes from the app container, not the browser, so check that the app container
can reach the issuer and trusts its certificate (a provider on a private CA needs that CA in
the bundle `requests` uses, named by `REQUESTS_CA_BUNDLE`, and since `IRIS-NG-v2.36.0` that CA's certificates need
RFC 5280's extensions -
[`certificate verify failed` ... after IRIS-NG-v2.36.0](#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360)
says how to read the reason). `OIDC_ISSUER_URL` must be the issuer
exactly as the document writes it, a trailing `/` aside; Microsoft Entra ID's `common` and
`organizations` addresses name a template issuer and are refused — use the tenant's issuer
(see [Single Sign-On](Single-Sign-On#what-iris-checks-at-sign-in)).

### OIDC sign-in says "Sign-in with the identity provider failed."

The provider signed you in, but IRIS refused what came back: an ID token that fails a check
(its signature, its issuer, an audience without `OIDC_CLIENT_ID`, an expiry more than two
minutes past - compare the clocks of the IRIS host and the provider - or a nonce that is not
the sign-in's), a token without the username or the email claim, no ID token at all, or a
callback that is not this browser's sign-in: the Back button after a sign-in, an old callback
link, a sign-in started in another tab. Click *OIDC Sign In* to start again. The log line after
`OIDC sign-in refused:` names the check.

### OIDC sign-in says "The identity provider did not sign you in."

The provider sent the browser back with an error instead of a sign-in - `access_denied`
when the user is not assigned to the application or refused consent, or an error about the
client's configuration. The log line quotes the provider's error code; the fix is at the
provider.

### The browser stops with too many redirects after an OIDC sign-in fails

On `IRIS-NG-v2.27.0` with `IRIS_AUTHENTICATION_LOCAL_FALLBACK=False`: `/login` sends the
browser straight to the provider, and a sign-in IRIS refuses returns to `/login`, so the
browser goes round (through the provider again, for a refused callback) until it gives up, and
the message never shows. `IRIS-NG-v2.27.1` shows the sign-in page once after a refused
sign-in - the *OIDC Sign In* button and why the sign-in was refused - and the next visit to
`/login` goes to the provider as before. On `IRIS-NG-v2.27.0`, leave the setting unset or `True`
(the default). A good sign-in works either way.

### Logging out of IRIS signs straight back in

With `IRIS_AUTHENTICATION_LOCAL_FALLBACK=False` before `IRIS-NG-v2.27.1`: a logout that did not
go through the provider's end-session endpoint - a provider whose discovery document names
none and no `OIDC_END_SESSION_ENDPOINT`, or a session from before `IRIS-NG-v2.27.0` - landed on
`/login`, which sent the browser to the provider, and a provider that still had a session
signed the user in again at once. Since `IRIS-NG-v2.27.1` the sign-in page is shown once after
such a logout. To end the provider's session as well, the provider needs an end-session
endpoint (next entry).

### Logging out of IRIS does not sign out of the identity provider

Since `IRIS-NG-v2.27.0` logout sends the browser to the provider's end-session endpoint with
the session's ID token, when the discovery document names an `end_session_endpoint` (or
`OIDC_END_SESSION_ENDPOINT` is set). A session that signed in before the update holds no ID
token and logs out of IRIS only; sign in again once. Before `IRIS-NG-v2.27.0` a logout after
the app had restarted was local only.

### A user sees "ACCESS DENIED … case #1" right after logging in, and the switcher fails with a CSRF error

Fixed in `IRIS-NG-v2.1.0`; on earlier versions the workaround was to grant every
user access to the lowest-numbered case. Two inherited defects stacked: the session's
starting case was the lowest case id in the database, chosen with no access check, so
anyone without that case landed on the access-denied page on their first case-scoped
click (the sidebar **Case** link, a bare `/case`); and the case switcher on that page —
the only way out — posted no CSRF token because the page renders no form, so every
switch returned `400 Invalid CSRF token`. Since 2.1.0 the starting case is the lowest
one the user can actually open (a user with no case access lands on Home) and the
switcher carries its own token on every page. If you granted everyone case #1 as a
workaround, you can revoke it after upgrading.

### The header shows "Access denied to #N" on Home or another page

The page was opened with `?cid=N` (a link someone shared, a bookmark) for a case you cannot
open. Since `IRIS-NG-v2.15.5` the header then says `Access denied to #N` instead of showing
the case's name, and nothing about the case is stored in your session. Open the page without
`?cid=`, or ask a case owner or an administrator for access to the case. A page opened with an
id that does not exist still takes you to your default case (a request to the API naming one answers `404` since
`IRIS-NG-v2.43.3`).

### There is no MFA enrolment QR code on "My settings"

There is not meant to be one. The profile page shows a **button** — *Set up MFA*, or
*Reset MFA* once you have enrolled — and the QR code is on the page it links to.

Two reasons the button itself can appear to be missing:

- **Enforcement is off.** Every MFA control is hidden until *Enforce MFA for all users*
  is saved under **Settings → Server settings → Security**. Before that the interface
  genuinely looks as though it has no MFA support.
- **It is below the fold.** Up to and including `IRIS-NG-v1.4.0`, the account actions sit
  *after* the whole cyber-security skills catalogue — roughly 34 checkboxes further down
  the page — next to *Change password*. Scroll to the very bottom. Fixed in
  `IRIS-NG-v1.4.1`.

The simpler route is to log out and back in: with enforcement on, login takes you straight
into enrolment. Have your authenticator and your password ready — confirming enrolment
needs a current code *and* the password.

### The MFA button is greyed out

The account is exempt and is never prompted for a second factor, so there is nothing to
set up or reset. The tooltip says which case applies: the **built-in administrator**
(user #1), or a **service account** — the latter cannot log in interactively at all and
authenticates by API key, which has no MFA step. Exempt accounts also cannot reach
`/auth/mfa-setup` directly. See [Multi-Factor Authentication](Multi-Factor-Authentication).

### Enforcing MFA locked everyone out

There are no recovery codes. Disable enforcement directly and restart — **the restart is
required**, because server settings are cached in the process and are not re-read:

```bash
docker exec iriswebapp_db psql -U postgres -d iris_db \
  -c "UPDATE server_settings SET enforce_mfa = false;"
docker restart iriswebapp_app
```

Since `IRIS-NG-v1.4.1` the built-in administrator is exempt, so it can still log in and
reset another user's MFA from **Settings → Access control → Users** without touching the database.
On `IRIS-NG-v1.4.0` and earlier that account is subject to enforcement like any other,
and the database route above is the only way out.

### "Too many failed attempts. Try again in N minutes."

Since `IRIS-NG-v2.16.0` ten wrong codes lock an account's second factor for 15 minutes. The
count belongs to the account, so signing in again or using another browser does not reset
it; a correct code does. Wait for the minutes shown, or have an administrator click *Reset
MFA* (**Settings → Access control → Users** → the user), which clears the lock - and the
authenticator, so the user sets MFA up again. To lift only the lock, see
[Multi-Factor Authentication → Lift a lock without resetting](Multi-Factor-Authentication#lift-a-lock-without-resetting).

### "Invalid or already used token" for a code that is correct

Since `IRIS-NG-v2.16.0` each code is accepted once. Right after a setup, the verification asks
for a code again, and the one that confirmed the setup is refused; so is a code entered twice
within the same 30 seconds (two browsers, a double click). Wait for the next code. If every
code is refused, check the time on the server and on the phone - TOTP needs both clocks to
agree.

### "Your MFA setup can no longer be used. Ask an administrator to reset your MFA"

The account's stored secret is one that IRIS-NG's code library refuses since `IRIS-NG-v2.16.0`
(shorter than 80 bits - 112 before `IRIS-NG-v2.44.4` -, or not valid Base32). IRIS has always generated longer secrets, so it
was written some other way. No code can ever match it, and no attempt is counted. An
administrator's *Reset MFA* clears it; the user then sets up a new authenticator at the next
sign-in. See [Multi-Factor Authentication](Multi-Factor-Authentication#a-stored-secret-iris-no-longer-accepts).

### The MFA setup page sends me back to the code prompt

Since `IRIS-NG-v2.16.0` an account that already has MFA set up can open `/auth/mfa-setup` only
from a session that has passed the second factor: right after the password, the page returns
to the code prompt, so a password alone cannot enrol a new authenticator. To move to a new
phone, sign in with a code from the old one and use *Reset MFA* on My settings. Without
the old phone, an administrator's *Reset MFA* is the way back.

### Changing `IRIS_MFA_ENABLED` in `.env` does nothing

Correct behaviour. That variable only seeds the setting when the settings row is first
created, and is never read again. On an existing instance the checkbox on Server settings
owns the value. The `MFA enabled`/`MFA disabled` line in the startup log reflects the
environment variable, **not** the current database value.

### SSO users are never asked for MFA

Expected — OIDC logins are exempt by design. Enforce a second factor at your identity
provider instead. Enforcement still applies to local and LDAP logins; in `oidc` mode the
sign-in page offers no password form, so every browser sign-in goes through the provider. See
[Single Sign-On](Single-Sign-On#keep-a-way-back-in).

---

### `POST /user/update` answers "Only your password can be changed here"

Since `IRIS-NG-v2.16.5` the route a user calls for their own account changes only the password - the
profile page has only ever sent that, and shows the name, login and email read-only. A request naming
any other field (`user_name`, `user_login`, `user_email`, `user_is_service_account`, ...) gets `400` with
that message and changes nothing, the password included. An administrator changes those fields from
**Manage > Users** (or `POST /manage/users/update/<id>` with an administrator's API key); a script that
kept its own account's details current through `/user/update` moves to that route.

## Guest portal

### The invitation link uses the instance's own address

No public URL is set on Settings → Guest portal and no connected tunnel has reported a
hostname. Start the tunnel agent (in quick mode its hostname is picked up automatically) or
set the public URL. Existing links are not rewritten — issue a *New link*.

### Settings → Guest portal says the agent is silent

The `tunnel` container is not running, cannot reach `app`, or carries a different
`PORTAL_TUNNEL_AGENT_KEY` than the app. `docker logs iriswebapp_tunnel` says which. The app
reads the key at container start, so after changing it recreate `app` too.

### Settings → Guest portal shows a `cloudflared` version older than 2026.10.2

The agent was built before `IRIS-NG-v2.8.5` from `cloudflared:latest`, which a rebuild never
re-downloads, so it still runs the cloudflared it was first built with — and releases before
2026.10.2 trust compromised eMudhra intermediate certificates. Update to 2.8.5 or later with
`scripts/update.sh`, or rebuild the agent alone with `build --pull tunnel` (see
[Guest Portal](Guest-Portal#keeping-cloudflared-current)). Restarting the container without
rebuilding keeps the old binary.

### A quick tunnel never connects

Settings → Guest portal shows the agent reporting, but the tunnel stays *not connected*. cloudflared reaches
Cloudflare's edge on port 7844, first over QUIC (UDP) and, when QUIC does not get through, over HTTP/2 (TCP) after
about two and a half minutes. From `IRIS-NG-v2.16.0` to `IRIS-NG-v2.17.0` the agent's cloudflared (2026.11.0)
tried QUIC only for a quick tunnel, so a network that drops outbound UDP left the portal unreachable: update to
`IRIS-NG-v2.17.1` or later with `scripts/update.sh`, which rebuilds the agent with cloudflared 2026.11.1 or later
(2026.12.2 since `IRIS-NG-v2.53.1`) while the
portal is enabled, or rebuild the agent alone (see
[Guest Portal](Guest-Portal#keeping-cloudflared-current)). The tunnel's own log shows each attempt and the switch to
HTTP/2: `docker exec iriswebapp_tunnel tail -n 40 /tmp/cloudflared.log`. If the HTTP/2 attempts time out as well,
the network blocks port 7844 over TCP too: allow outbound 7844, UDP and TCP, to Cloudflare's edge.

### The tunnel never connects: "Bootstrap request failed; retrying"

Since cloudflared 2026.12.2 (`IRIS-NG-v2.53.1`) the agent's cloudflared first fetches its settings from
`api.cftunnel.com` on port 443 (TCP), once Cloudflare has turned that step on for the account. A host whose outbound
traffic is filtered and does not allow that name never connects: the tunnel stays *not connected* and its log
repeats `Bootstrap request failed; retrying` (at most every 32 seconds):
`docker exec iriswebapp_tunnel tail -n 40 /tmp/cloudflared.log`. Allow outbound HTTPS to `api.cftunnel.com`, besides
port 7844 to Cloudflare's edge ([Guest Portal](Guest-Portal#keeping-cloudflared-current)).

### Named tunnel: "not connected" with "Provided Tunnel token is not valid."

The token was pasted incompletely or belongs to a deleted tunnel. Paste it again; the agent
retries every fifteen seconds and the status card updates.

### A guest gets 503 on the invitation link or the sign-in

The join and sign-in paths are rate-limited to ten per minute per client. Wait a minute.
Ten *failed* sign-ins lock the guest for fifteen minutes instead (the Members tab shows
`locked`); a password reset clears that.

## AI surfaces

### "No AI backend configured"

Expected when none is set. Every other feature works normally — the AI layer is optional.
Configure under **Settings → AI backends**.

### A summary or chat request never completes

AI summary and chat are queued rather than run inline: the POST returns `202` with a
`task_id` and the client polls. If jobs stay queued forever, nothing consumes `ai_queue`:
the `ai_worker` container is not running, or a deployment of your own has none. Since
`IRIS-NG-v2.14.2` the main worker takes only the default queue, so it no longer picks
them up instead.

```bash
docker ps --filter name=iriswebapp_ai_worker
docker logs --tail 40 iriswebapp_ai_worker
docker exec iriswebapp_worker celery -A app.celery inspect active_queues   # who takes which queue
```

Start the AI worker, or set `IRIS_WORKER_QUEUES=celery,ai_queue` on the main worker to run
AI jobs there. When `ai_worker` is listed *Up* but the broker shows no consumer on `ai_queue`,
see [AI jobs stay queued and module hooks never run](#ai-jobs-stay-queued-and-module-hooks-never-run-though-every-container-is-up).

A different shape — **"AI summary failed. job poll failed: HTTP 502 `<!DOCTYPE html>`…"** —
is nginx answering while the app container was restarting (an update, a `docker restart`).
The job itself keeps running in `ai_worker`; press *Refresh* on the panel once the app is
back and the finished artifact is there.

### The summary panel says "Could not load the cached summary"

Since `IRIS-NG-v2.8.10` the case page carries the cached summary itself. This message means two
reads failed: the server could not read the summary while building the page (the app log says
`cached summary not embedded` with the reason, for that case), and the panel's own request for it
failed as well. Reload the page. If it keeps happening, start from that app-log line: showing a
cached summary reads the database only — no AI backend is called — so the backend's settings are
not the cause. A panel stuck on *Loading the cached summary…* is the same request not answering.

### The Executive Case Summary pill reads *Draft · not reviewed*

Expected after upgrading to `IRIS-NG-v2.8.0`: the summary on the card was generated before the
pipeline recorded claims and checks, so there is nothing to review and nothing to verify. The
text itself is untouched. **Re-run** builds a verified summary (the five specialists re-run once
because their prompts changed, so the first run after the upgrade takes the full cold path). The
pill then reads *Draft · N questions* until every question on the Review tab is answered, and
*Verified* after that.

### Executive summary generation takes several minutes

Since `IRIS-NG-v2.8.0` a generation is one writer call, one verifier call per ten claims plus one
whole-document pass, one question-building call — and the same again when a high-severity flag
triggers the automatic revise pass — on top of the specialists on a cold cache. A reasoning model
on the writer role thinks before each claim list; four to five minutes per generation on a Bedrock
reasoning model is normal, and every call has the 600 s timeout. Levers: pin **Case Summary** (the
writer) to the model you trust for prose and **Case Summary verifier** (the verifier and the
question builder) to a faster backend under **Settings → AI backends → per-feature overrides**; or switch
**Verify executive summaries** off to keep the deterministic checks only. The Audit tab's step
table shows where the time went (start / finish, model and token usage per step).

### The pill reads *Verified · checks only*, or the Audit tab says the verifier is *unavailable* or *failed*

Three different states, all named on the Audit tab:

- **`disabled` / *checks only*** — **Verify executive summaries** is off in Settings → AI backends. The
  deterministic checks ran and their questions are asked (with fixed options: a lower tier, drop,
  keep, other); no model judged the claims. Switch it on and **Re-run** if you want the verifier.
- **`verifier_unavailable`** — the switch is on but no backend answers the *Case Summary
  verifier* role (AI disabled, or no active backend). The summary stands as a draft with a
  high-severity `VERIFIER_UNAVAILABLE` question; configure a backend and **Re-run**.
- **`verifier_failed`** — the verifier backend errored or did not return the contract (a
  refusal, a truncated reply). Batches that succeeded keep their flags; the pass carries a
  high-severity `VERIFIER_FAILED` question quoting the error. Read the step's `error` on the
  Audit tab: a persona-locked gateway or a model too small for a ten-claim batch are the usual
  causes — pin the verifier role to another backend and **Re-run**.

`verifier_status: carried` on an *answers* pass is not an error: the answers pass applies your
choices in code and re-runs the checks; the verifier's verdicts carry over from the pass you
answered.

### *Apply answers* is disabled

The button's hint says why: a question is still unanswered (answer it on the Review tab), every
answer is *Keep as written* (there is nothing to apply — confirming every flag is itself the
review), or the summary predates `IRIS-NG-v2.8.0` (Re-run first). The same reasons come back as
**409 `apply_refused`** from `POST …/ai/summary/apply-answers?sync=true`.

### *Load models* on a Bedrock backend says the key "is not authorized to perform: bedrock:ListInferenceProfiles"

Since `IRIS-NG-v2.5.0`. The key can run inference but not list the inference profiles,
which is a separate control-plane permission that a console-generated long-term API key
does not get. In the Bedrock console open **API keys → Long-term**, select the key,
**Manage in IAM Console**, and attach a policy allowing `bedrock:ListInferenceProfiles` and
`bedrock:GetInferenceProfile` on resource `*`. Until then pick **Other** in the Model row and
paste the inference profile ARN — the whole value, plain or URL-encoded as the console
copies it. See [AI Features → AWS Bedrock](AI-Features#aws-bedrock).

### A Bedrock model returns nothing, or the log says it "rejected an explicit temperature"

Both are expected shapes, not faults. A warning that the model rejected `temperature`
means the model (Kimi K3, for one) does not accept the field; the adapter retried without
it and omits it for the rest of that job. An empty answer at the token limit from a
thinking model is the reasoning budget problem described under
[AI Features → `max_tokens` for reasoning models](AI-Features#max_tokens-for-reasoning-models):
the model spent the budget thinking. Since `IRIS-NG-v2.5.2` every JSON surface retries such
a reply once with a compact instruction (see the next entry); the surfaces that still carry
small budgets (the evidence-type and case-template suggesters, the working-event *Explain*
pill) show it first — make a non-thinking model's backend the active one, or pin that surface's override to it.

### Every AI surface fails with `Unsupported parameter: 'max_tokens' is not supported with this model. Use 'max_completion_tokens' instead.`

The backend is OpenAI's own API (or a gateway passing its errors through) and the model is
one of OpenAI's current ones: they reject the classic `max_tokens` field, and their reasoning
models also reject any explicit `temperature` (*"Unsupported value: 'temperature' does not
support 0.0 with this model"*). The executive case summary shows it on every domain
specialist at once; a JSON surface shows it as a plain `AI backend returned HTTP 400`.
**Before `IRIS-NG-v2.6.0`** no setting changes this: upgrade. **Since `IRIS-NG-v2.6.0`**
either Provider works — *OpenAI (api.openai.com)* sends `max_completion_tokens` from the first
call, and *OpenAI-compatible* learns it: the first rejected call in each worker process is
resent with the right field (the log says *rejected max_tokens; resending with
max_completion_tokens and remembering it for this backend*), the same for `temperature`, and
the lesson holds for that backend URL and model until the worker restarts. Pick *OpenAI* to
avoid the one rejected call per worker; nothing else differs. Reasoning tokens count against
`max_completion_tokens` exactly as they do on Bedrock, so the budgets under
[AI Features → `max_tokens` for reasoning models](AI-Features#max_tokens-for-reasoning-models)
apply unchanged.

### "AI backend returned no JSON object", or "did not return JSON (the reply hit the output limit)", on a reasoning model

**Before `IRIS-NG-v2.5.2`** (the task suggester: before `IRIS-NG-v2.5.1`) this was the
truncation shape itself: the operational summary, the SitRep AI draft, the cluster narrative,
the alert-cluster triage and the ICS pass budgeted 800 to 6 000 tokens for a model that
thinks first, and a reply cut mid-string was reported as a parse error — the cluster
narrative's message even quoted the opening of the JSON. **Before `IRIS-NG-v2.5.3`** the same
held for IOC extraction from notes (its message quoted the opening of the indicator list),
the ATT&CK, evidence-type and case-template suggesters, the IOC deduplication pass and mail
triage. Upgrade: the budgets were raised and a reply cut before its JSON closes is retried
once with a compact instruction.

**On `IRIS-NG-v2.5.2` or later** the surfaces say what happened. *"the reply hit the output
limit twice, even with a compact instruction: point the <surface>'s Settings override at a
non-reasoning model"* means both attempts truncated — that model thinks more than the budget
allows for this case; pin that surface's **per-feature override** (Settings → AI backends) to a Claude
or GPT profile, or a local non-thinking model, and leave the active backend as it is. A message
without the "twice" clause at a normal stop is still a model that answered in prose or
refused — see *A model declines the request* on the [AI Features](AI-Features#a-model-declines-the-request) page.

### *Load models* says "Save the backend first", or Delete says the backend is the active one

Since `IRIS-NG-v2.7.0` each AI backend is its own card. *Load models* caches the listing on
the saved backend, so a card that was just added must be saved once (*Save backend*) before
the button works. *Delete* refuses the backend the **Use this backend** radio points at:
pick another backend, save the tab, then delete. A backend that a per-feature override was
pinned to can be deleted; those surfaces fall back to the active backend and the reply names
them. After the upgrade your two slots appear as two cards with their labels; nothing needs
retyping.

### The API Key field on Settings → AI backends is empty although a key is configured

Since `IRIS-NG-v2.5.0` the field never shows a stored key; the green *stored* badge beside it
says one is set. Leave it blank to keep the key, type a new one to replace it.

### An AI panel shows an authentication error, but the backend is fine

Typical shape: a panel reads *"Failed to authenticate. API Error: 401 …"* or *"OAuth
session expired"*, while the configured backend answers normally and nothing is failing
right now.

**Read the panel footer first.** If it says `cached`, you are looking at a **stored
record of a past failure**, not a live one. When a generation fails, the error text can be
saved as the panel's content and then served indefinitely — long after the outage that
caused it ended. The timestamp in the footer tells you when it actually happened.

**Fix:** click **Re-run** on the panel. That regenerates from current data and replaces
the stored error.

**Why it matters beyond the panel:** a cluster narrative is also published outward — it
becomes the campaign name and description in the [STIX export](IOC-Correlation) and in a
[MISP cluster push](MISP-Cluster-Publishing). A cached error there is not a cosmetic
problem; re-run the narrative before exporting or pushing a cluster whose panel has ever
shown an error.

**If it is genuinely failing now**, the error repeats immediately after a Re-run. Then
check the backend under **Settings → AI backends**.

### The panel header shows an old prompt version after an upgrade

Not a failure. The version is stamped when the output was generated, and the panel renders
the newest cached artifact. It changes on the next regeneration, not on upgrade. Use
**Re-run** if you want it now. Since `IRIS-NG-v2.40.0` an id ending in `+custom.<code>` was produced by a
customized prompt: the code is the version's in Settings -> AI prompts.

### An AI surface fails or returns less after its prompt was edited

Open the prompt in Settings -> AI prompts (since `IRIS-NG-v2.40.0`). A key shown in red under *What the feature
reads from the reply* is no longer mentioned, and the model may have stopped writing it: the surface then reports
that the reply is not JSON or not the contract, or leaves the items out. Put the key back, restore an earlier
version, or **Revert to default**; the surface's next run uses the change.

### Saving a prompt says it "no longer mentions what the feature reads from the reply"

The edited text drops a key or marker the surface reads back (since `IRIS-NG-v2.40.0`). **Keep editing** returns to
the text; **Save anyway** saves it, and the version records what was missing. A key counts as mentioned only in
quotes or backticks (`"narrative"`, `` `narrative` ``): the word in a sentence does not count.

### "Default updated" on a prompt in Settings -> AI prompts

An IRIS-NG release changed the shipped prompt after it was customized (since `IRIS-NG-v2.40.0`). The customized text
is still the one in use; **Compare with the new default** shows the shipped text beside it.

### A settings page is missing from the Settings menu

Since `IRIS-NG-v2.41.0` the menu lists only the pages you may open: the same permissions as the page itself (a
page needing `server_administrator` shows to administrators only). Grant the permission to a group in Manage ->
Groups and sign out and in again. The Settings entry itself shows once any page but Activities and DIM tasks is
yours.

### AI prompts is missing from the Settings menu

It needs `ai_prompts_manage` or server administrator (since `IRIS-NG-v2.40.0`): grant the permission to a group in
Manage -> Groups. Permissions are read at sign-in, so sign out and in again.

### An AI job fails with `Unknown AI feature '<name>'` after an upgrade

A worker started before that feature existed is answering from a stale in-memory
registry. Both `worker` and `ai_worker` keep their own copy, so restart both, not just the
one you would expect to run AI jobs:

```bash
docker compose -f docker-compose.dev.yml restart worker ai_worker
```

### An AI pass reports "AI backend returned no JSON object" and the reply was empty

Seen with small reasoning models on a large input: the model spends its whole completion
budget thinking and emits nothing, so the reply is empty at `finish_reason: length`. The
app logs the head of the reply, which for this case is `''`. The [ICS forms](ICS-Forms)
pass already retries once on a trimmed payload; if it still comes back empty, use a
larger model for that surface (**Settings → AI backends → per-feature overrides**) or a backend
with a higher completion limit. Nothing is written to the forms on a failed call.

---

### A chat answer stops mid-sentence

The model hit its output limit. Reasoning models spend tokens on a thinking step before the
visible answer, and on a large case that step alone can exhaust a small budget — measured:
1 912 of 2 000 tokens, leaving a few lines of answer. Releases up to `IRIS-NG-v2.2.0` give
the chat 2 000 tokens and show the cut-off answer with no warning. Since `IRIS-NG-v2.2.1`,
the budget is 6 000, a cut-off answer is labelled as such and offers a
**Continue** chip. On an affected release, pin the *Case Chat assistant* to a non-reasoning
model with a per-feature override ([AI Features](AI-Features#backend-configuration)).

### The chat shows no follow-up question chips

*(Since `IRIS-NG-v2.2.1`.)* The chips are optional by design: a reply
without the follow-up block is shown as a plain answer. A small model skips the block now
and then, and always skips it when the answer was cut off before reaching it (previous
entry). If chips never appear, the backend is ignoring the instruction — typical of a
gateway that replaces the system prompt with its own; see *A model declines the request*
on [AI Features](AI-Features#a-model-declines-the-request).

### Every task suggestion comes back with no proposed assignee

*(Since `IRIS-NG-v2.2.1`.)* Proposals come from skill overlap, and
only among active users with **full** access to the case. No proposal means nobody who can
work the case has a matching skill recorded — on a fresh install, usually that nobody has
any. Record skills under [Analyst Skills and Teams](Analyst-Skills-and-Teams); the picker
meanwhile defaults to the analyst accepting. See [AI Task Suggester](AI-Task-Suggester#who-gets-proposed).

### Task suggestions fail with `AI backend did not return JSON`

*(Since `IRIS-NG-v2.2.1`.)* The backend answered with prose — a
refusal, a policy notice, an error page — and the message quotes what it said. Nothing is
stored from such a reply, deliberately: read leniently it would become "no tasks needed".
If the quoted text ends abruptly the reply hit the output limit instead; the message says
so.

### "Link known IOCs" says there is no unlinked mention, but the value is in the note

*(Since `IRIS-NG-v2.3.0`.)* Mentions are matched against the IOC's **canonical** value with the
usual defanged spellings tolerated (`hxxp`, `[.]`, `(.)`, `{.}`, `[dot]`, `[at]`, `(at)`,
`[:]`), case-insensitively and at word boundaries. Four things are deliberately not a
mention: the value inside a longer hostname or hash (`x.c2.example.invalid` for
`c2.example.invalid`), text already inside a markdown link, a code span or a fenced block,
text inside an HTML tag, and a spelling the matcher does not know (a value split across
lines, a zero-width character, a defang shape not listed above). Edit the mention into one
of the recognised shapes, or link it by hand with *Copy MD link* on the IOC. A value shorter
than three characters is never linked.

### Suggest tags reports "exhausted its output budget before answering"

*(since `IRIS-NG-v2.3.0`)* The backend is a reasoning model and spent the whole completion budget on
its thinking step, twice — once on the normal request and once on the automatic retry that
asks for the answer first. The message names `finish_reason=length`. Give the *Tag
suggester* a non-reasoning model with a per-feature override (**Settings → AI backends**), or a
backend with a higher completion limit. Releases up to `IRIS-NG-v2.2.1` asked for 1 200
tokens and reported this as *AI backend returned empty response (finish_reason=length)* on
the first attempt, for every object type; a reply that started but was cut off before its
JSON closed now says *truncated* instead of *did not return JSON*.

## Case graph

### The Graph tab is empty, or an asset or IOC is missing from it

An object is drawn once a line touches it - a relation, an IOC-asset link, *Seen together* (two objects on the same
timeline event *included in the graph*) or a data layer's line - or once you add it. The others are in **Off the
canvas** (the button with their count). Up to `IRIS-NG-v2.40.1` every object on an event included in the graph was
drawn; since 2.41.0 one alone on its events is not. View -> *Show assets / IOCs without relations* draws every one. An object
you hid (**Hide**) stays off until you add it again or **Expand** one related to it (the view is remembered per case
in the browser: View -> *Reset the view*). A [time window](Knowledge-Map#the-time-window) hides what falls outside
it (the clock button; **Clear** ends it), and a saved view - the case's default included - opens with its own
objects. See [Knowledge Map](Knowledge-Map#objects-on-the-canvas).

### Adding a relation answers "This relation exists already"

The same type joins the same two objects already - for a type with no direction, in either order (409
`duplicate`, with the existing relation's id). It may be hidden: a rejected relation shows only with View -> *Show
rejected*, a relation to review only with *Show the ones to review*. Accept or edit that one instead.

### Settings -> Graph relations will not delete a type

A built-in type is never deleted (409 `builtin`); change its label, colour or line instead. A type in use answers
409 `in_use` with the number of relations: change their type or delete them on the case graphs first.

### Settings -> Graph relations opens only the first type

On `IRIS-NG-v2.41.0` a click, or Enter, on any relation type but the first left the first one selected, so the
others could not be opened, edited, moved or deleted on the page. Fixed in `IRIS-NG-v2.41.1`. On 2.41.0 the API
changes them: `PUT` / `DELETE /api/v2/manage/graph-relations/<id>` and `POST /api/v2/manage/graph-relations/reorder`.

### Materialise answers "These two objects are not seen together"

The timeline no longer draws that pair (404 `not_derived`): since the graph was loaded, one of the two left the
events they shared, or those events were marked out of the graph or deleted. Reload the tab. To keep a pair whatever
the timeline does, Materialise it while the line is there ([Knowledge Map](Knowledge-Map#materialise)).

### Paste indicators says a checked indicator has no IOC type

The server has no IOC type for that kind of indicator: choose one in its row, or uncheck it. The types tried are
`ip-dst`, `ip-any` and `ip-src` for an IP address, `url` and `uri` for a URL, `email`, `email-src` and `email-dst` for
an e-mail address, `domain` and `hostname` for a domain, and `md5`, `sha1`, `sha256` and `sha512` for a hash (the IOC
types of Settings -> Case objects). See [Knowledge Map](Knowledge-Map#paste-indicators).

### An undo says "Someone changed it since: that step was dropped"

Someone else changed that relation or free node after your step (409 `changed`), or deleted it: the step is dropped
so their change is not written over, and nothing else is undone. Reload the tab to see the change. A deleted relation
or free node comes back only within 12 hours of its delete (409 `restore_expired`), and the history is the page's: a
reload empties it. See [Knowledge Map](Knowledge-Map#undo-and-redo).

### Suggest relations answers "No new suggestion"

The AI proposed nothing new: every suggestion repeated a stored relation - a rejected one included, so it is not
suggested again - or another of the same reply, or named an object or a type the case does not have; the message
counts what was left out. A large case is read in part (the 400 objects the newest events name, the newest 300
events), and the message then says how many objects were not shown to the AI. A reply that is not the expected
format is an error, never "no suggestion": check the backend (Settings -> AI backends) and the prompt *Relation
suggester (Graph tab)* in Settings -> AI prompts. See [AI Features](AI-Features#relation-suggester-graph-tab).

### Making a view the default is refused

Choosing the case's default view needs full access to the case (403 `default_needs_full_access`); a reader saves and
opens views but is not offered the choice. A view is updated, renamed or deleted by the one who saved it, or by
anyone with full access (403 `not_yours`). See [Knowledge Map](Knowledge-Map#saved-views).

### The Alerts layer is unavailable

It needs the `alerts_read` permission, and shows only the alerts of customers you have access to.

## Dashboards

### A dashboard counts fewer cases than I can open

Since `IRIS-NG-v2.12.1` every [custom dashboard](Custom-Dashboards#sharing-and-access), the built-in Statistics
included, leaves out the IrisInitialClient customer: the bootstrap customer kept for testing. Its cases, what they
hold and its alerts count nowhere, and the Customer filter does not offer it; [Metrics](Dashboard-Analytics#metrics)
has always left it out. If a real case was filed under it, give the case its customer in the case's information
window (Edit); it counts from the next load.

### A widget says *Needs the alerts-read permission.*

Since `IRIS-NG-v2.16.10` a widget over the alerts source needs the alerts-read permission, as the Alerts page
does. Without it the widget says so, the dashboard's other widgets still draw, and the editor does not offer
the alerts source; on a shared dashboard only such viewers see the message. Permissions come from your groups:
ask an administrator. See [Sharing and access](Custom-Dashboards#sharing-and-access).

## Help icons, lists and timeline files

### No (i) icons on any page

The icons are switched off for your account: **My settings → Show help icons → Shown**.
The Glossary page (user menu) works either way. On the guest portal only the war-room
definitions are shown, by design. See [Help Icons](Help-Icons).

### A lookup list shows the same value twice

Before `IRIS-NG-v2.9.0`, editing the description of a seeded value (an evidence type, IOC
type, case state or classification) added the original again at the next restart. 2.9.0
stops new duplicates; the ones already there stay until an administrator removes the extra
entry under Manage.

### Events moved by hours after importing a timeline CSV

A file downloaded before `IRIS-NG-v2.9.0` holds each event's UTC time next to the offset it
was entered in, and the import reads the time in that offset, so events entered with a
non-zero offset move by it. Download the timeline again from 2.9.0 or later and import that
file; events entered in UTC (`+00:00`) were never affected.

## Tutorials

### The tutorial panel says *Waiting for you…* and does not move on

The step finishes when what it waits for happens: an element appears, a page opens, or IRIS saves
something - a save the server refuses does not count. **Take me there** opens the page the step is
about. **Skip** marks the step done by hand, except on a step whose result the next steps need (the
id of the case it opens, for example): there, do the step. See [Tutorials](Tutorials#running-a-tutorial).

### A Fill button says "That field is not on the page yet: open the form first."

The value goes into a field of a form that is not open. Open it (the step's outline usually points at
the button that does), then click **Fill** again.

### The clean-up does not offer to delete the case

It offers only what you created after the tutorial started, with the right you already have to delete
it, and says why otherwise. A case you opened before starting, someone else's, or one you cannot open
with full access stays, and since `IRIS-NG-v2.16.10` so does a case when you lack the `standard_user` permission
the case delete routes need; delete it from the case's own menu if you should. See
[Practice data and clean-up](Tutorials#practice-data-and-clean-up).

### A webhook does not run when time is logged

Up to and including `IRIS-NG-v2.44.4` adding, changing or deleting a time entry fired no hook at all, so a sync saw the
new total only at the next edit of the case ([#221](https://github.com/zach115th/iris-ng/issues/221)). Since
`IRIS-NG-v2.45.0` it fires `on_postload_case_time_update`, not `on_postload_case_update`. If a webhook stays silent:

- Its `trigger_on` must name `on_postload_case_time_update`. A webhook on `all` or `all_update` gets it only once the
  IrisWebHooks configuration has been saved again after the update.
- On Settings → Webhooks (since `IRIS-NG-v2.46.0`) the event is `case.time_updated`.
- Saving an entry without changing it fires nothing.

The total is in the body as `total_minutes` ([Analyst Time Tracking](Analyst-Time-Tracking#logged-time-in-webhooks)).

### A built-in tutorial is missing from the list

A server administrator saved a version of it and unpublished that version (Settings → Tutorials shows
it as *Hidden*), or the tutorial is for administrators only.

## Database

### After migrating from vanilla DFIR-IRIS, no account can log in

Covered in detail at
[Getting Started](Getting-Started#troubleshooting--post-migration-login-failure). Short
version: the secrets in `.env` did not match the ones the password hashes were made with.
Applies when importing with a bundle produced by an older copy of the migration script.

### The database is empty after a restart

Check whether the Postgres volume is still attached, and — on Kubernetes — whether the
chart is using a node-local `hostPath` volume. A `hostPath` volume does not follow a pod to
another node, so a rescheduled database comes up **silently empty** rather than failing.
The shipped chart defaults to a normal PersistentVolumeClaim; `hostPath` is opt-in.

---

## Still stuck

[Open an issue](https://github.com/zach115th/iris-ng/issues) with the output of
`docker logs --tail 60 iriswebapp_app`, your release version from **Settings → Server settings → System**, and
whether the instance was upgraded or installed fresh. For anything security-relevant, follow
[Security](Security) rather than filing publicly.
