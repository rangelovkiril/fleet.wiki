# Bootstrap

**English** · [Български](Bootstrap-BG)

This page is the bootstrap procedure for the cluster: how to go from a fresh Hetzner node to a reconciling cluster serving `api.rampme.site`, plus the narrower failure cases short of a full rebuild. Recovering from a lost node follows the same procedure, since there is no node-specific state to restore beyond what "What survives a lost node" below covers. For the steady-state topology and reconcile chain, see [Home](Home); for the parts of the setup that were done by hand, see [Operations](Operations).

> [!IMPORTANT]
> This procedure has not yet been exercised end to end, whether as an initial bootstrap or as a rebuild after loss. It is assembled from the current state of the repository, the running node's `k3s.service`, and the Flux and GitHub documentation, cross-checked at the time of writing. Treat it as the best available record, not as a rehearsed runbook.

## What survives a lost node, and what does not

The `fleet` repository, the Flux GitHub App, and the Cloudflare Tunnel all live outside the node and survive its loss. The tunnel in particular does not need to be recreated: it is declared in OpenTofu under `tofu/` and keeps running against Cloudflare's edge regardless of which cluster is behind it. What a fresh node needs from the tunnel is only the `cloudflared-token` secret, which is SOPS-encrypted in the repository at `infrastructure/controllers/cloudflared/token-secret.yaml` and comes back automatically once the cluster can decrypt SOPS secrets again.

Two things do not survive a lost node, because they only ever existed on it:

> [!CAUTION]
> The SOPS age private key has no backup; it exists only on the maintainer's machine (tracked as [issue #2](https://github.com/rangelovkiril/fleet/issues/2)). If that machine, not just the cluster node, is lost, nothing already encrypted in the repository for that recipient can ever be decrypted again. Recovery in that case means generating a new age key pair, adding it as the recipient in `.sops.yaml`, and recreating every secret from its original source: a fresh Cloudflare tunnel token, and real MQTT credentials in place of the `REPLACE_ME` placeholders in `apps/rampme/backend/secret.yaml`. The rest of this page assumes the existing age key is available.

> [!WARNING]
> The ramp SQLite database has no backup mechanism of any kind: no CronJob, nothing declared in this repository, and whether Hetzner keeps VPS or volume snapshots for this node has never been confirmed (**TODO**: check the Hetzner account for existing snapshots or a snapshot schedule on this VPS). If the node is lost without a separate copy of the database file, the ramp database is lost with it. Establishing an actual backup is open work; see "Restore backend data" below for what can be done today.

## Prerequisites

Before starting, the following need to exist or be obtained:

- **The SOPS age private key**, from the maintainer's machine, in the usual `age1...` key file format.
- **A GitHub App for Flux**, with Contents permission set to Read and write (write is required because the image automation commits tags back to `main`). If the App from a previous bootstrap still exists, it can be reused as is; if not, step 5 below covers creating one. Either way, only its App ID and installation ID are needed, never recorded in the repository.
- **A GitHub personal access token (PAT)**, scoped to the `fleet` repository, used only transiently to run `flux bootstrap` and revoked immediately after the GitHub App takes over.
- **A fresh Hetzner VPS** (or equivalent), with root or sudo access and outbound internet access. No inbound firewall opening or DNS change is needed: the Cloudflare Tunnel dials outward from the node, and the `api.rampme.site` DNS record in `tofu/dns.tf` already points at the tunnel by its id, not at any node address.

## Bootstrap procedure

### 1. Install k3s

The node is installed with the upstream install script. Traefik and the bundled ServiceLB are disabled because ingress is Envoy Gateway behind the tunnel and nothing needs a LoadBalancer address; the metrics server is disabled because nothing scrapes it. `--disable-cloud-controller` removes a controller with no Hetzner integration to drive. `--disable-network-policy` and `--kube-apiserver-arg=watch-cache=false` trade isolation and API server memory for headroom on a small node. `--write-kubeconfig-mode=644` is covered in the next step. The built-in local-path storage provisioner is left enabled: k3s ships it running in `kube-system` with `local-path` already the default StorageClass, which is what `apps/rampme/backend/pvc.yaml` needs, since it declares no `storageClassName`.

```sh
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.36.2+k3s1 sh -s - server \
  --disable=traefik \
  --disable=servicelb \
  --disable=metrics-server \
  --disable-cloud-controller \
  --disable-network-policy \
  --write-kubeconfig-mode=644 \
  --kube-apiserver-arg=watch-cache=false
```

> [!NOTE]
> `INSTALL_K3S_VERSION` pins the same k3s release the current node runs. Omitting it installs the latest stable release instead, which is also acceptable, but then the version will drift from what is recorded here.

> [!IMPORTANT]
> The running node was not built this way. It was installed with `--disable=local-storage`, followed by the upstream Rancher local-path-provisioner v0.0.36 installed by hand into the `local-path-storage` namespace, with its StorageClass patched to default; that is what [Operations](Operations) records, because it is what is actually running. This page describes the simpler path for the next node. The two are functionally equivalent: k3s's bundled provisioner is the same Rancher local-path-provisioner, just already enabled and already default.

> [!WARNING]
> A missing or non-default storage provisioner leaves `rampme-backend-data` `Pending` forever and the backend never starts. That failure mode is covered under "Verify healthy" below.

### 2. Set up kubeconfig

`--write-kubeconfig-mode=644` makes `/etc/rancher/k3s/k3s.yaml` world readable, so it can be copied without `sudo`:

```sh
mkdir -p ~/.kube
cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
kubectl get nodes
```

### 3. Load the `sops-age` secret

Both `infra-controllers` and `apps` need this secret to decrypt anything in the repository, so it has to exist before those Kustomizations reconcile. Create the namespace and the secret from the age private key file (the key inside the secret must be named `age.agekey`, not the source file's name):

```sh
kubectl create namespace flux-system
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=/path/to/age-private-key.txt
```

### 4. Bootstrap Flux with the personal access token

`flux bootstrap github` only knows how to authenticate its own git operations with a personal access token, `GITHUB_TOKEN`, or SSH; it has no flag for a GitHub App at bootstrap time. The GitHub App is attached afterward, in step 5. This repository uses six Flux components, the two image automation ones are not part of the default set, so `--components-extra` is required:

```sh
export GITHUB_TOKEN=<personal access token>
flux bootstrap github \
  --owner=rangelovkiril \
  --repository=fleet \
  --branch=main \
  --path=clusters/hetzner \
  --personal \
  --components-extra=image-reflector-controller,image-automation-controller
```

`--personal` is required because the repository sits under a personal account rather than an organization. This installs the Flux controllers, and applies (or re-applies) `clusters/hetzner/flux-system/gotk-components.yaml` and `gotk-sync.yaml` from the repository.

### 5. Attach the GitHub App

If the App from a previous bootstrap still exists, reuse it: open its settings page under the account's Developer settings, GitHub Apps, and note the **App ID** shown near the top. If its private key was only ever stored on the lost node, generate a new one from the same page; old keys can be revoked once the new one is confirmed working. If no App exists yet, create one first, with Contents permission set to Read and write, and install it on the `fleet` repository.

The **installation ID** is found after the App is installed: under the account's Installed GitHub Apps settings, opening "Configure" on the app shows a URL ending in a numeric id; that number is the installation ID.

Create the secret from those two values and the private key file:

```sh
flux create secret githubapp flux-system-github-app \
  --namespace=flux-system \
  --app-id=<APP_ID> \
  --app-installation-id=<INSTALLATION_ID> \
  --app-private-key=./private-key.pem
```

`clusters/hetzner/flux-system/gotk-sync.yaml` in the repository already declares `provider: github` and `secretRef.name: flux-system-github-app` on the `GitRepository`, reflecting the finished state from the original bootstrap. Confirm the file on disk still matches that; if step 4 regenerated it back to token-based auth, edit it to restore those two fields, then commit and push with the still-valid PAT:

```sh
git add clusters/hetzner/flux-system/gotk-sync.yaml
git commit -m "chore(flux): restore GitHub App auth after rebootstrap"
git push
```

Confirm the GitRepository reconciles successfully with the new credential before doing anything else:

```sh
flux reconcile source git flux-system
flux get sources git flux-system
```

Once that shows `Ready: True`, revoke the personal access token from GitHub settings. It is not needed again until the next bootstrap.

### 6. Watch the chain reconcile

The rest comes up on its own, in order, each stage waiting on the previous:

```sh
flux get kustomizations --watch
```

`flux-system` should go ready first, then `infra-controllers` (Envoy Gateway, cloudflared), then `infra-configs` (Gateway, GatewayClass, EnvoyProxy), then `apps` (the `rampme` namespace, backend, image automation). Each has a 5 minute timeout; a stage that has not gone ready well before that is worth inspecting rather than waiting out.

### 7. Verify the request path end to end

```sh
kubectl -n rampme get pods,pvc
kubectl -n cloudflared get pods
kubectl -n envoy-gateway-system get pods,gateway
curl -sS https://api.rampme.site/health
```

A healthy result is the backend pod `Running` and ready, the `rampme-backend-data` PVC `Bound`, the cloudflared pod `Running` with a registered connection in its logs, and the `curl` returning a successful response from the backend's `/health` endpoint through the whole chain.

### 8. Restore backend data

This is the step with the least good news, see the callout under "What survives a lost node" above: there is no backup mechanism, so the honest default outcome of bootstrapping onto a fresh node is an empty ramp database. What follows only applies if a copy of the database file exists from before the loss, for example a manual copy taken earlier, or a Hetzner snapshot if one turns out to exist.

The `local-path` StorageClass backs each PersistentVolume with a plain directory on the node itself. To copy a database file back in, first find that directory for the current PVC, then scale the backend to zero so nothing else is writing to it:

```sh
kubectl -n rampme scale deployment rampme-backend --replicas=0
kubectl -n rampme get pvc rampme-backend-data -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl get pv <pv-name-from-above> -o jsonpath='{.spec.hostPath.path}{"\n"}'
```

With the backend scaled down, either copy the file directly into that path on the node, or run a temporary pod mounting the same PVC and use `kubectl cp` into it:

```sh
kubectl -n rampme run restore-shell --rm -it --restart=Never --image=busybox \
  --overrides='{"spec":{"containers":[{"name":"restore-shell","image":"busybox","command":["sleep","3600"],"volumeMounts":[{"name":"data","mountPath":"/app/data"}]}],"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"rampme-backend-data"}}]}}' \
  -- sh
# in another shell:
kubectl -n rampme cp ./ramp.db rampme/restore-shell:/app/data/<database file>
```

Delete the temporary pod, then scale the backend back up:

```sh
kubectl -n rampme scale deployment rampme-backend --replicas=1
```

> [!NOTE]
> The exact database file name under `/app/data` is not recorded on this page; check what the source copy is named, or inspect a running backend pod's volume before deleting it, before writing this procedure down further.

## Verify healthy

A fully bootstrapped cluster shows every Kustomization ready at the current `main` revision, and every controller pod running:

```sh
flux get kustomizations -A
flux get sources git flux-system
kubectl get pods -A
```

`flux get kustomizations -A` should show `flux-system`, `infra-controllers`, `infra-configs`, and `apps` all `True` under Ready, with the same revision hash for all four once a moment has passed for the chain to catch up. `kubectl get pods -A` should show the six Flux controllers in `flux-system`, the Envoy Gateway pods and `eg-envoy` service in `envoy-gateway-system`, `cloudflared` in `cloudflared`, and `rampme-backend` in `rampme`, all `Running`.

> [!WARNING]
> The most common failure mode is `rampme-backend-data` stuck `Pending`:
> ```sh
> kubectl -n rampme get pvc
> kubectl get storageclass
> kubectl -n kube-system get pods -l app=local-path-provisioner
> ```
> This means no StorageClass is marked default, most likely because step 1 ran with `--disable=local-storage` by mistake, or because the `local-path-provisioner` pod in `kube-system` is not running. Fixing the StorageClass and then deleting the pending pod so the Deployment controller retries scheduling is the fix; no other part of the chain is affected by this on its own.

## Narrower failure cases

Not every incident calls for a full bootstrap from scratch. These are the smaller cases, roughly in the order they are worth checking.

**Flux stops reconciling.** Check the controllers are actually running and the GitRepository is authenticated:

```sh
kubectl -n flux-system get pods
flux get sources git flux-system
```

If the GitRepository is not `Ready`, the most likely cause is the GitHub App: its installation may have been removed, its permissions changed, or its private key rotated without updating the `flux-system-github-app` secret. Recreate the secret as in step 5 above with a fresh private key if needed.

**A Kustomization is stuck.** Find which one and read its conditions:

```sh
flux get kustomizations -A
flux describe kustomization <name> -n flux-system
```

The common causes are a manifest that fails to apply, an unmet `dependsOn` on an earlier stage, or a decryption failure because `sops-age` is missing or holds the wrong key. Forcing an immediate retry rather than waiting for the next interval:

```sh
flux reconcile kustomization <name> --with-source
```

**The backend will not start.** `kubectl -n rampme get pods` shows the failure mode. `Pending` almost always means the PVC is not `Bound`, see the storage check above. `CrashLoopBackOff` is worth checking against the logs and against whether `apps/rampme/backend/secret.yaml` still holds the `REPLACE_ME` placeholders instead of real MQTT credentials:

```sh
kubectl -n rampme logs deploy/rampme-backend
```

**The tunnel is down.** Check the cloudflared pod first, then the Cloudflare side:

```sh
kubectl -n cloudflared get pods
kubectl -n cloudflared logs deploy/cloudflared
```

Authentication errors in those logs point at the `cloudflared-token` secret being stale. If the tunnel token was rotated on the Cloudflare side, for example after a `tofu apply` that replaced rather than updated the tunnel (see the warning in `tofu/README.md` about that exact danger), the new token has to be re-encrypted into `infrastructure/controllers/cloudflared/token-secret.yaml` with `sops` and committed. If cloudflared itself looks healthy but requests still fail, the problem is more likely on the Envoy Gateway side:

```sh
kubectl -n envoy-gateway-system get gateway,httproute -A
```

## Related documentation

[Operations](Operations) covers the parts of the setup that were done by hand and never written down elsewhere; this page exists so that bootstrapping the cluster, whether for the first time or after a loss, does not depend entirely on the maintainer's memory of the steps above.
