---
title: Customizable Features
description: What parts of EduIDE can be adapted to the needs of a specific course.
---

# Customizable Features

EduIDE is not one fixed IDE setup. The IDE students get can be prepared for the course before they log in.

## The IDE Image

The image that runs the IDE is the main customization point.
A university builds its own image from one of the published edition images (`<language>-artemis` or `<language>-standalone`), and the admins offer it as a template.
The template repository for such an image is [EduIDE-image-mannheim](https://github.com/EduIDE/EduIDE-image-mannheim).

An image can bring:

- language runtimes, compilers and interpreters
- build tools, package managers and CLI utilities
- editor settings and preinstalled extensions
- starter projects with run and debug configurations

So students start with the exact toolchain version of the course, its settings and its helper tools, instead of configuring them on their own machines.

## Run and Debug

An exercise can ship its own run and debug entries, so students do not configure them from scratch.
See [Run and Debug Configurations](../course-operations/run-and-debug-configurations.md) for the files and examples, and for how an exercise sets the level of each task.

## Experience Levels

EduIDE shows students more or less of the IDE, in three levels:

| Level | What students see |
|---|---|
| **Beginner** | Explorer, Search and Problems, plus the Artemis view in Artemis sessions. One labelled **Run** button, a short menu bar, no debugger |
| **Advanced** | Adds source control, tests, the build tool, the output panel and the terminal. Still no debugger |
| **Expert** | The full IDE, including the debugger and the full task list |

Levels exist for every language: Java, C, Python, JavaScript, Rust and Go.
Students can switch level at any time from the status bar or the **Experience Levels** menu, and the change applies immediately, without reloading.

The tasks offered by the **Run** button in the toolbar follow the level. In the starter projects:

- **Beginner** offers Run, which builds and runs the program (Start in the Web starter project).
- **Advanced** adds Lint for Python, Vet for Go, Clippy for Rust and Valgrind for C.
- **Expert** offers the full task list, including Build and Test.

An exercise brings its own `tasks.json` and can set the level of each task, so its list can differ. See [Run and Debug Configurations](../course-operations/run-and-debug-configurations.md).

An exercise can choose the level students start at. Put a file named `.vscode/eduide.json` into the exercise template:

```json
{ "level": "beginner" }
```

In Artemis 10.4 or later you can instead set **Starting experience level in the Online IDE** in the exercise, below the online IDE image.
Artemis then writes this file into every student repository it creates afterwards.

The file sets the starting level only. Once a student picks a level themselves, their choice wins over the file. The choice is stored in the session, so a new session starts from the file again. The file cannot lock students to a level.

Without the file, students start at **Expert**. The level is a setting inside the session, so it resets to the starting level in every new session, also with a saved workspace.

Beyond the three levels, the **Customize** panel (**Experience Levels**, then **Customize Individual Elements**) switches single elements on or off, for example spelling hints, Clippy lints for Rust, the linter findings, the Maven view or the workspace mode in the status bar.

![Customize panel](/img/instructor/customize-panel.png)

## Starter Projects

For students who start a language themselves, the image ships starter projects, for example Maven or Gradle for Java, Make or Bazel for C, and Cargo for Rust.
A starter project is a small example project with its tasks for running and testing it.
Students pick one when they start a tile on the landing page.
Exercises started from Artemis bring their own files, so no starter project applies.
See [Languages and Starter Projects](/student/getting-started/languages-and-templates) for the list.

## Formatting and Spell Checking

Every image includes Error Lens, EditorConfig support and a spell checker for English and German.
The spell checker is off by default. A repository turns it on with `"cSpell.enabled": true` in `.vscode/settings.json`.
In Python, Ruff formats files on save at the Beginner and Advanced levels, also for Artemis submissions. Expert, the default without `.vscode/eduide.json`, leaves format on save off.

## Limits

Deep customization does not make every workflow equally easy or advisable.
When you evaluate EduIDE, do not judge only the default demo template. Ask what a template prepared for your course would look like, because that is where most of the value comes from.
