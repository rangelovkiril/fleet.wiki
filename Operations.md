# Operations

**English** · [Български](Operations-BG)

This is the runbook for the cluster. It captures the parts that were done by hand and never written down, so that recovering or extending the setup does not depend on one person's memory. For the overall topology and reconcile chain, see [Home](Home).

> [!IMPORTANT]
> The cluster is currently maintained by a single person, and some steps below assume that. Where a step is only reproducible by the maintainer today (the SOPS key, the manual cluster setup), that is called out rather than hidden.

## The cluster

The cluster is a single k3s node on a Hetzner VPS, brought up by hand. Every default add-on is disabled, the built-in storage provisioner included. The server runs with these flags, read back from `ExecStart` in `/etc/systemd/system/k3s.service` on the node, which is the authoritative record of how it was installed:

```
k3s server \
  --disable=traefik \
  --disable=servicelb \
  --disable=metrics-server \
  --disable=local-storage \
  --disable-cloud-controller \
  --disable-network-policy \
  --write-kubeconfig-mode=644 \
  --kube-apiserver-arg=watch-cache=false
```

There is no `/etc/rancher/k3s/config.yaml`, so those flags are the entire configuration. Traefik and the bundled ServiceLB are disabled because ingress is Envoy Gateway behind a Cloudflare Tunnel, and nothing needs a LoadBalancer address. `--disable-network-policy` and `--kube-apiserver-arg=watch-cache=false` trade isolation and API server memory for headroom on a small node.

> [!NOTE]
> `--write-kubeconfig-mode=644` is what makes `/etc/rancher/k3s/k3s.yaml` readable without `sudo`, so it can be copied into `~/.kube/config` and `kubectl` used as a normal user. Anyone with a shell account on the node can then read the cluster admin credentials, which is acceptable here because the maintainer is the only user.

Storage is provided by the upstream local-path-provisioner from Rancher, running in the `local-path-storage` namespace and supplying the default `local-path` StorageClass. It backs the RampMe backend's SQLite volume.

> [!WARNING]
> That provisioner was installed by hand after bootstrap and is not declared anywhere in this repository. `--disable=local-storage` means k3s will not provide it either. A rebuild that skips this step leaves `rampme-backend-data` Pending forever and the backend never starts. [Bootstrap](Bootstrap) documents the simpler built-in alternative for the next node rather than this manual step; moving this one into `infrastructure/controllers/` so Flux owns it is open work.

## Flux and repository access

Flux reconciles from this repository. The entry Kustomization is `flux-system`, pointing at `clusters/hetzner`; the chain from there is described in [Home](Home).

Flux authenticates to GitHub through a GitHub App, stored in the cluster as the `flux-system-github-app` secret and referenced by the `flux-system` GitRepository with `provider: github`. The App holds Read and Write on repository contents, Write being required because the image automation commits updated tags back to `main`.

> [!NOTE]
> Bootstrapping originally used a personal access token, then moved to the GitHub App for durable, automatically rotated credentials. That sequence is not a preference: `flux bootstrap github` authenticates only with a token, so the App is attached afterwards. [Bootstrap](Bootstrap) has the full procedure and the exact commands.

## Secrets and SOPS

Secrets are encrypted in the repository with SOPS using an age key. The `.sops.yaml` rule encrypts the `data` and `stringData` fields of any YAML with the age recipient `age1aa4n35h4ptkqpvtre9ees6z82wsevxpr28ctu4dmzszqy9d6kd3sf4mtlr`. Inside the cluster, the `sops-age` secret holds the matching private key, and the `infra-controllers` and `apps` Kustomizations reference it for decryption.

> [!WARNING]
> The age private key exists only on the maintainer's machine. There is no copy elsewhere. If that machine is lost, nothing already encrypted for this recipient can be decrypted, and a rebootstrap would need a fresh key and re-encryption of every secret. This is a known single point of failure, accepted for now because only the maintainer touches the infrastructure.

To edit an encrypted secret, decrypt it locally with the age key, change the plaintext, and re-encrypt before committing. Never commit a secret with plaintext in `data` or `stringData`.

> [!CAUTION]
> `apps/rampme/backend/secret.yaml` currently ships with `REPLACE_ME_...` placeholders in plaintext `stringData` rather than encrypted values. Any real MQTT credentials must be filled in and SOPS-encrypted before commit. It is easy to commit a live secret by accident here, so check every diff to that file.

## Cloudflare

Everything public terminates at Cloudflare. The account id is `128bba3db2913a3022728e0278795ac6`.

The **tunnel** is named `rampme-backend`, id `46f92e59-a6c8-44c5-9ec3-a7a058a815ce`. It has two ingress routes, both pointing at the same `eg-envoy` service since Envoy Gateway's `HTTPRoute` hostname matching does the actual split: `api.rampme.site` and `api-stage.rampme.site`, each a published application pointing at `http://eg-envoy.envoy-gateway-system.svc.cluster.local:80`. Both mappings are declared in OpenTofu under `tofu/` in the repository, described below, rather than existing only as dashboard state. The in-cluster side is the cloudflared Deployment, which authenticates with the `cloudflared-token` secret.

The **frontend** is a Cloudflare Pages project named `rampme`, with `rampme.site` attached as a custom domain. It is deployed by the frontend CI in the app repository, not by the cluster.

The **WAF** is the intended first line of abuse containment described in the [threat model](https://github.com/rangelovkiril/rampme-software/wiki/Threat-Model). Per-IP rate limiting on the ramp reservation create/cancel routes is live (`tofu/waf.tf`, issue #1): 5 requests per 10 seconds combined across `POST /ramp/reserve` and `DELETE /ramp/reserve/:id`, one rule and one 10s window because that's what this account's plan tier allows (not the originally-designed 20/60s — neither the one-rule-per-phase limit nor the 10s-only period nor the matching `mitigation_timeout` requirement are documented anywhere checkable in advance; all three surfaced only via failed apply attempts). Verified live: a scripted burst against production got exactly the expected 200×5 then 429×N split.

**Bot Fight Mode** is also live, enabled by hand in the dashboard (Security Settings → Bot traffic → Bot fight mode), not tofu-managed: `cloudflare_bot_management`/`fight_mode` kept failing `403`/code 10000 even with the correct token scope, which reads as a Free-plan API entitlement gate rather than a permission problem (Cloudflare's own setup docs only describe the dashboard path, never an API call). Zone-wide, no per-route scoping available at this plan — Super Bot Fight Mode (Pro) is tracked as a deferred upgrade in issue #17. Verified live: a bare `curl` request and normal reservation create/cancel both passed through unaffected; no evidence either way on whether it actually deters a scripted abuser, since Bot Fight Mode's trigger conditions are an opaque Cloudflare implementation detail.

> [!NOTE]
> For local Cloudflare operations, `bunx wrangler login` authenticates the CLI against this account. The API token and account id used by CI live in GitHub Actions secrets, not in this wiki.

### Cloudflare account as code

The Cloudflare side of the request path is declared in OpenTofu, in the `fleet` repository under `tofu/`: the `rampme-backend` tunnel and its ingress config, the `api.rampme.site` DNS record, the `rampme` Pages project with its `rampme.site` custom domain, and (per issue #1) a `cloudflare_ruleset` in `waf.tf` rate-limiting the ramp reservation create/cancel routes by source IP across both `api.rampme.site` and `api-stage.rampme.site`. The tunnel, DNS, and Pages resources were adopted by import rather than recreated, so nothing about the live account changed when they came under management.

`tofu/` sits outside every path Flux reconciles, so nothing there is ever applied by the cluster. Changes are planned and applied by hand from inside `tofu/`, after exporting `CLOUDFLARE_API_TOKEN` and `TF_ENCRYPTION` as documented in `tofu/README.md`. The state file is committed to the repository, encrypted with OpenTofu's native state encryption.

The passphrase that decrypts the state is itself encrypted with SOPS for the same age recipient as every other secret here, in `tofu/encryption.sops.yaml`, and OpenTofu is run through `sops exec-env`. The age key therefore stays the single root of trust, and adding a second maintainer means adding an age recipient rather than sharing a passphrase.

> [!WARNING]
> That also widens the blast radius of the age key. Losing it now costs the OpenTofu state as well as the cluster secrets. The live Cloudflare resources would survive, but managing them again would mean importing every one of them from scratch.

> [!WARNING]
> The tunnel is the dangerous resource. If a plan ever proposes replacing `cloudflare_zero_trust_tunnel_cloudflared` rather than updating it in place, do not apply. A replace rotates the tunnel token, and `api.rampme.site` stays down until the `cloudflared-token` secret is re-encrypted with the new token and rolled out.

## Backend runtime

The backend runs as a single-replica Deployment in the `rampme` namespace with a `Recreate` strategy, so the old pod is torn down before the new one starts. This matters because it mounts a `ReadWriteOnce` 1Gi PVC (`rampme-backend-data`) backed by local-path, holding the SQLite ramp database; two pods must never hold it at once. Readiness and liveness probes hit `/health`. Environment comes from the `mqtt-broker-credentials` secret.

Image updates are automatic. The app CI publishes a `prod-<timestamp>` tag, the `rampme-backend` ImagePolicy picks the numerically highest one, and the ImageUpdateAutomation commits it into `deployment.yaml`. Do not hand-edit the image tag; the `# {"$imagepolicy": ...}` marker on that line is managed by Flux. The publishing side is documented in the [app CI/CD page](https://github.com/rangelovkiril/rampme-software/wiki/CI-CD).

### Vehicle accessibility data

`apps/rampme/backend/accessibility-refresh/configmap.yaml` holds the vehicle wheelchair-ramp accessibility dataset, mounted into both the production and stage Deployments from `base/deployment.yaml` (one shared `ConfigMap`, no per-environment copy). `.github/workflows/refresh-accessibility.yaml` (in this repo, not `rampme-software`) runs Monday 03:00 UTC, curls a small dependency-free Node script published as a [gist](https://gist.github.com/rangelovkiril/8288bc4d272915fe86414526242fb276) (it fetches `rampme-software`'s curated model table over HTTP for the join, so that stays PR-reviewed in one place), writes the result as a plain `ConfigMap` YAML (`echo`/`sed`, no `kubectl` needed for one JSON blob under one key), and commits it via `stefanzweifel/git-auto-commit-action` — the same commit-and-let-Flux-apply pattern `ImageUpdateAutomation` already uses for image tags, using the workflow's own `GITHUB_TOKEN` since it's a same-repo commit. No CronJob, no RBAC, no cross-repo credential. Hand-editing the file is harmless but pointless; the next weekly run overwrites it.

## Stage environment

`backend-stage` is a full peer of the production backend, not a flag on it, an isolated `Deployment` with its own `PersistentVolumeClaim` and `ImagePolicy` (filtering `stage-<timestamp>` tags, the ones the app CI already produced but nothing consumed before this existed). `apps/rampme/backend/` is a Kustomize `base/` (the shape shared by both environments) plus `overlays/production/` and `overlays/stage/`, each supplying its own name, image, and MQTT wiring.

Instead of the production Flespi broker, `backend-stage`'s `MQTT_URL` points at `hw-sim`, an in-process MQTT broker plus a scriptable per-vehicle hardware state machine in the same `rampme` namespace. `hw-sim` has no `PersistentVolumeClaim` and no `Secret`; it holds no state worth persisting and accepts unauthenticated MQTT connections, since it is never reachable outside the cluster. Its `Service` exposes both the MQTT port and an HTTP control API for switching a vehicle's response profile at runtime. See the [ramp MQTT protocol page](https://github.com/rangelovkiril/rampme-software/wiki/Ramp-MQTT-Protocol#testing-without-hardware) for what it simulates.

`backend-stage` is reachable at `api-stage.rampme.site`, wired up the same way production is: a second Gateway listener (`rampme-api-stage`), a second `HTTPRoute`, a second ingress rule on the same Cloudflare tunnel, and a second DNS record, all covered above and in [Cloudflare account as code](#cloudflare-account-as-code). That OpenTofu step is manual, same as production's; nothing about it is applied by Flux.

## Second project on the cluster

The cluster is intended to host a second project alongside RampMe, which is why an empty `apps/lms/` placeholder exists. Whether it lands depends on maintainer availability. It is unrelated to RampMe and can be ignored for RampMe work.

## Disaster recovery

The full procedure, from a fresh node to a reconciling cluster serving traffic, is on the [Bootstrap](Bootstrap) page, along with the narrower cases where only one part has failed.

> [!WARNING]
> Bootstrapping restores the cluster, not the data. There is no backup of the `rampme-backend-data` volume holding the SQLite ramp database: no CronJob, nothing in the repository, and no confirmation that Hetzner snapshots are enabled. A rebuild onto a fresh node starts with an empty database. Establishing an actual backup is unfinished work.

> [!CAUTION]
> Bootstrapping also depends entirely on the age private key, which exists only on the maintainer's machine. Without it nothing encrypted in the repository can be decrypted, and every secret has to be recreated from its original source. This is tracked as issue #2 and is the weakest link in the whole procedure.
