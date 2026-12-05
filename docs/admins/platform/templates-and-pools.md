---
title: Templates and Pools
description: Which IDEs an installation offers, how templates are defined in the chart values, and how pools keep start times short.
---

# Templates and Pools

A template (`IDETemplate`) is a kind of IDE: image, resources, port, environment variables, timeouts, persistence and the allowlist for launch data.
A pool (`IDEPool`) keeps idle instances of one template, so a session claims one instead of starting a pod.
The `eduide` chart renders both from the values. Edit the values and run `helm upgrade`; do not edit the objects by hand.

Templates replace the app definitions of EduIDE 2.x.

## Editions

Every language image comes in two editions:

| Edition | Template name | Listed | For |
|---|---|---|---|
| `artemis` | `java-17`, `python`, ... | No | Artemis courses. Includes the Artemis extension. Started from Artemis links |
| `standalone` | `java-17-standalone`, ... | Yes | Everyone else. Users pick a start tile on the landing page |

Languages: Java 17, Java 25, Python, JavaScript, C, Rust, Go.
The chart carries a catalog of all of them, so a `templates` entry only names a template and overrides what differs.

## Choosing templates

```yaml
templates:
  java-17-standalone:
    pool: {minIdle: 1, maxInstances: 5}
  python-standalone: {}
  java-17:                # artemis edition, unlisted
    pool: {minIdle: 1, maxInstances: 5}
```

| Key | Meaning |
|---|---|
| `displayName`, `image`, `tag` | Display name, image, image tag (digest pin allowed: `tag: 3.1.0@sha256:...`). An empty tag falls back to `images.tag`, then to the `appVersion` of the chart (3.1.0 for chart 3.1.1) |
| `listed` | `true`: a start tile on the landing page. `false`: only by name through Artemis links and the API |
| `resources`, `port`, `placement` | Pod resources, IDE port, node placement |
| `buildSystems` | Starter projects a session may pick (launch data key `TEMPLATE`) |
| `timeouts`, `persistence`, `env`, `imagePullPolicy`, `gitUriAllowCredentials` | Usually set once in `templateDefaults`, can be overridden per template |
| `pool` | `minIdle` and `maxInstances`. No pool means every session starts cold |

An unlisted template still shows its name and logo in "Your sessions".
`templateDefaults` applies to every template first: resources, user id 101, timeouts (idle 60 minutes, warning 50 minutes, maximum 24 hours) and persistence (`none` and `volume` allowed, default `none`).

## Pools

| Field | Owner | Meaning |
|---|---|---|
| `minIdle` | you, in the values | Floor of idle instances |
| `maxInstances` | you | Ceiling for idle plus claimed instances |
| `targetIdle` | the pool scaler | Current target. The chart never renders it |

The operator keeps the larger of `minIdle` and `targetIdle` idle, at most `maxInstances` minus the claimed ones, and 0 while the node pool is under capacity pressure.
A warm start claims an idle instance and takes under 2 seconds. A cold start creates a pod.
Sessions with a saved workspace always start cold.
Turn on image prepull (`eduide-control-plane.config.placement.prepull.enabled`) so cold starts and new idle instances do not wait for image pulls.

### Pool scaler

The pool scaler raises and lowers `targetIdle` from demand it reads from Prometheus and, optionally, Artemis. Enable it with `eduide-control-plane.poolScaler.enabled`.

| `poolScaler.mode` | Effect |
|---|---|
| `shadow` (default) | Computes and exports decisions, changes nothing |
| `active` | Writes `targetIdle` |

`poolScaler.config.poolLimits.<pool>.{floor,ceiling}` bounds it per pool. The floor is never below `minIdle`.
Per pool, the annotation `eduide.github.io/scaler-mode` (`shadow`, `active` or `off`) overrides the global mode. `eduide.github.io/scaler-override=<n>` pins a fixed target until you remove the annotation.
For an emergency scale without the scaler, set its mode for the pool to `off` first, otherwise an active scaler overwrites your value:

```bash
kubectl -n eduide-<deployment> annotate idepool <pool> eduide.github.io/scaler-mode=off --overwrite
kubectl -n eduide-<deployment> scale idepool <pool> --replicas=<n>
```

The scale subresource sets `targetIdle`. A value above `maxInstances` is rejected.

## Launch data and allowed hosts

Users and Artemis pass launch data such as a repository URL or an Artemis token. Each template lists the keys it accepts (`injectableKeys`), with a format check per key.
Unknown keys answer HTTP 400. `GIT_URI` and `ARTEMIS_URL` must be `https` and their host must appear in `config.allowedHosts`. A [Git account](./git-accounts.md) provider host counts as allowed for `GIT_URI` only.
Add every Git and Artemis host your users need, and nothing else.
`gitUriAllowCredentials: true` lets the repository URL carry user info, which Artemis uses to pass the student's token.
Set it only for templates that Artemis opens. See [Session Hardening](../security/session-hardening.md).

:::note Artemis
From Artemis 10.8 on ([ls1intum/Artemis#14702](https://github.com/ls1intum/Artemis/pull/14702)), Artemis puts the Artemis token and a repository URL with credentials into the URL fragment instead of the query. Older Artemis versions pass them in the query, which the landing page still accepts (deprecated). Cloning from Artemis works with both.
:::

## Checking

```bash
kubectl -n eduide-<deployment> get idetemplate,idepool
kubectl -n eduide-<deployment> get idepool <pool> -o jsonpath='{.status}{"\n"}'
```

The pool is warm when `idleReady` reaches the target. The control plane reads image metadata (logo, starter projects, included tools) from the OCI annotation `io.eduide.template` of the image; the condition `ImageMetadata` on the template tells why it is empty.
