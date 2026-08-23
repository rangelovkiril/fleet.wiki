# fleet

**English** · [Български](Home-BG)

`fleet` is the Flux GitOps repository for the k3s cluster that runs the RampMe backend. Everything the cluster should contain is declared here; Flux reconciles the live state to match the repository. Nothing in the cluster is configured by hand after bootstrap, with the deliberate exceptions noted in the [Operations](Operations) runbook.

> [!NOTE]
> This wiki owns the cluster and infrastructure documentation. The application code, its architecture, the threat model, and the ramp hardware contract live in the [rampme-software wiki](https://github.com/rangelovkiril/rampme-software/wiki).

Repository-level conventions, the directory layout, and contributor rules live in [`AGENTS.md`](https://github.com/rangelovkiril/fleet/blob/main/AGENTS.md) in the repository itself; this wiki stays focused on the infrastructure.

## What runs in the cluster

The cluster hosts four relevant namespaces. `flux-system` runs Flux itself. `envoy-gateway-system` runs Envoy Gateway, the ingress layer. `cloudflared` runs the tunnel daemon that connects the cluster to Cloudflare. `rampme` runs three workloads: the production backend Deployment with its SQLite volume, an isolated `backend-stage` Deployment with its own volume, and `hw-sim`, an in-process MQTT broker plus hardware simulator that `backend-stage` points at instead of the production broker.

The frontend is not in the cluster at all. It is a static site on Cloudflare Pages, so the cluster only ever serves the API.

## Reconcile chain

Flux reconciles from `clusters/hetzner`. The entry `flux-system` Kustomization brings up the rest in order, each waiting on the previous:

```
flux-system            (clusters/hetzner)
  -> infra-controllers (Envoy Gateway HelmRelease, cloudflared)
  -> infra-configs     (Gateway, GatewayClass, EnvoyProxy)
  -> apps              (rampme namespace, backend, backend-stage, hw-sim, image automation)
```

The `infra-controllers` and `apps` stages decrypt SOPS-encrypted secrets with the in-cluster `sops-age` key.

## Request path

```
browser
  -> Cloudflare edge (TLS termination, WAF)
  -> Cloudflare Tunnel "rampme-backend"
  -> cloudflared pod (cloudflared namespace)
  -> Envoy Gateway service eg-envoy (envoy-gateway-system, ClusterIP :80)
  -> HTTPRoute rampme-backend (listener rampme-api, api.rampme.site)
  -> rampme-backend service :3000
```

The stage backend is reachable the same way, on its own hostname through the same tunnel and Gateway, terminating at a separate `Service`/`Deployment` pair rather than the production one:

```
browser
  -> Cloudflare edge (TLS termination, WAF)
  -> Cloudflare Tunnel "rampme-backend"  (same tunnel, second ingress rule)
  -> cloudflared pod (cloudflared namespace)
  -> Envoy Gateway service eg-envoy (envoy-gateway-system, ClusterIP :80)
  -> HTTPRoute rampme-backend-stage (listener rampme-api-stage, api-stage.rampme.site)
  -> rampme-backend-stage service :3000
```

TLS terminates at the Cloudflare edge, which is why both Gateway listeners are plain HTTP on port 80 and there is no cert-manager in the cluster. The WAF has to inspect requests in plaintext anyway, so terminating TLS behind it would be redundant. The full reasoning for the security posture is in the [rampme-software threat model](https://github.com/rangelovkiril/rampme-software/wiki/Threat-Model).

> [!IMPORTANT]
> The tunnel's ingress hostname mapping is not in the Kubernetes manifests. Reading only the YAML will not reveal that `api.rampme.site` routes to `eg-envoy`. That mapping is declared in OpenTofu under `tofu/` in the repository, applied by hand rather than by Flux. The [Operations](Operations) page records the tunnel and account identifiers.

## Pages

- [Operations](Operations): the runbook covering cluster bootstrap, Flux, secrets, Cloudflare, backend runtime, and recovery
