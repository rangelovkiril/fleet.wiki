# fleet

[English](Home) · **Български**

`fleet` е Flux GitOps хранилището за k3s клъстъра, който върти backend-а на RampMe. Всичко, което клъстърът трябва да съдържа, е декларирано тук; Flux привежда живото състояние към състоянието в хранилището. Нищо в клъстъра не се конфигурира на ръка след bootstrap, с изричните изключения, описани в [Операции](Operations-BG).

> [!NOTE]
> Това wiki съдържа документацията за клъстъра и инфраструктурата. Кодът на приложението, неговата архитектура, моделът на заплахите и контрактът с хардуера на рампата се намират в [rampme-software wiki](https://github.com/rangelovkiril/rampme-software/wiki).

Конвенциите на ниво хранилище, структурата на директориите и правилата за contributor-и се намират в [`AGENTS.md`](https://github.com/rangelovkiril/fleet/blob/main/AGENTS.md) в самото хранилище; това wiki остава фокусирано върху инфраструктурата.

## Какво работи в клъстъра

Клъстърът съдържа четири релевантни namespace-а. `flux-system` върти самия Flux. `envoy-gateway-system` върти Envoy Gateway, ingress слоя. `cloudflared` върти тунел демона, който свързва клъстъра с Cloudflare. `rampme` върти три workload-а: продукционния backend Deployment със своя SQLite обем, изолиран `backend-stage` Deployment със собствен обем, и `hw-sim`, in-process MQTT брокер плюс хардуерен симулатор, към който `backend-stage` сочи вместо продукционния брокер.

Frontend-ът изобщо не е в клъстъра. Той е статичен сайт на Cloudflare Pages, така че клъстърът обслужва единствено API-то.

## Верига на реконсилиране

Flux реконсилира от `clusters/hetzner`. Входната `flux-system` Kustomization вдига останалото по ред, като всяка изчаква предишната:

```
flux-system            (clusters/hetzner)
  -> infra-controllers (Envoy Gateway HelmRelease, cloudflared)
  -> infra-configs     (Gateway, GatewayClass, EnvoyProxy)
  -> apps              (rampme namespace, backend, image automation)
```

Стъпките `infra-controllers` и `apps` декриптират SOPS-криптираните тайни с вътрешния за клъстъра `sops-age` ключ.

## Път на заявката

```
браузър
  -> Cloudflare edge (TLS терминация, WAF)
  -> Cloudflare Tunnel "rampme-backend"
  -> cloudflared pod (cloudflared namespace)
  -> Envoy Gateway service eg-envoy (envoy-gateway-system, ClusterIP :80)
  -> HTTPRoute rampme-backend
  -> rampme-backend service :3000
```

TLS терминира на Cloudflare edge-а, поради което Gateway listener-ът е обикновен HTTP на порт 80 и в клъстъра няма cert-manager. WAF-ът така или иначе трябва да инспектира заявките в чист вид, така че терминиране на TLS зад него би било излишно. Пълната обосновка на security позицията е в [модела на заплахите на rampme-software](https://github.com/rangelovkiril/rampme-software/wiki/Threat-Model-BG).

> [!IMPORTANT]
> Ingress hostname съответствието на тунела не се намира в Kubernetes манифестите. Четенето само на YAML-а няма да разкрие, че `api.rampme.site` рутира към `eg-envoy`. Това съответствие е декларирано в OpenTofu, в `tofu/` в хранилището, и се прилага на ръка, не от Flux. Страницата [Операции](Operations-BG) записва идентификаторите на тунела и акаунта.

## Страници

- [Операции](Operations-BG): runbook-ът за bootstrap на клъстъра, Flux, тайните, Cloudflare, backend runtime и възстановяване
