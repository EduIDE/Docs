---
title: Start from Artemis
description: Open your exercise in EduIDE directly from Artemis.
---

# Start from Artemis

Use this path when you begin from an Artemis exercise page.

:::note Artemis version
Artemis passes your repository and access token to EduIDE from Artemis 10.8 on.
With an older Artemis server, EduIDE starts but may not clone the exercise, and you have to clone it yourself.
Ask your tutor if the exercise does not clone.
:::

## 1) Start the exercise

Open your exercise in Artemis and click **Start exercise**.

![Start exercise in Artemis](/img/student/getting-started/artemis-01-start-exercise.png)

## 2) Open the online IDE

In the repository section, click **Open online IDE**.

![Open online IDE from Artemis](/img/student/getting-started/artemis-02-open-online-ide.png)

If you are not signed in to EduIDE yet, the login page appears first. Sign in, and the exercise starts.

## 3) If you see an error about the repository host

EduIDE only opens repositories from hosts that your installation trusts, usually your university's Artemis.
If you see "Repositories from ... cannot be opened here", do not try to work around it.
Ask your tutor.

## 4) Wait for the clone

EduIDE clones your repository into the empty workspace.
A **Preparing your workspace** notification shows the steps.
The notification never shows passwords or tokens.
If the project folder already holds the exercise repository, EduIDE keeps it and skips the clone.
If it holds other files, EduIDE keeps them, clones nothing and shows the warning "The exercise was not cloned because this workspace already contains files".
Push or back up your work first, then start a new session to get the exercise. Empty the project folder only when nothing in it is needed.

In Java exercises with Gradle, the IDE prepares Gradle in the background, so your first build is faster.

## 5) Use one browser tab

Keep the IDE open in one tab.
If you open the same session in a second tab, it shows the same files and does not download your exercise again.

## 6) Come back after a break

Exercises from Artemis can use a saved workspace or a temporary one, depending on your installation.
The status bar shows which.
With a saved workspace, open the landing page and click **Start** on your exercise under **Your sessions**, or start the exercise from Artemis again.
With a temporary session, starting again gives you a new session with only the work you pushed before.
See [When Your Session Ends](./session-timeout.md).

## Next step

When the IDE opens, continue with the [IDE Tour](./workspace-tour.md).
