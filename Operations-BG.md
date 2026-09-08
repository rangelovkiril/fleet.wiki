# Операции

[English](Operations) · **Български**

Това е runbook-ът за клъстъра. Той залавя нещата, които бяха направени на ръка и никога не бяха записани, за да не зависи възстановяването или разширяването на средата от паметта на един човек. За общата топология и веригата на реконсилиране виж [Начало](Home-BG).

> [!IMPORTANT]
> Клъстърът в момента се поддържа от един човек и някои от стъпките по-долу приемат това. Там, където дадена стъпка днес е възпроизводима само от поддържащия (SOPS ключът, ръчната настройка на клъстъра), това е отбелязано, а не скрито.

## Клъстърът

Клъстърът е единичен k3s node на Hetzner VPS, вдигнат на ръка. Всяка default добавка е изключена, включително вграденият storage provisioner. Сървърът работи със следните флагове, прочетени от `ExecStart` в `/etc/systemd/system/k3s.service` на машината, който е авторитетният запис как е инсталиран:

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

Няма `/etc/rancher/k3s/config.yaml`, така че тези флагове са цялата конфигурация. Traefik и вграденият ServiceLB са изключени, защото ingress-ът е Envoy Gateway зад Cloudflare Tunnel и нищо няма нужда от LoadBalancer адрес. `--disable-network-policy` и `--kube-apiserver-arg=watch-cache=false` разменят изолация и памет на API сървъра срещу свободен ресурс на малката машина.

> [!NOTE]
> `--write-kubeconfig-mode=644` е това, което прави `/etc/rancher/k3s/k3s.yaml` четим без `sudo`, за да може да се копира в `~/.kube/config` и `kubectl` да се ползва като обикновен потребител. Всеки с shell акаунт на машината обаче може да прочете admin credential-ите на клъстъра, което е приемливо тук, защото поддържащият е единственият потребител.

Хранилището се осигурява от upstream local-path-provisioner на Rancher, който работи в namespace-а `local-path-storage` и предоставя default StorageClass-а `local-path`. Той стои под SQLite обема на backend-а.

> [!WARNING]
> Този provisioner е инсталиран на ръка след bootstrap и не е деклариран никъде в това хранилище. `--disable=local-storage` означава, че k3s също няма да го осигури. Пресъздаване на node, което пропусне тази стъпка, оставя `rampme-backend-data` завинаги Pending и backend-ът никога не тръгва. [Bootstrap](Bootstrap-BG) описва по-простата вградена алтернатива за следващия node, вместо тази ръчна стъпка; преместването на тази стъпка в `infrastructure/controllers/`, за да я поеме Flux, е отворена работа.

## Flux и достъп до хранилището

Flux реконсилира от това хранилище. Входната Kustomization е `flux-system`, сочеща към `clusters/hetzner`; веригата оттам е описана в [Начало](Home-BG).

Flux се автентикира към GitHub чрез GitHub App, съхранен в клъстъра като тайната `flux-system-github-app` и рефериран от `flux-system` GitRepository с `provider: github`. App-ът има Read и Write върху съдържанието на хранилището, като Write е необходим, защото image automation-ът комитва обновените тагове обратно в `main`.

> [!NOTE]
> Първоначалният bootstrap използваше personal access token, после мина към GitHub App за трайни, автоматично ротирани credential-и. Тази последователност не е предпочитание: `flux bootstrap github` се автентикира само с token, така че App-ът се закача след това. [Bootstrap](Bootstrap-BG) съдържа пълната процедура и точните команди.

## Тайни и SOPS

Тайните са криптирани в хранилището със SOPS чрез age ключ. Правилото в `.sops.yaml` криптира полетата `data` и `stringData` на всеки YAML с age получателя `age1aa4n35h4ptkqpvtre9ees6z82wsevxpr28ctu4dmzszqy9d6kd3sf4mtlr`. В клъстъра тайната `sops-age` държи съответния частен ключ, а Kustomization-ите `infra-controllers` и `apps` я реферират за декриптиране.

> [!WARNING]
> Частният age ключ съществува само на машината на поддържащия. Няма копие другаде. Ако тази машина се загуби, нищо вече криптирано за този получател не може да се декриптира, а rebootstrap би изисквал нов ключ и повторно криптиране на всяка тайна. Това е известна единична точка на отказ, приета засега, защото само поддържащият пипа инфраструктурата.

За да се редактира криптирана тайна, тя се декриптира локално с age ключа, променя се чистият текст и се криптира отново преди commit. Никога не се комитва тайна с чист текст в `data` или `stringData`.

> [!CAUTION]
> `apps/rampme/backend/secret.yaml` в момента съдържа `REPLACE_ME_...` placeholder-и в чист `stringData`, вместо криптирани стойности. Всякакви реални MQTT credential-и трябва да се попълнят и криптират със SOPS преди commit. Тук е лесно да се комитне жива тайна по погрешка, затова всеки diff към този файл се проверява.

## Cloudflare

Всичко публично терминира на Cloudflare. Account id-то е `128bba3db2913a3022728e0278795ac6`.

**Тунелът** се казва `rampme-backend`, id `46f92e59-a6c8-44c5-9ec3-a7a058a815ce`. Има два ingress route-а, и двата сочещи към същия `eg-envoy` service, тъй като действителното разделяне го прави hostname съвпадението на `HTTPRoute`-овете в Envoy Gateway: `api.rampme.site` и `api-stage.rampme.site`, всеки като published application, сочещ към `http://eg-envoy.envoy-gateway-system.svc.cluster.local:80`. И двете съответствия са декларирани в OpenTofu, в `tofu/` в хранилището, описано по-долу, вместо да съществуват само като състояние в dashboard-а. Вътрешната за клъстъра страна е cloudflared Deployment-ът, който се автентикира с тайната `cloudflared-token`.

**Frontend-ът** е Cloudflare Pages проект на име `rampme`, с `rampme.site` закачен като custom domain. Той се деплойва от frontend CI-я в хранилището на приложението, не от клъстъра.

**WAF-ът** е замислената първа линия за ограничаване на злоупотребите, описана в [модела на заплахите](https://github.com/rangelovkiril/rampme-software/wiki/Threat-Model-BG). Rate limiting по IP на create/cancel route-овете за резервация на рампа е live (`tofu/waf.tf`, issue #1): 5 заявки на 10 секунди, комбинирано между `POST /ramp/reserve` и `DELETE /ramp/reserve/:id`, едно правило и един 10s прозорец, защото това позволява тарифният план на този акаунт (не оригинално проектираните 20/60s — нито лимитът от едно правило на фаза, нито 10s-само прозорецът, нито изискването `mitigation_timeout` да съвпада с периода, са документирани никъде проверимо предварително; и трите излязоха наяве само чрез неуспешни apply опити). Потвърдено на живо: скриптиран burst срещу production получи точно очакваното разделение 200×5, после 429×N.

**Bot Fight Mode** също е live, пуснат ръчно през dashboard-а (Security Settings → Bot traffic → Bot fight mode), не tofu-managed: `cloudflare_bot_management`/`fight_mode` постоянно гърмеше с `403`/код 10000 дори с верния token scope, което се чете като API entitlement gate на Free плана, не permission проблем (собствените setup docs на Cloudflare описват само dashboard пътя, никога API call). Zone-wide, без per-route scoping на този план — Super Bot Fight Mode (Pro) е отбелязан като отложен upgrade в issue #17. Потвърдено на живо: гол `curl` заявка и нормален reservation create/cancel минаха незасегнати; няма доказателство в никоя посока дали реално разубеждава скриптиран abuser, тъй като trigger условията на Bot Fight Mode са opaque детайл на Cloudflare.

> [!NOTE]
> За локални Cloudflare операции `bunx wrangler login` автентикира CLI-я срещу този акаунт. API token-ът и account id-то, използвани от CI, се намират в GitHub Actions secrets, не в това wiki.

### Cloudflare акаунтът като код

Cloudflare страната на request path-а е декларирана в OpenTofu, в хранилището `fleet` под `tofu/`: тунелът `rampme-backend` и неговият ingress config, DNS записът `api.rampme.site`, Pages проектът `rampme` заедно с custom domain-а `rampme.site`, и (по issue #1) `cloudflare_ruleset` в `waf.tf`, ограничаващ по IP create/cancel route-овете за резервация на рампа върху `api.rampme.site` и `api-stage.rampme.site`. Тунелът, DNS записът и Pages проектът са осиновени чрез import, а не пресъздадени, така че нищо в живия акаунт не се е променило, когато са минали под управление.

`tofu/` стои извън всички пътища, които Flux реконсилира, така че нищо там не се прилага от клъстъра. Промените се планират и прилагат на ръка от вътре в `tofu/`, след експортиране на `CLOUDFLARE_API_TOKEN` и `TF_ENCRYPTION`, както е описано в `tofu/README.md`. Файлът със state-а се комитва в хранилището, криптиран с вграденото в OpenTofu криптиране на state.

Passphrase-ът, който декриптира state-а, сам е криптиран със SOPS за същия age recipient като всяка друга тайна тук, във файла `tofu/encryption.sops.yaml`, а OpenTofu се пуска през `sops exec-env`. Така age ключът остава единственият корен на доверието, а добавянето на втори maintainer означава добавяне на age recipient, а не споделяне на парола.

> [!WARNING]
> Това обаче разширява обхвата на щетите при загуба на age ключа. Сега загубата му струва и OpenTofu state-а, не само тайните на клъстъра. Живите Cloudflare ресурси биха оцелели, но повторното им управление би означавало всеки един от тях да се импортира наново.

> [!WARNING]
> Тунелът е опасният ресурс. Ако някой план предложи да замени (replace) `cloudflare_zero_trust_tunnel_cloudflared`, вместо да го обнови на място, не се прилага. Replace ротира tunnel token-а и `api.rampme.site` остава недостъпен, докато тайната `cloudflared-token` не се криптира отново с новия token и не се разгърне.

## Backend runtime

Backend-ът работи като Deployment с една реплика в namespace-а `rampme` със стратегия `Recreate`, така че старият pod се сваля преди новият да стартира. Това е важно, защото монтира `ReadWriteOnce` 1Gi PVC (`rampme-backend-data`), поддържан от local-path, който държи SQLite базата на рампата; два pod-а никога не бива да я държат едновременно. Readiness и liveness probe-овете удрят `/health`. Средата идва от тайната `mqtt-broker-credentials`.

Обновяванията на image-а са автоматични. CI-ят на приложението публикува таг `prod-<timestamp>`, `rampme-backend` ImagePolicy-то избира числово най-високия, а ImageUpdateAutomation-ът го комитва в `deployment.yaml`. Тагът на image-а не се редактира на ръка; маркерът `# {"$imagepolicy": ...}` на този ред се управлява от Flux. Публикуващата страна е описана в [страницата за CI/CD на приложението](https://github.com/rangelovkiril/rampme-software/wiki/CI-CD-BG).

### Данни за достъпност на возилата

`apps/rampme/backend/accessibility-refresh/configmap.yaml` държи датасета за достъпност с рампа, монтиран в production и stage Deployment-ите от `base/deployment.yaml` (един общ `ConfigMap`, без копие per environment). `.github/workflows/refresh-accessibility.yaml` (в този repo, не в `rampme-software`) пуска в понеделник 03:00 UTC, тегли малък dependency-free Node скрипт, публикуван като [gist](https://gist.github.com/rangelovkiril/8288bc4d272915fe86414526242fb276) (той тегли курираната таблица на `rampme-software` през HTTP за join-а, така тя си остава PR-review-ната на едно място), записва резултата като обикновен `ConfigMap` YAML (`echo`/`sed`, не трябва `kubectl` за един JSON blob под един ключ), и го комитва през `stefanzweifel/git-auto-commit-action` — същия commit-and-let-Flux-apply паттърн, който `ImageUpdateAutomation` вече ползва за image таговете, със собствения `GITHUB_TOKEN` на workflow-а, защото е commit в собствения му repo. Без CronJob, без RBAC, без cross-repo credential. Ръчна редакция на файла е безобидна, но безсмислена — следващото седмично пускане го презаписва.

## Staging среда

`backend-stage` е пълен пълноправен partner на продукционния backend, не флаг върху него, изолиран Deployment със собствен PersistentVolumeClaim и ImagePolicy (филтриращо `stage-<timestamp>` тагове, същите, които CI-ят на приложението вече произвеждаше, но никой не консумираше преди това). `apps/rampme/backend/` е Kustomize `base/` (формата, споделена от двете среди) плюс `overlays/production/` и `overlays/stage/`, всяко от които доставя собствено име, image и MQTT връзка.

Вместо продукционния Flespi брокер, `MQTT_URL` на `backend-stage` сочи към `hw-sim`, in-process MQTT брокер плюс скриптируема машина на състояния за хардуер по возило, в същия `rampme` namespace. `hw-sim` няма PersistentVolumeClaim и няма Secret; не държи състояние, което си струва да се пази, и приема неавтентикирани MQTT връзки, тъй като никога не е достъпен извън клъстъра. Неговият Service излага и MQTT порта, и HTTP control API за смяна на активния профил на возило по време на работа. Виж [страницата за ramp MQTT протокола](https://github.com/rangelovkiril/rampme-software/wiki/Ramp-MQTT-Protocol-BG#тестване-без-хардуер) за това какво симулира.

`backend-stage` е достъпен на `api-stage.rampme.site`, свързан по същия начин както продукцията: втори Gateway listener (`rampme-api-stage`), втори HTTPRoute, второ ingress правило на същия Cloudflare тунел, и втори DNS запис, всичко описано по-горе и в [Cloudflare акаунтът като код](#cloudflare-акаунтът-като-код). Тази OpenTofu стъпка е ръчна, както и продукционната; нищо от нея не се прилага от Flux.

## Втори проект в клъстъра

Клъстърът е замислен да поеме втори проект редом с RampMe, поради което съществува празен placeholder `apps/lms/`. Дали ще се появи зависи от наличността на поддържащия. Той няма връзка с RampMe и може да се игнорира при работа по RampMe.

## Възстановяване при бедствие

Пълната процедура, от чиста машина до реконсилиращ клъстър, който обслужва трафик, е на страницата [Bootstrap](Bootstrap-BG), заедно с по-тесните случаи, в които е отказала само една част.

> [!WARNING]
> Bootstrap-ването връща клъстъра, но не и данните. Няма никакъв backup на обема `rampme-backend-data`, който държи SQLite базата на рампите: нито CronJob, нито нещо в хранилището, нито потвърждение, че Hetzner snapshot-ите са включени. Пресъздаване на чиста машина започва с празна база. Осигуряването на реален backup е недовършена работа.

> [!CAUTION]
> Bootstrap-ването зависи изцяло и от age частния ключ, който съществува само на машината на поддържащия. Без него нищо криптирано в хранилището не може да се декриптира и всяка тайна трябва да се пресъздаде от първоизточника ѝ. Това се проследява като issue #2 и е най-слабото звено в цялата процедура.
