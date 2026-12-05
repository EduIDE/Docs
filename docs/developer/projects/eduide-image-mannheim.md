---
title: EduIDE Image Mannheim
sidebar_label: EduIDE Image Mannheim
---

# EduIDE Image Mannheim

The **EduIDE Image Mannheim** repository is TH Mannheim's IDE image for the course "PR2" (Java 25). It is also a GitHub template repository for deriving an installation-specific image from an [EduIDE](/developer/projects/eduide) edition image: `FROM` an edition image plus the few things one installation needs.

It is published as `ghcr.io/eduide/eduide-image-mannheim/java-25`.

:::note Built for the Java stack
The Mannheim installation still runs the Java stack (chart 2.x) and uses the image `eduide/thm-java-25` of the EduIDE 2.x build, not this one. The `Dockerfile` builds on the EduIDE test build `pr-221`, and the smoke test checks for the 2.x extensions `data-bridge` and `theia-cloud-monitor`. The repository has no release yet.
:::

## What it shows

- **Derive from an edition.** The `Dockerfile` starts `FROM ghcr.io/eduide/eduide/java-25-standalone:${EDUIDE_VERSION}`. Use `<language>-standalone` for installations without Artemis and `<language>-artemis` for Artemis installations. Keep Scorpio and, on EduIDE 3.x, the `eduide-session` extension in the image.
- **Add packages, extensions and settings.** Packages go in with `USER root` and `apt-get`. An extension is a vsix unpacked into `/home/theia/plugins/<extension id>`. The course settings (`user/settings.json`) are merged into the edition's settings, and the course wins. The course keybindings (`user/keymaps.json`) replace the edition's `keymaps.json`.
- **Build and test.** `build.yml` uses the shared build workflow of the organization and publishes multi-arch images. Every build runs `scripts/smoke-test.sh`: the IDE answers on port 3000, the required extensions are present, and `java` and `mvn` run.

## Versioning

The image tag is the release version of this repository, cut with `release.yml`. The EduIDE version it builds on is the `EDUIDE_VERSION` build argument of the `Dockerfile`, which Renovate bumps. Pushes to `main` publish `latest` and `latest-<sha7>`, pull requests `pr-<number>` and `pr-<number>-<sha7>`. Do not use `latest` in a cluster.

## Using the image in an installation

Add the image as a template in the installation's values. The installation chart turns an image name without a tag into `ghcr.io/eduide/<name>:<tag>`, where the tag is the template's `tag`, else `images.tag`, else the chart `appVersion`, so give the full path with a tag, for example `ghcr.io/eduide/eduide-image-mannheim/java-25:<version>`. See [Templates and Pools](/admins/platform/templates-and-pools).

A workspace belongs to a template. In an installation with saved workspaces, keep the template name and change only the image.

## Repository

[EduIDE/EduIDE-image-mannheim](https://github.com/EduIDE/EduIDE-image-mannheim)
