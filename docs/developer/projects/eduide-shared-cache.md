---
title: EduIDE Shared Cache
sidebar_label: EduIDE Shared Cache
---

# EduIDE Shared Cache

The **EduIDE Shared Cache** repository provides an HTTP build cache server for **Gradle** and **Bazel** on Kubernetes. It implements the Gradle HTTP build cache API and the Bazel HTTP remote cache (action cache and content-addressable store), so sessions and CI pipelines can share build outputs.

:::note Not in use
No installation runs the cache today, and the `eduide` 3.x chart does not deploy it. The Java and C language images still read `BUILD_CACHE_ENABLED` and `BUILD_CACHE_PUSH`, plus `BUILD_CACHE_URL` for Gradle (`images/java-*/gradle/remote-cache.gradle`) or `BAZEL_BUILD_CACHE_URL` for Bazel (`images/c/entrypoint.sh`) in [EduIDE](/developer/projects/eduide), so a session reaches the cache only when its template sets these variables.
:::

## Features

- **Storage in Redis 7.**
- **Two roles.** HTTP Basic authentication with a reader (read-only) and a writer (read and write).
- **Artifact validation.** Optional static analysis of uploaded Gradle entries: it checks the Java bytecode for forbidden API use (network, process execution, reflection, file system) before the entry enters the cache.
- **CAS integrity.** Optional hash check of Bazel CAS uploads.
- **Dependency proxy.** Optional Reposilite subchart that caches Maven and Gradle dependencies.
- **Observability.** Prometheus metrics, a Redis exporter sidecar and a ServiceMonitor.

The server is written in Go with [Gin](https://github.com/gin-gonic/gin) and `go-redis`. The Helm chart `eduide-shared-cache` and the `gradle-cache` image release together.

## API

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/ping` | GET | No | Liveness probe |
| `/health` | GET | No | Storage connectivity (readiness probe) |
| `/metrics` | GET | No | Prometheus metrics |
| `/gradle/:key` | GET, HEAD | reader or writer | Read or check a Gradle cache entry |
| `/gradle/:key` | PUT | writer | Store a Gradle cache entry (subject to artifact validation) |
| `/bazel/ac/:hash` | GET | reader or writer | Read a Bazel action cache entry |
| `/bazel/ac/:hash` | PUT | writer | Store a Bazel action cache entry |
| `/bazel/cas/:hash` | GET | reader or writer | Read a Bazel CAS blob |
| `/bazel/cas/:hash` | PUT | writer | Store a Bazel CAS blob (optional hash check) |

## Repository

[EduIDE/EduIDE-shared-cache](https://github.com/EduIDE/EduIDE-shared-cache)
