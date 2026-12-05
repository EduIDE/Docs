---
title: EduIDE Control Plane
sidebar_label: EduIDE Control Plane
---

# EduIDE Control Plane

[EduIDE-control-plane](https://github.com/EduIDE/EduIDE-control-plane) is the platform of EduIDE 3.x. A student clicks an exercise in Artemis or picks a template on the landing page, and a few seconds later the IDE opens in the browser with the exercise cloned. The repository is a monorepo under the [EPL-2.0 license](https://github.com/EduIDE/EduIDE-control-plane/blob/main/LICENSE).

## What it contains

| Path | Content |
| --- | --- |
| `cmd/`, `internal/` | The Go binaries `operator`, `service`, `authz`, `agent`, `git-proxy` (from 3.1.0) and `usage-export` |
| `api/` | The contracts: CRD types, the REST API ([`openapi/v1.yaml`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/api/openapi/v1.yaml)) and the agent protocol |
| `pool-scaler/` | The pool scaler, its own Go module |
| `landing-page/` | The landing page with the status page and the admin panel. It is installable as an app (`public/manifest.webmanifest`); sessions then open in the app window, where the IDE gets Ctrl/Cmd+W and the other browser shortcuts |
| `extensions/eduide-session/` | The IDE extension that receives the launch data and reports activity |
| `clients/typescript/` | The generated TypeScript client of the REST API |
| `charts/` | Helm charts for the CRDs, the control plane and the landing page |
| `test/` | End-to-end tests on kind with a fake IDE and a fake Git provider, and scale tests on kwok |
| `docs/` | Architecture, ADRs, contracts, operations, development |

`usage-export` writes aggregated, anonymous usage data from Prometheus, see [`docs/operations/usage-export.md`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/operations/usage-export.md).

See [Architecture](/developer/platform/architecture) for how the parts work together, [Contributing](/developer/guides/contributing#rules-of-the-control-plane-repository) for the rules of the repository and [Local Development](/developer/guides/local-development) for setup and commands.

## Releases

One tag `vX.Y.Z` versions the images, the charts, the OpenAPI spec and the TypeScript client. Since 3.1.0 the control plane carries the EduIDE version. See [Releases and Dependencies](/developer/guides/releases-and-dependencies).
