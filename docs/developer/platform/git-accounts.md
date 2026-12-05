---
title: Git Accounts
description: Where the design, the API and the developer guide of Git accounts and the git-proxy live.
---

# Git Accounts

Git accounts let a student connect GitHub or GitLab once and use private repositories in every session.
The token stays in the control plane. A separate `git-proxy` adds it to Git traffic.
The feature is available from EduIDE 3.1.0 (installation chart and control plane 3.1.0) and is marked experimental on the landing page. Installations on chart 3.0.x do not have it. Use 3.1.1 or later with GitHub: in 3.1.0, an account on a GitHub OAuth app with expiring tokens stops working eight hours after it was connected.
This page points to the sources. It does not copy them.

## Where to read

| What | Where |
|---|---|
| Design, credential rule, approvals, threat model, limits | [ADR 0023](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/adr/0023-git-accounts-and-git-proxy.md) |
| Developer guide for the code | [`docs/development/git-accounts.md`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/development/git-accounts.md) in the control plane repository: the pieces, where each rule lives, running it locally with the e2e cluster, adding a provider type |
| REST API | Tag `git` in [`api/openapi/v1.yaml`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/api/openapi/v1.yaml) and the section in [`docs/api/README.md`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/api/README.md) |
| Runbook for admins | [`docs/operations/git-proxy.md`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/operations/git-proxy.md) |
| Admin guide | [Git Accounts](/admins/platform/git-accounts) |
| Internal contract between the `git-proxy` and the service | [`internal/gitapi`](https://github.com/EduIDE/EduIDE-control-plane/blob/main/internal/gitapi/gitapi.go). It is not part of the public API. |

## The parts in one paragraph

The landing page lists repositories and connects accounts (dialog behind the profile menu) through `/api/v1/git/...` and the redirect route `/git/callback`.
The service stores one encrypted Secret per user and provider and decides every Git request.
The agent in the session pod forwards `/git/<host>/...` from `127.0.0.1:8082` to the `git-proxy`, which adds the token and streams to the provider.
The `git-proxy` has no state and never decides alone.
Providers are the feature toggle: no provider in `config.gitAccounts.providers` means no feature.

## What a client has to know

- **Connect flow.** The Git host redirects the browser to `https://<hosts.service>/git/callback`, a route of the landing page. The page reads `code` and `state`, posts them to `POST /api/v1/git/callback` with its own bearer token, and goes to `returnTo`. If the user denies access, the host returns `error` and `state` instead of `code`. The page then posts `error` and `state`, and the API answers `git-denied`. No cookie is involved.
- **Preflight.** A client that starts a session with a `gitUri` calls `POST /git/preflight` first. A failing call must never block the start. Skip the call for a `gitUri` that carries credentials: the API rejects such a URL, and the call would only send the token.
- **Template for a link without `appDef`.** `GET /templates` is enough: offer the templates with `listed: true` whose `injectableKeys` contain `GIT_URI`.
- **Approval link.** `https://<hosts.service>/?session=<name>&approveRepo=<url-encoded repository URL>&access=<read|write>`. The links carry `access=write`, or `access=read` in mode `read`. The page asks for what the mode allows, whatever the link says, keeps **Allow** disabled until it has loaded the session's repositories and for one second after it shows or gets the focus, calls `PUT /sessions/{name}/git/repositories` only after a click, closes its tab afterwards and treats every parameter as untrusted.
- **Repository list.** `GET /git/providers/{name}/repositories?q=` returns at most 100 entries (`fullName`, `url`, `private`, `updatedAt`), newest activity first. The token stays in the service, the route is rate limited per user and is no use of the account for `inactivityExpiry`. Problem codes: `git-not-connected` (409), `git-provider-error` (502). GitHub has no name search there, so the service filters the 300 most recently pushed repositories. The `url` is ready for the start link `/?gitUri=`.
- **Approval from the IDE.** The `git-proxy` sends the link in the response header `X-EduIDE-Git-Approve`. The agent removes it before Git sees the answer and queues one notice of the kind `git-approval` (field `url`, only for links that start with its landing page URL; `POST /v1/notify` refuses that kind). It keeps at most 4 pending and hands them only to a caller that polls with `approvals=1`, which `eduide-session` 0.3.0 does. The IDE shows an **Approve** button that opens the link in a browser tab. The page is not embedded in the IDE, so code in the session cannot cover its button.
- **Tokens the API accepts.** The API accepts bearer tokens whose `azp` is in `oidc.clientIDs`. A token without `azp` is accepted when one of its `aud` entries is in the list. The installation has two clients: a public one for the landing page (for example `eduide`, in `oidc.clientIDs`) and a confidential one for the gateway (for example `eduide-gateway`, `oidc.gatewayClientID`). The gateway client must stay out of `oidc.clientIDs`, so that script in the IDE origin cannot get a token for the API. The reasoning is in ADR 0023, section "What keeps a bearer token away from the pod and the IDE origin", and the admin side is in [Access Control](/admins/platform/access-control#two-oidc-clients).
- **IDE image.** The image must carry `eduide-session` 0.2.0 or later, which writes the Git `insteadOf` entries from `GET /v1/git/hosts`, and Scorpio 3.5.0 or later. Version 0.3.0 adds the approval notice.

## The status contract for clients

`GET /api/v1/status` is public. With providers configured, it carries `gitProviders`:

```json
{"gitProviders": [{"name": "github", "type": "github", "host": "github.com", "displayName": "GitHub"}]}
```

The field is absent when no provider is configured.
The landing page does not use it for its connect buttons: it initializes Keycloak first, then loads the providers of the user, with the connection state, from `GET /git/providers`.
The browser extension reads it to show its button on every host the installation announces, and the agent serves the same hosts to the IDE at `GET /v1/git/hosts` on its local listener.
Clients must tolerate unknown fields. This is the only public Git field.

## Related

- [API Specification](./api-specification.md)
- [Session Lifecycle](./session-lifecycle.md)
- [EduIDE Control Plane](../projects/eduide-control-plane.md)
