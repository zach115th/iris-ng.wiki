# Kubernetes

IRIS-NG ships a Helm chart at [`deploy/kubernetes/charts`](../tree/main/deploy/kubernetes/charts)
(chart `1.53.2`, appVersion `IRIS-NG-v2.53.2`).

> **Status.** The chart tracks the current stack: published images, an AI worker
> deployment, a normal cluster volume instead of a node-local one, and (since chart
> `1.14.0`) an Ingress that works with any controller. **Verified on live single-node
> clusters (kind):** on Kubernetes 1.34 all five pods reach `Running`, the schema is
> created and the app serves HTTP 200; chart `1.14.0` on Kubernetes 1.37, behind Traefik,
> serves the login page, signs the administrator in and accepts a 60 MB request through
> the Ingress. It has **not** been tested on a managed multi-node cluster, where node
> rescheduling and a real CSI driver are the parts that differ. See
> [Test results](#test-results).
> [Docker Compose on a single host](#simpler-docker-compose-on-one-host) remains the
> configuration this project tests continuously.

## Try it on DigitalOcean

[![DigitalOcean Referral Badge](https://web-platforms.sfo2.cdn.digitaloceanspaces.com/WWW/Badge%202.svg)](https://www.digitalocean.com/?refcode=cf43f24085eb&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge)

DigitalOcean Kubernetes (DOKS) is a straightforward place to run the chart, and the
badge above is a referral link — it gives you free starting credit, and credits this
project. Nothing in IRIS-NG depends on DigitalOcean; the chart is plain Helm and runs
on any conformant cluster.

## Images

Public images are on GHCR, multi-arch (`linux/amd64`, `linux/arm64`), pullable
anonymously — no registry secret needed.

**The chart does not pin an image tag.** `values.yaml` ships `tag: ""` for the
iris-ng images and the templates fall back to the chart's own `appVersion`, so a
packaged chart always deploys the release it shipped with. Override per component
if you need to (`irisapp.tag`, `irisworker.tag`, `irisaiworker.tag`,
`postgres.tag`); `rabbitmq` is the official RabbitMQ image on its own version
(`rabbitmq:4.4-management-alpine` since chart `1.14.0`) and is unaffected.

> Charts attached to releases before `IRIS-NG-v1.0.1` **did** pin, and the one
> attached to `IRIS-NG-v1.0.0` pinned the *previous* release's images — installing
> from that asset deploys `v2.5.0-beta.1+iris-ng.7` despite the chart being labelled
> v1.0.0. Use `IRIS-NG-v1.0.1` or later.

```bash
docker pull ghcr.io/zach115th/iriswebapp_app:IRIS-NG-v2.53.2
docker pull ghcr.io/zach115th/iriswebapp_db:IRIS-NG-v2.53.2
```

> **The image tag matches the release name** under the current
> `IRIS-NG-v<x.y.z>` scheme. Releases made under the older `+iris-ng.<build>` scheme
> substitute `-` for `+` in their image tags, since `+` is not valid in a Docker tag.

The `app` image runs three roles; the entrypoint target selects which. There is no
`nginx` deployment — the ingress controller terminates TLS in its place.

## Requirements

- **Kubernetes 1.19 or later** (`kubeVersion` in `Chart.yaml`, for the `networking.k8s.io/v1`
  Ingress) — in practice a version your provider still supports.
- **Helm 4.** Helm 3 still works, but its security fixes end on 2027-02-10.
- **An Ingress controller and its IngressClass** (`kubectl get ingressclass`). ingress-nginx,
  which earlier versions of this page installed, was retired in March 2026 and receives no
  more fixes; use a maintained controller — Traefik, HAProxy Ingress, the F5 NGINX Ingress
  Controller, Contour, or your cloud provider's.
- **A default StorageClass**, or set `postgres.persistence.storageClass` (see Persistence
  below).

## Installing

```bash
git clone https://github.com/zach115th/iris-ng.git && cd iris-ng

# An Ingress controller, once per cluster, if it has none - Traefik for example,
# made the cluster's default IngressClass:
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik -n traefik --create-namespace --set ingressClass.isDefaultClass=true

cp deploy/kubernetes/charts/values.yaml my-values.yaml
$EDITOR my-values.yaml          # see "What you must change" below

helm install iris-ng ./deploy/kubernetes/charts -n iris --create-namespace -f my-values.yaml
```

Or install the chart attached to a release, whose image tags always exist:

```bash
helm install iris-ng https://github.com/zach115th/iris-ng/releases/download/IRIS-NG-v2.53.2/iris-web-1.53.2.tgz \
  -n iris --create-namespace -f my-values.yaml
```

The app applies its database migrations when it starts; the first start takes a few
minutes. Then point DNS at the address the controller gives the Ingress:

```bash
kubectl get ingress -n iris
```

## What you must change

The chart installs with defaults, but these are placeholders you are expected to
replace or check.

**The ingress hostname.** `ingress.hosts[0].host` and `ingress.tls[0].hosts[0]` both
default to `iris.example.com`.

**The Ingress class and certificate.** `ingress.className` names your controller's
IngressClass; leave it empty to use the cluster's default class (Kubernetes writes the
default into the Ingress when it is created). `ingress.tls[0].secretName` is a TLS Secret
for the hostname in the release's namespace (`kubectl create secret tls ...`, or
cert-manager); remove `tls` if the controller provides the certificate itself.

**Every secret.** `IRIS_SECRET_KEY`, `IRIS_SECURITY_PASSWORD_SALT`, the Postgres
passwords and `IRIS_ADM_PASSWORD` all ship with well-known development values, and
they appear in `values.yaml` in plaintext. Change them, and prefer wiring them to a
Kubernetes Secret rather than committing a filled-in values file.

**Storage size.** `postgres.persistence.size` defaults to 20 GiB.

## Settings that depend on your controller

The chart sets nothing controller-specific; such settings go in `ingress.annotations` (the
chart quotes each value, so numbers and booleans arrive as the strings annotations must be).

- **Uploads.** Timeline imports and datastore files can be hundreds of megabytes. A
  controller that limits the request body needs the limit raised for this Ingress — the
  F5 NGINX Ingress Controller, for example, with `nginx.org/client-max-body-size: "0"`
  (no limit). Traefik sets no limit by default. Since `IRIS-NG-v2.15.5` the app itself
  refuses a body over 32 MB on every route that does not take files or an import
  ([Security](Security#request-size-limit-iris_max_request_mb)); the controller's limit only
  has to admit the uploads.
- **Long requests.** A synchronous AI request can take up to ten minutes; raise the
  controller's read timeout for the app's responses where it has one (F5 NGINX:
  `nginx.org/proxy-read-timeout: "600s"`).
- **HTTP to HTTPS.** Redirecting plain HTTP is a controller setting (an entry-point or
  annotation option), not part of the chart.
- **Your own Ingress.** `ingress.enabled: false` leaves the chart's out (honoured since
  chart `1.14.0`).

## Upgrading the chart

```bash
kubectl exec -n iris deploy/postgres -- pg_dump -U postgres -Fc iris_db > iris.dump
helm upgrade iris-ng ./deploy/kubernetes/charts -n iris -f my-values.yaml
```

Take the dump first: a migration is one-way. RabbitMQ keeps no volume, so an upgrade that
changes its image (chart `1.14.0` moves it from 3.13 to 4.4) starts it with empty queues —
upgrade when no background task is waiting. Keep the app, worker and AI worker on the
chart's own image: from chart `1.14.0` on, workers older than `IRIS-NG-v2.14.0` cannot start
on its broker, so do not pin an older `irisapp.tag`, `irisworker.tag` or `irisaiworker.tag`.

**Chart `1.14.1`** changes only the image version. The chart runs no nginx, so the app
server (gunicorn 27 since `IRIS-NG-v2.14.1`) takes requests straight from your Ingress
controller: besides the stricter answers listed in the [Changelog](Changelog), it refuses a
request whose `Transfer-Encoding` is not `chunked` (such as `gzip` or `identity`) with `400`,
if your controller passes one on.

**Chart `1.14.2`** sets `IRIS_WORKER_QUEUES=celery,ai_queue` on the worker when
`irisaiworker.enabled` is false (see [The AI worker](#the-ai-worker)); with the AI worker
deployed, the default, nothing in your values changes.

**Chart `1.15.0`** changes only the image version (SQLAlchemy 2.1 in the app image); nothing
in your values changes.

**Chart `1.15.1`** changes only the image version (the case-deletion fix); nothing in your
values changes.

**Chart `1.15.2`** changes only the image version (the case-routes access fix); nothing in
your values changes.

**Chart `1.15.3`** changes only the image version (the cluster-narrative access fix); nothing
in your values changes.

**Chart `1.15.4`** changes only the image version (the link fixes in AI replies and rendered
Markdown); nothing in your values changes.

**Chart `1.15.5`** changes only the image version (sign-in before a request body is read, and
the request size limit); nothing in your values changes. The chart does not set
`IRIS_MAX_REQUEST_MB`, so the app refuses a body over 32 MB on its ordinary routes; the
upload and import routes are not limited by it.

**Chart `1.16.0`** changes only the image version (the MFA hardening and the user-route changes);
nothing in your values changes. Its image carries migration `b3f7d1a9c5e2`, which runs when the
app pod starts: take a database dump before `helm upgrade`.

**Chart `1.16.1`** changes only the image version (attribute escaping, the case import's event colour and time zone
check, and the start-up wait for the database); nothing in your values changes, and there is no migration. Since this
image each role is its container's main process: a worker that exits - for example because the database was not
reachable within its wait - is now restarted by Kubernetes (the pod's restart count goes up), where before the pod
stayed *Running* with nothing consuming its queue. The chart sets `DB_RETRY_COUNT` / `DB_RETRY_DELAY` to 5 / 5 for the app only; the two workers use the
defaults, 30 tries 2 s apart.

**Chart `1.16.2`** changes only the image version (stored text in the graphs and the visual timeline
shown as text, and the alert Relationships graph limited to the cases the viewer can open); nothing in your values
changes, and there is no migration.

**Chart `1.16.3`** changes only the image version (Markdown drawn in the browser is always
filtered); nothing in your values changes, and there is no migration.

**Chart `1.16.4`** changes only the image version (no value inside an inline click handler, the
alert owner list's names as text, Markdown table alignment); nothing in your values changes, and there is no
migration.

**Chart `1.16.5`** changes only the image version (table cells as text, `POST /user/update` for the
password only); nothing in your values changes, and there is no migration.

**Chart `1.16.6`** changes only the image version (the guest invitation form's example text); nothing in
your values changes, and there is no migration.

**Chart `1.16.7`** changes only the image version (the timeline's IOC highlighting); nothing in your values
changes, and there is no migration.

**Chart `1.16.8`** changes only the image version (case access on Home's task status route, module-only
`html` / `raw` custom attributes, the review's last front-end items); nothing in your values changes, and there is no
migration.

**Chart `1.16.9`** changes only the image version (customers and related records in alert requests, the alert
list's custom conditions); nothing in your values changes, and there is no migration.

**Chart `1.16.10`** changes only the image version (what war rooms, custom dashboards, asset flags and tutorials
show and change); nothing in your values changes, and there is no migration.

**Chart `1.17.0`** changes only the image version (the schema layer on marshmallow 4); nothing in your values
changes, and there is no migration.

**Chart `1.17.1`** changes only the image version (dependency updates: SQLAlchemy, jQuery, the Markdown
renderer); nothing in your values changes, and there is no migration.

**Chart `1.18.0`** changes only the image version (celery 5.7: task results stored as JSON); nothing in your
values changes, and there is no migration of IRIS's own. At their first start the pods' celery adds two empty
columns to its own `celery_taskmeta` table; as the app and both workers start together, one of them may log
`Failed to add missing column ... already exists`, which is harmless ([Troubleshooting](Troubleshooting#failed-to-add-missing-column-at-the-first-start-of-iris-ng-v2180)).

**Chart `1.19.0`** changes only the image version (Chart.js 4 for the charts); nothing in your values changes, and
there is no migration.

**Chart `1.20.0`** changes only the image version (unused static files and script loads removed); nothing in your
values changes, and there is no migration.

**Chart `1.21.0`** changes only the image version (vis-network 10 and vis-timeline 8 for the graphs); nothing in your
values changes, and there is no migration. The release's other change, the nginx image's Content-Security-Policy,
does not reach a cluster: the chart deploys no nginx.

**Chart `1.22.0`** changes only the image version (sweetalert2 for the dialogs); nothing in your values
changes, and there is no migration.

**Chart `1.23.0`** changes only the image version (spark-md5 for the Evidence dialogs' hash); nothing in your
values changes, and there is no migration.

**Chart `1.24.0`** changes only the image version (DataTables 3 for the tables); nothing in your values changes,
and there is no migration. The release's other change, the guest-portal tunnel agent's cloudflared, does not
reach a cluster: the chart runs no tunnel agent.

**Chart `1.24.1`** changes only the image version (a code scanning fix in the tables' compatibility layer);
nothing in your values changes, and there is no migration.

**Chart `1.25.0`** changes only the image version (the select widgets, jQuery UI and the PNG export from npm);
nothing in your values changes, and there is no migration.

**Chart `1.26.0`** changes only the image version (Bootstrap's stylesheet 4.6.2, drawn as 4.1.3 drew it);
nothing in your values changes, and there is no migration.

**Chart `1.26.1`** changes only the image version (form fields marked invalid or valid drawn as before 2.26.0);
nothing in your values changes, and there is no migration.

**Chart `1.27.0`** changes only the image version (OpenID Connect sign-in on Authlib: an OIDC provider must publish
its discovery document, see [Single Sign-On](Single-Sign-On#what-iris-checks-at-sign-in)); nothing in your values
changes, and there is no migration.

**Chart `1.27.1`** changes only the image version (OpenID Connect sign-in with the local fallback off: the sign-in
page shown once after a refused sign-in or a local logout); nothing in your values changes, and there is no migration.

**Chart `1.28.0`** changes only the image version (the datastore's password archives written with AES-256); nothing in
your values changes, and there is no migration.

**Chart `1.29.0`** changes only the image version (the PostgreSQL driver, psycopg 3 instead of psycopg2); nothing in
your values changes, and there is no migration.

**Chart `1.30.0`** changes only the image version (IRIS's own theme, the sidebar scrolling natively, keyboard focus
rings); nothing in your values changes, and there is no migration.

**Chart `1.31.0`** changes only the image version (IRIS's own toasts); nothing in your values changes, and there
is no migration.

**Chart `1.32.0`** changes only the image version (the select pickers on Tom Select); nothing in your values
changes, and there is no migration.

**Chart `1.33.0`** changes only the image version (Bootstrap's script on Bootstrap 5.3); nothing in your values
changes, and there is no migration.

**Chart `1.33.1`** changes only the image version (dependency updates and a code scanning fix); nothing in your
values changes, and there is no migration.

**Chart `1.34.0`** changes only the image version (Bootstrap's stylesheet on Bootstrap 5.3); nothing in your values
changes, and there is no migration.

**Chart `1.34.1`** changes only the image version (a dependency update: pyotp 2.12.2); nothing in your values
changes, and there is no migration.

**Chart `1.35.0`** changes only the image version (jQuery 4); nothing in your values changes, and there is no
migration.

**Chart `1.35.1`** changes only the image version (a dependency update for the UI's linter: cross-spawn 7.1.2,
ESLint 10.16.0); nothing in your values changes, and there is no migration.

**Chart `1.36.0`** changes only the image version (Python 3.14 in the app, the worker and the AI worker); nothing
in your values changes, and there is no migration. Python 3.13 and later check outbound certificates more
strictly: a mail server, MISP, identity provider or AI backend behind a certificate authority of your own may need
new certificates
([Troubleshooting](Troubleshooting#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360)).

**Chart `1.37.0`** changes only the image version (the user interface built with Node.js 26; the interface itself
is unchanged); nothing in your values changes, and there is no migration.

**Chart `1.37.1`** changes only the image version (a security fix for server-rendered Markdown); nothing in your values
changes, and there is no migration.

**Chart `1.37.2`** changes only the image version (the IMAP mail poller checks the mail server's certificate); nothing
in your values changes, and there is no migration. A mail server whose certificate comes from an authority of your own
needs that authority trusted, through `SSL_CERT_FILE` ([Troubleshooting](Troubleshooting#test-imap-says-certificate-verify-failed-or-mail-stops-arriving-after-iris-ng-v2372)).

**Chart `1.37.3`** changes only the image version (a security fix for .docx reports); nothing in your values changes,
and there is no migration.

**Chart `1.38.0`** adds `extraEnv` to the app, the worker and the AI worker (empty by default, so nothing in your
values changes) and moves the image version (the .docx report engine in IRIS's source; reports unchanged); there
is no migration. An `SSL_CERT_FILE` set with `kubectl set env` goes into `extraEnv`
([Extra environment variables](#extra-environment-variables)).

**Chart `1.38.1`** changes only the image version (two war-room fixes: `/decision` and the list of slash commands);
nothing in your values changes, and there is no migration.

**Chart `1.39.0`** changes only the image version (expanded role-based access control); nothing in your values
changes. Its image carries migration `d8a3f5c1e7b2`, which runs when the app pod starts: take a database dump
before `helm upgrade`. Then grant the new group permissions in Manage -> Groups
([Changelog](Changelog)).

**Chart `1.39.1`** changes only the image version (war-room guest access); nothing in your values changes. Its
image carries migration `e6c2a9f4b8d3`, which runs when the app pod starts: take a database dump before
`helm upgrade`. Every existing guest keeps what it had ([Changelog](Changelog)).

**Chart `1.40.0`** changes only the image version (custom AI prompts); nothing in your values changes. Its
image carries migration `c7f2e9a4d1b3`, which runs when the app pod starts: take a database dump before
`helm upgrade`. Nothing changes until a prompt is customized ([Changelog](Changelog)).

**Chart `1.40.1`** changes only the image version (a dependency update: flask-marshmallow 1.6.0, with
python-socketio 5.19.0 and python-engineio 4.15.2); nothing in your values changes, and there is no migration.

**Chart `1.41.0`** changes only the image version (the case graph's relations, the Settings menu); nothing in your
values changes. Its image carries migration `a4d8e2f6c9b1`, which runs when the app pod starts: take a database dump
before `helm upgrade`. Then grant `graph_relations_manage` in Manage -> Groups where wanted ([Changelog](Changelog)).

**Chart `1.41.1`** changes only the image version (the case graph: selection and its actions, a relation's
supporting events, Materialise, Paste indicators; a fix to Settings -> Graph relations); nothing in your values
changes. Its image carries migration `e9c4b2a7d5f1`, which runs when the app pod starts: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.42.0`** changes only the image version (Markdown on mistletoe 1.6.0, a security fix for .docx reports,
dependency updates); nothing in your values changes, and there is no migration. An upgrade from chart `1.41.0` or
earlier also runs 1.41.1's migration, `e9c4b2a7d5f1`, when the app pod starts: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.43.0`** changes only the image version (the case graph: free nodes, saved views, a Table view, a time
window, undo / redo, Insights); nothing in your values changes. Its image carries migration `c3f8a1d6e9b2`, which runs
when the app pod starts: take a database dump before `helm upgrade`. An upgrade from chart `1.41.0` or earlier also
runs 1.41.1's migration, `e9c4b2a7d5f1` ([Changelog](Changelog)).

**Chart `1.43.1`** changes only the image version (the app reports the new version; two read-only scans run
from the clone); nothing in your values changes, and there is no migration. An upgrade from chart `1.42.0` or
earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app pod starts, and from chart `1.41.0` or earlier
1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.43.2`** changes only the image version (small fixes: a number too large for its column answers
404, an id that names nothing gets the reply of the routes beside it, the alert lists' `like` conditions,
dates such as `05 March 2026`, four lists in one order); nothing in your values changes, and there is no
migration. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the
app pod starts, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.53.2`** changes only the image version (python-engineio 4.16.0, pinned: the socket.io layer no
longer takes IRIS's address from `X-Forwarded-Host`, so an Ingress must pass the browser's own `Host` -
[Troubleshooting](Troubleshooting#live-updates-stop-after-iris-ng-v2532-behind-a-proxy-that-rewrites-host), [Changelog](Changelog)); nothing in your values
changes, and there is no migration. An upgrade from chart `1.50.1` or earlier also runs 1.51.0's migration,
`e4c7b1d9f3a8`, when the app pod starts, and the earlier ones the paragraphs below name: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.53.1`** changes only the image version (the socket.io layer reads the Ingress's `X-Forwarded-Proto`
itself, urllib3 2.8.1 for a security fix, and other dependency updates - [Changelog](Changelog)); nothing in your
values changes, and there is no migration. An upgrade from chart `1.50.1` or earlier also runs 1.51.0's migration,
`e4c7b1d9f3a8`, when the app pod starts, and the earlier ones the paragraphs below name: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.53.0`** changes only the image version (the [Run menus](AI-Workflows#run-menus): a lightning bolt runs
an AI workflow, a webhook or a module's action on a case or one of its items); nothing in your values changes, and
there is no migration. An upgrade from chart `1.50.1` or earlier also runs 1.51.0's migration, `e4c7b1d9f3a8`, when
the app pod starts, and the earlier ones the paragraph below names: take a database dump before `helm upgrade`
([Changelog](Changelog)).

**Chart `1.52.0`** changes only the image version (three new [tutorials](Tutorials) and **Ctrl + K** to jump to a
case); nothing in your values changes, and there is no migration. An upgrade from chart `1.50.1` or earlier also
runs 1.51.0's migration, `e4c7b1d9f3a8`, when the app pod starts, and the earlier ones the paragraph below names:
take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.51.2`** changes only the image version (the [help icons](Help-Icons) and their glossary brought up to
date); nothing in your values changes, and there is no migration. An upgrade from chart `1.50.1` or earlier also
runs 1.51.0's migration, `e4c7b1d9f3a8`, when the app pod starts, and the earlier ones the paragraph below names:
take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.51.1`** changes only the image version (Export and Duplicate keep a
[keystore](AI-Workflows#the-keystore) reference); nothing in your values changes, and there is no migration. An
upgrade from chart `1.50.1` or earlier also runs 1.51.0's migration, `e4c7b1d9f3a8`, when the app pod starts, and
the earlier ones the paragraph below names: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.51.0`** changes only the image version (the [keystore](AI-Workflows#the-keystore) for AI workflows and
webhooks); nothing in your values changes. Its migration, `e4c7b1d9f3a8`, runs when the app pod starts: take a
database dump before `helm upgrade`. An upgrade from chart `1.49.1` or earlier also runs 1.50.0's migration,
`a6d3f9c2e7b5`, from chart `1.48.0` or earlier 1.49.0's, `f2c7a9e4b6d1`, from chart `1.45.0` or earlier 1.46.0's,
`d5b9e3f7a1c4`, from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or earlier
1.41.1's, `e9c4b2a7d5f1` ([Changelog](Changelog)).

**Chart `1.50.1`** changes only the image version (the Suggestions page follows workflow sharing); nothing in your
values changes, and there is no migration. An upgrade from chart `1.49.1` or earlier also runs 1.50.0's migration,
`a6d3f9c2e7b5`, when the app pod starts, from chart `1.48.0` or earlier 1.49.0's, `f2c7a9e4b6d1`, from chart
`1.45.0` or earlier 1.46.0's, `d5b9e3f7a1c4`, from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from
chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade`
([Changelog](Changelog)).

**Chart `1.50.0`** changes only the image version (the [AI workflows](AI-Workflows) page - categories, a library,
sharing with groups, a Runs page - and the Suggestions page as a review queue); nothing in your values changes.
**One migration**, `a6d3f9c2e7b5` (the tables `ai_workflow_category`, `ai_workflow_library` and `ai_workflow_share`,
the columns `ai_workflow.category_id`, `owner_id` and `builders_access`), runs when the app pod starts: take a
database dump before `helm upgrade` - going back to chart `1.49.1` needs it. An upgrade from chart `1.48.0` or
earlier also runs 1.49.0's migration, `f2c7a9e4b6d1`, from chart `1.45.0` or earlier 1.46.0's, `d5b9e3f7a1c4`, from
chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`
([Changelog](Changelog)).

**Chart `1.49.1`** changes only the image version (dependency updates: Python 3.14.11, four Python packages, the
browser libraries); nothing in your values changes, and there is no migration. An upgrade from chart `1.48.0` or
earlier also runs 1.49.0's migration, `f2c7a9e4b6d1`, when the app pod starts, from chart `1.45.0` or earlier
1.46.0's, `d5b9e3f7a1c4`, from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or
earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.49.0`** changes only the image version ([AI workflows](AI-Workflows)); nothing in your values changes.
**One migration**, `f2c7a9e4b6d1` (the tables `ai_workflow`, `ai_workflow_version`, `ai_workflow_run`,
`ai_workflow_run_step` and `ai_suggestion`, the columns `server_settings.ai_workflows_enabled` and
`ai_workflows_daily_tokens`), runs when the app pod starts: take a database dump before `helm upgrade` - going back
to chart `1.48.0` needs it. An upgrade from chart `1.45.0` or earlier also runs 1.46.0's migration, `d5b9e3f7a1c4`,
from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's,
`e9c4b2a7d5f1` ([Changelog](Changelog)).

**Chart `1.48.0`** changes only the image version (three access fixes, the case header's new items, the top bar's
Search box); nothing in your values changes, and there is no migration. An upgrade from chart `1.45.0` or earlier
also runs 1.46.0's migration, `d5b9e3f7a1c4`, when the app pod starts, from chart `1.42.0` or earlier 1.43.0's,
`c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.47.0`** changes only the image version (Search narrowed to chosen cases); nothing in your values
changes, and there is no migration. An upgrade from chart `1.45.0` or earlier also runs 1.46.0's migration,
`d5b9e3f7a1c4`, when the app pod starts, from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart
`1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.46.2`** changes only the image version (code scanning alert #59 in the webhooks, Markdown that took
seconds to render); nothing in your values changes, and there is no migration. An upgrade from chart `1.45.0` or earlier also runs 1.46.0's migration, `d5b9e3f7a1c4`, when the app pod starts,
from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's,
`e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.46.1`** changes only the image version (a code scanning fix and a slow search in the webhooks); nothing
in your values changes, and there is no migration. An upgrade from chart `1.45.0` or earlier also runs 1.46.0's migration, `d5b9e3f7a1c4`, when the app pod starts,
from chart `1.42.0` or earlier 1.43.0's, `c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's,
`e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.46.0`** changes only the image version (IRIS's own [webhooks](Webhooks)); nothing in your values
changes. **One migration**, `d5b9e3f7a1c4` (the tables `webhook` and `webhook_delivery`, the column
`server_settings.instance_url`), runs when the app pod starts: take a database dump before `helm upgrade` - going
back to chart `1.45.0` needs it. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration,
`c3f8a1d6e9b2`, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1` ([Changelog](Changelog)).

**Chart `1.45.0`** changes only the image version (logged time reaches webhooks); nothing in your values changes, and
there is no migration. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when
the app pod starts, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.44.4`** changes only the image version (dependency updates); nothing in your values changes, and there is
no migration. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app
pod starts, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.44.3`** changes nothing in the templates or in your values. Its image carries small fixes - an
escalated case takes the customer's sector tags and the CERT-XLM tag among them ([Changelog](Changelog)) - and
there is no migration. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`,
when the app pod starts, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump
before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.44.2`** changes nothing in the templates or in your values. Its image carries small fixes - the
STIX exports redact entity names as the MISP push does among them ([Changelog](Changelog)) - and there is no
migration. An upgrade from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app
pod starts, and from chart `1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before
`helm upgrade` ([Changelog](Changelog)).

**Chart `1.44.1`** changes nothing in the templates or in your values. Its image carries small fixes - the
Pinecone API key write-only among them ([Changelog](Changelog)) - and there is no migration. An upgrade from
chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app pod starts, and from chart
`1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.44.0`** changes nothing in the templates or in your values. Its image deletes what a case or an alert
holds when it is deleted, in one transaction ([Changelog](Changelog)), and there is no migration. An upgrade from
chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app pod starts, and from chart
`1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**Chart `1.43.3`** passes `irisapp.IRIS_ANALYTICS_SCRIPT_URL` and `irisapp.IRIS_ANALYTICS_SITE_ID` to the app when
they are set; no earlier chart rendered them (set them through `irisapp.extraEnv` there, and set each in one place:
drop it from `extraEnv` when you set the value). `irisworker.NUMBER_OF_CHILD`, the worker's process count, is listed
in `values.yaml` and rendered only when it is set (empty = one per CPU, as before), and `DOCKERIZED`, which nothing
reads, is no longer rendered for the worker and the AI worker. The image carries small fixes (a case id that names
no case answers `404`, the legacy timeline lists, a module's removal, the datastore, error messages, the OpenID
Connect log line, marked checkboxes). Nothing else in your values changes, and there is no migration. An upgrade
from chart `1.42.0` or earlier also runs 1.43.0's migration, `c3f8a1d6e9b2`, when the app pod starts, and from chart
`1.41.0` or earlier 1.41.1's, `e9c4b2a7d5f1`: take a database dump before `helm upgrade` ([Changelog](Changelog)).

**From chart `1.13.3` or earlier,** the Ingress changed:

- The old path `/(.*)` was an ingress-nginx regular expression; other controllers read it
  literally, and on Traefik it served nothing (404 for every page). The new path is `/` with
  `pathType: Prefix`. A values file kept from an earlier chart keeps its own path and
  annotations, so copy the new `ingress` section from `values.yaml` into it.
- The chart no longer sets `className: nginx` or ingress-nginx annotations. Set
  `ingress.className` (or leave it empty for the default class) and put what your controller
  needs in `ingress.annotations`. Still on ingress-nginx for now? Keep `className: nginx`,
  and leave `nginx.ingress.kubernetes.io/rewrite-target: /$1` behind: it rewrote the old
  path's capture group, which `/` does not have.

## Persistence — read this before storing real cases

Case data, evidence metadata and AI artifacts all live in Postgres, so the database
volume is the thing that matters.

By default the chart now requests a normal `ReadWriteOnce` volume from the **cluster
default StorageClass** (`do-block-storage` on DOKS). Earlier chart versions hardcoded
a `hostPath` PersistentVolume with `ReadWriteMany`, which is wrong twice over on a
managed cluster: `hostPath` is node-local, so the database comes up **silently empty**
if the pod ever reschedules onto another node, and `ReadWriteMany` is unsupported by
most block-storage CSI drivers.

```yaml
postgres:
  persistence:
    enabled: true
    storageClass: ""          # "" = cluster default
    accessMode: ReadWriteOnce
    size: 20Gi
    hostPath:
      enabled: false          # true only for kind/minikube single-node clusters
```

Confirm the claim actually bound before putting anything real on it:

```bash
kubectl get pvc -n iris
```

Back up that volume. `scripts/import_vanilla_db.sh` covers migrating an existing
database in.

## The AI worker

`irisaiworker` is deployed by default and consumes the dedicated `ai_queue` at
concurrency 1 — one model call in flight at a time.

Keep `replicaCount` at 1. The bound is deliberate; scaling it up multiplies concurrent
load on whatever backend is serving the model.

The main worker takes only the default queue, so AI jobs run on this deployment alone.
With `irisaiworker.enabled: false` the chart sets `IRIS_WORKER_QUEUES=celery,ai_queue` on
the main worker (since chart `1.14.2`), so AI jobs still run, there - but a long model
call then holds a slot that module hooks, imports and MISP sync need. Without an AI
backend configured, nothing is queued either way. See
[AI Features → Async job queue](AI-Features#async-job-queue).

The model itself runs outside the cluster in most setups; if that is a local LM Studio
or Ollama, it must be reachable from the pods.

## TLS material

The app and worker mount four Secrets built from files under `charts/certificates/`
via `.Files.Glob`. That directory is **not shipped with the chart**, so this is off by
default (`certificates.enabled: false`) — otherwise the Secrets render empty and
mount an empty directory where the CA file should be.

Enable it only after placing `rootCA/irisRootCACert.pem`, `rootCA/*`,
`web_certificates/*` and `ldap/*` under `charts/certificates/`. The CA file is mounted
at `/etc/irisRootCACert.pem` in the app, worker and AI worker pods, and nothing reads it
until `SSL_CERT_FILE` names it - which a mail server with a certificate authority of your
own needs since `IRIS-NG-v2.37.2`. Since chart `1.38.0` it goes into `extraEnv`
([Extra environment variables](#extra-environment-variables)); with an earlier chart, set it
with `kubectl set env` ([Troubleshooting](Troubleshooting#test-imap-says-certificate-verify-failed-or-mail-stops-arriving-after-iris-ng-v2372)).
For ingress TLS use [cert-manager](https://cert-manager.io/) with a ClusterIssuer plus `ingress.tls`.

## Extra environment variables

Since chart `1.38.0` the app, the worker and the AI worker each take a list of extra environment variables -
`irisapp.extraEnv`, `irisworker.extraEnv` and `irisaiworker.extraEnv` - appended after the chart's own. An entry is a
Kubernetes `env` entry: a `name` with a `value`, or a `valueFrom` (a Secret key, for example). The lists are empty by
default, and the chart renders as before without them.

A mail server whose certificate comes from a certificate authority of your own: place the authority's certificate in
`charts/certificates/rootCA/irisRootCACert.pem` with `certificates.enabled: true` ([TLS material](#tls-material)) and
name it in `SSL_CERT_FILE` for the app (**Test IMAP**, **Test SMTP**) and the worker (the mail poller, and the mail
IRIS sends):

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

`SSL_CERT_FILE` replaces only the image's default certificate file; its directory of public authorities is still read,
so servers with public certificates stay trusted. An `SSL_CERT_FILE` set earlier with `kubectl set env` belongs here.

## Database authentication

`postgres.POSTGRES_HOST_AUTH_METHOD` now defaults to `scram-sha-256`. Earlier chart
versions hardcoded `trust`, which accepts any connection reaching the service with no
password at all. Set it back to `trust` only if you deliberately want an
unauthenticated database.

## Sizing

| Component | Requests |
|---|---|
| `iris_app` | 1 CPU / 2 GB |
| `iris_worker` | 0.5 CPU / 1 GB |
| `ai_worker` | 0.5 CPU / 1 GB |
| `postgres` | 1 CPU / 2 GB + 20 GB volume |
| `rabbitmq` | 0.25 CPU / 512 MB |

Two 4 GB nodes is a reasonable starting point.

## Simpler: Docker Compose on one host

For evaluation, a single 4 GB Droplet running the compose stack is faster to stand up
and is the configuration this project actually tests:

```bash
git clone https://github.com/zach115th/iris-ng.git && cd iris-ng
bash scripts/generate_dev_certs.sh
bash scripts/iris_helper.sh --init
docker compose -f docker-compose.dev.yml up -d --build
```

Full walkthrough in [Getting Started](Getting-Started).

## Test results

### Chart `1.38.0`'s `extraEnv` (kind v0.33.0, Kubernetes 1.37, single node)

With `certificates.enabled`, a test certificate authority and a server certificate it signed under
`charts/certificates/`, and `SSL_CERT_FILE=/etc/irisRootCACert.pem` in each component's `extraEnv`: the app, worker and
AI worker pods each carried the variable, Python's default verify paths named the file, and a client built with
`ssl.create_default_context()` - as the IMAP poller builds it - verified the signed certificate (TLS 1.3); the
PostgreSQL pod was untouched. The previous chart with the same values set no variable in any pod, and the same check
failed (`unable to get local issuer certificate`). `helm template` without `extraEnv` renders as before, and with it
appends each component's own entries to that component only.

### Chart `1.14.0` (kind v0.33.0, Kubernetes 1.37, single node)

Traefik installed as the cluster's default IngressClass, the chart with its shipped
values, and the app, worker and AI worker on an image built from the `IRIS-NG-v2.14.0`
code (the published release images were booted separately, with Docker Compose):

| Check | Result |
|---|---|
| The previous chart's path (`/(.*)`, `pathType: Prefix`) to a test service | `404` for `/` and `/login` (the new `/`: `200`) |
| App pod | reports ready |
| Broker | `rabbitmq:4.4-management-alpine` |
| Worker + AI worker | both answer `celery inspect ping` |
| The Ingress | created without a class; Kubernetes stored the default (`traefik`) |
| `GET /login` through the Ingress | `HTTP 200` with the login form |
| Administrator login through the Ingress | `302` into the application |
| A 60 MB request body through the Ingress | not refused (no `413`) |

### First test (kind, Kubernetes 1.34, single node)

Installing with the shipped defaults and no overrides:

| Check | Result |
|---|---|
| `helm install` with defaults | succeeds, no overrides needed |
| Pods | 5/5 `Running` — app, worker, ai-worker, postgres, rabbitmq |
| PVC | `Bound`, 20Gi, RWO, cluster default StorageClass |
| Schema | 95 tables, Alembic at head, migrations ran |
| App | `HTTP 200` on `/login`, locally and cross-pod via Service DNS |
| AI worker | bound to `ai_queue`, `concurrency: 1`, reports ready |
| Postgres auth | `pg_hba` shows `scram-sha-256` **and** the app connects |
| `irisaiworker.enabled=false` | AI worker cleanly removed, rest unaffected |

That last Postgres row is the meaningful one: password auth is enforced *and* the
application authenticates, which could not happen while the env var was misspelled.

**Not covered:** any managed multi-node cluster. Node rescheduling, a real CSI
driver, an Ingress controller behind a cloud load balancer, and cert-manager are
exactly the parts a single-node test cannot exercise.

## Known gaps

- **Only single-node tested** — see [Test results](#test-results).
- **Secrets are plaintext values**, not Kubernetes Secrets.
- **No HorizontalPodAutoscaler, PodDisruptionBudget, NetworkPolicy or resource
  defaults** — `resources: {}` means pods are BestEffort until you set them.
- **Postgres is a Deployment, not a StatefulSet**, with `replicaCount` exposed;
  running more than one replica against one RWO volume will not work.

Reports from a real install are welcome — see
[CONTRIBUTING.md](https://github.com/zach115th/iris-ng/blob/main/CONTRIBUTING.md).
- **Guest portal** (since `IRIS-NG-v2.4.0`): its portal-only nginx server block and the tunnel agent overlay are Docker Compose features; the chart has no nginx pod, so guests are not reachable on a Helm install. See [Guest Portal](Guest-Portal).
