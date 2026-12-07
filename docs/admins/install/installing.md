---
title: Installing EduIDE
description: Installing the CRDs once per cluster and EduIDE once per installation, with the OIDC clients and the first checks.
---

# Installing EduIDE

Install order: the CRDs once per cluster, then the installation chart once per installation.
An installation is one namespace. Read [Prerequisites](prerequisites.md) and [Hostnames and Certificates](certificates.md) first.

:::info Chart reference
This page is the only place that names the charts. All other pages use these variables.
The installation chart `eduide` and the cluster chart `eduide-cluster` always share one version. Take it from the [releases of EduIDE-Helm](https://github.com/EduIDE/EduIDE-Helm/releases).

```bash
export EDUIDE_CHART=oci://ghcr.io/eduide/charts/eduide
export EDUIDE_VERSION=3.1.1
export EDUIDE_CLUSTER_CHART=oci://ghcr.io/eduide/charts/eduide-cluster
export EDUIDE_CRDS_CHART=oci://ghcr.io/eduide/eduide-control-plane/charts/eduide-control-plane-crds
export EDUIDE_CRDS_VERSION=3.1.1   # the CRD chart that eduide-cluster $EDUIDE_VERSION pins
```

`helm show chart $EDUIDE_CLUSTER_CHART --version $EDUIDE_VERSION` shows the pinned CRD chart under `dependencies`.
Pass a release candidate such as `3.1.0-rc.1` explicitly in `EDUIDE_VERSION`, because `helm` skips prereleases otherwise.
:::

## 1. Cluster chart (once per cluster)

The cluster chart goes first. It carries the control plane CRDs, the cluster identity ConfigMap (only with `clusterName` set) and, optionally, the Envoy Gateway `GatewayClass` and `EnvoyProxy` (with `mergeGateways: true`, so all installations share one data plane) and cert-manager alerting.
Helm does not upgrade CRDs from a chart's `crds/` directory, so the chart ships them as templates. Changes are additive.

```bash
helm upgrade --install eduide-cluster $EDUIDE_CLUSTER_CHART \
  --version $EDUIDE_VERSION --namespace eduide-system --create-namespace \
  --set clusterName=<cluster name>
```

:::warning Cluster with a 2.x installation
Do not install or upgrade the cluster chart on a cluster that still runs a 2.x (Theia Cloud) installation. Version 3 no longer ships the Theia CRDs, so Helm would delete them and with them every 2.x session and workspace.
The chart looks up the CRD `appdefinitions.theia.cloud` and refuses while it exists, unless you set `allowRemovingTheiaCloud=true`. Set that only when the 2.x installation is gone or should be destroyed.
The check needs a cluster: `helm template` cannot look up the CRD and never trips it.
To run 3.x next to 2.x during a [migration](../maintenance/upgrades.md#migrating-from-2x), install only the CRDs and leave the 2.x release alone:

```bash
helm upgrade --install eduide-crds $EDUIDE_CRDS_CHART --version $EDUIDE_CRDS_VERSION \
  --namespace eduide-system --create-namespace
```

Or use a separate cluster.
:::

## 2. Namespace and gateway secret

```bash
kubectl create namespace eduide-<deployment>
```

Set up Keycloak first ([Setting Up Keycloak](keycloak.md)). Then store the secret of the gateway client in the namespace under the key `client-secret`.
Create it from a file or a pipe. Never print it and never put it in a values file in Git.

```bash
kubectl -n eduide-<deployment> create secret generic eduide-oidc \
  --from-file=client-secret=<path-to-file>
```

## 3. Values

Hosts, gateway and OIDC settings appear in the control plane block and the landing page block. State them once with YAML anchors. The chart refuses to render when the two blocks disagree, and when the landing page `keycloak.clientId` is not in `oidc.clientIDs`.
This example uses the two clients from [Setting Up Keycloak](keycloak.md): `eduide` for the landing page and `eduide-gateway` for the gateway.

```yaml
x-hosts: &hosts
  service: eduide.example.org
  instance: instance.eduide.example.org
  webview: webview.instance.eduide.example.org

x-gateway: &gateway
  name: eduide
  namespace: eduide-<deployment>
  sectionName: ""
  port: 443          # only the HTTPS listeners carry routes

gateway:
  create: true
  className: envoy

certManager:
  issuerRef: {name: letsencrypt, kind: ClusterIssuer}

templates:
  java-17-standalone:
    pool: {minIdle: 1, maxInstances: 5}
  python-standalone: {}

eduide-control-plane:
  poolScaler: {enabled: true, mode: active}
  config:
    deployment: course-a
    hosts: *hosts
    gateway: *gateway
    oidc:
      issuerURL: https://keycloak.example.org/realms/eduide
      clientIDs: [eduide]
      gatewayClientID: eduide-gateway
      admin: {rolePath: resource_access.eduide.roles, role: eduide-admin}
    admin:
      prometheusURL: http://prometheus-operated.monitoring:9090
    allowedHosts: [github.com, gitlab.com, artemis.example.org]
    workspaces: {storageClassName: standard}
    telemetry: {otlpEndpoint: jaeger-collector.eduide-<deployment>:4317}
  monitoring:
    podMonitor: {enabled: true}
    rules: {enabled: true}
    dashboard: {enabled: true}
  oidc:
    clientSecretName: eduide-oidc

eduide-landing-page:
  host: eduide.example.org
  gateway: *gateway
  legal:
    imprint: {url: https://example.org/imprint}
    privacy: {url: https://example.org/privacy}
  config:
    title: EduIDE
    keycloak:
      url: https://keycloak.example.org/
      realm: eduide
      clientId: eduide
```

`monitoring.dashboard` writes the Grafana dashboard ConfigMap into the release namespace. If your Grafana sidecar watches only one namespace (for example `cattle-dashboards`), set `monitoring.dashboard.namespace` to it. The deploy credentials then need write access there.

The chart sets the IDE image tag to its `appVersion`, so a chart version pins the IDE images it was tested with. Override it only for tests, with `images.tag` or a template's `tag`.

The `values.yaml` of the installation chart and of its subchart `eduide-control-plane` list every value with its default. The most important ones:

| Value | Meaning |
|---|---|
| `eduide-control-plane.config.deployment` | Short name of the installation, used in metrics and traces. Unique per cluster. |
| `...config.hosts.*`, `...config.gateway.*` | The three hostnames and the Gateway all routes attach to. |
| `...config.oidc.issuerURL`, `clientIDs`, `gatewayClientID` | The realm, the clients whose tokens the service accepts (the landing page client), and the confidential gateway client. |
| `...config.allowedHosts` | Git and Artemis hosts users may pass in. See [Templates and Pools](../platform/templates-and-pools.md). |
| `...config.sessionsPerUser` | Parallel sessions per user (default 3). |
| `...config.workspaces.*` | Storage class, size, retention, grace and the workspace limit per user. See [Storage and Workspaces](../platform/storage-and-workspaces.md). |
| `...config.placement.*` | Node selector, tolerations, affinity, node pool label, image prepull. |
| `...config.capacity.exhaustedAfter` | How long a session waits for room before it fails (default 45 s). |
| `...config.telemetry.otlpEndpoint` | OTLP endpoint for traces. |
| `...config.rateLimit.launchesPerMinute` | Launch rate per user (default 10). |
| `eduide-landing-page.config.instanceHost` | Optional. The instance host. When set, "Sign out" on the landing page signs out of the instance host first and then at Keycloak, so no login stays behind in the browser. |
| `eduide-landing-page.config.footerLinks.attribution.version` | The version in the landing page footer. The chart fills it from the landing page image tag. A value you set wins, and an empty value hides the version. |
| `templates` | The templates this installation offers, picked from the chart's `catalog`. See [Templates and Pools](../platform/templates-and-pools.md). |

Image prepull on every IDE node (`placement.prepull.enabled`) matters: a cold start without it can wait for image pulls for a long time.

## 4. Install

```bash
helm upgrade --install eduide $EDUIDE_CHART --version $EDUIDE_VERSION \
  --namespace eduide-<deployment> -f values.yaml
```

The chart installs the operator, the service (2 replicas), authz (2 replicas), the landing page, PodDisruptionBudgets, RBAC, the Gateway, the SecurityPolicy, the NetworkPolicies, the `/oauth2/` route, the configuration, and the templates and pools.
Unknown keys under `eduide-control-plane.config` make the binaries fail on start, so a typo shows up at once.

### Keycloak

[Setting Up Keycloak](keycloak.md) walks through the realm, the clients, the admin role and the token check with screenshots.
The realm of the installation needs two clients:

| Use | Settings |
|---|---|
| Landing page | Public client (**Client authentication** off), valid redirect URI `https://<service host>/*`, web origin `https://<service host>`. The client id goes into `oidc.clientIDs` and the landing page `keycloak.clientId`. |
| Gateway | Confidential client (**Client authentication** on), exactly one valid redirect URI `https://<instance host>/oauth2/callback`. The client id is `oidc.gatewayClientID` and the audience `authz` checks. Its secret goes into `eduide-oidc`. Never list it in `oidc.clientIDs`. |

The landing page signs in in the browser and has no secret, so its client must stay public. A confidential landing page client breaks every landing page login.
Do not use one public client for both: script in a session could then get a token that the API accepts, see [Separate gateway client](keycloak.md#separate-gateway-client). [Git accounts](../platform/git-accounts.md) require two clients.
The control plane still accepts one shared client. Installations that run with one split it as described there.

The tokens must carry the claim named in `oidc.userClaim` (default `preferred_username`), plus `name` and `email`. The default client scopes of Keycloak add them. [Mappers on the client](keycloak.md#6-mappers-on-the-client) keep the tokens smaller.
Envoy offers only the curves X25519 and P-256 for upstream TLS. If your identity provider accepts neither, the gateway login fails.
For that case the chart has a TLS bridge: set `oidcBridge.enabled: true`, `eduide-control-plane.oidc.providerBackendRefs: [{name: <release>-oidc-bridge, port: 443}]` and the endpoints `authorizationEndpoint`, `tokenEndpoint` and `endSessionEndpoint` (see the comment in the chart's `values.yaml`).

### HSTS

The service and the landing page send `Strict-Transport-Security: max-age=31536000; includeSubDomains`.
If the instance and webview hosts are not subdomains of the service host, set `config.security.hstsIncludeSubdomains: false` for the service and `hstsIncludeSubdomains: false` in the landing page config.

### Salt for pseudonymous ids

The chart generates a salt once and keeps it on `helm upgrade`. Traces, logs and the admin API show users as an HMAC with this salt.
authz also derives the key of its session cookie from it. Treat it as an authentication secret.
A renderer without cluster access (`helm template`, Argo CD) cannot look the Secret up and renders a new salt every time.
Then create the Secret yourself (key `salt`) and set `userSalt.secretName`.

## Verify

```bash
kubectl -n eduide-<deployment> get pods
kubectl -n eduide-<deployment> get idetemplate,idepool
kubectl -n eduide-<deployment> get networkpolicy
```

- Operator, service and authz pods are `Ready`.
- Each pool shows `idleReady` (column `Ready`) equal to `minIdle` after a minute.
- Open `https://<service host>/`, sign in, start a session, and check `kubectl -n eduide-<deployment> get idesession`.
- An unauthenticated request to `https://<instance host>/anything/` redirects to the login and never returns IDE content.
- NetworkPolicy smoke test: start a foreign pod in the namespace and confirm it cannot reach an IDE pod on port 8080 or 8081. From a terminal in a session, confirm that the node address on port 10250, the API server and a pod of another namespace do not answer.
  If they answer, the CNI does not enforce policies. Do not release the installation.

:::note Artemis links
From Artemis 10.8 ([ls1intum/Artemis#14702](https://github.com/ls1intum/Artemis/pull/14702)), Artemis passes the token and a repository URL with credentials in the URL fragment. Older Artemis versions pass them in the query (`?artemisToken`, `?gitUri`), which the landing page still accepts with a deprecation warning in the browser console.
For templates that Artemis starts, set `templateDefaults.gitUriAllowCredentials: true` (or `gitUriAllowCredentials` per template), so the repository URL may carry the student's token.
:::
