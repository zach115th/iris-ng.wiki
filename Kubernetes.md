# Kubernetes

IRIS-NG ships a Helm chart at [`deploy/kubernetes/charts`](../tree/main/deploy/kubernetes/charts).

> **Status: experimental.** The chart is inherited from upstream DFIR-IRIS and has
> not been brought forward to the iris-ng stack. Read [Before you start](#before-you-start)
> — there are three gaps you have to close yourself, and one of them fails silently.
> For evaluating IRIS-NG, [Docker Compose on a single host](#simpler-docker-compose-on-one-host)
> is the supported path.

## Try it on DigitalOcean

[![DigitalOcean Referral Badge](https://web-platforms.sfo2.cdn.digitaloceanspaces.com/WWW/Badge%202.svg)](https://www.digitalocean.com/?refcode=cf43f24085eb&utm_campaign=Referral_Invite&utm_medium=Referral_Program&utm_source=badge)

DigitalOcean Kubernetes (DOKS) is a straightforward place to run the chart, and the
badge above is a referral link — it gives you free starting credit, and credits this
project if you later become a paying customer. Nothing in IRIS-NG depends on
DigitalOcean; the chart is plain Helm and runs on any conformant cluster.

## Before you start

Three things stand between the chart as committed and a working deployment.

### 1. There are no published images

The image workflows publish to `ghcr.io/<owner>/iriswebapp_{app,db,nginx}` and fire
only on a `v*.*.*` tag or a manual dispatch. **No images are currently published**, so
there is nothing for a cluster to pull. You must build and push your own first:

```bash
git clone https://github.com/zach115th/iris-ng.git && cd iris-ng

REG=registry.digitalocean.com/<your-registry>   # or ghcr.io/<you>
docker build -f docker/webApp/Dockerfile -t $REG/iriswebapp_app:local .
docker build -f docker/db/Dockerfile     -t $REG/iriswebapp_db:local .
docker push $REG/iriswebapp_app:local
docker push $REG/iriswebapp_db:local
```

On DOKS, `doctl registry login` plus `doctl kubernetes cluster registry add <cluster>`
wires the pull secret in for you.

### 2. `values.yaml` ships placeholders, not defaults

The committed values contain literal placeholder strings that Helm will happily
render into unusable manifests:

| Key | Committed value |
|---|---|
| `postgres.image` / `.tag` | `<postgres_image>` / `<tag>` |
| `irisapp.image` / `.tag` | `<irisapp_image>` / `<tag>` |
| `irisworker.image` / `.tag` | `<irisworker_image>` / `<tag>` |
| `irisapp.env.POSTGRES_SERVER` | `postgres.<name_space>.svc.cluster.local` |
| `ingress.hosts[].host` | `<host_name>` |

Copy it and fill every one before installing:

```bash
cp deploy/kubernetes/charts/values.yaml my-values.yaml
$EDITOR my-values.yaml
```

### 3. The chart has no `ai_worker` — this one fails silently

The chart deploys **rabbitmq**, **postgres**, **iris_app**, **iris_worker** and an
**ingress**. It predates the split-out AI worker, and its `appVersion` is still
`2.4.5`.

IRIS-NG routes AI work to a dedicated `ai_worker` container consuming a separate
`ai_queue` (single concurrency, because it is GPU-bound). Without that deployment the
**executive case summary and case chat enqueue jobs that are never consumed** — the UI
shows them queued forever rather than reporting an error. Every non-AI feature works.

Two options: leave the AI layer unconfigured (everything else is unaffected), or add an
`ai_worker` Deployment mirroring `iris_worker` with the entrypoint target `iris-ai-worker`.

See [AI Features → Async job queue](AI-Features#async-job-queue).

## Installing

```bash
# Ingress controller (once per cluster)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress ingress-nginx/ingress-nginx -n iris --create-namespace

# IRIS-NG
helm install iris-ng ./deploy/kubernetes/charts -n iris -f my-values.yaml
```

Point DNS at the ingress load balancer once it has an external IP:

```bash
kubectl get svc -n iris ingress-ingress-nginx-controller
```

For TLS, install [cert-manager](https://cert-manager.io/) and add a ClusterIssuer plus
`ingress.tls`; the chart does not manage certificates. Nginx is not part of the chart —
the ingress controller terminates TLS in its place.

## Persistence and backups

Postgres is the only stateful component that matters. On DOKS, DigitalOcean Block
Storage is the default StorageClass — confirm your PVC is bound and set an appropriate
`ReclaimPolicy` before putting real case data on it:

```bash
kubectl get pvc -n iris
```

Case data, evidence and AI artifacts all live in Postgres, so back up that volume.
`scripts/import_vanilla_db.sh` covers migrating an existing database in.

## Sizing

Roughly what the stack wants for a small team:

| Component | Requests |
|---|---|
| `iris_app` | 1 CPU / 2 GB |
| `iris_worker` | 0.5 CPU / 1 GB |
| `ai_worker` (if added) | 0.5 CPU / 1 GB |
| `postgres` | 1 CPU / 2 GB + 20 GB volume |
| `rabbitmq` | 0.25 CPU / 512 MB |

Two 4 GB nodes is a reasonable starting point. The AI layer's real cost is wherever the
model runs — if that is a local LM Studio or Ollama, size that host separately, and note
it must be reachable from the cluster.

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

## Helping fix the chart

Bringing the chart up to the current stack is a well-scoped contribution: add the
`ai_worker` Deployment, replace the placeholders with real defaults, bump `appVersion`,
and publish images by cutting a `v*.*.*` tag. See
[Development Guide](Development-Guide) and
[CONTRIBUTING.md](https://github.com/zach115th/iris-ng/blob/main/CONTRIBUTING.md).
