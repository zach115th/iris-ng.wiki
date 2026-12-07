# Getting Started

IRIS-NG is the Community Edition — LGPL-3.0, free, and self-hosted. There is no
registration, activation, or license key at any point in this guide, and no feature is
gated behind one.

Running it on a cloud host instead of your laptop? See [Kubernetes](Kubernetes) for the
Helm chart and DigitalOcean notes — though a single Droplet running the compose stack
below is the faster and better-tested way to evaluate IRIS-NG.

## Prerequisites

- Docker 24+ and Docker Compose v2
- 8 GB RAM minimum (16 GB recommended when running local LLM via LM Studio)
- Git
- On Windows: Docker Desktop, and Git for Windows, whose Git Bash runs the `scripts/*.sh` files - see
  [On Windows](#on-windows)

## Clone and run

```bash
git clone https://github.com/zach115th/iris-ng.git
cd iris-ng

# Generate the self-signed dev certs — REQUIRED, the stack will not start without them
bash scripts/generate_dev_certs.sh

# Copy and edit the environment file
cp .env.model .env
# Edit .env — set POSTGRES_PASSWORD, SECRET_KEY, IRIS_ADM_PASSWORD at minimum

docker compose -f docker-compose.dev.yml up -d --build
```

> **The cert step is not optional.** nginx, app, and worker all bind-mount
> `./certificates/` read-only. If those files don't exist, nginx refuses to start
> and crash-loops (it prints the resolved path and which variable produced it —
> check `docker logs iriswebapp_nginx`), and the app/worker file mounts fail.

**One-shot alternative.** `bash scripts/iris_helper.sh --init` does everything above in a
single command: generates the certs if missing, writes a `.env` from `.env.model` with
random secrets and a generated admin password, then builds and starts the stack. It
prints the generated admin password at the end.

The stack comes up on `https://localhost` (nginx with a self-signed cert).
Default admin credentials are whatever you set in `.env`.

To use your own certificate instead — Let's Encrypt, an internal CA, or a commercial
cert — point `CERT_DIR` in `.env` at the directory holding it. No image rebuild is
needed. See [TLS Certificates](TLS-Certificates).

### On Windows

With Docker Desktop, run the commands above in **Git Bash** (installed with Git for Windows) as they are, or in
PowerShell with the cert script run through Git Bash:

```powershell
git clone https://github.com/zach115th/iris-ng.git
cd iris-ng
& "$env:ProgramFiles\Git\bin\bash.exe" scripts/generate_dev_certs.sh
Copy-Item .env.model .env     # then edit .env as above
docker compose -f docker-compose.dev.yml up -d --build
```

`bash scripts/iris_helper.sh --init` runs in Git Bash. Two things differ from Linux:

- **Start a Compose build after a `cd` into the clone.** Compose builds through Buildx Bake, which refuses the build
  ("additional privileges requested") when the command starts in a folder whose drive letter is lower case
  (`c:\iris-ng` rather than `C:\iris-ng`); a `cd` in PowerShell or Git Bash writes the letter in upper case. Seen with
  Docker Compose v5.6.1 and Buildx v0.38.1 - see
  [Troubleshooting](Troubleshooting#a-build-on-windows-stops-with-additional-privileges-requested). Since
  `IRIS-NG-v2.16.2` `scripts/iris_helper.sh` and the `import` of `scripts/import_vanilla_db.sh` make that `cd`
  themselves; up to `IRIS-NG-v2.16.1` start them from the clone root. Or leave Compose's build out:
  [build the images directly](#building-the-images-without-compose).
- **Take database dumps in Git Bash or PowerShell 7.** Windows PowerShell 5.1's `>` rewrites a command's output as
  UTF-16 text, which breaks the binary `pg_dump -Fc` file the backup commands on this page write (PowerShell 7.6 keeps
  the bytes). In PowerShell, write the date as `$(Get-Date -Format yyyy-MM-dd)` where the commands have
  `$(date +%F)`.

#### Building the images without Compose

`docker buildx build` builds each image directly, on Windows or Linux, without Bake's check; Compose then starts the
stack from those images. From the clone root (the image names are the ones `docker-compose.dev.yml` uses):

```
docker buildx build --load -t iriswebapp_db:develop docker/db
docker buildx build --load -t iriswebapp_app:develop -f docker/webApp/Dockerfile .
docker buildx build --load -t iriswebapp_nginx:develop --build-arg NGINX_CONF_GID=1234 --build-arg NGINX_CONF_FILE=nginx.conf docker/nginx
docker compose -f docker-compose.dev.yml up -d
```

The images come out as Compose's own build makes them (the same layers and settings; Compose only adds three
`com.docker.compose.*` labels). One app image serves `app`, `worker` and `ai_worker`. If `.env` sets
`NGINX_CONF_FILE`, pass that value instead of `nginx.conf`. `up -d` without `--build` starts from the images as they
are, so after a code change build the image again and recreate the services that use it:

```
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
```

(`--no-deps nginx` after rebuilding nginx). The [guest-portal](Guest-Portal) tunnel agent:
`docker buildx build --load -t iriswebapp_tunnel:develop docker/tunnel`, then
`docker compose -f docker-compose.dev.yml -f docker-compose.portal.yml up -d tunnel`.

### Run the published images instead

`docker-compose.yml` runs the released images from `ghcr.io/zach115th` instead of
building them. Check out a release tag: since `IRIS-NG-v2.14.2` each image defaults to the
checkout's own release, so the compose files and the images always match.

```bash
git clone https://github.com/zach115th/iris-ng.git && cd iris-ng
git checkout IRIS-NG-v2.44.3
bash scripts/generate_dev_certs.sh
cp .env.model .env    # set the passwords and secrets; leave the *_IMAGE_* lines commented
docker compose pull && docker compose up -d
```

To update, take a database dump first, then check out the new tag:

```bash
docker compose exec -T db pg_dump -U postgres -Fc iris_db > ../iris-backup-$(date +%F).dump
git fetch --tags && git checkout <new tag>
docker compose pull && docker compose up -d
```

On Windows these commands build nothing, so the drive letter does not matter; run them in Git Bash, or see
[On Windows](#on-windows) for the cert script and the dump line in PowerShell.

`scripts/update.sh` builds from source with `docker-compose.dev.yml` and does not apply
here. A `.env` made from an older `.env.model` sets `NGINX_IMAGE_*`, `DB_IMAGE_*` and
`APP_IMAGE_*` to `iris-next/*:latest`, which was never published: remove those lines, or
set them only to run other images. Releases before `IRIS-NG-v2.14.2` also had no AI worker
in this file.

### Services

| Container | Role |
|---|---|
| `iriswebapp_app` | Flask/gunicorn web + REST API |
| `iriswebapp_worker` | Celery default queue only (hooks, modules, imports, MISP sync, scheduled tasks) |
| `iriswebapp_ai_worker` | Celery `ai_queue` (AI jobs, concurrency=1) |
| `iriswebapp_db` | PostgreSQL 17 |
| `iriswebapp_nginx` | TLS termination + reverse proxy |
| `iriswebapp_rabbitmq` | RabbitMQ broker |

## AI backend configuration

IRIS-NG ships with an AI backend admin UI at **Settings → AI backends** (`/manage/settings?tab=ai`).

The default backend is **LM Studio** (always-on, runs locally).  Add a backend card with
the URL `http://host.docker.internal:1234/v1` and the model name of whatever you have
loaded, save the card, and pick it with the **Use this backend** radio.

Since `IRIS-NG-v2.7.0` you can keep **as many backends as you want** (two fixed slots before
that): **+ Add backend** adds a card, each card saves and deletes on its own, the radio picks
the active one with no restart, and the per-feature override table pins individual AI
surfaces to a backend by label. Since `IRIS-NG-v2.5.0` a backend can name **AWS Bedrock** as its provider: enter the region, a Bedrock API key, save, and pick an inference profile by name with *Load models*. Since `IRIS-NG-v2.6.0` a backend can name **OpenAI (api.openai.com)** directly — OpenAI's current models want `max_completion_tokens`, which that provider sends from the first call (the *OpenAI-compatible* provider learns it after one rejected call). See [AI Features](AI-Features#backend-configuration). Since `IRIS-NG-v2.8.0` the tab also carries **Verify executive summaries** (on by default) and a *Case Summary verifier* override row, so a different backend can check the summary writer's work — see [AI Features → Executive case summary](AI-Features#executive-case-summary).

## Migrating from vanilla DFIR-IRIS

IRIS-NG is **purely additive** over v2.5.0-beta.1 (new tables and columns only —
no renames, no removals), but vanilla DFIR-IRIS cannot connect to an iris-ng
database without the schema additions in place.

`scripts/import_vanilla_db.sh` handles the full migration in two phases — one
command on the old host, one command on the new host.

### Step 1 — Export from the old host

Run this from the root of your vanilla DFIR-IRIS checkout on the **source server**:

```bash
bash scripts/import_vanilla_db.sh export --out ./iris-export
```

`--out` is optional; if omitted the script auto-names the directory
`./iris-export-YYYYMMDD-HHMMSS`. The export creates a **directory** (not a
single file) containing up to five files:

```
iris-export/
├── iris.dump              ← Postgres dump (required — migration aborts without this)
├── server_data.tar.gz     ← uploaded evidence files and datastore
├── user_templates.tar.gz  ← uploaded .docx report templates
├── iris-downloads.tar.gz  ← previously generated reports
└── secrets.env            ← IRIS_SECRET_KEY + IRIS_SECURITY_PASSWORD_SALT
```

> **Important:** copy the **entire directory** (all files) to the new host.
> If you only copy `iris.dump`, the script will still run but user passwords
> and uploaded files will not carry over.

### Step 2 — Import on the new host

Run this from the root of your iris-ng checkout on the **destination server**
(since `IRIS-NG-v2.16.2`, from any folder: the import changes into the clone root itself and reads a relative
`--from` from the folder you start in).
The `--from` flag is **required** and must point to the directory you copied over:

```bash
bash scripts/import_vanilla_db.sh import --from /path/to/iris-export
```

For example, if you copied the bundle to `/root/iris-ng/iris-export-20260629-184838`:

```bash
bash scripts/import_vanilla_db.sh import --from /root/iris-ng/iris-export-20260629-184838
```

The script will print a migration plan and ask for confirmation before wiping
the existing iris-ng database. It then:

1. Stops the app, worker, and ai_worker containers (leaves db running)
2. Drops and recreates `iris_db`, restores the Postgres dump
3. Runs a pre-Alembic schema sanity check
4. Restores the named volumes (evidence, templates, generated reports)
5. Carries `IRIS_SECRET_KEY` + `IRIS_SECURITY_PASSWORD_SALT` into iris-ng's `.env`
6. Reconciles any columns that vanilla's broken `alembic/env.py` left uncommitted
7. Brings the app back up — Alembic adds iris-ng's new tables on startup
8. Runs a post-Alembic check confirming all iris-ng tables exist

### Additional flags

| Flag | What it does |
|---|---|
| `--out <dir>` | (export) write bundle to this directory (default: auto-named) |
| `--from <dir>` | (import) **required** — path to the exported bundle directory |
| `--skip-volumes` | (import) do not restore evidence/template volumes |
| `--skip-secrets` | (import) do not carry over IRIS_SECRET_KEY / IRIS_SECURITY_PASSWORD_SALT |
| `-f` / `--force` | skip the confirmation prompt |

### After import

- Login with your existing credentials at `https://localhost/login`
- If secrets were not carried over, find the generated admin password with:
  `docker compose logs app | grep "Administrator password"`
- Reconfigure MISP sync under `/manage/modules` — the old upstream
  `iris_misp_module` config does **not** carry over (iris-ng uses a different
  module, `iris_misp_sync_module`)

The script supports vanilla DFIR-IRIS v2.4.x and v2.5.0-beta.1.

### Troubleshooting — post-migration login failure

**Symptom:** migration completes without errors but no account can log in.

The most common cause is `IRIS_SECURITY_PASSWORD_SALT` not matching the value that was used to hash passwords in the source database.  When the salt is wrong, every password verification fails regardless of whether the password is correct.

**Diagnose:**

```bash
diff \
  <(grep -E 'IRIS_SECRET_KEY|IRIS_SECURITY_PASSWORD_SALT' /path/to/bundle/secrets.env) \
  <(grep -E 'IRIS_SECRET_KEY|IRIS_SECURITY_PASSWORD_SALT' .env)
```

No output = secrets match (not this issue).  Any diff = secrets were not applied.

**Fix — apply the source secrets manually:**

```bash
python3 - /path/to/bundle/secrets.env /path/to/iris-ng/.env <<'EOF'
import sys, re
secrets_file, env_file = sys.argv[1], sys.argv[2]
with open(secrets_file) as f:
    pairs = {l.split('=',1)[0]: l.rstrip() for l in f if l.strip() and not l.startswith('#')}
with open(env_file) as f:
    content = f.read()
for key, line in pairs.items():
    pat = re.compile(f'^{re.escape(key)}=.*$', re.MULTILINE)
    content = pat.sub(line, content) if pat.search(content) else content + '\n' + line
with open(env_file, 'w') as f:
    f.write(content)
print("Done")
EOF
```

Then restart the stack so the new env vars take effect — `docker restart` alone is **not** sufficient:

```bash
docker compose -f docker-compose.dev.yml up -d --force-recreate --no-deps app worker ai_worker
```

## Upgrading iris-ng

> **Coming from 1.4.x?** The jump to version 2 is one-way and needs a database backup
> first — follow [Upgrading to Version 2](Upgrading-to-Version-2) instead of the
> commands below.

### With the update script (since `IRIS-NG-v2.4.0`)

`scripts/update.sh` does the whole procedure below in one go, from the clone
directory on the Docker host: it checks it is inside the clone with no local edits
the reset would lose, fetches, prints what the update brings (commits, database
migrations, whether the db and nginx images changed, the version before and after),
backs the database up with `pg_dump` into `backups/` (gitignored; the restore command
is printed with it), resets the checkout, rebuilds and recreates `app`, `worker`,
`ai_worker` and `nginx` (and `db` or the RabbitMQ broker only when its image changed), starts the
[guest-portal](Guest-Portal) tunnel agent when `PORTAL_TUNNEL_AGENT_KEY` is set, and
waits for the app's ready line. It asks for confirmation once and stops at the first
failure.

```bash
bash scripts/update.sh                        # to the tip of main
bash scripts/update.sh --ref IRIS-NG-v2.3.0   # to a release tag
bash scripts/update.sh --dry-run              # print the plan, change nothing
bash scripts/update.sh --enable-portal        # also generate the tunnel key and start the agent
```

**When an update changes the broker's image** (`IRIS-NG-v2.14.0` moves it from RabbitMQ 3.13
to 4.4), the broker restarts empty: it keeps no data volume, so tasks still queued are
lost. Since `IRIS-NG-v2.14.0` the script builds the new images first, then waits up to
`IRIS_BROKER_DRAIN_TIMEOUT` seconds (default 120) for the task queues to empty; if tasks
remain it says how many would be lost and asks — `--yes` continues, answering no restores
the checkout and stops before anything restarts. Update while the instance is idle.
Earlier scripts replace the broker straight away, so fetch the newest script first (below).

Fetch the newest copy of the script first and let it update the rest — on a checkout
that predates the script, and before any update, since the script changes with releases:

```bash
git fetch origin && git show origin/main:scripts/update.sh > scripts/update.sh
bash scripts/update.sh
```

`--skip-backup` when you keep your own backups, `--discard-local` to let the reset
throw away local edits to tracked files, `--yes` for unattended runs, `--help` for the
rest. Installs that run compose with a project name or extra override files pass them
through `IRIS_COMPOSE_PROJECT` and `IRIS_COMPOSE_EXTRA` (for example
`IRIS_COMPOSE_EXTRA="-f my.override.yml"`).

### By hand

Always use `--build --force-recreate` together:

```bash
docker compose -f docker-compose.dev.yml exec -T db pg_dump -U postgres -Fc iris_db > ../iris-backup-$(date +%F).dump
git fetch --all
git reset --hard origin/main
docker compose -f docker-compose.dev.yml up -d --build --force-recreate
```

(`git reset --hard`, not `git pull`: `main` is published as a snapshot whose history
can be replaced, so `git pull` may fail with a divergent-branches error. The reset
discards local edits to tracked files; `.env`, certificates and the database are
untouched. The dump is the only road back once a migration has run, so take it every
time; the `-U` user and database name are `POSTGRES_USER` and `POSTGRES_DB` from your
`.env`. On Windows, take the dump in Git Bash or PowerShell 7 and start the build after a `cd` into the clone - see
[On Windows](#on-windows).)

> **`IRIS-NG-v2.2.0`, `IRIS-NG-v2.3.0`, `IRIS-NG-v2.4.0`, `IRIS-NG-v2.4.1`, `IRIS-NG-v2.4.4`, `IRIS-NG-v2.5.0`, `IRIS-NG-v2.7.0`, `IRIS-NG-v2.8.0`, `IRIS-NG-v2.9.0`, `IRIS-NG-v2.10.0`, `IRIS-NG-v2.11.0`, `IRIS-NG-v2.12.0`, `IRIS-NG-v2.13.0`, `IRIS-NG-v2.16.0`, `IRIS-NG-v2.39.0`, `IRIS-NG-v2.39.1` and `IRIS-NG-v2.40.0` each carry database migrations**
> (2.2.0 also adds a Python dependency; 2.4.0 carries four and changes the nginx image; 2.4.1, 2.4.4, 2.5.0, 2.7.0, 2.8.0 and 2.9.0 carry one each — 2.7.0's turns the two AI backend slots into backend cards, 2.8.0's adds the executive summary's review tables; 2.10.0 carries five, one of them filling each war room's activity log, and adds the `cvss` dependency; 2.11.0 carries two, 2.12.0, 2.13.0, 2.16.0, 2.39.0, 2.39.1 and 2.40.0 one each - 2.16.0's adds the MFA attempt counters, 2.39.0's the war-room team and guest roles and `war_rooms_create` for every group, 2.39.1's a guest's topics and case access and a poll's topic, 2.40.0's the custom AI prompts' tables).
> Back the database up before those upgrades (migrations are one-way), and keep `--build`:
> the rebuild is what installs the dependency, bakes the new static assets and rebuilds
> nginx. `scripts/update.sh` does all of that.

### Update notifications

Since `IRIS-NG-v2.1.0`. When a newer release exists on GitHub, a strip at the top of every page except Home
says so (the Home strip is reserved for your own announcements from Settings →
Banners), and a small icon appears next to the version in the sidebar. Everyone sees
the notice and can hide it for their browser until the next release; server
administrators also get the release link and a **How to upgrade** panel with the
commands above and the release notes. To pin to the announced release rather than the
tip of `main`, the panel uses `git reset --hard IRIS-NG-v<version>` after
`git fetch --all --tags`.

The check reads `https://api.github.com/repos/zach115th/iris-ng/releases/latest`
through the proxy configured on Server settings → General, caches the answer for six
hours, and shows nothing when GitHub is unreachable. **Server settings → System →
Updates** has the **Check for new releases** toggle (on by default; turn it off for
air-gapped deployments) and a **Check now** button.

Since `IRIS-NG-v2.8.10` the strip arrives with the page instead of pushing it down once the page has
been drawn, as long as the server's last check is under six hours old; right after a restart, or once
that answer is older, the page fetches it as before. Announcements from Settings → Banners arrive
with the page too.

**Do not omit `--force-recreate`.** A plain `up --build` can leave `worker`
and `ai_worker` on the old container while only `app` is rebuilt, causing ORM
mapper state mismatches that crash hook tasks with a `NotImplementedError` deep
in `task_hook_wrapper` before any module's `hooks_handler` runs.

## First login

1. Navigate to `https://localhost/login`
2. Sign in with the admin credentials from `.env`
3. Open **Settings → Modules** (`/manage/modules`) → enable **IrisMISPSync** if you have a MISP instance
4. Open **Settings → AI backends** (`/manage/settings?tab=ai`) → enter your LM Studio (or cloud) backend URL
5. New to IRIS? **Tutorials** in the user menu walks you through a first investigation, alert triage and more on
   the real pages - see [Tutorials](Tutorials)

**The Settings menu** (since `IRIS-NG-v2.41.0`): the sidebar's **Settings** entry opens the administration pages
grouped by area - Access, Cases, Alerts, War rooms, Integrations, AI and Platform. It is open on a settings page
with that page marked, and folded elsewhere; an entry shows to the users who can open its page. Server settings
is one page with tabs: *Mail server* and *AI backends* open its Mail and AI tabs (`?tab=mail`, `?tab=ai`).

**The Settings menu** (since `IRIS-NG-v2.41.0`): the sidebar's **Settings** entry opens the administration pages
grouped by area - Access, Cases, Alerts, War rooms, Integrations, AI and Platform. It is open on a settings page
with that page marked, and folded elsewhere; an entry shows to the users who can open its page. Server settings
is one page with tabs: *Mail server* and *AI backends* open its Mail and AI tabs (`?tab=mail`, `?tab=ai`).

> **Going beyond a local lab?** Work through the checklist in [Security](Security) before
> the instance is reachable by anyone else. The short version: change every credential in
> `.env`, use a real certificate, rotate the admin password that was printed to the
> container log, and put a VPN or an allowlist in front of port 443.

## Ports

| Port | Service |
|---|---|
| `443` | IRIS-NG web UI and API (nginx, TLS) |

## TLS

The dev stack serves HTTPS with a self-signed certificate that you generate on the
**host** before first start (`bash scripts/generate_dev_certs.sh`) — it is **not**
generated inside the container. The script writes:

- `certificates/web_certificates/iris_dev_cert.pem` + `iris_dev_key.pem` (nginx TLS)
- `certificates/rootCA/irisRootCACert.pem` (placeholder root CA)

`docker-compose.dev.yml` bind-mounts `./certificates/` into nginx (and the app/worker)
**read-only**. The browser will warn about the self-signed cert on first visit — accept
it (**Advanced → Proceed**). For production, replace these with certs from your real CA.

### Troubleshooting — nginx `cannot load certificate key ... Permission denied`

nginx runs as `www-data` (UID 33) and reads the bind-mounted key. If the key was created
by another tool with mode `0600` (root-only), nginx cannot read it and crash-loops with
`cannot load certificate key "/www/certs/iris_dev_key.pem" ... Permission denied`.
`generate_dev_certs.sh` deliberately `chmod 644`s the key to avoid this. If you generated
certs another way, make the key world-readable (`chmod 644 certificates/web_certificates/iris_dev_key.pem`)
and restart nginx.