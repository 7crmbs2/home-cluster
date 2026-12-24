# odysseus

[Odysseus](https://github.com/pewdiepie-archdaemon/odysseus) — a personal AI
workspace, on k3s, LAN-only, no public access. Migrated from the local
docker-compose stack.

## What this is

One Helm release (bjw-s `common` 5.4.0) deploying the full Odysseus stack as
four controllers in a single namespace:

- `main` — `ghcr.io/odysseus-dev/odysseus:1.0.3-dev.a8c147b`, port **7000**
  (web UI + API + agent). Single replica.
- `chromadb` — `chromadb/chroma:latest`, port 8000 (vector store for
  memory / RAG).
- `searxng` — `searxng/searxng:2026.9.25-12f8b6515`, port 8080 (metasearch
  backend for the web-search tool).
- `ntfy` — `binwiederhier/ntfy:latest`, port 80 (push notifications).

- Web UI exposed **only** via MetalLB LoadBalancer IP `192.168.178.211`
  (pool `default-pool`, range 192.168.178.205–.215). No Ingress, no
  frp/cloudflared route — LAN-only by design. Do not add public routes.
- `main` uses the image entrypoint that starts as root, repairs ownership of
  `/app/data`, runs the idempotent `setup.py`, then drops to UID 1000 via
  `gosu`. Do not override `command`/`entrypoint`.
- Persistence: one longhorn RWO PVC per controller (`odysseus-data` 10Gi at
  `/app/data`, plus chromadb / searxng / ntfy volumes). FastEmbed +
  HuggingFace model caches are redirected onto the data PVC
  (`FASTEMBED_CACHE_PATH`, `HF_HOME`) so they persist and aren't re-downloaded.

## Auth

Built-in bcrypt auth (upstream has no OIDC/SAML/LDAP — confirmed). Single
admin user, `AUTH_ENABLED=*** `LOCALHOST_BYPASS=false`.

## Secrets

Created out-of-band; never commit values:

- `odysseus-auth` — `admin-password` (setup.py bootstrap fallback, used only
  if `data/auth.json` is absent) and `internal-token` (`ODYSSEUS_INTERNAL_TOKEN`).
- `odysseus-searxng` — `secret` (SearXNG `server.secret_key`).

```sh
kubectl -n odysseus create secret generic odysseus-auth \
  --from-literal=admin-password=*** --from-literal=internal-token=***
kubectl -n odysseus create secret generic odysseus-searxng \
  --from-literal=secret=***
```

## strata LLM backend

Odysseus talks to the xmg strata endpoint (`http://192.168.178.39:47831/v1`,
OpenAI-compatible). There is no env seeding for model endpoints — register it
once via the admin API. `require_admin` accepts the internal-token header from
any caller, so no user password is needed:

```sh
TOKEN=*** -n odysseus get secret odysseus-auth \
  -o jsonpath='{.data.internal-token}' | base64 -d)
curl -s -X POST http://192.168.178.211:7000/api/model-endpoints \
  -H "X-Odysseus-Internal-Token: $TOKEN" \
  -F base_url=http://192.168.178.39:47831/v1 \
  -F "api_key=*** /var/lib/strata/api-key)" \
  -F name=strata-live -F model_type=llm
```

(The strata API key lives at `/var/lib/strata/api-key` on xmg.)

## Install / upgrade

Managed by ArgoCD (app `odysseus`, auto-sync). Manual:

```sh
cd deployments_k3s/odysseus
helm dependency update
helm lint .
helm upgrade --install odysseus . -n odysseus
```

## Data migration

App data (app.db, auth.json, memory, presets, settings) was carried over from
the local compose volume (`~/Documents/git/odysseus/data`) into the
`odysseus-data` PVC. A carried-over `auth.json` wins over the bootstrap admin,
so the existing login is preserved and `admin-password` stays unused.

## Gotchas

- **Replicas:** keep `main` at 1 — the SQLite RWO PVC is single-writer.
- **Entrypoint:** keep `runAsUser: 0` + `seccompProfile: RuntimeDefault`; the
  root→re-own→setup.py→gosu path owns `/app/data` ownership handling.
- **Probes:** bjw-s `common` reads probe timing under `spec:` (top-level
  timing keys are silently dropped). Startup budget: 5s × 60 = 300s.
- **Dependencies:** the bjw-s `common` tarball is NOT committed; ArgoCD
  resolves it from the helm repo (same as hermes). `helm dependency update`
  creates `charts/common-*.tgz` + `Chart.lock` locally — leave both untracked.
- **Image tags:** `main` is pinned to the exact commit tag
  `1.0.3-dev.a8c147b` (DB-schema compatibility); avoid `:latest` for it.