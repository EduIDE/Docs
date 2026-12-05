---
title: Evaluating Course Fit
description: Which types of courses are a good fit for EduIDE.
---

# Evaluating Course Fit

EduIDE is most useful for courses where the browser IDE is part of the teaching value, not just a deployment detail.

## Strong fit

EduIDE is usually a strong fit when:

- students struggle with local setup and toolchain drift
- many students need a consistent toolchain
- exercises depend on non-trivial tooling that is hard to install locally
- instructors want a predictable IDE during labs, tutorials, or exams
- fast onboarding matters more than local IDE freedom
- the course already uses or seriously evaluates Artemis

## Artemis integration

EduIDE integrates with Artemis through its Artemis and Scorpio extensions.
Artemis opens the exercise in the Artemis edition of the IDE and passes the repository and an access token to it.
From Artemis 10.8 on, these travel in the URL fragment, so they stay out of server logs.

If Artemis is already part of the course, or under evaluation, EduIDE fits more naturally than a generic hosted IDE: exercise, IDE and submission sit in one workflow.

## Mixed fit

EduIDE may still work, but should be evaluated carefully, when:

- students are expected to use custom local tools extensively
- advanced hardware access is part of the course
- offline work is common
- the course relies on highly specialized desktop integrations

## Weak fit

EduIDE is usually a weak fit when:

- local-first workflows are a core learning objective
- students need unrestricted machine-level access
- the course depends heavily on native GUI tooling
- the teaching concept assumes continuous offline availability

## Main question for instructors

The key question is not "can EduIDE run our code?" but "does a managed browser IDE improve the course enough to justify its constraints?"
