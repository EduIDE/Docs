---
title: Projects Overview
description: Overview of the repositories that make up the EduIDE ecosystem.
---

# Projects Overview

These repositories in the [EduIDE organization](https://github.com/EduIDE) make up the platform, the IDE images, the installations and the tooling around them.

## Platform

- [EduIDE-control-plane](/developer/projects/eduide-control-plane): The Go control plane with operator, service, authz, agent, pool scaler, git-proxy, landing page and the `eduide-session` extension.
- [EduIDE](/developer/projects/eduide): The IDE and its language images, each in an `artemis` and a `standalone` edition.
- [EduIDE-Helm](https://github.com/EduIDE/EduIDE-Helm): The installation chart `eduide` (one per installation) and the cluster chart `eduide-cluster`.
- [scorpio](https://github.com/EduIDE/scorpio): The IDE extension that prepares a workspace (clone, starter projects, Gradle warmup).
- [eduide-keycloak-theme](https://github.com/EduIDE/eduide-keycloak-theme): The Keycloak login and email theme.
- [EduIDE-Browser-Extension](https://github.com/EduIDE/EduIDE-Browser-Extension): Experimental browser extension that adds **Open in EduIDE** to Git hosts.
- [.github](https://github.com/EduIDE/.github): Reusable workflows and the Renovate preset of the organization.

## Operations and tooling

- [EduIDE Deployment](/developer/projects/eduide-deployment): The installations and the deploy workflows.
- [EduIDE Image Mannheim](/developer/projects/eduide-image-mannheim): An installation-specific image derived from an edition image.
- [EduIDE Shared Cache](/developer/projects/eduide-shared-cache): Shared Gradle and Bazel build cache.
- [Theia Scale Tests](/developer/projects/theia-scale-tests): Functional and load tests against an installation.
- [dashboard](https://github.com/EduIDE/dashboard): Open pull requests, issues and release state of all public EduIDE repositories.

## Archived

EduIDE 3.x replaces the Java stack (chart 2.x) with the Go control plane. Only the Mannheim installation still runs the Java stack. These repositories are archived:

| Repository | Replaced by |
| --- | --- |
| EduIDE-Cloud (operator, REST service, conversion webhook, session monitor) | The operator, service, authz and agent of the control plane |
| EduIDE-Landing-Page | The landing page of the control plane |
| EduIDE-data-bridge | The `eduide-session` extension |
| workspace-garbage-collector | The workspace expiry of the operator, see [Session Lifecycle](/developer/platform/session-lifecycle#expiry-of-saved-workspaces) |
| EduIDE-pool-scaler | The pool scaler of the control plane |
| EduIDE-lsp-extension | Not replaced. The IDE images do not use a remote language server. |

The login proxy sidecar per session is gone too. The gateway does the login and the owner check, see [Architecture](/developer/platform/architecture#access-to-a-session).
