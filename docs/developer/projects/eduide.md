---
title: EduIDE
sidebar_label: EduIDE
---

# EduIDE

## Overview

The **EduIDE** repository builds the IDE and the images that students use. The IDE is an [Eclipse Theia](https://theia-ide.org/) browser application. There is no desktop (Electron) build. The control plane starts these images as session pods, see [EduIDE Control Plane](/developer/projects/eduide-control-plane).

## Images and editions

The images stack in three layers:

```
base                    Theia, Scorpio, eduide-session
 |- base-standalone     adds a git credential cache (cache --timeout=10800)
 |   '- <lang>-standalone
 '- base-artemis        adds the Artemis extension
     '- <lang>-artemis
```

Every language ships in two **editions**, published as `ghcr.io/eduide/eduide/<lang>-<edition>`:

- **`artemis`** carries the Artemis extension (with Iris) for exercises launched from Artemis.
- **`standalone`** has no Artemis extension. Students type their git credentials once, and the cache forgets them after three hours.

Both editions carry Scorpio and `eduide-session`, the same toolchain and the same starter projects.

| Language | Images |
| --- | --- |
| Java 17 | `java-17-artemis`, `java-17-standalone` |
| Java 25 | `java-25-artemis`, `java-25-standalone` |
| Python | `python-artemis`, `python-standalone` |
| JavaScript | `javascript-artemis`, `javascript-standalone` |
| C | `c-artemis`, `c-standalone` |
| Rust | `rust-artemis`, `rust-standalone` |
| Go | `go-artemis`, `go-standalone` |

The matrix of the `images` job in `.github/workflows/build.yml` is the source of truth for what is published. Haskell, OCaml and Swift are no longer published, and there are no per-university images. A university with its own needs derives an image `FROM` an edition image, see [EduIDE Image Mannheim](/developer/projects/eduide-image-mannheim).

Each language has one edition-agnostic `images/<lang>/ToolDockerfile` that takes the edition image as `BASE_IMAGE` and is built twice. The language images run on Ubuntu 26.04. Theia is built once in `base`, so adding a language never rebuilds the IDE.

In the installation chart, a template names an image. The artemis editions are usually unlisted templates that only Artemis links start. The standalone editions are listed and show as start tiles. See [Architecture](/developer/platform/architecture#domain-objects).

## The `eduide-session` extension

The base image ships the `eduide-session` extension, built from the [EduIDE-control-plane](https://github.com/EduIDE/EduIDE-control-plane) repository at the commit in the build argument `EDUIDE_SESSION_COMMIT` of `images/base-ide/BaseDockerfile`. The IDE contacts the agent in the pod on the loopback interface, receives the launch data and sends activity heartbeats. See [Session Prewarming](/developer/platform/session-prewarming#launch-data-reaches-the-ide).

`scripts/check-required-plugins.sh` runs in every `ToolDockerfile` and fails the build if a language patch removes `scorpio` or `eduide-session`.

## Starter projects

A starter project is an example project that Scorpio copies into an empty project folder. Starter projects live in `images/<lang>/templates/<id>/`, and the folder name is the id. Each has a `template.json` with `label`, `description` and `order`. The optional `"needsNetwork": true` marks a starter project whose tasks download on first use. A folder without `template.json` is ignored.

| Image | Starter project ids |
| --- | --- |
| `java-17-*`, `java-25-*` | `maven`, `gradle` |
| `c-*` | `make`, `bazel` |
| `python-*` | `python` |
| `javascript-*` | `node`, `web` |
| `rust-*` | `cargo` |
| `go-*` | `go` |

`*` is the edition. A launch asks for a starter project with the key `TEMPLATE`. Scorpio copies `/home/theia/templates/<id>` into the project folder only if it is empty and no `GIT_URI` is set.

Every language image writes `/opt/eduide/template.json` with its starter projects and installed tools. CI copies it into the OCI annotation `io.eduide.template`, which the operator reads to fill the template information of the landing page.

## HTML preview

Live Preview does not work in the cloud. The images use Theia's mini browser. Each `ToolDockerfile` sets `THEIA_WEBVIEW_EXTERNAL_ENDPOINT` and `THEIA_MINI_BROWSER_HOST_PATTERN` to `webview.{{hostname}}`, so webviews and previews share the fixed webview host that the gateway routes. Environment variables do not travel from the base image, so every `ToolDockerfile` repeats them. Locally, open the IDE through `localhost` (for example `http://localhost:3103`), not `127.0.0.1`, so the browser resolves `webview.localhost`.

## Features in the IDE

- **Start mode.** The status bar shows "Saved workspace" or "Temporary session". The IDE compares the device of the workspace folder with the device of `/`.
- **Back to landing page.** File > "Back to Landing Page" returns to the landing page of the installation. The session keeps running.
- **Experience levels.** Beginner, Advanced and Expert decide how much of the IDE a student sees. An exercise sets the starting level in `.vscode/eduide.json`. See [Customizable Features](/instructor/course-evaluation/customizable-features#experience-levels).
- **Image version.** **Help > About** shows the container image and the build revision.
- **Keyboard shortcuts in a browser tab.** Browsers keep Ctrl/Cmd+W, +N, +T, +Shift+T and Ctrl+Tab, so Theia binds Alt variants in the browser (Alt+W, Alt+N, Alt+Shift+T). `application.confirmExit` is `always` in `applications/browser/package.json`, so the browser asks before it closes the tab. In an installed app window (`display-mode` standalone, minimal-ui or window-controls-overlay) and in **View > Appearance > Full Screen with All Shortcuts** (Chrome and Edge, Keyboard Lock) the browser hands these keys over, and the context key `eduideNativeShortcuts` turns on Ctrl/Cmd+W, Ctrl/Cmd+N and Ctrl/Cmd+Shift+T. On Linux and Windows the terminal keeps Ctrl+W and Ctrl+N. A button at the right end of the menu bar enters and leaves that full screen, and a one-time tip explains it. The code is `theia-extensions/product/src/browser/native-shortcuts-contribution.ts`. Course keymaps (`keymaps.json`) can use `eduideNativeShortcuts` in a `when` clause. Students read [Keyboard Shortcuts](/student/getting-started/keyboard-shortcuts).

## Security

The Theia server has no authentication of its own, so every image binds it to `127.0.0.1:3000`. Only containers in the same pod reach it, which in a session is the agent. The agent accepts only requests with a valid instance token. Never widen that bind. The compose file overrides the hostname for local testing only. Never carry that into Kubernetes.

## CI checks

- `build.yml` builds `base`, both edition bases and then the language images. The release tooling reads the image names from the matrix of the job `images`, so keep that job name and the flat entries.
- The `smoke` job runs `scripts/smoke-test-image.sh <image> <edition>` on every image. It checks that the IDE answers on port 3000, that the required extensions are present, that the toolchain runs and that the Test task of every starter project passes without network. Starter projects marked `needsNetwork` run with network.
- The `Extension tests` workflow runs the unit tests of `theia-extensions/*` on pull requests.

## Local build

```bash
docker compose -f docker-compose.images.yml up --build java-17-standalone
```

Each service publishes its own port on `127.0.0.1`. Open the IDE at `http://localhost:3103/` so webviews and the HTML preview work. Pull requests publish images with the tag `pr-<number>`, see [Deploying Pull Requests](/developer/guides/deploying-pull-requests).

To add a language, copy `images/java-17` and follow the [walkthrough](https://github.com/EduIDE/EduIDE/blob/main/docs/how-to-build-ide-variants.md).

## Repository

[EduIDE/EduIDE](https://github.com/EduIDE/EduIDE)
