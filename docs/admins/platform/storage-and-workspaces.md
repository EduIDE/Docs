---
title: Storage and Workspaces
description: Temporary sessions and saved workspaces, the storage class, quotas, and when saved workspaces are deleted.
---

# Storage and Workspaces

A session runs with a workspace or without one. A template allows one or both start modes:

| Mode (`persistence`) | Name for users | Storage | Start |
|---|---|---|---|
| `none` | Temporary session | The container filesystem. Gone when the session stops | Warm or cold |
| `volume` | Saved workspace | A PersistentVolumeClaim, owned by an `IDEWorkspace` | Always cold |

The default mode is `none`. A user who starts a saved workspace again gets the same files.
A saved workspace never uses the pool, because Kubernetes cannot attach a volume to a running pod.

## Storage class and size

```yaml
eduide-control-plane:
  config:
    workspaces:
      storageClassName: standard
```

Further keys under `workspaces`: `defaultSize` (default `1Gi`), `retention`, `grace` and `perUser` (default 20 workspaces per user).
A template can set its own `persistence.size` and `persistence.mountPath` (default `/home/project`).

## Retention

The operator deletes saved workspaces a while after their last use. No separate cleanup job runs.

- `status.lastUsed` is set when a session starts and when it stops. A workspace with a running session never expires.
- `workspaces.retention` is 14 days by default. Values are Go durations such as `336h`; `14d` is rejected.
- `spec.retention` of an `IDETemplate` overrides it, and `spec.retention` of an `IDEWorkspace` overrides both. The `eduide` chart renders no template retention.
- After the retention the workspace turns `Expired`. After the grace period (`workspaces.grace`, default 24 hours) the claim and the object are deleted.
- The landing page warns three days before the deletion. Starting the workspace again extends it.
- The annotation `eduide.github.io/retain=true` on an `IDEWorkspace` cancels expiry.

```bash
kubectl -n eduide-<deployment> get ideworkspace
kubectl -n eduide-<deployment> annotate ideworkspace <name> eduide.github.io/retain=true
```

Tell users the retention in your course material. After the deletion the data is gone.

## Quotas and limits

All keys are under `config`.

| Limit | Default | Effect |
|---|---|---|
| `sessionsPerUser` | 3 | More starts answer `session-limit-reached` (409) with the list of running sessions |
| `workspaces.perUser` | 20 | More answer `workspace-limit-reached` (409) |
| `rateLimit.launchesPerMinute` | 10 | More starts per user and minute answer `rate-limited` (429) |

Plan cluster quotas for the worst case: `maxInstances` of all pools plus cold sessions, times the template limits.
If the storage quota of the namespace is exhausted, new workspaces stay `Pending`. The admin panel shows the requested size per workspace and the namespace storage quota if one exists.

## Lost volumes

If the claim of a saved workspace disappears, for example by a manual delete, the workspace shows `Ready=False` with reason `VolumeLost`. See [Incident Response](../operations/incident-response.md#workspace-volume-lost).
