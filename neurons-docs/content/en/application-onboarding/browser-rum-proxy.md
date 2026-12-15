---
title: Browser RUM Through Your Own Servers (Proxy Mode)
linkTitle: Browser RUM — proxy mode
lede: Collect Browser RUM without any call from the browser to another address. The page only talks to its own domain; your web server relays the telemetry to your OpenTelemetry Collector, which sends it to Neurons with the ingestion token, like your backend traces.
menus:
  onboarding:
    parent: application-onboarding
    weight: 3
labels:
  principle: How it works
  scenario: Choose your scenario
  neurons: 1. Declare the application
  collector: 2. The collector
  routes: 3. Routes on the web server
  test: 4. Test and switch the script
  troubleshooting: Troubleshooting
  example: Example
---

## How it works {#principle}

The browser only calls the application's own domain: no call to Neurons or to any other address. The site's web server relays traces and logs to the OpenTelemetry Collector, which sends them to Neurons with the ingestion token, exactly like the backend APM traffic. Use this mode when a site's security policy forbids calls to third-party addresses, or when the Neurons address is not reachable from your users' browsers.

{{< flow label="How browser telemetry reaches Neurons in proxy mode" >}}
app | Browser | Loads the script from `/neurons-rum/` on the site's own domain
→ same domain only
app | Your web server | ingress-nginx, Traefik, nginx, Apache, IIS, Caddy or Node
→ traces and logs, port 4319
app | Your OpenTelemetry Collector | Adds the visitor's IP and browser, then the ingestion token
→ OTLP over HTTPS (JSON)
platform | Neurons ingestion | Checks the company key, the page's domain, the application status and rate limits
{{< /flow >}}

Everything goes through the `/neurons-rum/` prefix on the site's domain:

| Path called by the browser | Relayed to | Content |
|---|---|---|
| `/neurons-rum/v1/traces`, `/neurons-rum/v1/logs` | Your collector, port 4319 → Neurons | Page views, Web Vitals, API calls, errors |
| `/neurons-rum/rum/v1/sdk.js` | Neurons (`<NEURONS_ADDRESS>`) | The RUM script |
| `/neurons-rum/rum/config/…` | Neurons (`<NEURONS_ADDRESS>`) | The application's settings |
| `/neurons-rum/rum/replay`, `/neurons-rum/rum/discovery` | Neurons (`<NEURONS_ADDRESS>`) | Session replay, field discovery |
{firstcol="34"}

Neurons keeps data only when the company key, the page's domain and the application's status (enabled) match. Data from an unknown application or an undeclared domain is dropped, even though it arrives with the ingestion token.

## Choose your scenario {#scenario}

Two questions describe every installation: **where does the collector run**, and **which web server answers the site's domain**. The first gives the address `<COLLECTOR_TARGET>` the site sends traces to; the second, the block of routes to copy in step 3.

**Where is the collector?**

| Collector location | Collector's RUM receiver | `<COLLECTOR_TARGET>` seen from the web server | Network |
|---|---|---|---|
| Same server as the site (systemd service) | `127.0.0.1:4319` | `127.0.0.1:4319` | Nothing to open — the simplest and safest case |
| Same server, site or proxy in Docker | `0.0.0.0:4319` | `host.docker.internal:4319` (or the Docker bridge IP, often `172.17.0.1:4319`) | Port 4319 closed to the internet |
| Another server | `0.0.0.0:4319` | `<COLLECTOR_IP>:4319` | Open 4319 from the site's server |
| Same Kubernetes cluster (pod) | `0.0.0.0:4319` + a Service | `<SERVICE>.<NAMESPACE>.svc.cluster.local:4319` | Nothing to open |
| Site in Kubernetes, collector outside the cluster | `0.0.0.0:4319` | Service + EndpointSlice to `<COLLECTOR_IP>` | Open 4319 from the nodes |
{firstcol="24"}

**Which web server answers the site's domain?**

| Web server | How to tell | Block in step 3 |
|---|---|---|
| ingress-nginx (Kubernetes) | `kubectl get ingressclass` shows `nginx` | [Kubernetes + ingress-nginx](#ingress-nginx) |
| Traefik (Kubernetes) | `kubectl get ingressclass` shows `traefik` | [Kubernetes + Traefik](#traefik) |
| nginx on a server | `nginx -v`, files in `/etc/nginx/` | [nginx](#nginx) |
| Apache httpd | `httpd -v` or `apache2 -v` | [Apache](#apache) |
| IIS (Windows) | IIS Manager, a `web.config` in the site | [IIS](#iis) |
| Caddy | `caddy version`, a `Caddyfile` | [Caddy](#caddy) |
| No proxy: the Node application answers alone | Port 80/443 is opened by the Node process | [Node (Express)](#node) |
{firstcol="26"}

Anything else (Spring Boot, Django, .NET on its own, a CDN in front): put one of these proxies in front, or ask the Neurons platform team for the matching route.

Values to replace in the commands: `<APP_DOMAIN>` (the site's domain), `<NEURONS_ADDRESS>` (your Neurons address), `<COLLECTOR_TARGET>` (table above), `<COMPANY_KEY>` (your company key), `<APP>` (a short name) and `<NAMESPACE>` (Kubernetes).

## Step 1 — Declare the application in Neurons {#neurons}

1. Open **User experience › RUM › Applications**.
2. Check that the application exists, that `<APP_DOMAIN>` is one of its domains (with or without `www.`, and with the port if it isn't 443), and that its status is **Active**. Otherwise enable it, or add the domain in its **Settings**.
3. Copy the `data-app-key` value from the **Your RUM script** block: this is `<COMPANY_KEY>`, the same for every site of the company.
{.steps}

Without this step Neurons drops the data, even when everything else works.

## Step 2 — The collector {#collector}

The collector must be **otelcol-contrib** 0.96 or newer: the `resource/rum` processor, which passes on the visitor's IP and browser for geolocation, isn't part of the core `otelcol` distribution. This is done once per collector, whatever the number of applications.

### Where to change its configuration

| Collector | Where its configuration is changed |
|---|---|
| On a server, with the Neurons agent | Neurons › Settings › Collector config › the collector › Edit › YAML. Never on the server: the agent would overwrite it. |
| On a server, without the agent | `/etc/otelcol-contrib/config.yaml`, then `systemctl restart otelcol-contrib` |
| In Kubernetes (Helm chart `opentelemetry-collector`) | The `config:` section of the Helm values, then `helm upgrade` |
{firstcol="30"}

No collector yet: **Neurons › Settings › Collector config › Add collector** installs the collector and its agent from a configuration template — see [OpenTelemetry Collector](../../deployment/otel-collector/).

### RUM blocks to add

Add them to the existing configuration without removing anything. `<RECEIVER>` is the "Collector's RUM receiver" column of the scenario table (`127.0.0.1:4319` or `0.0.0.0:4319`). `<NEURONS_EXPORTER>` is the name of the exporter that already sends to Neurons (the one carrying `X-Neurones-Token`).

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

Without an exporter to Neurons, add this one (Neurons reads only uncompressed JSON):

```yaml
exporters:
  otlphttp/neurones:
    endpoint: https://<NEURONS_ADDRESS>
    encoding: json
    compression: none
    headers:
      X-Neurones-Token: ${env:NEURONES_INGEST_TOKEN}
```

Without a `memory_limiter` processor in the configuration, remove it from both pipelines or add it (`check_interval: 1s`, `limit_percentage: 75`, `spike_limit_percentage: 20`).

### Depending on where the collector runs

- **Same server as the site:** `<RECEIVER>` = `127.0.0.1:4319`. Nothing else.
- **Same server, site in Docker:** `<RECEIVER>` = `0.0.0.0:4319`, and port 4319 must not be reachable from the internet (firewall, or the hosting provider's private network).
- **Another server:** `<RECEIVER>` = `0.0.0.0:4319`. If `systemctl is-active firewalld` answers `active`, allow the site's server once, then one line per new server:

```bash
sudo firewall-cmd --permanent --new-ipset=neurons-rum-sources --type=hash:ip
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source ipset=neurons-rum-sources port port=4319 protocol=tcp accept'
sudo firewall-cmd --permanent --ipset=neurons-rum-sources --add-entry=<SITE_SERVER_IP>
sudo firewall-cmd --reload
```

- **In Kubernetes (Helm chart):** `<RECEIVER>` = `0.0.0.0:4319`, the contrib image, and the port added to the chart's Service:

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

### Switching from otelcol to otelcol-contrib (server with the agent)

On the collector's server, keep the version already installed (`otelcol --version`), here 0.158.0:

```bash
sudo dnf install -y https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.158.0/otelcol-contrib_0.158.0_linux_amd64.rpm
sudo systemctl disable --now otelcol-contrib
sudo mkdir -p /etc/systemd/system/otelcol.service.d
printf '[Service]\nExecStart=\nExecStart=/usr/bin/otelcol-contrib $OTELCOL_OPTIONS\n' | sudo tee /etc/systemd/system/otelcol.service.d/contrib.conf
sudo /usr/bin/otelcol-contrib validate --config=/etc/otelcol/config.yaml
sudo systemctl daemon-reload && sudo systemctl restart otelcol
sudo systemctl restart otel-collector-agent
```

On Debian or Ubuntu the package ends in `.deb` and is installed with `sudo dpkg -i`. Neurons then shows "otelcol-contrib version …" for this collector.

## Step 3 — Routes on the site's web server {#routes}

Whatever the web server, it does the same thing: `/neurons-rum/v1/traces` and `/neurons-rum/v1/logs` to `<COLLECTOR_TARGET>`; `/neurons-rum/rum/…` to `https://<NEURONS_ADDRESS>/rum/…` with Neurons' `Host` header; and the `X-Forwarded-For` header passed on (without it, no geolocation). Put these routes **before** the application's own routes — especially before a single-page app's catch-all to `index.html`.

### Kubernetes + ingress-nginx {#ingress-nginx}

In the application's namespace. The first block depends on where the collector runs; the two Ingresses are per application.

```yaml
# Collector OUTSIDE the cluster: Service + EndpointSlice to its IP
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
# Collector INSIDE the cluster, another namespace: replace the two objects above with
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
# (same namespace: use its Service directly in the Ingress)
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

Apply with `kubectl apply -n <NAMESPACE> -f <APP>-neurons-rum.yaml`. With Flux or Argo CD, put the file in the application's Git repository instead.

### Kubernetes + Traefik {#traefik}

The same Services as for ingress-nginx (collector and `neurons-host`), then this Middleware and IngressRoute. Traefik v3: `traefik.io/v1alpha1`; Traefik v2: `traefik.containo.us/v1alpha1`. Traefik's Kubernetes provider must accept ExternalName Services (`--providers.kubernetescrd.allowExternalNameServices=true`).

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
  tls: {}   # reuse the tls / certResolver of the site's existing route
```

### nginx on a server {#nginx}

In the site's `server { }` block, before `location /`:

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

Then `sudo nginx -t && sudo systemctl reload nginx`.

### Apache httpd {#apache}

Modules `proxy`, `proxy_http` and `ssl` (Debian: `sudo a2enmod proxy proxy_http ssl`). In the site's `<VirtualHost>`, before the application's `ProxyPass /` if there is one:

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

Apache adds `X-Forwarded-For` itself. Then `sudo apachectl configtest && sudo systemctl reload httpd` (or `apache2`).

### IIS (Windows) {#iis}

IIS needs the **URL Rewrite** and **Application Request Routing** (ARR) modules, and the proxy enabled once on the server:

```powershell
%windir%\system32\inetsrv\appcmd.exe set config -section:system.webServer/proxy /enabled:"True" /preserveHostHeader:"False" /commit:apphost
```

In the site's `web.config`, at the top of `<rules>`, before the single-page app's fallback rule:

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

In IIS › Application Request Routing › Server Proxy Settings, keep "Preserve client IP in the following header" set to `X-Forwarded-For`.

### Caddy {#caddy}

In the site's block of the `Caddyfile` (`handle_path` removes the prefix):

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

Then `caddy reload`. Caddy passes on `X-Forwarded-For` itself.

### Node (Express) with no proxy in front {#node}

`npm install http-proxy-middleware@3`, then in the server, **before** `express.json()` and before the single-page app's fallback:

```js
const { createProxyMiddleware } = require('http-proxy-middleware');
app.use('/neurons-rum/v1', createProxyMiddleware({ target: 'http://<COLLECTOR_TARGET>/v1', xfwd: true }));
app.use('/neurons-rum/rum', createProxyMiddleware({ target: 'https://<NEURONS_ADDRESS>/rum', changeOrigin: true, xfwd: true }));
```

Behind a load balancer, the IP passed on is the load balancer's — see "Sessions without a country" in [Troubleshooting](#troubleshooting).

## Step 4 — Test, switch the script, verify {#test}

**Tests from the site's server**, before touching the application:

```bash
# The collector answers              -> {"partialSuccess":{}}
curl -s -m 5 -X POST http://<COLLECTOR_TARGET>/v1/traces -H 'Content-Type: application/json' -d '{"resourceSpans":[]}'; echo
# The script goes through the domain -> HTTP/2 200
curl -sI https://<APP_DOMAIN>/neurons-rum/rum/v1/sdk.js | head -1
# Traces go through the domain       -> {"partialSuccess":{}}
curl -s -X POST https://<APP_DOMAIN>/neurons-rum/v1/traces -H 'Content-Type: application/json' -d '{"resourceSpans":[]}'; echo
# Neurons recognises the site        -> JSON with "enabled":true and the application's name
curl -s https://<APP_DOMAIN>/neurons-rum/rum/config/<COMPANY_KEY> -H 'Referer: https://<APP_DOMAIN>/' | head -c 300; echo
```

On Windows (IIS), the same test with PowerShell: `Invoke-WebRequest -Method Post -Uri https://<APP_DOMAIN>/neurons-rum/v1/traces -ContentType 'application/json' -Body '{"resourceSpans":[]}'`.

**The script line.** In the frontend's code (often `index.html`), replace:

```html
<script src="https://<NEURONS_ADDRESS>/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" async></script>
```

with:

```html
<script src="/neurons-rum/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" data-endpoint="/neurons-rum" async></script>
```

Then redeploy the site. To guarantee that the browser makes no external call, add `connect-src 'self'` to the site's Content Security Policy.

**Verification**

- The page serves the new line: `curl -s https://<APP_DOMAIN>/ | grep -o '<script[^>]*neurons[^>]*>'`
- In Chrome › DevTools › Network, every request goes to `<APP_DOMAIN>`, and `/neurons-rum/v1/traces` answers 200.
- In Neurons, the collector shows "Receiving".
- Sessions appear in Neurons within one or two minutes, with the visitor's country.

{{< callout >}}
The script needs Neurons RUM SDK **1.0.3** or newer: it sends its data as `application/json` when it posts to its own site. An older cached script sends `text/plain`, which the collector refuses with `415`.
{{< /callout >}}

## Troubleshooting {#troubleshooting}

Check the links in order, from the browser to Neurons: the first test that fails tells you where the problem is.

| Symptom | Cause | Fix |
|---|---|---|
| `404` on `/neurons-rum/…` | Route missing, or wrong domain | Apply the routes of step 3 with the right domain (`host`) and namespace. |
| `502`, `504` or timeout | Collector unreachable | Test `curl http://<COLLECTOR_TARGET>/v1/traces` from this server; check the network and port 4319. |
| `413` | Body too large | Check the size limits (1 MB for traces, 4 MB for replay). |
| `415` on `/neurons-rum/v1/traces` | Request sent as `text/plain` | The page loads an old cached script; with nginx, keep `proxy_set_header Content-Type application/json`. |
| Configuration: `"enabled":false` or empty | Application waiting for approval, or domain not declared | User experience › RUM › Applications: enable it, add the domain (mind `www.` and the port). |
| Calls to `<NEURONS_ADDRESS>` in DevTools | Old `<script>` line | Redo step 4 and redeploy. |
| CSP error in the console | Content Security Policy too strict | Allow `'self'` for `script-src` and `connect-src`. |
| Collector shows "No recent data" in Neurons | Export failing | On the collector: `journalctl -u otelcol-contrib -n 50 --no-pager`; `401` = wrong token. |
| Data refused by Neurons | Ingestion checks | Ask the platform team for the `apm_ingest_rum_public_collector_dropped_*` counters: `unknown_app` = key or domain, `origin` = undeclared domain, `not_enabled` = application disabled, `rate_limit` = too much traffic. |
| Sessions without a country | A proxy or load balancer in front of the web server (Cloudflare, cloud load balancer…) | ingress-nginx: `use-forwarded-headers: "true"`; nginx: `real_ip_header` and `set_real_ip_from`. The collector must be otelcol-contrib with `resource/rum`. |
{firstcol="24"}

Session replay and field discovery go from your web server straight to Neurons. Give the platform team your web server's outgoing IP so it is added to the trusted proxies (`TRUSTED_PROXY_CIDRS`); otherwise every visitor shares that server's per-visitor rate limit.
{.ref-note}

## Example {#example}

A real installation: a site in Kubernetes behind ingress-nginx, with the collector on a separate server.

| Item | Value |
|---|---|
| Scenario | Site in Kubernetes + ingress-nginx, collector outside the cluster |
| Collector | otelcol-contrib 0.167.0 managed by the Neurons agent, RUM receiver `0.0.0.0:4319` |
| Routes | The [ingress-nginx](#ingress-nginx) file above, with the collector's IP in the EndpointSlice |
| Script | `<script src="/neurons-rum/rum/v1/sdk.js" data-app-key="<COMPANY_KEY>" data-endpoint="/neurons-rum" async></script>` |
| Result | Every browser request goes to the site's domain; sessions arrive with the visitor's country |
{firstcol="20"}
