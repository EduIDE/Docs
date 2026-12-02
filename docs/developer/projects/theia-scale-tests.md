---
title: Theia Scale Tests
sidebar_label: Theia Scale Tests
---

# Theia Scale Tests

The **Theia Scale Tests** repository holds Playwright tests that use an EduIDE 3.x installation the way a class does: log in on the landing page, start sessions from the listed templates and work in the IDE.

## Test suites

| Playwright project | Tests |
| --- | --- |
| `functional`, `platform` | Functional tests of the landing page and the IDE |
| `scale` | Many parallel sessions under one account (`NUM_INSTANCES`) |
| `benchmark` | Latency benchmarks of one template |
| `artemis` | Starts from Artemis exercises |
| `unit` | Pure helper tests, no installation needed |
| `local` | Tests against a local IDE on `localhost` |

Artillery runs the load tests at larger scale, and the `mcp` folder holds tests for AI features through MCP. A spec whose template or starter project the installation does not offer is skipped.

## Where the tests run

CI runs lint, the typecheck and the unit tests on every pull request and push. After each deploy of the e2e installation, EduIDE Deployment calls `functional-tests.yml`, but its e2e job is switched off: the Keycloak of the test installations blocks GitHub-hosted runners. Run the functional suite from a machine inside the allowed network, as the [README](https://github.com/EduIDE/theia-scale-tests#run-the-e2e-suite-locally) describes.

The control plane has its own end-to-end suite on kind, see [Local Development](/developer/guides/local-development).

## Repository

[EduIDE/theia-scale-tests](https://github.com/EduIDE/theia-scale-tests)
