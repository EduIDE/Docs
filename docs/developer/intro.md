---
title: Developer Overview
description: Project catalog, platform internals, API references and developer guides for EduIDE.
---

# Developer Overview

This section is for developers who work on EduIDE or integrate with it.

EduIDE 3.x runs on the Go control plane in [EduIDE-control-plane](https://github.com/EduIDE/EduIDE-control-plane).
It starts browser IDEs on Kubernetes, keeps the files of students and lets only the owner into a session.
Where a page describes behavior that is new in 3.1.0, it says so. Installations on chart 3.0.x do not have it.

:::info Institution independent
EduIDE is an independent product. Hosts, realms and node labels live in the values of each installation, not in the code. Where a page names a university, it is an example.
:::

Terms such as template, session and workspace are defined in the [glossary](/glossary).

## What lives here

- [Project overviews](/developer/projects/projects-overview) for the repositories of the EduIDE organization
- [Architecture](/developer/platform/architecture) and the technical boundaries of the control plane
- The [REST API](/developer/platform/api-specification) and the [Artemis link contract](/developer/platform/external-integration)
- Guides for [local development](/developer/guides/local-development), [contributing](/developer/guides/contributing), [deploying pull requests](/developer/guides/deploying-pull-requests) and [releases](/developer/guides/releases-and-dependencies)

## Start here

For the repository map, open the [Projects Overview](/developer/projects/projects-overview).
To understand how a session starts, read [Architecture](/developer/platform/architecture) and then [Session Prewarming](/developer/platform/session-prewarming).
