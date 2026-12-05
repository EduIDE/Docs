---
title: What Instructors Can Choose
description: The choices an instructor has in EduIDE 3.x, and which ones the admins make.
---

# What Instructors Can Choose

Some choices are yours. Others the admins make in the installation. Ask early.

## Templates: listed or unlisted

A template is a kind of IDE: a language image with its settings.

- **Listed** templates appear as a tile on the landing page. Use them for practice and open courses.
- **Unlisted** templates have no tile. Students reach them only from an Artemis link. The Artemis editions are unlisted by default.

## Saved workspace or temporary session

Each template allows a start mode.
A saved workspace is kept after the session ends, a temporary one is not.
A saved workspace that students start without a repository belongs to one starter project: "Node.js", "Web" and "Empty project" each give a separate workspace, and picking the same one again resumes it.
**Your sessions** names such a workspace after its starter project.
Choose saved workspaces for multi-day work and temporary ones for short labs and exams where nothing should remain.

## Retention

A saved workspace is deleted a number of days after its last use.
The default is 14 days, and the admins can change it.
Pick a value that covers the gaps in your course, for example a term break.
The platform shows the deletion date to students and warns them 3 days before.

## Pools for lab starts

A pool keeps idle instances ready, so the first students start almost at once.
Pools apply to sessions without a saved workspace.
Sessions with a saved workspace always start cold, which takes longer.
Tell the admins the time and the number of students before a lab, so they can raise the pool for that day.

## Artemis links

Artemis opens the landing page with the template name and passes the access token, and the repository URL when it carries credentials, in the URL fragment (after `#`), so they stay out of server logs and the browser history.
The query holds only non-secret values such as the template and the Artemis URL.
This needs Artemis 10.8 or later.
The repository host must be on the installation's list of allowed hosts, or the start fails with an error that names the host.
Older Artemis versions put the token and the repository URL in the query. Such links still work, but they are deprecated.

## Starting level

Put `.vscode/eduide.json` into the exercise template, or set **Starting experience level in the Online IDE** in the Artemis exercise (Artemis 10.4 or later), to set the starting experience level.
See [Customizable Features](../course-evaluation/customizable-features.md#experience-levels).

## Run and debug entries

Put `.vscode/tasks.json` and `.vscode/launch.json` into the exercise template to fill the Run and Debug buttons.
See [Run and Debug Configurations](run-and-debug-configurations.md).

## What you cannot choose

- The set of languages is fixed by the published images. A university can build its own image from an edition image. Ask the admins.
- Timeouts and the number of running sessions per student. The admins set them per installation or template.

Admins find the settings in the [admin guide](/admins/platform/templates-and-pools).
