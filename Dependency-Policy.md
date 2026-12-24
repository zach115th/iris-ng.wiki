# Dependency Policy

Why some dependencies sit well behind their latest release, and what it would take to move
them. Everything here is deliberate — if you are wondering why an automated bump keeps
being closed, this is the page.

## Held back on purpose

| Dependency | Held at | Why |
|---|---|---|
| **PostgreSQL** | 17 | A major Postgres version is a data migration, not a dependency bump |
| **jQuery** | 4.x | A major removes APIs and nothing fails at build time: pages break one interaction at a time (4.x took one, `IRIS-NG-v2.35.0`) |
| **Bootstrap** | 5.3.x | A major is a migration of the whole interface, not an update (the script took one to 5.3 in `IRIS-NG-v2.33.0`, the stylesheet in `IRIS-NG-v2.34.0`) |
| **Node** | 26 LTS | Build-time only; a major moves deliberately to the next LTS line (26 since `IRIS-NG-v2.37.0`) |
| **Python** | 3.14 | A new minor version is an interpreter upgrade; the development container moves with the app image (3.14 since `IRIS-NG-v2.36.0`) |
| **marshmallow** | 4.x | A major is a migration of every schema, not an update (4.x took one, `IRIS-NG-v2.17.0`) |
| **python-docx / docxtpl** | 1.x / 0.x | The report engine writes .docx reports with them: a minor or patch moves with a comparison of rendered reports, a major is a migration (1.2.0 / 0.20.2 since `IRIS-NG-v2.38.0`) |
| **mistletoe** | 1.x | Both Markdown renderers - the report's and the server-rendered HTML - are written for its tokens, so they move together: a minor or patch with a comparison of rendered pages and reports, a major is a migration (1.6.0 since `IRIS-NG-v2.42.0`, 0.7.2 before) |
| **graphql-core** | 3.2.x | graphene 3.4.3 requires `graphql-core<3.3`; `/graphql` runs on it directly |
| **python-dateutil** | 2.x | graphene, behind `/graphql`, requires `python-dateutil<3` and celery 5.7.0 pins 2.9.0.post0 — 3.0 cannot install yet; pymisp 3 waits on it |
| **pymisp** | 2.5.x | pymisp 3 requires python-dateutil 3, which cannot install yet |
| **Chart.js** | 4.x | A major is a migration of every chart, not an update (4.x took one, `IRIS-NG-v2.19.0`) |
| **vis-network / vis-timeline** | 10.x / 8.x | A major is a migration of the case graph, the alert graph and the visual timeline (`IRIS-NG-v2.21.0` took one) |
| **sweetalert2** | 11.x | A major is a migration of every dialog: `iris/swal_compat.js` maps sweetalert 2.1.2's `swal()` onto its options, results and class names |
| **DataTables** | 3.x | A major (of DataTables or one of its extensions) is a migration of every table: `iris/datatables_compat.js` reaches DataTables 3's settings object and patches its extensions |
| **RabbitMQ** | 4.x | A major can remove broker features Celery relies on: 4.0 refused queues Celery declares until the app opted out (`IRIS-NG-v2.14.0`) |
| **actions/download-artifact** | 7.x | v8 stops unzipping artifacts by default; it moves with the CI test jobs that download the image tarballs |

### PostgreSQL

A PostgreSQL 18 server **will not start on a PostgreSQL 17 data directory**. Bumping the
image tag means every existing installation comes up with a crash-looping database, not a
warning. Moving majors requires a `pg_dumpall`, removing the volume, starting the new
version clean, and restoring — the shape `scripts/migrate_postgres_17.sh` implements for
the 12 → 17 move.

There is also no urgency: **PostgreSQL 17 is supported until 2029**. The 12 → 17 move was
forced by end of life; this one is not.

### jQuery

**jQuery 4.1** since `IRIS-NG-v2.35.0` (3.8.0 before), the classic build from the npm package `jquery`, served as
`js/core/jquery.min.js`. The move was a migration, not an update. jQuery 4 removed helpers (`$.trim`, `$.isNumeric`,
`$.isArray`, `$.parseJSON`, `$.isFunction`, ..., and `.sort()`, `.push()` and `.splice()` on a jQuery object), adds
`px` to a bare number only for sizes, margins, paddings, border widths and offsets, removes an attribute set to
`false`, and runs focus events in the browser's order. IRIS's calls were rewritten, and the tag widget
(`js/plugin/tagsinput/suggesttag.js`, a plugin IRIS keeps a patched copy of) was patched: it sorted its suggestions
on a jQuery object, which jQuery 4 no longer allows ([Development Guide](Development-Guide#jquery-is-41-what-it-removed-and-what-it-changes)). The
plugins IRIS loads run on jQuery 4: select2 4.2 and jQuery UI 1.14 were compared on it in IRIS's own pages,
jquery-validation declares it since 1.22.0, and DataTables 3 and Bootstrap 5.3 need no jQuery and add their jQuery
plugins when it is on the page.

**Majors are held.** Nothing fails at build time: the bundle builds, ships and breaks in the browser one interaction
at a time. A major moves as a migration, compared page by page with the release before it, with jQuery Migrate
loaded to find any removed API still called. What jQuery 4 only deprecates still runs, and IRIS still uses it: the
event shorthands (`.click(fn)`, `.submit()`, ...), `.hover()`, `.bind()` and `$.proxy()` (in jquery-ui-touch-punch,
the touch adapter for jQuery UI's drags, unchanged since 2014), and the positional selectors (`:first`, `:eq()`); a
later major may remove them.

Before `IRIS-NG-v2.25.0` jQuery was served as `jquery.3.2.1.min.js`, a name that held whichever 3.x the lockfile had.

### Bootstrap

**The script is 5.3** since `IRIS-NG-v2.33.0` - Bootstrap 5.3.9's bundle, Popper 2 inside - and **the stylesheet**
since `IRIS-NG-v2.34.0`, both from the npm package `bootstrap`. The script's move was a migration, not an update:
Bootstrap 5 reads only `data-bs-*` attributes (the markup's `data-toggle`, `data-dismiss`, `data-backdrop` and the
rest were renamed), opens a dialog only with `'show'` (67 calls were rewritten), and places tooltips, popovers and
menus with Popper 2, which `js/iris/bootstrap_defaults.js` makes place them as Popper 1 did
([Development Guide](Development-Guide#bootstraps-script-is-53-bootstrap_defaultsjs)). So was the stylesheet's: the
markup and IRIS's stylesheets took Bootstrap 5's class names, input groups lost their `-prepend` / `-append`
wrappers, and `css/bootstrap_compat.css`, rewritten for 5.3, keeps 4.1.3's look
([Development Guide](Development-Guide#bootstraps-stylesheet-is-53-drawn-as-413-drew-it)). The stylesheet came from
npm from `IRIS-NG-v2.26.0` (4.6.2, from the npm alias `bootstrap4` in 2.33.0 and 2.33.1; a hand-copied 4.1.3
before).

Dependabot ignores Bootstrap majors (6, on `@floating-ui`, would be a migration of its own); 5.3.x patch releases
come through, and one is checked against the build before it - the script control by control, the stylesheet page
by page, element by element.

### Node

The user interface is built with Node 26 since `IRIS-NG-v2.37.0` (24 before): `node:26.15.1-alpine3.24` since
`IRIS-NG-v2.53.1` (26.15.0 from `IRIS-NG-v2.49.1`, 26.14.0 from `IRIS-NG-v2.42.0`, 26.13.1 before), named by
its **patch release** on a named Alpine, as the Python stages are - a floating tag such as `node:26-alpine` drifts
(a build keeps whatever it pulled first). Minor and patch releases still arrive as updates; a major is moved by
hand, together with the development compose's `new-ui` service, the end-to-end CI job's `node-version` and the
end-to-end tests' `@types/node`.

Node is **build-time only** here: it compiles the UI bundle, and the runtime image contains no Node binary. Moving
from 24 to 26 produced a byte-identical bundle - the same 689 files on Node 24.22.3, 24.23.0 and 26.13.1, and for
arm64 on 24.23.0 and 26.13.1 - so tracking Current buys nothing. The project moves to the next LTS line
deliberately. A minor or patch release is checked like any update: 26.13.1 -> 26.14.0 (`IRIS-NG-v2.42.0`) and
26.14.0 -> 26.15.0 (`IRIS-NG-v2.49.1`, a security release) and 26.15.0 -> 26.15.1 (`IRIS-NG-v2.53.1`) each built
the same interface, file for file, for amd64 and arm64.

Odd-numbered majors up to 25 were "Current" for about six months and reached end of life without ever becoming
LTS - Node 25 was already past end of life when an automated bump first proposed it. Node's release schedule gives
27 an LTS phase (from 2027-10-20); a line is not adopted before it is LTS.

### Python

The app image runs Python 3.14 since `IRIS-NG-v2.36.0` (3.12 before): `python:3.14.11-slim-trixie` since
`IRIS-NG-v2.49.1` (3.14.10 before), with its build stage on `python:3.14.11-trixie`. Both stages name the same **patch release**, so a rebuild gets the same
interpreter - a minor tag such as `python:3.14` drifts (a build keeps whatever it pulled first), and the Python
environment built in the first stage must run on the interpreter of the second. Patch releases still arrive as
updates, for both stages at once. 3.14.11 (`IRIS-NG-v2.49.1`) left the installed packages, the application code and
the static files as they were; a run of 435 standard-library cases inside both images (dates, HTTP framing,
cookies, the bundled OpenSSL, expat, sqlite and zlib) differed in exactly the 27 its release notes describe, and in
none between two runs of the same image. Two of its changes reach IRIS: two misread date forms are refused
([Troubleshooting](Troubleshooting#give-a-date-as-yyyy-mm-dd-or-a-date-filter-answers-400-after-iris-ng-v2491)),
and a malformed Content-Length from a server IRIS calls fails the request.

A new minor version (3.15, ...) is an interpreter upgrade, not a tag bump: the vendored report generator and
wheels below are exercised only when the app boots and builds a report, compiled extensions need wheels for the
new interpreter, and the standard library changes under the code, so a green build proves nothing. It is
adopted deliberately, with the full boot, report and GraphQL checks; 3.14 was compared with 3.12 on the same code
- the installed packages, the database migrations, the API's replies, the suites, the server-rendered pages,
the reports, the mail IRIS sends and reads, the datastore's zips and OpenID Connect sign-in. Python 3.13 and later
check server certificates more strictly
([Troubleshooting](Troubleshooting#certificate-verify-failed-from-a-mail-server-misp-an-identity-provider-or-an-ai-backend-after-iris-ng-v2360)).

The development container (`.devcontainer/`) runs **the same interpreter as the app image**
(`devcontainers/python:3.14-trixie`; its tags name the minor version only) and is built from its own
Dockerfile. One on a different interpreter fails, or passes, for reasons production will not reproduce: it once
sat on 3.9 long enough to stop importing the app at all. Proposals to move it on its own (3.13, and 3.15 in
`IRIS-NG-v2.8.8`) are declined, Dependabot ignores minor and major updates for both the `python` and the
`devcontainers/python` images, and the development container's `FROM` line changes in the same commit as the
app image's.

### marshmallow

marshmallow moved to 4.x in `IRIS-NG-v2.17.0` (4.4.0), with flask-marshmallow 1.5.0 (1.6.0 since
`IRIS-NG-v2.40.1`) and
marshmallow-sqlalchemy 1.6.0; until then those two were held at 1.4.0 and 1.5.x, the last releases that
accept marshmallow 3. A major stays held: it changes how every schema loads and writes, so it moves as a
project of its own. What the move kept as it was:

- **the placeholder session.** flask-marshmallow 1.5.0 and later hand auto schemas the database session
  (1.4.0 set it on the wrong class), and with it a create request naming an existing record's id would load that
  record and overwrite it. IRIS's schemas keep the placeholder, so such a request still fails before any
  record is read (see the
  [Development Guide](Development-Guide#every-auto-schema-derives-from-irisautoschema)).
- **how Boolean and date-time fields write their values.** marshmallow 4 passes a non-boolean value
  through a Boolean field and fails on a plain date in a date-time field; IRIS's fields keep
  marshmallow 3's output.

What changed: marshmallow 4 reads dates with Python's own parser, so a date-time field also takes a date
alone, a date and an hour, the basic format and ISO week dates (see
[A date sent without a time is now stored as midnight](Troubleshooting#a-date-sent-without-a-time-is-now-stored-as-midnight)).
The move was proven by a contract probe that dumped real records and fed every field of every schema (53)
the same inputs on both versions, by the full test suite, and by mutants of each kept behaviour.

### The report generator

The report engine, `docx_generator`, is part of IRIS's source since `IRIS-NG-v2.38.0`
(`source/docx_generator/`: the 0.8.0 wheel IRIS shipped until 2.37.3, file for file, with two
fixes from 0.9.1), and `requirements.txt` pins what it needs - python-docx, docxtpl,
docxcompose and mistletoe - where Dependabot sees them. Moving python-docx or docxtpl changes
the reports it writes, so they move only with a comparison of rendered reports: for 1.2.0 and
0.20.2 the bundled templates, two customised ones and templates embedding a document rendered
identical, part for part. Dependabot proposes their minor and patch releases; a major is held.
mistletoe moved to 1.6.0 in `IRIS-NG-v2.42.0`, the report's renderer with the pages' ([mistletoe](#mistletoe)). The wheel's pin on `docxcompose` (1.1.2) was relaxed
in `IRIS-NG-v2.14.1`: docxcompose is pinned in `requirements.txt` (2.2.0, which brings Babel
for document date properties) and kept current. It is used when a report template embeds another document, and before 2.2.0
was adopted the reports were compared part by part: the bundled templates, a customised one,
and templates embedding documents with their own styles, numbering, tables, pictures and
sections rendered the same.

### mistletoe

mistletoe renders the Markdown the server draws into pages (`render_markdown_safe()`) and the Markdown a .docx report
prints (the report engine's renderer). Both are written for its tokens, so they move together. 1.6.0
(`IRIS-NG-v2.42.0`, from 0.7.2) changed those tokens and both renderers were rewritten for it. The move was proven
by rendering every stored Markdown field of a test database and written samples - 16,653 texts - as pages and as
report text on both versions: every render that differs is a difference the CHANGELOG lists, and no render that
worked fails now. A whole case report was compared too, every changed character accounted for (most were the word
"None" the old renderer printed for a style the template lacks). Dependabot proposes mistletoe's minor and patch
releases; a major is held. Its token types are shared by every renderer in the process - see the
[Development Guide](Development-Guide#mistletoes-token-types-are-shared-by-every-renderer-in-the-process).

### python-dateutil

python-dateutil 3.0 cannot be installed yet: **graphene** — the GraphQL library under
graphene-sqlalchemy and `/graphql`, at its newest release 3.4.3 — declares
`python-dateutil<3`, so pip refuses the combination outright. The hold lifts when a graphene
release accepts 3.x; the two then move together. There is no advisory against 2.9.0.post0.

IRIS itself uses only `dateutil.parser` (dates in the verified executive summary's checks and
in the API schemas). 3.0's large change is in `dateutil.tz`: a rewritten `tzfile` that follows
PEP 495 for times inside a daylight-saving gap (the offset from before the transition, where
2.x used the one after), time zone data read from the system or the `tzdata` package instead
of a bundled copy, and `tz.TZPATHS` removed. That move needs a before/after check of date
parsing with named zones, offsets and DST gaps.

**pymisp 3.0** (the MISP module's client) requires `python-dateutil>=3.0.0` and waits on it. The other way
round, **celery 5.7.0**, in IRIS since `IRIS-NG-v2.18.0`, pins `python-dateutil==2.9.0.post0` exactly, so the move
also needs a celery 5.7.x that relaxes that pin (celery's development branch already does). graphene's
only use of dateutil parses `DateTime` *inputs*, which IRIS's GraphQL schema has in one place - the date
filter of `cases`
(`filter: {initialDate: {eq: ...}}`) - so the dateutil move also checks that filter's date parsing.

### celery

celery is on **5.7.x** since `IRIS-NG-v2.18.0` (held at 5.6.x before). Its database result backend, the one IRIS
uses, encodes task results with the configured result serializer (JSON here) instead of pickling them. The status
object that module hooks, the import pipelines, the AI job runner and the update check return is stored through a
JSON type of IRIS's own, and IRIS's result backend never falls back to unpickling a stored result (see the
[Development Guide](Development-Guide#celery-stores-task-results-as-json)). Results that 5.6 stored are not
opened: DIM Tasks shows a note for them until celery's daily clean-up removes them. celery 5.7.0 also pins
python-dateutil (see above). A new celery
minor release is checked by running real tasks on both workers - a module hook, an AI job, the beat - and reading
each back through DIM Tasks, and against the broker's queue declarations, which a new default could change.

### pymisp

pymisp, the MISP client of the bundled MISP module, is held at **2.5.x**: pymisp 3.0 requires
python-dateutil 3, so the update cannot install (see above). Nothing else in 3.0 reaches IRIS: the
search and request code the module uses is unchanged, and it connects to an older MISP server the same
way, logging only that the server recommends an older PyMISP. It moves together with python-dateutil.

### Chart.js

The charts on Metrics, Inventory and the custom dashboards use **Chart.js 4** since `IRIS-NG-v2.19.0` (2.9.4 before;
the 2.x line has had no release since 2020). The build copies `chart.js/dist/chart.umd.min.js` to
`assets/js/core/charts.js`, the file the pages load. The copy step skips a source a release no longer ships
without failing the build, so the library would quietly disappear from the bundle: check `dist` after a Chart.js
update. The charts look as they did on 2.9.4 - `iris/chart_defaults.js`, loaded after `charts.js`, puts back the
2.x defaults 4.x changed (see the [Development Guide](Development-Guide#charts-are-chartjs-4-drawn-as-chartjs-294-drew-them)).

Minor and patch releases of 4.x are taken as they come. A major is a migration of every chart and stays held: the
move to 4.x ported each chart and compared it with 2.9.4 on the same data before and after - what it draws, its
legend, axes and plot area, and the tooltip a hover shows.

### vis-network and vis-timeline

The case graph, the alert graph and the visual timeline use **vis-network 10** and **vis-timeline 8** since
`IRIS-NG-v2.21.0` (vis 4.21 before; its npm package is deprecated). The build copies each library's standalone build
(`standalone/umd/`), which bundles what the library depends on, to `assets/js/plugin/vis/vis-network.min.js` and
`vis.graph.js`; npm also records the peer packages the libraries name (vis-data, vis-util, moment, ...), none of
which is served. As with Chart.js, a release that stops shipping that path would drop the library from the bundle
without failing the build: check `dist` after an update.

Minor and patch releases are taken as they come. A major is a migration and stays held: the move from 4.21 compared,
on the same data before and after, the tooltip every node and edge shows on a hover, every label drawn, the
timeline's items, axis and time window, and every page's Content-Security-Policy violations.

### sweetalert2

Every dialog uses **sweetalert2 11** since `IRIS-NG-v2.22.0` (sweetalert 2.1.2 before, with no release since 2018).
The build copies `sweetalert2/dist/sweetalert2.min.js` to `assets/js/plugin/sweetalert2/` and `sweetalert2.min.css`
to `assets/css/`; as with Chart.js, a release that stops shipping either path would drop it from the bundle without
failing the build: check `dist` after an update. Earlier 11.x releases (11.10.0 to 11.22.3 among them) carried code
that froze the page for some visitors, by browser language and domain; it is gone since 11.22.4. Read a new
release's diff for code that depends on the visitor's language, location or domain, or that reaches the network.

Minor and patch releases are taken as they come. A major is a migration and stays held: `iris/swal_compat.js` maps
2.1.2's `swal()` onto sweetalert2's options, its result object, its three button places and its class names, and
`css/swal_compat.css` restyles its parts. The move from 2.1.2 compared every dialog IRIS opens - what each button,
Escape, a click outside, the timer and `swal.close()` resolve with, what it shows to the pixel, its motion frame by
frame - and every confirm path in the pages: Cancel sends nothing, the confirm sends the request.

### DataTables

Every table uses **DataTables 3** since `IRIS-NG-v2.24.0` (1.10.16 before, a download-builder bundle from 2017 copied
in by hand), with Buttons 4, Responsive 4, Select 4 and RowGroup 2 and the Bootstrap 5 integrations of DataTables and
Buttons (the Bootstrap 4 ones until `IRIS-NG-v2.34.0`), all from npm (`datatables.net`, `datatables.net-bs5`,
`datatables.net-buttons`, `datatables.net-buttons-bs5`, `datatables.net-responsive`, `datatables.net-select`,
`datatables.net-rowgroup`). The build copies each package's minified script to `assets/js/plugin/datatables/` and
Buttons' Bootstrap 5 stylesheet to `assets/css/`; as with
Chart.js, a release that stops shipping one of those paths would drop it from the bundle without failing the build:
check `dist` after an update. The case pages' right-click menu, `dataTables.contextualActions.min.js`, is a copy
vendored in the tree and did not change.

Minor and patch releases are taken as they come. A major of any of them is a migration and stays held:
`iris/datatables_compat.js` gives DataTables 3 1.10.16's class names, layout, texts, ordering and column widths
through its settings object and patches Responsive's resize, RowGroup's group row and Buttons' exports, and
`css/datatables_compat.*.css` carry Select's, Responsive's and RowGroup's stylesheets of 1.10.16's time. The move from
1.10.16 compared every table IRIS shows, page by page, before and after: its rows, ordering, search, paging,
exports, column visibility, selection and right-click menu, Responsive's hidden columns and child rows, the task
status editor, and each table's look by computed style and screenshot.

### select2, Tom Select and jQuery UI

The select widgets and jQuery UI come from npm since `IRIS-NG-v2.25.0` (copies made by hand before): select2 4.2
(`dist/js/select2.full.min.js` to `js/plugin/select/select2.js`, its stylesheet to `css/select2.css`), Tom Select 2.7
since `IRIS-NG-v2.32.0` (`dist/js/tom-select.complete.min.js` to `js/plugin/tom-select/tom-select.complete.min.js`;
bootstrap-select 1.13.18 and ajax-bootstrap-select 1.4.5 from npm and a vendored bootstrap-multiselect 1.1.1 before),
and jQuery UI 1.14, of which the build joins only the modules IRIS calls into `js/plugin/jquery-ui/jquery-ui.js`
([Development Guide](Development-Guide#jquery-ui-is-iriss-build-of-the-widgets-it-calls)). The PNG export (*Export page as PNG*) uses
html2canvas-pro 2 (`js/plugin/html2canvas-pro/html2canvas-pro.min.js`, loaded on its first click), a fork of
html2canvas 1.4.1 that defines the same `html2canvas()`; 2.6.6 (`IRIS-NG-v2.42.0`) draws a centred field's text in
its middle and a right-aligned field's text inside the field, measured in Chrome with IRIS's options, while text, a
left-aligned field and a table give the same pixels. As with Chart.js, a release that stops shipping a copied path
would drop it from the bundle without failing the build: check `dist` after an update. A jQuery UI release that
moves or removes one of the joined modules stops the build instead.

Tom Select draws the pickers through `js/iris/picker_compat.js`, which gives it bootstrap-select's,
ajax-bootstrap-select's and bootstrap-multiselect's API and markup
([Development Guide](Development-Guide#pickers-are-tom-select-behind-the-plugins-api-picker_compatjs)) and replaces
some of Tom Select's own methods through its plugin hooks, so an update is read for changes to those methods as well as
checked on every picker. Only the complete build is copied, and it carries its own copy of Tom Select's search
libraries; `ui/package.json` holds the installed `@orchidjs/sifter` at 1.1.0 with an `overrides` entry, as 1.2.0 was a
day old when Tom Select came in. An update of these packages is checked on the pages that use them: select2's openers
on the case pages, every picker closed, open, searched and chosen (the case switcher's and the alerts merge dialog's
searches among them), a dialog dragged by its header, the comments panel and the notes pane resized, and the PNG
export's image.

### RabbitMQ

The broker moved from 3.13 to 4.4 in `IRIS-NG-v2.14.0`: RabbitMQ 3.13's community support
ended in September 2024 and its image stopped receiving updates. It stayed that long because
nothing proposed it — the compose files were not among the manifests Dependabot read, so
the tag never moved. Dependabot reads them now and proposes 4.x minor versions; a major is
a deliberate move, because it can remove what Celery relies on. RabbitMQ 4 refuses
transient queues that are not exclusive, the kind Celery declares for each worker's remote
control and events, so the app declares those exclusive (see the
[Development Guide](Development-Guide#rabbitmq-4-needs-celerys-control-and-event-queues-exclusive)).
The broker keeps no data volume, so a version change migrates nothing; replacing it drops
tasks still queued, which is why `scripts/update.sh` waits for the queues to empty first.
The Helm chart's `rabbitmq.tag` in `values.yaml` is kept equal to the compose files' tag
by hand (a comment beside it says so).

### actions/download-artifact

Held at 7. Version 8 stops unzipping artifacts by default and makes a digest mismatch an
error; the CI test jobs that would download the three image tarballs (`pattern:` +
`merge-multiple`) are switched off, so v8 moves together with them. The upload side follows
its majors (upload-artifact 7 since `IRIS-NG-v2.14.0`, Dependabot #186): version 7 added
optional unzipped uploads, which the workflow does not use.

## Kept current

Everything else tracks its latest release, including `alembic`, `Flask` and its extensions,
`cryptography`, `requests`, the nginx base image, Python's 3.14 patch releases, and celery (5.7 since
`IRIS-NG-v2.18.0`, see [celery](#celery)).
Dependency updates arrive grouped (Python, npm, GitHub Actions, base images, the compose
files' images), are applied
in the development tree, validated against a running stack — a rebuilt image, a lockstep
restart, before/after behaviour snapshots — and published; a proposed update that only
proves the image *builds* has proven nothing yet.

`setuptools` is kept current. **setuptools 81 removed `pkg_resources`**, which two
dependencies imported at module load; up to `IRIS-NG-v2.14.0` a build-time patch rewrote
those imports. Their current versions (docxcompose 2.2.0, graphene-sqlalchemy 3.0.0rc2) no
longer need it, and since `IRIS-NG-v2.14.1` the patch is gone. A dependency that imported
`pkg_resources` again would fail when the app boots, not when the image builds.

graphene-sqlalchemy has no final 3.0 release; IRIS runs its newest pre-release (3.0.0rc2)
and serves `/graphql` from its own view over graphql-core instead of graphql-server, whose
3.0.0 changed the answers clients get. gunicorn is kept current: 27.0 (`IRIS-NG-v2.14.1`)
parses HTTP/1.1 more strictly, and with raw requests sent before and after, through nginx
only two answers to malformed requests changed (`414` for a request line over 4094 bytes,
`400` for raw non-ASCII bytes in a path).

`PyJWT` is pinned exactly and kept current; its advisories concern token *parsing*, which
IRIS reaches only in the OIDC `signature` mode of SSO (every other path validates tokens at
the identity provider). A bump is probed per version on the old container and the built
image — 2.15.1 (`IRIS-NG-v2.5.3`), for instance, changed exactly one thing: a JWS segment
carrying trailing Base64URL `=` padding now decodes instead of raising. The e2e test suite's
own dependencies (`wait-on`, `joi`, `dotenv`) are kept current too, although the e2e job is
disabled and nothing in a running IRIS imports them: joi 18.2.9 closed a prototype-pollution
advisory in `IRIS-NG-v2.5.3` that could not have been reached, and follow-redirects 1.16.1
(`IRIS-NG-v2.8.3`, under `wait-on`) closed two advisories about credential headers surviving a
redirect to another host; 1.16.2 (`IRIS-NG-v2.9.3`) closed a third, in which a
`sensitiveHeaders` list created in another JavaScript realm was thrown away. The readiness
poll sends no credentials and sets no such list, but each was still reproduced on the old
version against two local servers and shown gone on the new one.

`Authlib` (OpenID Connect sign-in, since `IRIS-NG-v2.27.0`; oic 1.7.0, unmaintained, before it)
and `joserfc`, its JOSE library, are pinned exactly and kept current. IRIS names the ID token's
issuer and audience itself (Authlib 1.9's default checks the audience only through `azp`), so a
new version cannot loosen that check silently; a bump is compared against a test identity
provider on a throwaway stack, case by case - every check of an ID token, PKCE, state, the
discovery document, logout.

`pyzipper` (the datastore's password archives, since `IRIS-NG-v2.28.0`; pyminizip 0.2.6,
unmaintained since 2021 and compiled into every image from source, before it) and `pycryptodomex`,
its AES library, are pinned exactly and kept current. pyzipper writes AES only and reads ZipCrypto,
so archives stored before keep opening. A bump uploads through the datastore routes and opens each
download outside IRIS - 7-Zip and pyzipper - comparing the entry, the cipher and the bytes with the
previous version's.

`psycopg` (the PostgreSQL driver, since `IRIS-NG-v2.29.0`; psycopg2-binary 2.9.13 before it) is
pinned exactly with its `binary` extra (psycopg-binary, a wheel for each platform, libpq included)
and kept current. Statements are not prepared on the server - `prepare_threshold=None` on every
engine, as psycopg2 behaved - so a change in when psycopg prepares does not reach IRIS. A bump is
compared with the previous version on the same data: the API's and the pages' replies request by
request, every schema's dumps and loads, every model's values and their Python types, the raw-SQL
call sites, an upgrade of a 1.4.1 database through every migration and a fresh install, and the
case pages' Add dialogs submitted in a browser (they send ids as text; see the
[Development Guide](Development-Guide#the-database-driver-is-psycopg-3-values-travel-with-their-types)).

`pypdf` (the ICS form export, see [ICS Forms](ICS-Forms)) is pinned to an exact version
and kept current. It publishes security advisories often, almost all of the
crafted-PDF denial-of-service class (unbounded loops or memory on malformed input).
None of those reaches IRIS: pypdf is only ever opened on the bundled FEMA forms, which
ship with the image, never on a file a user uploads. A bump is validated by rendering
all seven forms under the old and the new version from the same note and comparing
page counts, field names and every field value read back, before the image is rebuilt.
6.20.0 (`IRIS-NG-v2.8.1`), which caps the work pypdf will do per stream, produced the seven
forms byte-for-byte the same as 6.19.0, and 6.21.1 (`IRIS-NG-v2.8.3`) and 6.21.2
(`IRIS-NG-v2.8.4`), which closed nine more of those advisories between them, did the same.
6.21.4 (`IRIS-NG-v2.9.2`, seven more) also changed how pypdf copies a document's internal
dictionaries, which every export runs; counting the calls showed that code running thousands
of times per set of forms, and the seven forms again came out the same. 7.0.1
(`IRIS-NG-v2.13.2`) is a major version: it removes deprecated calls (none of which the export uses),
makes file identifiers random (the export writes none) and closes five more advisories - 7.0.0, the
version proposed, still lacked one of them, so the update went straight to 7.0.1. The seven forms came
out the same again, ICS 204 byte for byte. 7.1.1 (`IRIS-NG-v2.16.0`) closes five more, and 7.2.0
(`IRIS-NG-v2.33.1`) three more; under 7.2.0 the seven forms came out the same, every field value, page
and widget count, byte size and log line. 7.3.1 (`IRIS-NG-v2.44.4`) closes two more, which 7.3.0, the version proposed, still
had; it draws the fields' text a little differently (the files grow by a few bytes), so the pages were also compared as
images: all 14 came out the same, pixel for pixel. 7.4.1 (`IRIS-NG-v2.49.1`) closes one more
(memory use while decoding a crafted ASCII85 stream), which 7.4.0, the version proposed, still had; filling the forms
decodes no ASCII85 or LZW stream and never reaches the changed measuring of multi-line fields, and the seven forms
came out the same, every field value, page and widget count and byte size.

**Dependency scanners read manifests, not images.** Until `IRIS-NG-v2.8.4` the image carried
idna 3.3, with two denial-of-service advisories against it, and no alert ever named it: the
pin sat inside the metadata of the vendored `evtx2splunk` wheel (`Requires-Dist: idna
(==3.3)`), and a scanner that reads `requirements.txt` never opens a wheel. The fix relaxed
that one line of the wheel's metadata and pinned idna in `requirements.txt`, where it is now
tracked. Before calling a set of alerts "all addressed", check what the built image actually
contains: GitHub's dependency-graph SBOM for the repository, and `pip list` of the pulled
image, both run through OSV. The `evtx2splunk` wheel itself left the image in `IRIS-NG-v2.13.3`,
with the EVTX import module that installed it, and the same one-line metadata repack dropped a
`pyunpack` requirement that the bundled Seika module's wheel declared and never imported.

**A dependency nothing pins can change under you.** Flask-Bcrypt accepts any bcrypt from 3.1.1
on, so every v2 image installed bcrypt 5, which refuses a password over 72 bytes where earlier
versions silently used its first 72: until `IRIS-NG-v2.13.3`, setting a longer password, or
logging in with one hashed before, failed with an error. bcrypt is now a direct requirement, and
IRIS cuts the password to its first 72 bytes before hashing and before checking, exactly as
bcrypt 4 did, so every stored hash still verifies. A transitive package's new major version is a
change like any other: read its release notes. A bcrypt move is checked by hashing with fixed salts on both
versions - published test vectors, the 2a / 2b / 2y formats at costs 4 to 12, passwords of 1 to 72 bytes, the refusals and IRIS's
own hasher: 5.0.0 -> 5.1.0 (`IRIS-NG-v2.42.0`), a packaging release, gave the same hashes and checks.

**Pin base images to a version, never `latest`.** `docker compose up --build` reuses a cached
`latest` image instead of downloading the current one, so a Dockerfile that starts from
`latest` keeps whatever version a host first pulled, indefinitely — and an automated bump
cannot propose anything for it. The guest-portal tunnel agent was built that way from
`cloudflare/cloudflared:latest` until `IRIS-NG-v2.8.5`; when cloudflared releases before
2026.10.2 turned out to trust compromised eMudhra intermediate certificates, installs that had
built the agent in September were still running a September cloudflared. It is now pinned
(2026.12.2 since `IRIS-NG-v2.53.1`), and Dependabot watches that Dockerfile as well (it
promptly proposed the move off Alpine 3.20, end of life since April 2026). Changing the pinned tag is also what makes the next
`up --build` download the new image.

**A rebuild is a dependency change of its own.** Packages that nothing pins resolve to their
newest release every time the image is built, so a release that bumps two pins can carry a
major version nobody proposed. `IRIS-NG-v2.8.3` picked up Pillow 13.0.0 that way (it was
12.3.0), pulled in by the QR-code library. Compare `pip freeze` of the old and the new image
before testing anything else, and check the code paths that reach whatever moved: here the
only one is the MFA setup QR code, whose PNG came out byte-identical under both versions.
`IRIS-NG-v2.8.5` picked up certifi 2026.10.23 the same way — the certificate bundle `requests`
uses for every outbound HTTPS call — which removed two eMudhra roots. A cached build layer
hides this: an image rebuilt with an unchanged `requirements.txt` reuses the old install step
and resolves nothing new, so the riders appear only in the first build after a requirements
change. Do not count on that cache in either direction: `IRIS-NG-v2.8.6` changed no
requirement, and its release build still picked up pyasn1 0.6.5 (it was 0.6.4; only ldap3, for
LDAP sign-in, uses it, and it imports unchanged). `IRIS-NG-v2.9.2` carried nine, among them
kombu 5.7.0 (celery's messaging library), which stopped installing the `tzdata` package — so
check that time zones still resolve (they do, from the image's system database) — and
python-socketio 5.18.1, which refuses a Socket.IO event that arrives while the connect handler
is still running. A check for a change like that has to reach the changed path: an event sent
before connecting was dropped by both versions and proved nothing, while one sent during a slow
connect handler showed the difference. `IRIS-NG-v2.9.4` shows the cache from the other side: a
local build without the cache resolved pycryptodomex 3.24.2, released that day, while the
release build reused its cached install step and shipped 3.24.1. `IRIS-NG-v2.10.0` added a
requirement (`cvss`), so its release build installed afresh and three unpinned packages moved
with it: click 8.5.1 (Flask, celery), graphql-core 3.2.14 (graphene) and pycryptodomex 3.24.2
(oic, pyjwkest), each imported from the published image. `IRIS-NG-v2.41.0` changed no requirement and still picked
up wcwidth 0.9.6, published an hour after 2.40.1's build (prompt_toolkit's, behind celery's `click-repl`: only
celery's interactive shell reaches it). `IRIS-NG-v2.53.1` met a rider that needed code: python-engineio 4.16.0,
released that day under Flask-SocketIO, stopped reading `X-Forwarded-Proto` for the socket.io address check, and
with IRIS's proxy handling inside the socket.io layer every earlier version built from source refused the
browser's socket.io connection behind its proxy; 2.53.1 moved that handling outside it, which works with 4.15.3 and
4.16.0 alike. 2.53.1's own published image still carries 4.15.3, while a build from source since that day takes
4.16.0 - its CHANGELOG, written from a local build, names 4.16.0. Describe the package list of the published image,
not of a local build. Since `IRIS-NG-v2.53.2` python-engineio is pinned in `requirements.txt` (4.16.0) and kept
current like the other pins, so the published image and a build from source carry the same version; 4.16.0 also
stopped trusting `X-Forwarded-Host` for that check, which 4.15.3 still read.

### SQLAlchemy

SQLAlchemy moved to the 2.1 series in `IRIS-NG-v2.15.0` (2.1.8) and is kept current. It was
held at 2.0.x until then, because installing 2.1 produced an image whose app **failed at
boot**, not at build, for two reasons outside this codebase:

- **SQLAlchemy-Utils** (used for `create_database` / `database_exists` at first boot, and
  imported by graphene-sqlalchemy's type converter) subclassed an internal attribute class
  that 2.1 made private, so up to 0.42.1 it raised `AttributeError` on import under 2.1.
  0.43.0, in the image since `IRIS-NG-v2.8.1`, supports 2.1.
- **greenlet** is no longer installed by default with 2.1, and graphene-sqlalchemy imports
  `sqlalchemy.ext.asyncio`, which refuses to import without it (`ImportError`, naming the
  extra). The requirement is therefore `SQLAlchemy[asyncio]`: the extra keeps greenlet
  installed.

`pip` resolves either way, because none of those packages declares an upper bound. What 2.1
changes was read against IRIS's own code before the move: the database URLs named `psycopg2`
explicitly, so 2.1's new default PostgreSQL driver did not apply (IRIS moved to it, psycopg 3, in
`IRIS-NG-v2.29.0`; see `psycopg` above); the `filter_by()`
ambiguity rule concerns 2.0-style `select()` statements, and IRIS uses the legacy `Query`
API, which 2.1 keeps; and raw SQL through the session now writes pending changes before it
runs (see the
[Development Guide](Development-Guide#raw-sql-through-the-session-writes-pending-changes-first)).
The move was proven by upgrading a copy of a 1.4.1 database through every migration on 2.0
and on 2.1 - the same schema and the same number of rows in every table - and by `/graphql`
answering its recorded requests identically, the reports and ICS exports rendering the same,
and every test suite giving the results it gave on 2.0.

## Verifying a dependency change

A green build is not evidence that a Python dependency upgrade worked. The `pkg_resources`
case (patched at build time up to `IRIS-NG-v2.14.0`) is the reference example: `pip install`
succeeded, `docker build` succeeded, the image was produced — and the application died at
startup, because the missing module was only imported when the app booted.

Check the things that actually break:

```bash
docker compose -f docker-compose.dev.yml build app
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
docker logs --tail 80 iriswebapp_app | grep -iE "traceback|failed to boot"
curl -sk -o /dev/null -w "%{http_code}\n" https://127.0.0.1/login
```

For specific areas: generate a `.docx` report after touching the reporter stack, query
`/graphql` and compare the printed schema after touching graphene, graphene-sqlalchemy or
graphql-core, confirm `alembic_version` advanced after touching
alembic, upgrade a copy of an older database through every migration and compare the
schema (`pg_dump -s`) and each table's row count with the old version's after touching
SQLAlchemy, and exercise a CSRF-protected POST after touching Flask-WTF. After touching WTForms,
compare the forms themselves: WTForms 3.3.0 (`IRIS-NG-v2.8.5`) refactored select fields,
render-time attributes and attribute escaping, so every form class was rendered field by field
(bare, with template-style arguments, with a hostile value) and validated with empty, valid and
invalid input on both versions, plus the CSRF check with a missing, a bad and a valid token —
30 forms and 113 fields came out identical. WTForms 3.3.1 (`IRIS-NG-v2.8.8`) changed `FieldList`
and the `URL` validator, neither of which IRIS's forms use, and the same comparison came out
identical; so did WTForms 3.3.2 (`IRIS-NG-v2.9.2`, another `FieldList` fix). A comparison like
that is evidence only if it can fail: a deliberately altered input renderer changed 474 of its
596 lines. Run that kind of comparison with a fixed `PYTHONHASHSEED`: a multi-select field's
error message lists the rejected values in set order, which otherwise differs between two runs
of the same version.

**A pin that is already an open floor validates nothing.** `setuptools>=83` → `>=84` was
declarative only: an open floor means the newer version was already being installed, so the
build cannot tell you anything. The question to ask about that kind of change is not
"does it still build" but "what was I actually running before". `>=84.2.1`
(`IRIS-NG-v2.8.5`) was the same: the image already installed 84.2.1; the raised floor only
rules out the older releases that carry a (Windows-only) advisory.

### UI dependencies

The usual control for an npm bump is that **every built file is byte-identical** — most of
these packages are development tooling and never reach the browser. When that holds, the
bump cannot have changed runtime behaviour, whatever the version numbers say.

**It does not hold for packages copied verbatim into the bundle.** A handful are not
compiled through the build but copied straight out of `node_modules` by
`vite-plugin-static-copy`, so bumping one *does* change a shipped byte. `marked`,
`ace-builds`, `xss`, `sweetalert2`, `spark-md5`, `bootstrap`, the DataTables packages, `select2`, `tom-select`,
`html2canvas-pro`, `socket.io-client` and `cytoscape` (the case graph, since `IRIS-NG-v2.41.0`) are the current
examples, and `jquery-ui`, whose
modules the build joins into one file. For those the control inverts: **only the copied files
may differ, each byte-equal to its package source** (the joined file equal to the join of the package's modules), and you check
behaviour rather than the hash.

spark-md5 (the Evidence dialogs' in-browser MD5 since `IRIS-NG-v2.23.0`, replacing CryptoJS 3.1.2) is checked by
what it computes: files on MD5's padding edges and on the 4 MiB read boundary, every byte value, and files past
512 MiB and past 4 GiB (where the bit length, then the byte length, needs more than 32 bits), each against `md5sum`.

The distinction is not obvious from the advisory, and it cuts both ways:

- `socket.io-parser` is a transitive dependency of `socket.io-client`, whose browser file ships
  **prebuilt inside the tarball** with the parser already compiled in. Bumping the parser
  clears the advisory in the lockfile and changes nothing in the browser. Until `IRIS-NG-v2.25.0` the same file
  was copied out of the server package `socket.io`, which is no longer installed.
- `engine.io` (the `IRIS-NG-v2.4.5` bump) is the **server** half of `socket.io`. IRIS never
  runs a Node socket server — the browser client is the prebuilt file above — so a server
  advisory was closed in the lockfile and reached no running code (since `IRIS-NG-v2.25.0` neither package is
  installed). The bump was still
  verified against a real server per version (the patched one refuses the mismatched
  upgrade the old one accepted), because "never runs here" is a claim worth a probe.
- `marked` **is** the source of the copied file. Bumping it changes what users load. 18.1.0
  (`IRIS-NG-v2.8.1`) is the case in point: it fixed cubic backtracking on unicode whitespace
  in a link destination, which let a crafted note freeze the browser tab rendering it — a
  fix that only reaches users because the file is copied. The control was a render
  comparison: note-shaped Markdown (indicator links, pasted images, datastore file links,
  defanged URLs, tables) rendered by both versions, plus marked's own regression input timed
  on each. 18.1.1 (`IRIS-NG-v2.8.3`) is CommonMark conformance fixes; the comparison gained one
  sample per fix, and only those changed. 18.1.2 (`IRIS-NG-v2.8.9`) is twelve parser fixes: of
  ten samples written to hit them, four render differently (proof the comparison reaches the new
  code, with the old version against itself as the zero-difference control), and of 27 note
  shapes three do — a `#` line directly under a list item, a tab after a quote's `>`, an HTML
  block opened with a tab — each one a named fix. The rest of that update (autoprefixer,
  svelte) left every built file byte-identical, which is the check for a bundler-side bump.
  18.1.3 (`IRIS-NG-v2.13.2`) fixes a quadratic scan over unmatched emphasis markers: marked's own
  fixtures (thousands of unmatched `*`, `_` or `~`) took 1.8 to 7.5 seconds to render on 18.1.2 and
  under 20 ms on 18.1.3; of 22 note shapes, one renders differently (`xwww.example.org` is no longer
  a link). 18.2.0 (`IRIS-NG-v2.13.3`) fixes four parsing cases; the comparison gained marked's own
  fixtures for two of them, each version against itself still gives zero differences, and of the
  note shapes one renders differently: an unindented line after a code block or a heading inside a
  nested list item now starts a paragraph after the list instead of joining the outer item. Notes
  pass through the sanitiser afterwards, and its output over notes and hostile markup is the same
  under both versions. 18.2.1 (`IRIS-NG-v2.17.1`) fixes fifteen parsing cases and a quadratic match over a long run of
  emphasis delimiters (`**` 10 000 times took 2 s on 18.2.0 and 2 ms on 18.2.1). marked's 15 new fixtures pass on
  18.2.1 (10 fail on 18.2.0), 18.2.0 against itself still gives zero differences, and of 49 note shapes four render
  differently, each a named fix: trailing blank lines kept in a fenced code block, backslashes kept in a code span
  inside link text, a tab kept in a code block under a quote, and an angle-bracket link destination holding an
  unescaped `<` or `>` no longer a link. 18.3.0 (`IRIS-NG-v2.33.1`) fixes three more quadratic scans (40 000
  links written next to each other took 3 s on 18.2.1 and 0.13 s on 18.3.0, a 50 000-character run before an `@`
  4.4 s and 1 ms, 5 000 lines alternating between indented and quoted indented code 1.9 s and 18 ms); four of
  marked's six new fixtures change (the other two already passed), 18.2.1 against itself still gives zero
  differences, and of 57 note shapes one renders differently: a closing fence followed by a tab now ends its code
  block. The sanitiser's output over 46 payloads is the same under both versions. 18.4.0 (`IRIS-NG-v2.42.0`) is a
  bug-fix release: a numbered item quoted inside a list item, followed by a continuation line, made 18.3.0 throw, so
  the Markdown failed to render. Of marked's 15 new fixtures 12 differ under 18.3.0 (one of them throws) and all 15 match
  under 18.4.0, and 16,773 note texts render the same under both versions. 18.4.1 (`IRIS-NG-v2.49.1`) is parser fixes: notes shaped as
IRIS's render the same, and seven edge cases change - an autolink holding Unicode whitespace, a list continued by an
HTML line, text directly after a letter no longer autolinked, indented text after a link definition, a non-breaking
space kept in a table cell, a link title with an unescaped `(`, and `#` followed by a non-breaking space no longer a
heading.
- `ace-builds` (the editor behind notes, the case summary, descriptions, comments and the
  alert filters) is copied as a whole directory, so one bump changes dozens of shipped files —
  65 in `IRIS-NG-v2.8.3`, six of them new language modes. The control: nothing outside the ace
  directory moves, every changed file equals its package source, and a headless browser drives
  the markdown and JSON editors on both versions (tokens, search, theme, completers). Its
  1.45.0 changelog line "V-001 security vulnerability" changes only ace's own build tooling —
  read the commit behind a security-sounding title before deciding what it means here.
- `xss` (js-xss) is the HTML sanitiser every page loads, and it sanitises rendered notes with
  IRIS's own allowlist. 1.0.16 (`IRIS-NG-v2.8.5`) ignores inherited object properties when it
  reads its options and allowlists: with `Object.prototype` polluted by some other script, 1.0.15
  let `<script>` through that note filter, and 1.0.16 escapes it. The control was a sanitiser
  comparison over rendered note-shaped Markdown and raw-HTML payloads, through both the default
  call and the note filter (taken from the source, not retyped): identical on both versions,
  while two reach controls — the polluted prototype, and a custom allowlist permitting form
  targets — differed as the changelog says. 1.0.17 (`IRIS-NG-v2.8.8`) falls back to the defaults
  when an option is null or not a function, treats a null allowlist as unset, and makes
  `filterXSSWithResult()` copy only the caller's own options. IRIS calls the filter with no
  options or with an explicit allowlist, so the same comparison, now also run under nine kinds
  of prototype pollution, came out identical, while three reach controls built on the changed
  behaviour differed.
- `source-map-js` and `postcss-selector-parser` (the `IRIS-NG-v2.5.4` bumps) sit under PostCSS,
  which runs only while the Docker node stage compiles the tree's own CSS. Their advisories
  (a malicious indexed source map, a quadratic flat selector) need attacker-supplied input the
  build never sees, and the shipped images run no Node. The second one shows the other trap:
  the fix exists only on the 7.x line while Tailwind CSS 3 declares 6.x, so a plain bump cannot
  move it — the lockfile pins 7.1.6 through an npm `overrides` entry, and the control was that
  the compiled Tailwind stylesheet is byte-identical with the forced version. Tailwind itself was
  removed in `IRIS-NG-v2.13.2` (no page used it, and the built UI is byte-identical without it); the
  override stays, because the linter's Svelte parser still installs the package.
- `minimatch` (`IRIS-NG-v2.9.4`) is the same trap in the linter. Its advisory (a crafted glob
  multiplying into pattern variants when `optimizationLevel` is 2) is fixed only in 11.x, while
  eslint declares 10.x. eslint never sets that option and matches only the repository's own
  patterns, and the image build never lints, so nothing reachable changed; the lockfile pins
  11.0.4 through `overrides` all the same. minimatch 11 is a rewrite, so the controls were
  eslint's own output — the same files linted with the same findings — and every pattern of the
  eslint configuration matched against every path of the tree, fully and partially, with the
  same result under both versions. The override was removed in `IRIS-NG-v2.16.0`, once eslint
  10.15 required minimatch 11 itself: npm resolves the same tree without it. 11.0.10
  (`IRIS-NG-v2.35.1`, past the 11.0.9 the update proposed) stops an options object carrying a
  `__proto__` key from poisoning the matcher cache shared by every later caller of the same
  pattern. eslint passes its own options, so the same two controls were run again on 11.0.8,
  11.0.9 and 11.0.10 (identical), with the advisory's own case poisoning the cache on the first
  two and not on the third.
- `vite` (`IRIS-NG-v2.13.2`) carried a critical advisory (GHSA-p4f5-76q4-ffq7) that only a Vite
  *development server* exposed to the network could hit; IRIS builds with `vite build` and never
  runs one. The grouped update proposed 8.3.6, which still had it - the fix, 8.3.7, was already
  out - so check the package's own repository advisories, not only the version an update proposes
  (`npm audit` and OSV did not list it yet). The advisory's own steps, run against a development
  server bound to localhost, read a file outside the project on 8.3.5 and 8.3.6 and were refused on
  8.3.7.
- `cross-spawn` (`IRIS-NG-v2.35.1`) is how eslint starts npm and npx. Its three advisories
  (GHSA-ghv9-86vm-4v8m, GHSA-w3gc-668g-rf8f, GHSA-m6qr-m48x-3xhh) are Windows-only: an argument
  passed to a batch file such as `npm.cmd`, or to a command that is not a plain name, could break
  out of its quoting and run commands, a `%VAR%` in one could be expanded, and backslashes before
  a double quote could split one. The alert named 7.1.0, which fixes the first and third; the
  second is fixed in 7.1.1, so the lockfile takes 7.1.2 - the `vite` lesson again. eslint loads
  cross-spawn on every run but calls it only for `--init`, `--mcp`, `--inspect-config` and
  `--env-info`: a trace of the calls, not the imports, showed `npm run lint` making none, and the
  image build never lints. The control ran on Windows against a stand-in `npm.cmd` that forwards
  `%*` as the real one does: eslint's own argument shapes arrive unchanged on 7.0.6, 7.1.0 and
  7.1.2, while the advisories' inputs break out, expand or split on 7.0.6, the quoted command
  still breaks out on 7.1.0, and none does on 7.1.2.
- `ws` (`IRIS-NG-v2.37.1`) comes in through socket.io-client's engine.io-client, which still requires
  `~8.21.0`, while its advisory (GHSA-37g9-w4hg-h9qr: a peer that floods Pings while it stops reading makes the other
  side queue automatic Pongs until memory runs out) is fixed only in 8.23.0 - so the lockfile pins 8.23.0 through
  `overrides`, the `minimatch` trap again. Nothing IRIS ships contains ws: the UI copies socket.io-client's prebuilt
  browser bundle, which uses the browser's own WebSocket, and the UI built and linted the same with ws deleted from
  `node_modules`. The advisory's own reproduction ran against both versions: 8.21.3 queued about 21 MB of Pongs and
  kept the connection, 8.23.0 ended it. The override goes once engine.io-client accepts 8.23.

So: work out whether the package is a *source* of a shipped file before deciding which
control applies.

**`npm install` does not sync `node_modules` after `npm audit fix --package-lock-only`.** It
prints "up to date" while leaving the vulnerable copy on disk, so `npm audit` — which reads
the lockfile — reports clean while a local build still uses the old version. Run `npm ci`
before testing.

**`npm run lint` already fails on an unmodified tree** (88 errors since `IRIS-NG-v2.13.2`, 94
before it - six were in the removed Tailwind scaffolding) and there is no eslint job
in CI, so eslint-only bumps are inert by construction. Use the error count as the control:
unchanged means the bump changed nothing.

## Version comparison

The release string `IRIS-NG-v<major>.<minor>.<patch>` is **not valid PEP 440**, so
`packaging.version.parse()` rejects it. Code comparing IRIS-NG versions must strip the
product prefix first — `parse_iris_version()` in `updater.py` does this. Before
`IRIS-NG-v1.1.1` the comparison relied on `LegacyVersion`, which `packaging` removed in
version 22.

See also: [Development Guide](Development-Guide) · [Changelog](Changelog)
