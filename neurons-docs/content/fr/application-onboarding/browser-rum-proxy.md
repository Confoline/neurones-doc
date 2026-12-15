---
title: RUM navigateur par vos propres serveurs (mode proxy)
linkTitle: RUM navigateur — mode proxy
lede: Collecter le RUM navigateur sans aucun appel du navigateur vers une autre adresse. La page ne parle qu'à son propre domaine ; votre serveur web relaie la télémétrie vers votre collecteur OpenTelemetry, qui l'envoie à Neurons avec le jeton d'ingestion, comme vos traces backend.
menus:
  onboarding:
    parent: application-onboarding
    weight: 3
labels:
  principle: Principe
  scenario: Choisir son scénario
  neurons: 1. Déclarer l'application
  collector: 2. Le collecteur
  routes: 3. Routes du serveur web
  test: 4. Tester et changer le script
  troubleshooting: Dépannage
  example: Exemple
---

## Principe {#principle}

Le navigateur n'appelle que le domaine de l'application : aucun appel vers Neurons ni vers une autre adresse. Le serveur web du site relaie les traces et les logs vers le collecteur OpenTelemetry, qui les envoie à Neurons avec le jeton d'ingestion, exactement comme le trafic APM des backends. Utilisez ce mode quand la politique de sécurité d'un site interdit les appels vers des adresses tierces, ou quand l'adresse de Neurons n'est pas joignable depuis les navigateurs de vos utilisateurs.

{{< flow label="Comment la télémétrie navigateur arrive dans Neurons en mode proxy" >}}
app | Navigateur | Charge le script depuis `/neurons-rum/` sur le domaine du site
→ même domaine uniquement
app | Votre serveur web | ingress-nginx, Traefik, nginx, Apache, IIS, Caddy ou Node
→ traces et logs, port 4319
app | Votre collecteur OpenTelemetry | Ajoute l'IP et le navigateur du visiteur, puis le jeton d'ingestion
→ OTLP over HTTPS (JSON)
platform | Ingestion Neurons | Vérifie la clé, le domaine de la page, le statut de l'application et les limites de débit
{{< /flow >}}

Tout passe par le préfixe `/neurons-rum/` sur le domaine du site :

| Chemin appelé par le navigateur | Relayé vers | Contenu |
|---|---|---|
| `/neurons-rum/v1/traces`, `/neurons-rum/v1/logs` | Votre collecteur, port 4319 → Neurons | Vues de page, Web Vitals, appels API, erreurs |
| `/neurons-rum/rum/v1/sdk.js` | Neurons (`<NEURONS_ADDRESS>`) | Le script RUM |
| `/neurons-rum/rum/config/…` | Neurons (`<NEURONS_ADDRESS>`) | Les réglages de l'application |
| `/neurons-rum/rum/replay`, `/neurons-rum/rum/discovery` | Neurons (`<NEURONS_ADDRESS>`) | Replay de session, découverte de champs |
{firstcol="34"}

Neurons garde une donnée seulement si la clé de l'entreprise, le domaine de la page et le statut de l'application (active) correspondent. Les données d'une application inconnue ou d'un domaine non déclaré sont ignorées, même si elles arrivent avec le jeton d'ingestion.

## Choisir son scénario {#scenario}

Deux questions décrivent chaque installation : **où tourne le collecteur**, et **quel serveur web répond au domaine du site**. La première donne l'adresse `<COLLECTOR_TARGET>` vers laquelle le site envoie les traces ; la seconde, le bloc de routes à copier à l'étape 3.

**Où est le collecteur ?**

| Emplacement du collecteur | Récepteur RUM du collecteur | `<COLLECTOR_TARGET>` vu du serveur web | Réseau |
|---|---|---|---|
| Même serveur que le site (service systemd) | `127.0.0.1:4319` | `127.0.0.1:4319` | Rien à ouvrir : le cas le plus simple et le plus sûr |
| Même serveur, site ou proxy dans Docker | `0.0.0.0:4319` | `host.docker.internal:4319` (ou l'IP du pont Docker, souvent `172.17.0.1:4319`) | Port 4319 fermé vers Internet |
| Un autre serveur | `0.0.0.0:4319` | `<COLLECTOR_IP>:4319` | Ouvrir 4319 depuis le serveur du site |
| Dans le même cluster Kubernetes (pod) | `0.0.0.0:4319` + un Service | `<SERVICE>.<NAMESPACE>.svc.cluster.local:4319` | Rien à ouvrir |
| Site dans Kubernetes, collecteur hors du cluster | `0.0.0.0:4319` | Service + EndpointSlice vers `<COLLECTOR_IP>` | Ouvrir 4319 depuis les nœuds |
{firstcol="24"}

**Quel serveur web répond au domaine du site ?**

| Serveur web | Comment le savoir | Bloc de l'étape 3 |
|---|---|---|
| ingress-nginx (Kubernetes) | `kubectl get ingressclass` affiche `nginx` | [Kubernetes + ingress-nginx](#ingress-nginx) |
| Traefik (Kubernetes) | `kubectl get ingressclass` affiche `traefik` | [Kubernetes + Traefik](#traefik) |
| nginx sur un serveur | `nginx -v`, fichiers dans `/etc/nginx/` | [nginx](#nginx) |
| Apache httpd | `httpd -v` ou `apache2 -v` | [Apache](#apache) |
| IIS (Windows) | Gestionnaire IIS, un `web.config` dans le site | [IIS](#iis) |
| Caddy | `caddy version`, un `Caddyfile` | [Caddy](#caddy) |
| Aucun proxy : l'application Node répond seule | Le port 80/443 est ouvert par le processus Node | [Node (Express)](#node) |
{firstcol="26"}

Autre cas (Spring Boot, Django, .NET seul, un CDN devant) : mettez l'un de ces proxys devant, ou demandez la route adaptée à l'équipe plateforme Neurons.

Valeurs à remplacer dans les commandes : `<APP_DOMAIN>` (domaine du site), `<NEURONS_ADDRESS>` (adresse de votre Neurons), `<COLLECTOR_TARGET>` (tableau ci-dessus), `<COMPANY_KEY>` (clé de l'entreprise), `<APP>` (un nom court) et `<NAMESPACE>` (Kubernetes).

## Étape 1 — Déclarer l'application dans Neurons {#neurons}

1. Ouvrez **User experience › RUM › Applications**.
2. Vérifiez que l'application existe, que `<APP_DOMAIN>` est dans ses domaines (avec ou sans `www.`, et le port s'il n'est pas 443) et que son statut est **Active**. Sinon, activez-la ou ajoutez le domaine dans ses **Settings**.
3. Copiez la valeur `data-app-key` du bloc **Your RUM script** : c'est `<COMPANY_KEY>`, la même pour tous les sites de l'entreprise.
{.steps}

Sans cette étape, Neurons ignore les données, même si tout le reste fonctionne.

## Étape 2 — Le collecteur {#collector}

Le collecteur doit être **otelcol-contrib** 0.96 ou plus récent : le processeur `resource/rum`, qui transmet l'IP et le navigateur du visiteur pour la géolocalisation, n'existe pas dans `otelcol` de base. Une fois par collecteur, quel que soit le nombre d'applications.

### Où modifier sa configuration

| Collecteur | Où se modifie sa configuration |
|---|---|
| Sur un serveur, avec l'agent Neurons | Neurons › Settings › Collector config › le collecteur › Edit › YAML. Jamais sur le serveur : l'agent l'écraserait. |
| Sur un serveur, sans agent | `/etc/otelcol-contrib/config.yaml`, puis `systemctl restart otelcol-contrib` |
| Dans Kubernetes (chart Helm `opentelemetry-collector`) | La section `config:` des values Helm, puis `helm upgrade` |
{firstcol="30"}

Pas encore de collecteur : **Neurons › Settings › Collector config › Add collector** installe le collecteur et son agent à partir d'un modèle de configuration — voir [Collecteur OpenTelemetry](../../deployment/otel-collector/).

### Blocs RUM à ajouter

À ajouter à la configuration existante, sans rien retirer. `<RECEIVER>` = la colonne « Récepteur RUM du collecteur » du tableau des scénarios (`127.0.0.1:4319` ou `0.0.0.0:4319`). `<NEURONS_EXPORTER>` = le nom de l'exporteur qui envoie déjà à Neurons (celui qui porte `X-Neurones-Token`).

```yaml
receivers:
  otlp/rum:
    protocols:
      http:
        endpoint: <RECEIVER>
        include_metadata: true
        max_request_body_size: 1048576
processors:
  resource/rum:
    attributes:
      - key: client.address
        action: delete
      - key: client.address
        from_context: metadata.x-forwarded-for
        action: insert
      - key: user_agent.original
        action: delete
      - key: user_agent.original
        from_context: metadata.user-agent
        action: insert
      - key: neurons.edge_attrs
        action: delete
  batch/rum:
    send_batch_size: 512
    timeout: 2s
service:
  pipelines:
    traces/rum:
      receivers: [otlp/rum]
      processors: [memory_limiter, resource/rum, batch/rum]
      exporters: [<NEURONS_EXPORTER>]
    logs/rum:
      receivers: [otlp/rum]
      processors: [memory_limiter, resource/rum, batch/rum]
      exporters: [<NEURONS_EXPORTER>]
```

Sans exporteur vers Neurons, ajoutez celui-ci (Neurons ne lit que du JSON non compressé) :

```yaml
exporters:
  otlphttp/neurones:
    endpoint: https://<NEURONS_ADDRESS>
    encoding: json
    compression: none
    headers:
      X-Neurones-Token: ${env:NEURONES_INGEST_TOKEN}
```

Sans processeur `memory_limiter` dans la configuration, retirez-le des deux pipelines ou ajoutez-le (`check_interval: 1s`, `limit_percentage: 75`, `spike_limit_percentage: 20`).

### Selon l'emplacement du collecteur

- **Même serveur que le site :** `<RECEIVER>` = `127.0.0.1:4319`. Rien d'autre.
- **Même serveur, site dans Docker :** `<RECEIVER>` = `0.0.0.0:4319`, et le port 4319 ne doit pas être joignable depuis Internet (pare-feu ou réseau privé de l'hébergeur).
- **Un autre serveur :** `<RECEIVER>` = `0.0.0.0:4319`. Si `systemctl is-active firewalld` répond `active`, autorisez le serveur du site une fois, puis une ligne par nouveau serveur :

```bash
sudo firewall-cmd --permanent --new-ipset=neurons-rum-sources --type=hash:ip
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source ipset=neurons-rum-sources port port=4319 protocol=tcp accept'
sudo firewall-cmd --permanent --ipset=neurons-rum-sources --add-entry=<IP_DU_SERVEUR_DU_SITE>
sudo firewall-cmd --reload
```

- **Dans Kubernetes (chart Helm) :** `<RECEIVER>` = `0.0.0.0:4319`, l'image contrib, et le port ajouté au Service du chart :

```yaml
image:
  repository: otel/opentelemetry-collector-contrib
ports:
  otlp-rum:
    enabled: true
    containerPort: 4319
    servicePort: 4319
    protocol: TCP
```

### Passer de otelcol à otelcol-contrib (serveur avec agent)

Sur le serveur du collecteur, gardez la version déjà installée (`otelcol --version`), ici 0.158.0 :

```bash
sudo dnf install -y https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.158.0/otelcol-contrib_0.158.0_linux_amd64.rpm
sudo systemctl disable --now otelcol-contrib
sudo mkdir -p /etc/systemd/system/otelcol.service.d
printf '[Service]\nExecStart=\nExecStart=/usr/bin/otelcol-contrib $OTELCOL_OPTIONS\n' | sudo tee /etc/systemd/system/otelcol.service.d/contrib.conf
sudo /usr/bin/otelcol-contrib validate --config=/etc/otelcol/config.yaml
sudo systemctl daemon-reload && sudo systemctl restart otelcol
sudo systemctl restart otel-collector-agent
```

Sur Debian ou Ubuntu, le paquet se termine en `.deb` et s'installe avec `sudo dpkg -i`. Neurons affiche ensuite « otelcol-contrib version … » pour ce collecteur.

## Étape 3 — Les routes sur le serveur web du site {#routes}

Quel que soit le serveur web, il fait la même chose : `/neurons-rum/v1/traces` et `/neurons-rum/v1/logs` vers `<COLLECTOR_TARGET>` ; `/neurons-rum/rum/…` vers `https://<NEURONS_ADDRESS>/rum/…` avec l'en-tête `Host` de Neurons ; et l'en-tête `X-Forwarded-For` transmis (sans lui, pas de géolocalisation). Placez ces routes **avant** celles de l'application, surtout avant le renvoi général vers `index.html` d'une SPA.

### Kubernetes + ingress-nginx {#ingress-nginx}

Dans le namespace de l'application. Le premier bloc dépend de l'emplacement du collecteur ; les deux Ingress sont par application.

```yaml
# Collecteur HORS du cluster : Service + EndpointSlice vers son IP
apiVersion: v1
kind: Service
metadata:
  name: neurons-rum-collector
spec:
  ports:
    - name: otlp-rum
      port: 4319
      targetPort: 4319
      protocol: TCP
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: neurons-rum-collector-1
  labels:
    kubernetes.io/service-name: neurons-rum-collector
addressType: IPv4
ports:
  - name: otlp-rum
    port: 4319
    protocol: TCP
endpoints:
  - addresses: ["<COLLECTOR_IP>"]
---
# Collecteur DANS le cluster, autre namespace : remplacez les deux objets ci-dessus par
# apiVersion: v1
# kind: Service
# metadata:
#   name: neurons-rum-collector
# spec:
#   type: ExternalName
#   externalName: <SERVICE>.<COLLECTOR_NAMESPACE>.svc.cluster.local
#   ports:
#     - name: otlp-rum
#       port: 4319
# (même namespace : utilisez directement son Service dans l'Ingress)
apiVersion: v1
kind: Service
metadata:
  name: neurons-host
spec:
  type: ExternalName
  externalName: <NEURONS_ADDRESS>
  ports:
    - name: https
      port: 443
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <APP>-neurons-rum-collector
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /v1/$1
    nginx.ingress.kubernetes.io/proxy-body-size: "1m"
spec:
  ingressClassName: nginx
  rules:
    - host: <APP_DOMAIN>
      http:
        paths:
          - path: /neurons-rum/v1/(traces|logs)$
            pathType: ImplementationSpecific
            backend:
              service:
                name: neurons-rum-collector
                port:
                  number: 4319
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <APP>-neurons-rum-neurons
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /rum/$1
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    nginx.ingress.kubernetes.io/upstream-vhost: <NEURONS_ADDRESS>
    nginx.ingress.kubernetes.io/proxy-ssl-server-name: "on"
    nginx.ingress.kubernetes.io/proxy-ssl-name: <NEURONS_ADDRESS>
    nginx.ingress.kubernetes.io/proxy-body-size: "4m"
spec:
  ingressClassName: nginx
  rules:
    - host: <APP_DOMAIN>
      http:
        paths:
          - path: /neurons-rum/rum/(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: neurons-host
                port:
                  number: 443
```

Appliquez avec `kubectl apply -n <NAMESPACE> -f <APP>-neurons-rum.yaml`. Avec Flux ou Argo CD, mettez plutôt le fichier dans le dépôt Git de l'application.

### Kubernetes + Traefik {#traefik}

Les mêmes Services que pour ingress-nginx (collecteur et `neurons-host`), puis ce Middleware et cet IngressRoute. Traefik v3 : `traefik.io/v1alpha1` ; Traefik v2 : `traefik.containo.us/v1alpha1`. Le fournisseur Kubernetes de Traefik doit accepter les Services ExternalName (`--providers.kubernetescrd.allowExternalNameServices=true`).

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: neurons-rum-strip
spec:
  stripPrefix:
    prefixes: ["/neurons-rum"]
---
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: <APP>-neurons-rum
spec:
  entryPoints: [websecure]
  routes:
    - match: Host(`<APP_DOMAIN>`) && (Path(`/neurons-rum/v1/traces`) || Path(`/neurons-rum/v1/logs`))
      kind: Rule
      middlewares: [{name: neurons-rum-strip}]
      services: [{name: neurons-rum-collector, port: 4319}]
    - match: Host(`<APP_DOMAIN>`) && PathPrefix(`/neurons-rum/rum/`)
      kind: Rule
      middlewares: [{name: neurons-rum-strip}]
      services: [{name: neurons-host, port: 443, scheme: https, passHostHeader: false}]
  tls: {}   # reprenez le tls / certResolver de la route existante du site
```

### nginx sur un serveur {#nginx}

Dans le bloc `server { }` du site, avant `location /` :

```nginx
location ~ ^/neurons-rum/v1/(traces|logs)$ {
    limit_except POST { deny all; }
    client_max_body_size 1m;
    proxy_pass http://<COLLECTOR_TARGET>/v1/$1;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Content-Type application/json;
}
location /neurons-rum/rum/ {
    client_max_body_size 4m;
    proxy_pass https://<NEURONS_ADDRESS>/rum/;
    proxy_ssl_server_name on;
    proxy_set_header Host <NEURONS_ADDRESS>;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Cookie "";
}
```

Puis `sudo nginx -t && sudo systemctl reload nginx`.

### Apache httpd {#apache}

Modules `proxy`, `proxy_http` et `ssl` (Debian : `sudo a2enmod proxy proxy_http ssl`). Dans le `<VirtualHost>` du site, avant le `ProxyPass /` de l'application s'il existe :

```apache
SSLProxyEngine on
ProxyPassMatch "^/neurons-rum/v1/(traces|logs)$" "http://<COLLECTOR_TARGET>/v1/$1"
<Location "/neurons-rum/rum/">
    ProxyPreserveHost Off
    ProxyPass "https://<NEURONS_ADDRESS>/rum/"
    ProxyPassReverse "https://<NEURONS_ADDRESS>/rum/"
    LimitRequestBody 4194304
</Location>
```

Apache ajoute `X-Forwarded-For` de lui-même. Puis `sudo apachectl configtest && sudo systemctl reload httpd` (ou `apache2`).

### IIS (Windows) {#iis}

IIS a besoin des modules **URL Rewrite** et **Application Request Routing** (ARR), et du proxy activé une fois sur le serveur :

```powershell
%windir%\system32\inetsrv\appcmd.exe set config -section:system.webServer/proxy /enabled:"True" /preserveHostHeader:"False" /commit:apphost
```

Dans le `web.config` du site, en tête de `<rules>`, avant la règle de repli de la SPA :

```xml
<rule name="neurons-rum-otlp" stopProcessing="true">
  <match url="^neurons-rum/v1/(traces|logs)$" />
  <action type="Rewrite" url="http://<COLLECTOR_TARGET>/v1/{R:1}" />
</rule>
<rule name="neurons-rum-neurons" stopProcessing="true">
  <match url="^neurons-rum/rum/(.*)" />
  <action type="Rewrite" url="https://<NEURONS_ADDRESS>/rum/{R:1}" />
</rule>
```

Dans IIS › Application Request Routing › Server Proxy Settings, gardez « Preserve client IP in the following header » sur `X-Forwarded-For`.

### Caddy {#caddy}

Dans le bloc du site du `Caddyfile` (`handle_path` retire le préfixe) :

```caddy
handle_path /neurons-rum/* {
    @otlp path /v1/traces /v1/logs
    handle @otlp {
        reverse_proxy <COLLECTOR_TARGET>
    }
    handle /rum/* {
        reverse_proxy https://<NEURONS_ADDRESS> {
            header_up Host {upstream_hostport}
        }
    }
}
```

Puis `caddy reload`. Caddy transmet `X-Forwarded-For` de lui-même.

### Node (Express) sans proxy devant {#node}

`npm install http-proxy-middleware@3`, puis dans le serveur, **avant** `express.json()` et avant le repli de la SPA :

```js
const { createProxyMiddleware } = require('http-proxy-middleware');
app.use('/neurons-rum/v1', createProxyMiddleware({ target: 'http://<COLLECTOR_TARGET>/v1', xfwd: true }));
app.use('/neurons-rum/rum', createProxyMiddleware({ target: 'https://<NEURONS_ADDRESS>/rum', changeOrigin: true, xfwd: true }));
```

Derrière un load balancer, l'IP transmise est celle du load balancer : voir « Sessions sans pays » dans le [Dépannage](#troubleshooting).

## Étape 4 — Tester, changer le script, vérifier {#test}

**Tests depuis le serveur du site**, avant de toucher à l'application :

```bash
# Le collecteur répond               -> {"partialSuccess":{}}
curl -s -m 5 -X POST http://<COLLECTOR_TARGET>/v1/traces -H 'Content-Type: application/json' -d '{"resourceSpans":[]}'; echo
# Le script passe par le domaine     -> HTTP/2 200
curl -sI https://<APP_DOMAIN>/neurons-rum/rum/v1/sdk.js | head -1
# Les traces passent par le domaine  -> {"partialSuccess":{}}
curl -s -X POST https://<APP_DOMAIN>/neurons-rum/v1/traces -H 'Content-Type: application/json' -d '{"resourceSpans":[]}'; echo
# Neurons reconnaît le site           -> JSON avec "enabled":true et le nom de l'application
curl -s https://<APP_DOMAIN>/neurons-rum/rum/config/<COMPANY_KEY> -H 'Referer: https://<APP_DOMAIN>/' | head -c 300; echo
```

Sur Windows (IIS), le même test avec PowerShell : `Invoke-WebRequest -Method Post -Uri https://<APP_DOMAIN>/neurons-rum/v1/traces -ContentType 'application/json' -Body '{"resourceSpans":[]}'`.

**La ligne du script.** Dans le code du frontend (souvent `index.html`), remplacez :

```html
<script src="https://<NEURONS_ADDRESS>/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" async></script>
```

par :

```html
<script src="/neurons-rum/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" data-endpoint="/neurons-rum" async></script>
```

Puis redéployez le site. Pour garantir que le navigateur ne fait aucun appel externe, ajoutez `connect-src 'self'` à la Content Security Policy du site.

**Vérification**

- La page renvoie la nouvelle ligne : `curl -s https://<APP_DOMAIN>/ | grep -o '<script[^>]*neurons[^>]*>'`
- Dans Chrome › DevTools › Network, toutes les requêtes vont vers `<APP_DOMAIN>`, et `/neurons-rum/v1/traces` répond 200.
- Dans Neurons, le collecteur affiche « Receiving ».
- Les sessions apparaissent dans Neurons en une à deux minutes, avec le pays du visiteur.

{{< callout >}}
Il faut le SDK RUM Neurons **1.0.3** ou plus récent : il envoie ses données en `application/json` quand il poste vers son propre site. Un ancien script en cache envoie du `text/plain`, que le collecteur refuse avec `415`.
{{< /callout >}}

## Dépannage {#troubleshooting}

Vérifiez les maillons dans l'ordre, du navigateur vers Neurons : le premier test qui échoue indique où est le problème.

| Symptôme | Cause | Correction |
|---|---|---|
| `404` on `/neurons-rum/…` | Route absente ou mauvais domaine | Appliquer les routes de l'étape 3 avec le bon domaine (`host`) et namespace. |
| `502`, `504` ou délai dépassé | Collecteur injoignable | Tester `curl http://<COLLECTOR_TARGET>/v1/traces` depuis ce serveur ; vérifier le réseau et le port 4319. |
| `413` | Corps trop gros | Vérifier les limites de taille (1 Mo pour les traces, 4 Mo pour le replay). |
| `415` on `/neurons-rum/v1/traces` | Requête envoyée en `text/plain` | La page charge un ancien script en cache ; avec nginx, gardez `proxy_set_header Content-Type application/json`. |
| Config : `"enabled":false` ou vide | Application en attente ou domaine non déclaré | User experience › RUM › Applications : l'activer, ajouter le domaine (attention à `www.` et au port). |
| Appels vers `<NEURONS_ADDRESS>` dans DevTools | Ancienne ligne `<script>` | Refaire l'étape 4 et redéployer. |
| Erreur CSP dans la console | Content Security Policy trop stricte | Autoriser `'self'` pour `script-src` et `connect-src`. |
| Collecteur « No recent data » dans Neurons | Export en échec | Sur le collecteur : `journalctl -u otelcol-contrib -n 50 --no-pager` ; `401` = mauvais jeton. |
| Données refusées par Neurons | Contrôles de l'ingestion | Demander à l'équipe plateforme les compteurs `apm_ingest_rum_public_collector_dropped_*` : `unknown_app` = clé ou domaine, `origin` = domaine non déclaré, `not_enabled` = application inactive, `rate_limit` = trop de trafic. |
| Sessions sans pays | Un proxy ou load balancer devant le serveur web (Cloudflare, load balancer cloud…) | ingress-nginx : `use-forwarded-headers: "true"` ; nginx : `real_ip_header` et `set_real_ip_from`. Le collecteur doit être otelcol-contrib avec `resource/rum`. |
{firstcol="24"}

Le replay de session et la découverte de champs vont de votre serveur web directement à Neurons. Donnez à l'équipe plateforme l'IP sortante de votre serveur web pour qu'elle soit ajoutée aux proxys de confiance (`TRUSTED_PROXY_CIDRS`) ; sinon tous les visiteurs partagent la limite de débit de ce serveur.
{.ref-note}

## Exemple {#example}

Une installation réelle : un site dans Kubernetes derrière ingress-nginx, avec le collecteur sur un serveur séparé.

| Élément | Valeur |
|---|---|
| Scénario | Site dans Kubernetes + ingress-nginx, collecteur hors du cluster |
| Collecteur | otelcol-contrib 0.167.0 géré par l'agent Neurons, récepteur RUM `0.0.0.0:4319` |
| Routes | Le fichier [ingress-nginx](#ingress-nginx) ci-dessus, avec l'IP du collecteur dans l'EndpointSlice |
| Script | `<script src="/neurons-rum/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" data-endpoint="/neurons-rum" async></script>` |
| Résultat | Toutes les requêtes du navigateur vont vers le domaine du site ; les sessions arrivent avec le pays du visiteur |
{firstcol="20"}
