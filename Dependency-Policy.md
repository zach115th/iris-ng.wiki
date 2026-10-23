# Dependency Policy

Why some dependencies sit well behind their latest release, and what it would take to move
them. Everything here is deliberate — if you are wondering why an automated bump keeps
being closed, this is the page.

## Held back on purpose

| Dependency | Held at | Why |
|---|---|---|
| **PostgreSQL** | 17 | A major Postgres version is a data migration, not a dependency bump |
| **jQuery** | 3.x | jQuery 4 removes APIs used in ~86 places, and Bootstrap 4 forbids it |
| **Node** | 24 LTS | Odd-numbered Node releases never get an LTS phase |
| **marshmallow** | 3.x | marshmallow 4 is a schema-wide migration |
| **docxcompose / python-docx / docxtpl** | pinned | The vendored report generator hard-pins them |
| **SQLAlchemy** | 2.0.x | Until 2.1 is adopted deliberately: SQLAlchemy-Utils supports it since 0.43.0 (in `IRIS-NG-v2.8.1`), but graphene-sqlalchemy still needs the `asyncio` extra and the move needs its own validation |

### PostgreSQL

A PostgreSQL 18 server **will not start on a PostgreSQL 17 data directory**. Bumping the
image tag means every existing installation comes up with a crash-looping database, not a
warning. Moving majors requires a `pg_dumpall`, removing the volume, starting the new
version clean, and restoring — the shape `scripts/migrate_postgres_17.sh` implements for
the 12 → 17 move.

There is also no urgency: **PostgreSQL 17 is supported until 2029**. The 12 → 17 move was
forced by end of life; this one is not.

### jQuery

The interface is Bootstrap 4 and jQuery 3. Two independent blockers:

- **Bootstrap 4 declares `jquery: "1.9.1 - 3"`.** jQuery 4 is outside the range its
  dropdowns, modals, tabs, tooltips and collapses are built against.
- **jQuery 4 removes APIs this codebase uses in roughly 86 places** — `.bind()`,
  `$.proxy`, `$.trim`, `$.isFunction`, `$.isArray`, `.unbind()`, `$.parseJSON` and others,
  before counting the bundled plugins.

Nothing fails at build time. The bundle would build, ship, and break in the browser one
interaction at a time. Migrating means moving to Bootstrap 5 first — which drops jQuery
entirely — then replacing jQuery UI and sweeping the removed APIs.

### Node

Node alternates: even-numbered releases become LTS, odd-numbered ones are "Current" for
about six months and then reach end of life without ever becoming LTS. An automated bump
sees a higher number, not the support policy — Node 25 was already past end of life when
it was first proposed.

Node is **build-time only** here: it compiles the UI bundle, and the runtime image contains
no Node binary. A major bump has also been verified to produce byte-identical bundles, so
tracking Current buys nothing. The project moves to the next LTS deliberately.

### marshmallow

`flask-marshmallow` 1.5.0 and later require `marshmallow>=4.0.0`, so **flask-marshmallow is
held at 1.4.0** — the last release that still accepts marshmallow 3. marshmallow 4 changes
schema semantics across every serializer in `datamgmt/`, which is a project rather than an
upgrade.

### The report generator

`docx_generator` is vendored as a wheel and hard-pins `docxcompose`, `python-docx` and
`docxtpl`. Bumping any of them breaks `.docx` report generation. This stack is deliberately
frozen; see [Development Guide](Development-Guide).

### SQLAlchemy

SQLAlchemy 2.1 is a new minor series, and it rides in the same automated "minor and patch"
group as everything else — but installing it produces an image whose app **fails at boot**,
not at build. Two independent reasons, both outside this codebase:

- **SQLAlchemy-Utils** (used for `create_database` / `database_exists` at first boot, and
  imported by graphene-sqlalchemy's type converter) subclassed an internal attribute class
  that 2.1 made private, so up to 0.42.1 it raised `AttributeError` on import under 2.1.
  **0.43.0 adds 2.1 support** and ships in `IRIS-NG-v2.8.1` (on SQLAlchemy 2.0.x, where the
  database helpers IRIS calls behave exactly as before).
- **greenlet** is no longer installed by default with 2.1, while **graphene-sqlalchemy**
  imports `sqlalchemy.ext.asyncio` unconditionally — that needs the `SQLAlchemy[asyncio]`
  extra.

`pip` resolves all of this happily, because none of those packages declares an upper bound.
The automated bump is therefore ignored for `sqlalchemy >= 2.1.0`. With SQLAlchemy-Utils no
longer in the way, the move is a deliberate change rather than an automated one: pin
`SQLAlchemy[asyncio]` 2.1 (which brings `greenlet` back), rebuild, and run the boot and
behaviour checks below before publishing it. The 2.0.x line keeps receiving its patch
releases. For this project's own code the 2.1 changes checked so far are inert: the database
URLs name `psycopg2` explicitly (2.1 changed the default PostgreSQL driver), and the
`filter_by()` ambiguity rule applies only to 2.0-style `select()` statements, not the legacy
`Query` API used throughout.

## Kept current

Everything else tracks its latest release, including `alembic`, `celery`, `Flask` and
its extensions, `cryptography`, `requests`, and the nginx and Python base images.
Dependency updates arrive grouped (Python, npm, GitHub Actions, base images), are applied
in the development tree, validated against a running stack — a rebuilt image, a lockstep
restart, before/after behaviour snapshots — and published; a proposed update that only
proves the image *builds* has proven nothing yet.

`setuptools` is kept current despite a complication worth knowing about: **setuptools 81
removed `pkg_resources`**, which two dependencies still import at module load. A build-time
patch (`source/patches/depatch_pkg_resources.py`) rewrites those imports to `importlib`
equivalents. It is content-matched and fails the build loudly if a future version moves the
code, rather than regressing silently.

`PyJWT` is pinned exactly and kept current; its advisories concern token *parsing*, which
IRIS reaches only in the OIDC `signature` mode of SSO (every other path validates tokens at
the identity provider). A bump is probed per version on the old container and the built
image — 2.15.1 (`IRIS-NG-v2.5.3`), for instance, changed exactly one thing: a JWS segment
carrying trailing Base64URL `=` padding now decodes instead of raising. The e2e test suite's
own dependencies (`wait-on`, `joi`, `dotenv`) are kept current too, although the e2e job is
disabled and nothing in a running IRIS imports them: joi 18.2.9 closed a prototype-pollution
advisory in `IRIS-NG-v2.5.3` that could not have been reached, and follow-redirects 1.16.1
(`IRIS-NG-v2.8.3`, under `wait-on`) closed two advisories about credential headers surviving a
redirect to another host. The readiness poll sends no credentials, but both were still
reproduced on the old version against two local servers and shown gone on the new one.

`pypdf` (the ICS form export, see [ICS Forms](ICS-Forms)) is pinned to an exact version
and kept current. It publishes security advisories often, almost all of the
crafted-PDF denial-of-service class (unbounded loops or memory on malformed input).
None of those reaches IRIS: pypdf is only ever opened on the bundled FEMA forms, which
ship with the image, never on a file a user uploads. A bump is validated by rendering
all seven forms under the old and the new version from the same note and comparing
page counts, field names and every field value read back, before the image is rebuilt.
6.20.0 (`IRIS-NG-v2.8.1`), which caps the work pypdf will do per stream, produced the seven
forms byte-for-byte the same as 6.19.0, and 6.21.1 (`IRIS-NG-v2.8.3`), which closed six more of
those advisories, did the same.

**A rebuild is a dependency change of its own.** Packages that nothing pins resolve to their
newest release every time the image is built, so a release that bumps two pins can carry a
major version nobody proposed. `IRIS-NG-v2.8.3` picked up Pillow 13.0.0 that way (it was
12.3.0), pulled in by the QR-code library. Compare `pip freeze` of the old and the new image
before testing anything else, and check the code paths that reach whatever moved: here the
only one is the MFA setup QR code, whose PNG came out byte-identical under both versions.

## Verifying a dependency change

A green build is not evidence that a Python dependency upgrade worked. The `pkg_resources`
case is the reference example: `pip install` succeeds, `docker build` succeeds, the image is
produced — and the application dies at startup, because the missing module is only imported
when the app boots.

Check the things that actually break:

```bash
docker compose -f docker-compose.dev.yml build app
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
docker logs --tail 80 iriswebapp_app | grep -iE "traceback|failed to boot"
curl -sk -o /dev/null -w "%{http_code}\n" https://127.0.0.1/login
```

For specific areas: generate a `.docx` report after touching the reporter stack, query
`/graphql` after touching graphene, confirm `alembic_version` advanced after touching
alembic, and exercise a CSRF-protected POST after touching Flask-WTF.

**A pin that is already an open floor validates nothing.** `setuptools>=83` → `>=84` was
declarative only: an open floor means the newer version was already being installed, so the
build cannot tell you anything. The question to ask about that kind of change is not
"does it still build" but "what was I actually running before".

### UI dependencies

The usual control for an npm bump is that **every built file is byte-identical** — most of
these packages are development tooling and never reach the browser. When that holds, the
bump cannot have changed runtime behaviour, whatever the version numbers say.

**It does not hold for packages copied verbatim into the bundle.** A handful are not
compiled through the build but copied straight out of `node_modules` by
`vite-plugin-static-copy`, so bumping one *does* change a shipped byte. `marked` and
`ace-builds` are the current examples. For those the control inverts: **only the copied files
may differ, each byte-equal to its package source**, and you check behaviour rather than the
hash.

The distinction is not obvious from the advisory, and it cuts both ways:

- `socket.io-parser` is a transitive dependency of `socket.io`, whose browser file ships
  **prebuilt inside the tarball** with the parser already compiled in. Bumping the parser
  clears the advisory in the lockfile and changes nothing in the browser.
- `engine.io` (the `IRIS-NG-v2.4.5` bump) is the **server** half of `socket.io`. IRIS never
  runs a Node socket server — the browser client is the prebuilt file above — so a server
  advisory is closed in the lockfile and reaches no running code. The bump was still
  verified against a real server per version (the patched one refuses the mismatched
  upgrade the old one accepted), because "never runs here" is a claim worth a probe.
- `marked` **is** the source of the copied file. Bumping it changes what users load. 18.1.0
  (`IRIS-NG-v2.8.1`) is the case in point: it fixed cubic backtracking on unicode whitespace
  in a link destination, which let a crafted note freeze the browser tab rendering it — a
  fix that only reaches users because the file is copied. The control was a render
  comparison: note-shaped Markdown (indicator links, pasted images, datastore file links,
  defanged URLs, tables) rendered by both versions, plus marked's own regression input timed
  on each. 18.1.1 (`IRIS-NG-v2.8.3`) is CommonMark conformance fixes; the comparison gained one
  sample per fix, and only those changed.
- `ace-builds` (the editor behind notes, the case summary, descriptions, comments and the
  alert filters) is copied as a whole directory, so one bump changes dozens of shipped files —
  65 in `IRIS-NG-v2.8.3`, six of them new language modes. The control: nothing outside the ace
  directory moves, every changed file equals its package source, and a headless browser drives
  the markdown and JSON editors on both versions (tokens, search, theme, completers). Its
  1.45.0 changelog line "V-001 security vulnerability" changes only ace's own build tooling —
  read the commit behind a security-sounding title before deciding what it means here.
- `source-map-js` and `postcss-selector-parser` (the `IRIS-NG-v2.5.4` bumps) sit under PostCSS,
  which runs only while the Docker node stage compiles the tree's own CSS. Their advisories
  (a malicious indexed source map, a quadratic flat selector) need attacker-supplied input the
  build never sees, and the shipped images run no Node. The second one shows the other trap:
  the fix exists only on the 7.x line while Tailwind CSS 3 declares 6.x, so a plain bump cannot
  move it — the lockfile pins 7.1.6 through an npm `overrides` entry, and the control was that
  the compiled Tailwind stylesheet is byte-identical with the forced version.

So: work out whether the package is a *source* of a shipped file before deciding which
control applies.

**`npm install` does not sync `node_modules` after `npm audit fix --package-lock-only`.** It
prints "up to date" while leaving the vulnerable copy on disk, so `npm audit` — which reads
the lockfile — reports clean while a local build still uses the old version. Run `npm ci`
before testing.

**`npm run lint` already fails on an unmodified tree** (94 errors) and there is no eslint job
in CI, so eslint-only bumps are inert by construction. Use the error count as the control:
unchanged means the bump changed nothing.

## Version comparison

The release string `IRIS-NG-v<major>.<minor>.<patch>` is **not valid PEP 440**, so
`packaging.version.parse()` rejects it. Code comparing IRIS-NG versions must strip the
product prefix first — `parse_iris_version()` in `updater.py` does this. Before
`IRIS-NG-v1.1.1` the comparison relied on `LegacyVersion`, which `packaging` removed in
version 22.

See also: [Development Guide](Development-Guide) · [Changelog](Changelog)
