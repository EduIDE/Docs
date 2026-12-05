---
title: Session Management
description: Looking at, stopping and cleaning up sessions and workspaces with kubectl and the admin panel.
---

# Session Management

Sessions (`IDESession`) and workspaces (`IDEWorkspace`) are Kubernetes objects. Users start, open and stop their sessions and delete their workspaces on the landing page. Admins look at everything with `kubectl` and the admin panel.

## Admin panel

The panel is on the landing page for users with the admin role ([Admin Access](../security/admin-access.md)). It is read-only.
It lists sessions, workspaces, pools and templates, groups recent problems by error code and shows status warnings.
Owners appear only as a pseudonymous hash, never as a name.
To act on something, use `kubectl`.

## Looking at sessions

```bash
kubectl -n <ns> get idesession
kubectl -n <ns> describe idesession <name>
kubectl -n <ns> get idesession <name> -o yaml
```

| Field | Meaning |
|---|---|
| `status.phase` | `Pending`, `Starting`, `Ready`, `Failed` |
| `status.startStrategy` | `warm-ready`, `warm-starting`, `cold` |
| `status.errorCode`, `status.message` | Why a session failed |
| `status.lastActivity` | Last sign of use. Drives the idle timeout |
| `status.timestamps` | `claimed`, `podReady`, `agentReady`, `ready` |

Events on a session: `Claimed`, `Created`, `Ready`, `Ended`, `Reclaimed` and, as warnings, `Failed` with the code and `QuotaExceeded` when the namespace quota refused the pod.
Kubernetes keeps events for about an hour. A failed session object stays 10 minutes, so the landing page can show the error.

## Timeouts

A template sets three timeouts: idle (default 60 minutes), warning (50 minutes) and maximum session duration (24 hours). The IDE warns after the warning time without activity and shortly before the maximum. When the idle timeout or the maximum fires, the operator stops the session and deletes the pod.
The files of a temporary session are gone at that moment. A saved workspace stays.

## Stopping a session

Deleting the `IDESession` stops it. The pod, Service, route and launch data Secret go with it.

```bash
kubectl -n <ns> delete idesession <name>
```

Do this for a stuck session or on a user's request. Deleting a session never deletes a saved workspace.
Deleting an `IDEWorkspace` stops its sessions and removes its volume. Check with the owner first.

## Seeing the pods

```bash
kubectl -n <ns> get pods -l eduide.github.io/component=session
kubectl -n <ns> get pods -l eduide.github.io/state=idle
```

Idle instances belong to a pool and carry no user data. Claimed pods belong to a session. Never delete session pods by hand to free capacity.
Lower the pool or delete the session instead.

## Workspaces

See [Storage and Workspaces](../platform/storage-and-workspaces.md) for retention and the `retain` annotation.

```bash
kubectl -n <ns> get ideworkspace
kubectl -n <ns> describe ideworkspace <name>
```

`status.lastUsed`, `status.expiresAt` and `status.phase` show when a workspace expires.

## Limits users hit

| Message code | Meaning |
|---|---|
| `session-limit-reached` | The user runs `sessionsPerUser` sessions already |
| `workspace-limit-reached` | The user owns `workspaces.perUser` workspaces |
| `rate-limited` | More than `rateLimit.launchesPerMinute` starts per minute |
| `capacity-exhausted` | No room for the pod. See [Incident Response](incident-response.md) |

These are not faults. Raise the value in the chart if the limit does not fit the course.
