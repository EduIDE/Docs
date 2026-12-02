---
title: Adding an Installation
description: Standing up a further EduIDE installation for a course, department or university in the same cluster or another.
---

# Adding an Installation

An installation is one namespace with its own hostnames, OIDC realm and clients, templates and branding.
The CRDs are shared, so adding an installation to a cluster that already runs EduIDE 3.x needs no cluster-wide step.
Use the variables from the [Chart reference](installing.md).

## Checklist

1. **Hostnames.** Three names and DNS records, see [Hostnames and Certificates](certificates.md).
2. **Keycloak.** A realm with the clients from [Setting Up Keycloak](keycloak.md), and the admin role if you want the admin panel ([Admin Access](../security/admin-access.md)).
3. **Namespace and secret.** `kubectl create namespace eduide-<deployment>` and the gateway client secret, see [Installing EduIDE](installing.md#2-namespace-and-gateway-secret).
4. **Values file.** Copy the values file of an existing installation and change `config.deployment`, hosts, realm, clients, `allowedHosts`, templates and branding. Keep the values file in Git, without secrets.
5. **Install.**

```bash
helm upgrade --install eduide $EDUIDE_CHART --version $EDUIDE_VERSION \
  --namespace eduide-<deployment> --create-namespace -f values.yaml
```

6. **Verify** with the checks at the end of [Installing EduIDE](installing.md#verify), including the NetworkPolicy smoke test.

## Things that differ per installation

Paths below `config` and `networkPolicy` belong to the `eduide-control-plane` block of the values.

| Setting | Why |
|---|---|
| `config.deployment` | Label in metrics and traces. Unique per cluster. |
| `config.hosts.*` | Three own hostnames. |
| `config.oidc.*` | Own realm or clients. |
| `config.allowedHosts` | The Git and Artemis hosts of this course. |
| Landing page `legal`, `config.title` | Imprint, privacy policy and title are the institution's own texts. |
| `templates` and their `pool` | Which templates and how many idle instances. |
| `networkPolicy.sessionEgressExtraDeny` | Pod and node ranges of the cluster, if public. |

Quotas, the node pool and the monitoring namespace are cluster facts. Reuse them from a working installation on the same cluster.
If you keep installations in a deployment repository, one directory per installation with its values file is enough.
Do not deploy a production installation during an exam period of another one on the same cluster without checking capacity.
