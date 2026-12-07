---
title: What Changed in 3.0
description: What instructors, students and admins notice in EduIDE 3.0.0.
---

# What Changed in 3.0

EduIDE 3.0.0 replaces the platform that starts and stops sessions.
The IDE still runs in the browser, but the landing page, the session handling and the way Artemis opens an exercise are new.
Read this page before the semester starts.

## For your students

- **A new landing page.** After login, **Your sessions** lists everything a student started, and **Start new** shows one tile per template. Each tile says how long a start takes and whether it starts a saved workspace or a temporary session.
- **Saved workspaces and temporary sessions.** A temporary session deletes its files when the session ends. A saved workspace keeps them and is deleted after a number of days without use (14 by default).
- **Resume and delete from one place.** Students continue a session with **Start**, and delete one they no longer need. There is no separate stop button: a session stops by itself after inactivity.
- **Back to the landing page.** **File > Back to Landing Page** in the IDE (**Back to Start Page** in images before 3.1.0) returns to the landing page and keeps the session running.
- **Session timeouts.** After 50 minutes without input the IDE warns, after 60 minutes the session stops, after 24 hours it stops in any case. The landing page shows the stop time. Installations can change these values.
- **Seven languages, two editions.** Java 17, Java 25, Python, JavaScript, C, Rust and Go. Each language has an Artemis edition and a standalone edition.
- **Browser only.** The desktop (Electron) application is gone.
- **Status and legal pages.** A public status page and the privacy statement and imprint of your installation are linked in the footer.

## For you as an instructor

- **You choose what students see.** Templates can be listed (a tile on the landing page) or unlisted (reachable only from an Artemis link). See [What Instructors Can Choose](./lecturer-choices.md).
- **Pools for lab starts.** Admins keep idle instances ready, so a lab start is fast. Tell them the time and headcount.
- **Artemis links changed.** Artemis now passes the access token, and a repository URL with credentials, in the URL fragment instead of the query. That needs Artemis 10.8 or later. Links from an older Artemis still work, but they are deprecated.
- **Experience levels** (Beginner, Advanced, Expert) work for every language and switch without a reload. `.vscode/eduide.json` still sets the starting level, and Artemis 10.4 or later writes it from the exercise setting **Starting experience level in the Online IDE**.
- **Privacy.** Logs and traces use a pseudonymous user id. See [Privacy and Data](./privacy-and-data.md).

## For admins

The platform is a new control plane with new custom resources (`IDETemplate`, `IDEPool`, `IDESession`, `IDEWorkspace`), Envoy Gateway as the only entry, login at the gateway, and OpenTelemetry and Prometheus for observability.
It replaces the earlier Java stack, the separate login proxies per session, the data bridge, the workspace garbage collector and error reporting through Sentry.
See the [admin guide](/admins/intro) for installation, migration and upgrades.

## 3.1.0: Git accounts

EduIDE 3.1.0 adds Git accounts as an experimental feature. It is off by default.
Installations that enable it let students connect a GitHub or GitLab account once, pick their repositories on the landing page or open them from a link, and push without a token.
See [Open a Repository from a Link](./open-in-eduide-links.mdx#git-accounts), the [student guide](/student/learning/connect-git-account) and the [admin guide](/admins/platform/git-accounts).

## 3.2.0: install as an app and safer closing

- **Install as an app.** Students can install the landing page as an app in Chrome or Edge. In the app window, Ctrl/Cmd+W, +N and +Shift+T work in the IDE, and sessions open in the same window.
- **A question before the tab closes.** The browser now asks "Leave site?" when a student closes the IDE tab or presses Ctrl/Cmd+W. This is new and intended, not an error. Tell your students. In a browser tab, Alt+W closes the current file. See [Keyboard Shortcuts](/student/getting-started/keyboard-shortcuts).
- **Account switching works.** Students who sign out and in with another account no longer get a 403 when they open a session.
- **Version in the footer.** The landing page footer shows the release, for example "EduIDE 3.2.0".

Admins: see [Upgrades](/admins/maintenance/upgrades) for the new `instanceHost` value.
Release notes: [EduIDE 3.2.0](https://github.com/EduIDE/EduIDE/releases/tag/v3.2.0), [EduIDE-control-plane 3.2.0](https://github.com/EduIDE/EduIDE-control-plane/releases/tag/v3.2.0) and [EduIDE-Helm 3.2.0](https://github.com/EduIDE/EduIDE-Helm/releases/tag/v3.2.0).

## What stays the same

- Grading, feedback and course management stay in Artemis.
- Pushed work is safe. Unpushed work in a temporary session is not.
- The IDE is a real Theia-based IDE with a terminal, debugger and language servers.
