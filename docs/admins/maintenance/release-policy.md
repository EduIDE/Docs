---
title: Release and Version Policy
description: What a version number means, which components carry their own versions, and how a release reaches an installation.
---

# Release and Version Policy

## One version, one meaning

| Thing | Form | Example |
|---|---|---|
| git tag | `vX.Y.Z`, `vX.Y.Z-rc.N` for a release candidate | `v3.1.0` |
| chart `version` (`eduide` and `eduide-cluster`) | `X.Y.Z` | `3.1.0` |
| image tag | `X.Y.Z` | `3.1.0` |

The chart version is the platform version and is what an installation pins. The `eduide` chart pins the IDE images (its `appVersion`) and the control plane and landing page (its dependencies). The `eduide-cluster` chart pins the CRD chart.
Semantic versioning applies: a major version may change the values or need a migration, a minor version adds features, a patch version fixes.

## Components release on their own

| Component | Repository | Version |
|---|---|---|
| IDE images | EduIDE | Platform version |
| Control plane (operator, service, authz, agent, pool scaler, git-proxy, landing page) | EduIDE-control-plane | Platform version from 3.1.0 on (0.2.x up to EduIDE 3.0.3). One tag versions the images, its three charts (CRDs, control plane, landing page), the OpenAPI spec and the TypeScript client |
| `eduide` and `eduide-cluster` charts | EduIDE-Helm | Platform version |

A patch of one component does not rebuild the others, so the versions of the components can differ within one chart version. The chart says exactly which versions belong together.
The CRD version is `v1alpha1`, the REST API version `v1`. Changes within a version are additive. A breaking REST change needs `/api/v2` next to `v1`.

## Cutting a release

Each repository releases on its own, in this order: IDE images and control plane, then the charts.
The chart release is a manual run of the `release.yml` workflow in EduIDE-Helm. It checks that the pinned images exist for both architectures, publishes both charts, verifies that they can be pulled, and only then publishes the GitHub release, which creates the tag. A failed run leaves a draft, not a tag.
The release notes list what the chart version pins. A release deploys nothing.

## Moving an installation

1. Read the changelog of the control plane and the release notes of the chart.
2. Change `$EDUIDE_VERSION` and your values file. Keep both in Git, and review the rendered diff.
3. Upgrade, see [Upgrades](upgrades.md). Roll back with [Rollback](rollback.md).

Pin versions in production. A floating tag, for example `latest`, can change under you when a node pulls the image again.
For exams, pin IDE images by digest with a template's `tag`, for example `tag: 3.1.0@sha256:<digest>`.

## Security fixes

Security fixes ship as patch releases. Watch the releases of EduIDE-Helm, and upgrade production within your own policy window.
