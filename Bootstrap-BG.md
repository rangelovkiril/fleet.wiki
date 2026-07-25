# Bootstrap

[English](Bootstrap) · **Български**

Тази страница е bootstrap процедурата за клъстъра: как се минава от чист Hetzner node до реконсилиращ клъстър, който обслужва `api.rampme.site`, плюс по-тесните случаи на провал, по-малки от пълно пресъздаване. Възстановяването на изгубен node следва същата процедура, защото няма специфично за node-а състояние за връщане отвъд това, което покрива "Какво преживява загубен node" по-долу. За стационарната топология и веригата на реконсилиране виж [Начало](Home-BG); за частите от средата, направени на ръка, виж [Операции](Operations-BG).

> [!IMPORTANT]
> Тази процедура още не е изпробвана докрай, нито като начален bootstrap, нито като пресъздаване след загуба. Съставена е от текущото състояние на хранилището, `k3s.service` на живата машина и документацията на Flux и GitHub, проверени към момента на писане. Приемай я като най-добрия наличен запис, не като репетиран runbook.

## Какво преживява загубен node и какво не

Хранилището `fleet`, GitHub App-ът на Flux и Cloudflare Tunnel-ът съществуват извън node-а и преживяват загубата му. Тунелът конкретно не се нуждае от пресъздаване: деклариран е в OpenTofu под `tofu/` и продължава да работи срещу edge-а на Cloudflare независимо кой клъстър стои зад него. Това, от което чист node се нуждае от тунела, е само тайната `cloudflared-token`, която е SOPS-криптирана в хранилището в `infrastructure/controllers/cloudflared/token-secret.yaml` и се връща автоматично, щом клъстърът отново може да декриптира SOPS тайни.

Две неща не преживяват загубен node, защото са съществували единствено на него:

> [!CAUTION]
> Частният age ключ на SOPS няма backup; съществува само на машината на поддържащия (проследено като [issue #2](https://github.com/rangelovkiril/fleet/issues/2)). Ако тази машина, не само node-ът на клъстъра, се загуби, нищо вече криптирано в хранилището за този получател не може да бъде декриптирано отново. Възстановяването в такъв случай означава генериране на нова age ключова двойка, добавянето ѝ като получател в `.sops.yaml` и пресъздаване на всяка тайна от нейния оригинален източник: нов Cloudflare tunnel token и реални MQTT credential-и на мястото на `REPLACE_ME` placeholder-ите в `apps/rampme/backend/secret.yaml`. Останалата част от тази страница приема, че съществуващият age ключ е наличен.

> [!WARNING]
> SQLite базата на рампата няма backup механизъм от никакъв вид: няма CronJob, няма нищо декларирано в това хранилище, и дали Hetzner пази VPS или volume snapshot-и за този node никога не е проверявано (**TODO**: провери Hetzner акаунта за съществуващи snapshot-и или график за snapshot-и на този VPS). Ако node-ът се загуби без отделно копие на файла с базата, базата на рампата се губи заедно с него. Изграждането на истински backup е отворена работа; виж "Възстановяване на данните на backend-а" по-долу за това, което може да се направи днес.

## Предпоставки

Преди началото трябва да съществуват или да бъдат набавени следните неща:

- **Частният age ключ на SOPS**, от машината на поддържащия, в обичайния формат на key файл `age1...`.
- **GitHub App за Flux**, с права за Contents, зададени на Read and write (write е необходим, защото image automation-ът комитва тагове обратно в `main`). Ако App-ът от предишен bootstrap все още съществува, може да се използва такъв, какъвто е; ако не, стъпка 5 по-долу покрива създаването на нов. И в двата случая са нужни само App ID-то и installation ID-то му, никога записани в хранилището.
- **GitHub personal access token (PAT)**, ограничен до хранилището `fleet`, използван само временно за пускането на `flux bootstrap` и отменен веднага след като GitHub App-ът поеме.
- **Чист Hetzner VPS** (или еквивалент), с root или sudo достъп и изходящ интернет достъп. Не е нужно отваряне на входящ firewall или промяна на DNS: Cloudflare Tunnel-ът звъни навън от node-а, а DNS записът за `api.rampme.site` в `tofu/dns.tf` вече сочи към тунела по неговото id, не към адрес на node.

## Bootstrap процедура

### 1. Инсталиране на k3s

Node-ът се инсталира с upstream install скрипта. Traefik и вграденият ServiceLB са изключени, защото ingress-ът е Envoy Gateway зад тунела и нищо няма нужда от LoadBalancer адрес; metrics сървърът е изключен, защото никой не го чете. `--disable-cloud-controller` премахва контролер без Hetzner интеграция, която да управлява. `--disable-network-policy` и `--kube-apiserver-arg=watch-cache=false` разменят изолация и памет на API сървъра срещу свободен ресурс на малката машина. `--write-kubeconfig-mode=644` е обяснен в следващата стъпка. Вграденият local-path storage provisioner остава включен: k3s го доставя работещ в `kube-system`, с `local-path` вече като default StorageClass, което е точно това, от което `apps/rampme/backend/pvc.yaml` се нуждае, тъй като не декларира `storageClassName`.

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
> `INSTALL_K3S_VERSION` фиксира същото k3s издание, което текущият node върти. Пропускането му инсталира последното стабилно издание, което също е приемливо, но тогава версията ще се разминае с записаната тук.

> [!IMPORTANT]
> Живият node не е построен по този начин. Той е инсталиран с `--disable=local-storage`, последвано от ръчно инсталиране на upstream local-path-provisioner-а на Rancher v0.0.36 в namespace-а `local-path-storage`, с неговия StorageClass, патчнат на default; точно това записват [Операции](Operations-BG), защото това реално работи. Тази страница описва по-простия път за следващия node. Двата подхода са функционално еквивалентни: вграденият provisioner на k3s е същият Rancher local-path-provisioner, само че вече включен и вече default.

> [!WARNING]
> Липсващ или не-default storage provisioner оставя `rampme-backend-data` завинаги `Pending` и backend-ът никога не тръгва. Този failure mode е покрит под "Проверка на здравето" по-долу.

### 2. Настройка на kubeconfig

`--write-kubeconfig-mode=644` прави `/etc/rancher/k3s/k3s.yaml` четим за всички, така че може да се копира без `sudo`:

```sh
mkdir -p ~/.kube
cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
kubectl get nodes
```

### 3. Зареждане на тайната `sops-age`

И `infra-controllers`, и `apps` се нуждаят от тази тайна, за да декриптират каквото и да е в хранилището, така че тя трябва да съществува преди тези Kustomization-и да реконсилират. Създай namespace-а и тайната от файла с частния age ключ (ключът в тайната трябва да се казва `age.agekey`, не както се казва изходният файл):

```sh
kubectl create namespace flux-system
kubectl create secret generic sops-age \
  --namespace=flux-system \
  --from-file=age.agekey=/path/to/age-private-key.txt
```

### 4. Bootstrap на Flux с personal access token

`flux bootstrap github` знае да автентикира собствените си git операции само с personal access token, `GITHUB_TOKEN` или SSH; няма флаг за GitHub App по време на bootstrap. GitHub App-ът се закача след това, в стъпка 5. Това хранилище използва шест Flux компонента, двата за image automation не са част от набора по подразбиране, така че `--components-extra` е задължителен:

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

`--personal` е необходим, защото хранилището седи под личен акаунт, не под организация. Това инсталира Flux контролерите и прилага (или прилага отново) `clusters/hetzner/flux-system/gotk-components.yaml` и `gotk-sync.yaml` от хранилището.

### 5. Закачане на GitHub App-а

Ако App-ът от предишен bootstrap все още съществува, използвай го отново: отвори страницата му с настройки под Developer settings на акаунта, GitHub Apps, и отбележи **App ID**-то, показано близо до върха. Ако частният му ключ е бил съхраняван само на загубения node, генерирай нов от същата страница; старите ключове могат да се отменят, след като новият е потвърден да работи. Ако все още не съществува App, създай го първо, с права за Contents, зададени на Read and write, и го инсталирай върху хранилището `fleet`.

**Installation ID**-то се намира, след като App-ът е инсталиран: под Installed GitHub Apps настройките на акаунта, отварянето на "Configure" върху App-а показва URL, завършващ с числов id; това число е installation ID-то.

Създай тайната от тези две стойности и файла с частния ключ:

```sh
flux create secret githubapp flux-system-github-app \
  --namespace=flux-system \
  --app-id=<APP_ID> \
  --app-installation-id=<INSTALLATION_ID> \
  --app-private-key=./private-key.pem
```

`clusters/hetzner/flux-system/gotk-sync.yaml` в хранилището вече декларира `provider: github` и `secretRef.name: flux-system-github-app` върху `GitRepository`-то, отразявайки завършеното състояние от оригиналния bootstrap. Провери дали файлът на диска все още съвпада с това; ако стъпка 4 го е регенерирала обратно към автентикация с token, редактирай го, за да възстановиш тези две полета, после комитни и push-ни с все още валидния PAT:

```sh
git add clusters/hetzner/flux-system/gotk-sync.yaml
git commit -m "chore(flux): restore GitHub App auth after rebootstrap"
git push
```

Потвърди, че GitRepository-то реконсилира успешно с новия credential, преди да правиш каквото и да е друго:

```sh
flux reconcile source git flux-system
flux get sources git flux-system
```

Щом това покаже `Ready: True`, отмени personal access token-а от настройките на GitHub. Не е нужен отново до следващия bootstrap.

### 6. Наблюдение на веригата, докато реконсилира

Останалото се вдига само, по ред, всяка стъпка изчаквайки предишната:

```sh
flux get kustomizations --watch
```

`flux-system` трябва да стане ready първо, после `infra-controllers` (Envoy Gateway, cloudflared), после `infra-configs` (Gateway, GatewayClass, EnvoyProxy), после `apps` (namespace-а `rampme`, backend-ът, image automation-ът). Всяка има timeout от 5 минути; стъпка, която не е станала ready доста преди това, си заслужава проверка, вместо да се изчаква докрай.

### 7. Проверка на пътя на заявката докрай

```sh
kubectl -n rampme get pods,pvc
kubectl -n cloudflared get pods
kubectl -n envoy-gateway-system get pods,gateway
curl -sS https://api.rampme.site/health
```

Здравословен резултат е backend pod-ът `Running` и ready, PVC-то `rampme-backend-data` `Bound`, cloudflared pod-ът `Running` с регистрирана връзка в логовете си, и `curl`-ът, връщащ успешен отговор от `/health` ендпойнта на backend-а през цялата верига.

### 8. Възстановяване на данните на backend-а

Това е стъпката с най-малко добри новини, виж callout-а под "Какво преживява загубен node" по-горе: няма backup механизъм, така че честният резултат по подразбиране от bootstrap върху чист node е празна база на рампата. Следващото важи само ако съществува копие на файла с базата отпреди загубата, например ръчно копие, взето по-рано, или Hetzner snapshot, ако такъв изобщо се окаже, че съществува.

StorageClass-ът `local-path` подпира всеки PersistentVolume с обикновена директория на самия node. За да се копира файл с база обратно, първо намери тази директория за текущото PVC, после свали backend-а на нула, за да не пише нищо друго в него:

```sh
kubectl -n rampme scale deployment rampme-backend --replicas=0
kubectl -n rampme get pvc rampme-backend-data -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl get pv <pv-name-from-above> -o jsonpath='{.spec.hostPath.path}{"\n"}'
```

Със свален backend, или копирай файла директно в този път на node-а, или пусни временен pod, монтиращ същото PVC, и използвай `kubectl cp` в него:

```sh
kubectl -n rampme run restore-shell --rm -it --restart=Never --image=busybox \
  --overrides='{"spec":{"containers":[{"name":"restore-shell","image":"busybox","command":["sleep","3600"],"volumeMounts":[{"name":"data","mountPath":"/app/data"}]}],"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"rampme-backend-data"}}]}}' \
  -- sh
# в друг shell:
kubectl -n rampme cp ./ramp.db rampme/restore-shell:/app/data/<database file>
```

Изтрий временния pod, после вдигни backend-а обратно:

```sh
kubectl -n rampme scale deployment rampme-backend --replicas=1
```

> [!NOTE]
> Точното име на файла с базата под `/app/data` не е записано на тази страница; провери как се казва изходното копие, или огледай volume-а на работещ backend pod, преди да го изтриеш, преди тази процедура да се доразпише още.

## Проверка на здравето

Напълно bootstrap-нат клъстър показва всяка Kustomization ready на текущата ревизия на `main`, и всеки контролерен pod работещ:

```sh
flux get kustomizations -A
flux get sources git flux-system
kubectl get pods -A
```

`flux get kustomizations -A` трябва да покаже `flux-system`, `infra-controllers`, `infra-configs` и `apps`, всичките `True` под Ready, със същия revision hash за четирите, щом мине момент веригата да навакса. `kubectl get pods -A` трябва да покаже шестте Flux контролера в `flux-system`, pod-овете на Envoy Gateway и `eg-envoy` service-а в `envoy-gateway-system`, `cloudflared` в `cloudflared` и `rampme-backend` в `rampme`, всичките `Running`.

> [!WARNING]
> Най-честият failure mode е `rampme-backend-data`, заседнало `Pending`:
> ```sh
> kubectl -n rampme get pvc
> kubectl get storageclass
> kubectl -n kube-system get pods -l app=local-path-provisioner
> ```
> Това означава, че никой StorageClass не е маркиран като default, най-вероятно защото стъпка 1 е пусната с `--disable=local-storage` по погрешка, или защото pod-ът `local-path-provisioner` в `kube-system` не работи. Поправянето на StorageClass-а и после изтриването на висящия pod, за да опита Deployment контролерът отново да го насрочи, е поправката; нищо друго във веригата не е засегнато от това само по себе си.

## По-тесни случаи на провал

Не всеки инцидент изисква пълен bootstrap от нулата. Това са по-малките случаи, приблизително в реда, в който си заслужава да се проверят.

**Flux спира да реконсилира.** Провери дали контролерите наистина работят и дали GitRepository-то е автентикирано:

```sh
kubectl -n flux-system get pods
flux get sources git flux-system
```

Ако GitRepository-то не е `Ready`, най-вероятната причина е GitHub App-ът: инсталацията му може да е премахната, правата му променени, или частният му ключ ротиран, без тайната `flux-system-github-app` да е обновена. Пресъздай тайната както в стъпка 5 по-горе, с нов частен ключ, ако е нужно.

**Kustomization заседва.** Намери коя и прочети условията ѝ:

```sh
flux get kustomizations -A
flux describe kustomization <name> -n flux-system
```

Честите причини са манифест, който не успява да се приложи, невъзвестен `dependsOn` към по-ранна стъпка, или провал в декриптирането, защото `sops-age` липсва или държи грешен ключ. Форсиране на незабавен опит, вместо чакане на следващия interval:

```sh
flux reconcile kustomization <name> --with-source
```

**Backend-ът не тръгва.** `kubectl -n rampme get pods` показва вида на провала. `Pending` почти винаги означава, че PVC-то не е `Bound`, виж проверката на storage-а по-горе. `CrashLoopBackOff` си заслужава проверка спрямо логовете и спрямо това дали `apps/rampme/backend/secret.yaml` все още държи `REPLACE_ME` placeholder-ите, вместо реални MQTT credential-и:

```sh
kubectl -n rampme logs deploy/rampme-backend
```

**Тунелът е недостъпен.** Провери първо cloudflared pod-а, после страната на Cloudflare:

```sh
kubectl -n cloudflared get pods
kubectl -n cloudflared logs deploy/cloudflared
```

Грешки за автентикация в тези логове сочат, че тайната `cloudflared-token` е остаряла. Ако tunnel token-ът е бил ротиран от страната на Cloudflare, например след `tofu apply`, който е заменил, вместо да обнови тунела (виж предупреждението в `tofu/README.md` за точно тази опасност), новият token трябва да се криптира отново в `infrastructure/controllers/cloudflared/token-secret.yaml` със `sops` и да се комитне. Ако cloudflared сам по себе си изглежда здрав, но заявките пак се провалят, проблемът е по-вероятно от страната на Envoy Gateway:

```sh
kubectl -n envoy-gateway-system get gateway,httproute -A
```

## Свързана документация

[Операции](Operations-BG) покрива частите от средата, направени на ръка и никъде другаде незаписани; тази страница съществува, за да не зависи bootstrap-ването на клъстъра, било то за пръв път или след загуба, изцяло от паметта на поддържащия за стъпките по-горе.
