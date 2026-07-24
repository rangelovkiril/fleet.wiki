# Operations

**English** · [Български](Operations-BG)

This is the runbook for the cluster. It captures the parts that were done by hand and never written down, so that recovering or extending the setup does not depend on one person's memory. For the overall topology and reconcile chain, see [Home](Home).

> [!IMPORTANT]
> The cluster is currently maintained by a single person, and some steps below assume that. Where a step is only reproducible by the maintainer today (the SOPS key, the manual cluster setup), that is called out rather than hidden.

## The cluster

The cluster is a single k3s node on a Hetzner VPS, brought up by hand. Every default k3s add-on is disabled except the local-path provisioner, which is kept so that PersistentVolumeClaims can bind to disk on the VPS. The RampMe backend relies on this for its SQLite volume.

> [!NOTE]
> The exact k3s install invocation and disabled-component flags are not yet captured here. They should be recorded verbatim once available, because a rebootstrap depends on reproducing them.

## Flux and repository access

Flux reconciles from this repository. The entry Kustomization is `flux-system`, pointing at `clusters/hetzner`; the chain from there is described in [Home](Home).

Flux authenticates to GitHub through a GitHub App, stored in the cluster as the `flux-system-github-app` secret and referenced by the `flux-system` GitRepository with `provider: github`. The App holds Read and Write on repository contents, Write being required because the image automation commits updated tags back to `main`.

> [!NOTE]
> Bootstrapping originally used a personal access token, then moved to the GitHub App for durable, automatically rotated credentials. The exact `flux bootstrap` command used is not yet captured here and should be recorded for a clean rebootstrap.

## Secrets and SOPS

Secrets are encrypted in the repository with SOPS using an age key. The `.sops.yaml` rule encrypts the `data` and `stringData` fields of any YAML with the age recipient `age1aa4n35h4ptkqpvtre9ees6z82wsevxpr28ctu4dmzszqy9d6kd3sf4mtlr`. Inside the cluster, the `sops-age` secret holds the matching private key, and the `infra-controllers` and `apps` Kustomizations reference it for decryption.

> [!WARNING]
> The age private key exists only on the maintainer's machine. There is no copy elsewhere. If that machine is lost, nothing already encrypted for this recipient can be decrypted, and a rebootstrap would need a fresh key and re-encryption of every secret. This is a known single point of failure, accepted for now because only the maintainer touches the infrastructure.

To edit an encrypted secret, decrypt it locally with the age key, change the plaintext, and re-encrypt before committing. Never commit a secret with plaintext in `data` or `stringData`.

> [!CAUTION]
> `apps/rampme/backend/secret.yaml` currently ships with `REPLACE_ME_...` placeholders in plaintext `stringData` rather than encrypted values. Any real MQTT credentials must be filled in and SOPS-encrypted before commit. It is easy to commit a live secret by accident here, so check every diff to that file.

## Cloudflare

Everything public terminates at Cloudflare. The account id is `128bba3db2913a3022728e0278795ac6`.

The **tunnel** is named `fest-projects`, id `46f92e59-a6c8-44c5-9ec3-a7a058a815ce`. It has a single ingress route: `api.rampme.site` as a published application pointing at `http://eg-envoy.envoy-gateway-system.svc.cluster.local:80`. This ingress mapping lives in the Cloudflare dashboard, not in the repository. The in-cluster side is the cloudflared Deployment, which authenticates with the `cloudflared-token` secret.

The **frontend** is a Cloudflare Pages project named `rampme`, with `rampme.site` attached as a custom domain. It is deployed by the frontend CI in the app repository, not by the cluster.

The **WAF** is the intended first line of abuse containment described in the [threat model](https://github.com/rangelovkiril/rampme-software/wiki/Threat-Model), but it currently has effectively no custom rules. Writing them is open work.

> [!NOTE]
> For local Cloudflare operations, `bunx wrangler login` authenticates the CLI against this account. The API token and account id used by CI live in GitHub Actions secrets, not in this wiki.

## Backend runtime

The backend runs as a single-replica Deployment in the `rampme` namespace with a `Recreate` strategy, so the old pod is torn down before the new one starts. This matters because it mounts a `ReadWriteOnce` 1Gi PVC (`rampme-backend-data`) backed by local-path, holding the SQLite ramp database; two pods must never hold it at once. Readiness and liveness probes hit `/health`. Environment comes from the `rampme-backend-secret` secret.

Image updates are automatic. The app CI publishes a `prod-<timestamp>` tag, the `rampme-backend` ImagePolicy picks the numerically highest one, and the ImageUpdateAutomation commits it into `deployment.yaml`. Do not hand-edit the image tag; the `# {"$imagepolicy": ...}` marker on that line is managed by Flux. The publishing side is documented in the [app CI/CD page](https://github.com/rangelovkiril/rampme-software/wiki/CI-CD).

## Second project on the cluster

The cluster is intended to host a second project alongside RampMe, which is why an empty `apps/lms/` placeholder exists. Whether it lands depends on maintainer availability. It is unrelated to RampMe and can be ignored for RampMe work.

## Disaster recovery

> [!WARNING]
> A written rebootstrap procedure does not exist yet. Recovery today means rebootstrapping the cluster from scratch, which requires the k3s install steps, the `flux bootstrap` command, and the SOPS key, none of which are fully captured above. Writing this procedure is the highest-value operations task, because without it the cluster is only as recoverable as the maintainer's memory.
