# hermes

Hermes Agent on k3s — LAN-only dashboard + gateway, no public access.

## What this is

- Single-replica Deployment running `nousresearch/hermes-agent` (`gateway run`).
- Web dashboard on port **9120** (basic-auth sign-in gate: scrypt hashes +
  HMAC sessions). Login endpoint: `POST /auth/password-login`.
- Data on a **longhorn** RWO PVC (10Gi) mounted at `/opt/data`
  (config.yaml, sessions, state.db).
- Exposed **only** via MetalLB LoadBalancer IP `192.168.178.210`
  (pool `default-pool`, range 192.168.178.205–.215). No Ingress, no
  cloudflared/frp route — LAN-only by design. Do not add public routes.
- Messaging platforms are imported **disabled** (`--messaging-off`) so the
  local xmg instance keeps the Discord bot token. Enable per-platform from
  the dashboard if ever wanted (watch for token conflicts).

## Secrets

Dashboard basic-auth password + signing secret live in Secret `hermes-auth`
(keys `password`, `secret`), wired via `env.valueFrom.secretKeyRef`.
Username is `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` in values.yaml (`ju`).

Create/rotate out-of-band; never commit values:

```sh
kubectl -n hermes create secret generic hermes-auth \
  --from-file=password --from-file=secret
```

## Install / upgrade

```sh
cd deployments_k3s/hermes
helm dependency update
helm lint .
helm upgrade --install hermes . -n hermes
```

## First boot / seeding

A fresh PVC boots empty. To seed from a local backup:

```sh
hermes backup -o hermes-seed.zip                      # on the source machine
kubectl -n hermes cp hermes-seed.zip <pod>:/tmp/hermes-seed.zip
kubectl -n hermes exec <pod> -c main -- \
  hermes import --force --keep-host --messaging-off --routines-paused /tmp/hermes-seed.zip
```

`--keep-host` preserves the cluster's own model/auth env; `--messaging-off`
keeps Discord off. `/tmp` is per-container: re-copy the seed after every pod
replacement (the PVC itself persists).

## Gotchas

- **UID:** longhorn mounts the PVC root-owned; the gateway refuses to start
  unless `/opt/data` is owned by UID 10000. The `fix-data-permissions`
  initContainer (runs as root) chowns it before the main container starts.
  Do not set `securityContext.runAsUser` on the main container — that skips
  the image's own root→re-own→drop remap path.
- **Probes:** bjw-s `common` reads probe timing from under `spec:` — timing
  keys at the top level are silently dropped. Startup budget: 5s × 36 = 180s.
- **Replicas:** keep at 1 — single-writer RWO PVC (state.db is SQLite WAL).
- **helm 4 has no `--force`:** if a live `kubectl patch` collides with the
  chart (SSA field-ownership error), `kubectl delete deploy hermes -n hermes`
  and re-run `helm upgrade` — PVC and Service are untouched.
- **Image tags:** pin finals only (e.g. `v1.0.8`); never `:latest`
  (500+ tags incl. canary/rc churn).
