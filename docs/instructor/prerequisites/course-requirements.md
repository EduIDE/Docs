---
title: Course Requirements
description: What should be true before a course seriously considers EduIDE.
---

# Course Requirements

Before adopting EduIDE for a course, a few conditions should be true.

## Good prerequisites

- the course has a defined toolchain
- exercise setups can be standardized
- browser-based development is acceptable for the course format
- instructors and tutors accept a managed IDE they do not control themselves
- the course team can run a realistic pilot before broad rollout

## Artemis

A course that uses Artemis, or evaluates it seriously, is a good fit for EduIDE.
EduIDE integrates with Artemis through its Artemis and Scorpio extensions, so exercise and IDE form one workflow.
Artemis passes the repository and an access token to EduIDE, in the URL fragment from Artemis 10.8 on.

That alone is no reason to adopt EduIDE, but the fit is usually stronger with Artemis than with other learning platforms.

## Questions instructors should answer

- Which languages and tools are required?
- Which exercises need persistence between sessions? Temporary sessions lose their files at the end of a session, so ask the admins which templates offer saved workspaces.
- How important is local IDE freedom?
- Do students need capabilities that a managed IDE may restrict?
- Is the course willing to adapt some workflows to gain consistency?
