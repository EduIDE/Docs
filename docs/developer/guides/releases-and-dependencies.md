---
title: Releases and Dependencies
description: How the EduIDE repositories depend on each other and how a manual release runs.
---

# Releases and Dependencies

Every EduIDE release is made by hand: a dispatched `release.yml`, or in the control plane a version tag. A push to `main` publishes `main` and preview artifacts, never a release. This page shows which repository pins which, the release order, and how a release runs.

## Dependency graph

An arrow points from the consumer to the repository whose release it pins.

```mermaid
flowchart LR
  scorpio["scorpio<br/>Open VSX + vsix"]
  cp["EduIDE-control-plane<br/>images, 3 charts, client"]
  ide["EduIDE<br/>IDE images"]
  helm["EduIDE-Helm<br/>installation chart"]
  mannheim["EduIDE-image-mannheim<br/>image"]
  deploy["EduIDE-deployment<br/>environments"]

  ide -- "scorpio" --> scorpio
  ide -- "eduide-session (commit in BaseDockerfile)" --> cp
  helm -- "chart dependencies" --> cp
  helm -- "appVersion = IDE images" --> ide
  mannheim -- "EDUIDE_VERSION" --> ide
  deploy -- "chartVersion" --> helm
```

All repositories also use the org `.github` repository through moving refs (`@v1`, `@main`).

## The control plane release

One tag `vX.Y.Z` on a commit of `main` versions everything in EduIDE-control-plane. The tag push starts `images.yml` and `release.yml`. There is no dispatched release:

| Artifact | Where |
| --- | --- |
| Images `operator`, `service`, `authz`, `agent`, `git-proxy`, `usage-export`, `pool-scaler`, `landing-page` | `ghcr.io/eduide/eduide-control-plane/<name>:X.Y.Z` |
| Charts `eduide-control-plane-crds`, `eduide-control-plane`, `eduide-landing-page` | `oci://ghcr.io/eduide/eduide-control-plane/charts` |
| OpenAPI spec | `api/openapi/v1.yaml`, semantic spec version |
| TypeScript client `@eduide/control-plane-client` | `clients/typescript` (no workflow publishes it to npm yet) |
| GitHub Release `vX.Y.Z` | Created by `release.yml` after the charts, with the `CHANGELOG.md` section as notes |

Up to 0.2.5 the control plane had its own version line. Since 3.1.0 it carries the EduIDE version, and the installation chart pins the matching control plane charts.

The checklist is in [`docs/development/release.md`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/development/release.md) and the `release` skill of the repository. In short:

1. Pick the version. A breaking REST change is a new API version, not just a new tag.
2. `make generate`, `make verify-generate`, `make lint`, `make test` and `make e2e` pass. Wait for a green `ci-ok` of the push run on the release commit on `main`, because CI does not run on the tag.
3. Update `CHANGELOG.md`. Set the chart `version` and `appVersion` and the client version to the release version.
4. Ask the maintainer, then create the tag `vX.Y.Z` on a commit of `main`. Both workflows stop unless the tag matches and its commit is on `main`. Never force-push a tag.
5. `images.yml` builds, scans and pushes the images. `release.yml` pushes the charts and then creates the GitHub Release, and fails when the `CHANGELOG.md` section is missing. A release candidate takes the `Unreleased` section and may publish without notes. Watch them and act on failures.
6. Verify on a local kind cluster with the isolated `KUBECONFIG`.

Upgrade order for admins: the cluster chart `eduide-cluster` first per cluster (it carries the CRDs, additive only), then the installation chart per installation. State it in the release notes. Never roll a productive deployment during an exam period.

## The IDE images release

EduIDE releases the images with `release.yml`, run by hand with the version (`gh workflow run release.yml -f version=3.1.0`). It creates a draft GitHub Release from the `CHANGELOG.md` section, builds all images with the version as tag, checks that every image exists for amd64 and arm64 and then publishes the release.

The base image builds `eduide-session` from the control plane repository at the commit in `EDUIDE_SESSION_COMMIT` of `images/base-ide/BaseDockerfile`. Move that commit to the control plane release commit before you release the images.

## The installation chart

The installation chart `eduide` in EduIDE-Helm installs one installation per namespace. It depends on the control plane chart and the landing page chart, and its `appVersion` is the IDE image tag (`images.tag` defaults to it). Chart version and IDE version can differ: chart 3.1.1 pins IDE images 3.1.0. A bare install without overrides pins every image, so nothing floats. See the chart reference in [Installing](/admins/install/installing) for how admins install it.

EduIDE-deployment pins the chart version of each installation in `spec.platform.chartVersion` of `environments/<host>/env.yaml`.

## Release order

A repository releases after everything it pins.

1. Leaves: scorpio and EduIDE-control-plane.
2. EduIDE, because it pins Scorpio (Open VSX URL in `images/base-ide/package.json.patch`) and the control plane commit.
3. EduIDE-Helm and EduIDE-image-mannheim, because they pin the control plane charts and the IDE images.
4. Deployment pull requests that move `chartVersion` in EduIDE-deployment.

Skip every step that has no unreleased changes. A release of a leaf usually needs a new release of EduIDE, EduIDE-Helm and then a deployment pull request, because each pins the one before it.

## What each repository publishes

| Repository | Publishes | Tag format |
| --- | --- | --- |
| EduIDE-control-plane | Images, charts, spec and client | `vX.Y.Z` |
| scorpio | Open VSX extension, vsix release asset | `vX.Y.Z` |
| EduIDE | IDE images (`base`, both edition bases, the language images) | `vX.Y.Z` |
| EduIDE-image-mannheim | Image | `vX.Y.Z` |
| EduIDE-Helm | The installation chart `eduide` and the cluster chart `eduide-cluster` (OCI) | `vX.Y.Z` (chart version) |
| EduIDE-shared-cache | Chart `eduide-shared-cache` (OCI) and the `gradle-cache` image, both with the release version | `vX.Y.Z` |
| eduide-keycloak-theme | JAR and checksum release assets | `vX.Y.Z` |
| EduIDE-Browser-Extension | `open-in-eduide.zip` release asset | `vX.Y.Z` |
| EduIDE-deployment | Not released | none |

Use strict semver: a breaking change is a major release. Tags are `vX.Y.Z`, with `-rc.N` for release candidates. Release candidates never go to Open VSX.

## How a release runs in the other repositories

Each released repository has a release skill at `.claude/skills/release/SKILL.md`. Run it from Claude Code in that repository. Outside the control plane, the skill finds the changes since the last release, proposes a version, checks that every pin on another EduIDE repository points at its latest release, writes the changelog and opens a release pull request. After the merge, `release.yml` is dispatched with the version.

The shared `release.yml` creates a **draft** GitHub Release first, the repository's own jobs publish the artifacts, a `verify` job checks that every artifact exists, and only then the draft is published and the tag appears. A failed run leaves a draft and no tag. Fix the cause and use "Re-run failed jobs".

A tag or Release created with `GITHUB_TOKEN` does not trigger other workflows. This is why the publish jobs run from `release.yml` and not from `on: release`.

## CI checks every repository shares

- **Action pinning.** The control plane pins actions by commit SHA. The shared Renovate preset pins digests going forward.
- **Release inputs through `env:`.** Release workflows pass `inputs.version` to scripts through an environment variable, not by string interpolation into the shell.
