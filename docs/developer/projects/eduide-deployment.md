---
title: EduIDE Deployment
sidebar_label: EduIDE Deployment
---

# EduIDE Deployment

The **EduIDE Deployment** repository describes every installation and deploys it with GitHub Actions and Helm. It holds no application code and no chart templates: the charts come from [EduIDE-Helm](https://github.com/EduIDE/EduIDE-Helm) through the OCI registry `ghcr.io/eduide/charts`.

## Layout

| Path | Content |
| --- | --- |
| `clusters/<name>.yaml` | A cluster: storage, gateway class, runner |
| `environments/<host>/env.yaml` | How an installation is deployed: cluster, namespace, stack, chart version |
| `environments/<host>/values.yaml` | How the chart is configured for it: hosts, gateway routing, Keycloak, branding |
| `environments/_base-go.yaml` | Chart values shared by all installations on the Go stack (3.x) |
| `environments/_base.yaml` | Chart values shared by installations on the Java stack (2.x) |
| `schemas/` | JSON schemas for the manifests |

Each installation is one namespace on one cluster and is named after its host name. `spec.platform.stack` in `env.yaml` picks the stack. All installations run the Go stack except Mannheim, which still runs the Java stack.

## Workflows

| Workflow | Does |
| --- | --- |
| **Deploy environment** (`deploy-dispatch.yml`) | Deploys one installation by hand, optionally with preview tags, see [Deploying Pull Requests](/developer/guides/deploying-pull-requests) |
| **Deploy e2e and test** (`deploy-e2e.yml`) | Deploys the e2e installation after a push to `main` that touches installations, clusters, scripts or deploy workflows, and on a `component-main-updated` dispatch. It is the only installation that follows `main`. |
| **Deploy staging** (`deploy-staging.yml`) | Deploys staging by hand |
| **Rollback** (`rollback.yml`) | Undoes a bad deploy |
| **Bootstrap cluster** (`bootstrap-cluster.yml`) | Installs the cluster part (on the Go stack the CRD chart) |
| **Validate environments** (`validate.yml`) | Validates the schemas and renders every installation |

Every deploy checks which cluster it reached, shows a `helm diff`, runs `helm upgrade --wait --atomic` and prints a summary read back from the cluster. A deploy of e2e then calls the functional tests of [Theia Scale Tests](/developer/projects/theia-scale-tests).

Secrets such as the kubeconfig and the OIDC client secret live in GitHub Environments, never in a file. Production moves only when someone bumps `chartVersion` in its `env.yaml` (or ticks the Renovate bump) and then runs **Deploy environment**. Merging alone deploys nothing.

## Repository

[EduIDE/EduIDE-deployment](https://github.com/EduIDE/EduIDE-deployment)
