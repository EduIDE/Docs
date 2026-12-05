---
title: Audit and Compliance
description: What EduIDE logs and traces, how users are pseudonymized, how long data is kept, and a review checklist.
---

# Audit and Compliance

EduIDE collects as little personal data as it can. This page lists what exists, where, and for how long. Your data protection office decides the rest.

## Pseudonymous ids

Logs, traces and the admin API show a user as a pseudonym: an HMAC-SHA256 of the owner name with the salt of the installation, 16 hex characters in logs.
No name, e-mail address, token or cookie appears in logs, traces, metrics or status objects.
Without the salt nobody can map a pseudonym back to a name. Keep the salt (`userSalt.secretName`) as secret as a password. With the salt and a list of names, you can compute the pseudonym of a user to follow a trace for support.
The label `eduide.github.io/owner-hash` on sessions, workspaces, claimed pods and Git account Secrets is a plain SHA-256 of the owner name, not salted. It only makes names label-safe. Anyone who can read the namespace can match it against a list of names, so treat namespace read access as access to owner names.

## What is stored where

| Data | Where | Kept |
|---|---|---|
| Owner name on sessions and workspaces | Object spec in Kubernetes | While the object exists. Sessions go when they end, workspaces after their retention |
| Workspace files | PVC (saved workspaces) | Retention after last use, default 14 days, plus 24 hours grace |
| Files of temporary sessions | Pod filesystem | Until the session ends |
| Launch data (repository URL, token) | Secret owned by the session | Deleted with the session. In the pod, held in memory by the agent |
| Git account (encrypted token, login, id, name, no-reply e-mail) | Secret per user and provider, only with [Git accounts](../platform/git-accounts.md) | Until disconnect, or after the inactivity period (default 90 days). A use in a session restarts the period |
| Logs | stdout of the components | Whatever your log stack keeps. Set it |
| Metrics | Prometheus | Your Prometheus retention. No user labels |
| Traces | Jaeger or your OTLP target | Your target retention |
| Events | Kubernetes | About one hour |
| Usage archive (aggregated, no user labels) | PersistentVolumeClaim, only with `usageArchive.enabled` | Until you delete it. `helm uninstall` keeps it |
| Identity provider | Keycloak | Your realm policy |

## Trace contents

Spans carry the session name, template, persistence, start strategy, pool, node pool, instance id, error code and the pseudonymous `eduide.user_id`.
They do not carry names, e-mail addresses, tokens, repository URLs or launch data values. The control plane runs a test that searches logs and spans for a planted token.
Jaeger is not public. Give access only to admins.

## Recommended retention

| Data | Suggestion |
|---|---|
| Logs | 30 to 90 days |
| Traces | 7 to 14 days |
| Metrics | 13 months for trends |
| Workspaces | The default 14 days, shorter or longer per template, announced to users |

## Review checklist

Every quarter:

1. Who has the admin role? Who has Kubernetes access to the namespace?
2. Who can read Jaeger, Grafana and the logs?
3. Is `config.allowedHosts` still exact?
4. Do the NetworkPolicies still hold? Repeat the smoke test.
5. Are the imprint and privacy links of the landing page current?
6. Is the retention in line with what you tell users?

## Questions from users

- Delete my data: delete the user's workspaces (`kubectl delete ideworkspace`) and sessions. The identity provider holds the account. Deleting it does not remove a connected Git account. Ask the user to disconnect it on the landing page, which revokes the token at the host and deletes the Secret. Otherwise the sweep deletes it after the inactivity period, or you delete it, see [Git accounts](../platform/git-accounts.md#revoke-all-accounts).
- What do you know about me: the owner name on objects, with Git accounts the login, id, name and no-reply e-mail of the connected account, and pseudonymous ids in logs and traces for the retention of those systems.
