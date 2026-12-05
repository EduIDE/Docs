---
title: Git Accounts
description: Register the OAuth applications, configure the providers, verify the rollout and operate Git accounts for GitHub and GitLab.
---

# Git Accounts

:::warning Experimental
Git accounts are new and marked as experimental in EduIDE. Details may still change.
:::

With Git accounts, a student connects a GitHub or GitLab account once and then clones and pushes private repositories in every session.
The token stays in the control plane and never enters the session pod. Git in a session reaches the provider through the `git-proxy`, which adds the token.
Git accounts ship with EduIDE 3.1.0: control plane, `eduide` chart and IDE images.

## How it fits together

- A **provider** is a Git host with its own OAuth application: GitHub (`github.com` or a GitHub Enterprise Server) or a GitLab instance. You can configure any number of GitLab instances.
- No provider means the feature is off. The chart then renders nothing for it.
- Students connect in the dialog **Git accounts** behind the profile menu of the landing page. The Git host redirects back to the landing page, which hands the result to the service with the student's own login.
- The service stores one encrypted Secret per student and provider.
- The `git-proxy` is a separate Deployment. Session pods reach it through the agent. It asks the service what is allowed and forwards Git traffic to the provider over HTTPS.
- The account is used only for the repository the session was started with and for repositories the student approved for that session. Everything else is read anonymously.
- With a connected account, the landing page lists the repositories of the account (**Your repositories**, tagged **Experimental**). The service reads the list with the student's token, rate limited per user. Listing does not count as a use for `inactivityExpiry`.
- When Git refuses a repository that needs an approval, the message in the terminal carries an approval link. With `eduide-session` 0.3.0 the IDE also shows a notice with an **Approve** button that opens the link in a new browser tab.

## Prerequisites

- Chart `eduide` 3.1.1 or later and IDE images 3.1.0 or later. The images carry `eduide-session` 0.3.0, which routes Git through the proxy and shows the **Approve** notice. Git in older images bypasses the proxy and uses no account. Chart 3.1.0 also works, but does not refresh expiring GitHub tokens (see [Step 1](#step-1-github)).
- Two Keycloak clients, a public one for the landing page and a confidential one for the gateway, see [Two OIDC clients](access-control.md#two-oidc-clients). With one shared client, code in a session can approve repositories for itself, so [split it](access-control.md#split-a-shared-client) first.
- The landing page on `hosts.service`. The OAuth flow ends on `https://<hosts.service>/git/callback`, a route of the landing page.
- A CNI that enforces NetworkPolicies, see [Session Hardening](../security/session-hardening.md).
- Outbound HTTPS to each provider host from the service (OAuth, account lookup, preflight) and from the `git-proxy` (Git traffic). The `git-proxy` may reach DNS, the internal port of the service and HTTPS to the internet without private and link-local ranges. For a provider on a private address, add a rule with `networkPolicy.gitProxyEgressExtra`.
- Permission to register OAuth applications as an owner of an organisation or group at each provider.

On this page, `<eduide-host>` is the value of `hosts.service`, `<ns>` the namespace of the installation and `<cp>` the prefix `<release>-eduide-control-plane`.

## Step 1: GitHub

Register one OAuth App per installation, owned by an organisation. An app owned by a person stops working when that person leaves.
A GitHub OAuth App has one callback URL, which contains the host of the installation, so each installation needs its own app.

1. As an owner of the organisation: **Settings > Developer settings > OAuth Apps > New OAuth App**.
2. Fill in the fields:

   | Field | Value |
   |---|---|
   | Application name | The name students see on the consent screen, for example `EduIDE (<your institution>)` |
   | Homepage URL | `https://<eduide-host>` |
   | Authorization callback URL | `https://<eduide-host>/git/callback`, exactly |
   | Enable Device Flow | Off |

3. Register the application and copy the **Client ID**.
4. Click **Generate a new client secret**, copy it once and put it into a Secret as in [Step 3](#step-3-put-the-credentials-into-the-cluster).

GitHub asks students for the scope `repo`, full control of private repositories. GitHub OAuth Apps have no narrower scope. EduIDE limits the effect in other ways, see [Security summary](#security-summary).
A GitHub token does not expire, unless the app issues expiring tokens: then it lives eight hours, and the service refreshes it from chart 3.1.1 on. With chart 3.1.0 such an account stops working after eight hours.
If the organisation that owns a repository restricts third-party OAuth apps, an owner of that organisation must approve the app first. Until then students see "not found, or your GitHub account has no access".

For a GitHub Enterprise Server, register the app there and configure a provider with `type: github` and that host.
EduIDE knows no no-reply commit address there and uses the name and e-mail of the identity provider for commits.

## Step 2: GitLab

Register one application per GitLab instance, gitlab.com included.

1. Open **Group > Settings > Applications** (recommended) or, on a self-managed instance, **Admin area > Applications**.
2. Fill in the fields:

   | Field | Value |
   |---|---|
   | Name | The name students see, for example `EduIDE (<your institution>)` |
   | Redirect URI | `https://<eduide-host>/git/callback`, exactly |
   | Confidential | Yes |
   | Scopes | `read_repository`, `write_repository`, `read_user`. No others |

3. Save. Copy the **Application ID** (the client ID) and the **Secret** once, and put the secret into a Secret as in [Step 3](#step-3-put-the-credentials-into-the-cluster).

GitLab access tokens expire after two hours and EduIDE refreshes them. Every refresh replaces the refresh token.

## Step 3: Put the credentials into the cluster

Create the Secrets in the namespace of the installation before you roll out the values.
Never put a client secret or the encryption key into a values file, into `--set` or into shell history.
Installations deployed through [EduIDE Deployment](/developer/projects/eduide-deployment) create them from protected secrets of the pipeline.

### Client secrets

One Secret per provider. The command asks for the secret without showing it:

```bash
read -rs -p "Client secret: " SECRET; echo
printf %s "$SECRET" | kubectl -n <ns> create secret generic eduide-git-oauth-github \
  --from-file=client-secret=/dev/stdin
unset SECRET
```

Repeat it with another name per provider, for example `eduide-git-oauth-gitlab-example`. The name and key go into `clientSecretRef`.

### Encryption key

The chart generates the key of the token store once as `<cp>-git-accounts-key` and keeps it on upgrade and uninstall.
A renderer without cluster access (`helm template`, Argo CD, Flux) cannot look it up and would draw a new key on every render, which drops all connected accounts.
With GitOps, create the key yourself and set `gitAccounts.encryptionKey.secretName`:

```bash
openssl rand -hex 32 | tr -d '\n' | kubectl -n <ns> create secret generic eduide-git-accounts-key \
  --from-file=key=/dev/stdin
```

### Proxy token

The `git-proxy` presents a shared token on every call to the internal port of the service. The chart generates it as `<cp>-git-proxy-token` (key `token`); with GitOps, set your own Secret in `gitAccounts.proxyToken.secretName`.
To rotate it, change the Secret. Both pods read the file on every call and pick up the new value within the kubelet sync period, a minute or two. Until both have it, Git requests fail as `unavailable`.

### A private CA

For a self-managed instance with a private CA, put the PEM bundle into a ConfigMap and name it in `caConfigMapRef`:

```bash
kubectl -n <ns> create configmap eduide-git-ca-gitlab-example --from-file=ca.crt=<path-to-ca.pem>
```

The service and the `git-proxy` add it to the system roots.

## Values

GitHub and a self-managed GitLab:

```yaml
eduide-control-plane:
  config:
    gitAccounts:
      approval:
        mode: write
        maxPerSession: 20
      providers:
      - name: github
        type: github
        host: github.com
        displayName: GitHub
        clientID: <github-client-id>
        clientSecretRef: {name: eduide-git-oauth-github, key: client-secret}
      - name: gitlab-example
        type: gitlab
        host: gitlab.example.org
        displayName: Example GitLab
        clientID: <gitlab-application-id>
        clientSecretRef: {name: eduide-git-oauth-gitlab-example, key: client-secret}
        caConfigMapRef: {name: eduide-git-ca-gitlab-example, key: ca.crt}
  gitAccounts:
    encryptionKey:
      secretName: eduide-git-accounts-key
```

With the `eduide-control-plane` chart alone, drop the top level `eduide-control-plane:`.
The client ID is not a secret. Do not set `config.gitAccounts.proxyURL` or `internalURL`; the chart sets them.
A provider host needs no entry in `config.allowedHosts` for repository links.

| Value | Default | Meaning |
|---|---|---|
| `config.gitAccounts.providers` | `[]` | The Git hosts users can connect. Empty means the feature is off |
| `providers[].name` | required | Lowercase DNS label, at most 40 characters, unique. Part of the API path and a label on the token Secrets |
| `providers[].type` | required | `github` (OAuth App, also GitHub Enterprise Server) or `gitlab` |
| `providers[].host` | required | Bare host name such as `github.com`. No scheme, port or path. Unique |
| `providers[].displayName` | the `name` | Name in buttons and Git messages |
| `providers[].clientID`, `.clientSecretRef` | required | Client ID, and `{name, key}` of the Secret with the client secret |
| `providers[].caConfigMapRef` | none | `{name, key}` of a ConfigMap with a PEM CA bundle |
| `providers[].inactivityExpiry` | `2160h` (90 days) | An account no session used for this long is revoked and deleted |
| `config.gitAccounts.approval.mode` | `write` | `off`: the account serves the session repository only. `read`: students may approve more repositories for reading. `write`: for reading and pushing. Quote `"off"`, an unquoted `off` is a YAML boolean |
| `config.gitAccounts.approval.maxPerSession` | `20` | Approved repositories per session |
| `gitAccounts.encryptionKey.secretName`, `.proxyToken.secretName` | generated | Own Secrets (keys `key` and `token`, at least 32 bytes). Set them for GitOps |
| `gitProxy.replicas`, `.logLevel`, `.resources`, `.nodeSelector`, `.tolerations`, `.affinity` | 2, `info`, 64Mi request, 256Mi limit | The proxy streams, so memory stays small however large a clone is |
| `networkPolicy.gitProxyEgressExtra` | `[]` | Extra `NetworkPolicyEgressRule`s for the `git-proxy`, for a provider on a private address |
| `networkPolicy.allowDisabledWithGit` | `false` | With providers, `networkPolicy.enabled: false` fails the render unless this is `true`. Set it only when the cluster isolates the pods in another way |

The values schema rejects a malformed provider, and the service refuses to start with providers but no key.

### What the chart renders with providers

- The Deployment `<cp>-git-proxy` (2 replicas, PodDisruptionBudget `maxUnavailable: 1`) and a ClusterIP Service. No HTTPRoute.
- The internal port 8083 on the Service of the control plane service.
- NetworkPolicies `<cp>-session-to-git-proxy`, `<cp>-git-proxy` and `<cp>-service-internal`.
- The key and proxy token Secrets, unless you name your own.
- More rights for the service: `list`, `update` and `patch` on all Secrets in the namespace, because the token Secrets have hashed names.
- Git settings for the agent of new session pods.

The Git settings are part of the pod hash. After you add, change or remove a provider, pools replace their idle instances. A session that was already running keeps the old settings: Git there answers 404 for the proxy path, and the student starts a new session.

## Step 4: Verify the rollout

```bash
kubectl -n <ns> get pods -l app.kubernetes.io/component=git-proxy
kubectl -n <ns> get networkpolicy
curl -s https://<eduide-host>/api/v1/status | jq .gitProviders
```

Expected: two `git-proxy` pods `Ready`, the three policies above, and one entry per provider with `name`, `type`, `host` and `displayName`.

Then test with a student account that owns a private repository:

1. On the landing page, open the profile menu, choose **Git accounts** and connect each provider. The host shows the consent screen with the name you registered.
2. Open `https://<eduide-host>/?appDef=<template>&gitUri=https://<git-host>/<owner>/<repository>.git`. The session starts and clones the repository.
3. In the terminal of the session, `git config --global --get-regexp insteadof` shows a rule from `https://<git-host>/` to the agent on `127.0.0.1:8082`.
4. Commit and push, and check that the push arrives.
5. `git ls-remote https://<git-host>/<owner>/<other-private-repository>.git` must be refused, or answered with an approval link when approvals are on.
6. If your Artemis VCS host is also a provider, push from an Artemis exercise once. The clone URL of an Artemis start carries the VCS token, so Git does not rewrite it and talks to the host directly.

### When something fails

| Symptom | Check |
|---|---|
| The provider shows an error about the redirect URI | The callback URL is not exactly `https://<eduide-host>/git/callback` |
| An error on the landing page after the consent | The service log. `git-provider-error` points to a wrong client ID or secret, a missing CA, or blocked outbound HTTPS from the service |
| `git-invalid-state` or `git-state-expired` | The flow is older than 10 minutes, or another user finished it. Start again |
| `git-denied` | The student did not allow the access at the provider |
| `GET /api/v1/status` has no `gitProviders` | No provider in the values, or the rollout did not finish |
| 404 on the Git path in a session | The session started before the change. Start a new one. If new sessions fail too, check `AGENT_GIT_PROXY_URL` in the agent container |
| 502 `git proxy unavailable` | The `git-proxy` is down, or the policy `<cp>-session-to-git-proxy` is missing or not enforced |
| `EduIDE cannot check your access right now` | The `git-proxy` cannot reach port 8083 of the service, or the service rejects the proxy token (`git-proxy` log `authorize call: status 403`). Check `<cp>-service-internal` and that both pods mount the same token Secret |
| `<name> is not reachable right now` | The provider is down, or the egress of the `git-proxy` is blocked |
| Session pods reach what they should not | The CNI does not enforce policies. Do not release the installation |

The full list is in the [git-proxy runbook](https://github.com/EduIDE/EduIDE-control-plane/blob/main/docs/operations/git-proxy.md).

## Operating

### Turn the feature or one provider off

- **One provider:** remove its entry and upgrade.
- **The whole feature:** set `providers: []`. The chart then renders no `git-proxy` and no policies for it.
- **Approvals only:** set `approval.mode: "off"`. Stored approvals stop counting at once.

Each change replaces the idle instances of the pools.
The service does not delete accounts of a removed provider, and their tokens stay valid at the host. Delete them and revoke them at the host:

```bash
kubectl -n <ns> delete secret -l eduide.github.io/component=git-account,eduide.github.io/git-provider=<provider-name>
kubectl -n <ns> delete secret -l eduide.github.io/component=git-account   # all providers
```

### Rotate a client secret

1. Generate a new secret at the provider. GitHub allows two at once, so there is no gap.
2. Delete the Secret and create it again as in [Client secrets](#client-secrets).
3. Restart the service, which reads the secret only at start: `kubectl -n <ns> rollout restart deploy/<cp>-service`.
4. Remove the old secret at the provider.

Connected students stay connected.

### Change the encryption key

A new key makes every stored account unreadable. The service deletes such Secrets on their next use, without a revoke at the host, and students connect again.
Change the key only after a leak or to end the feature.

### Revoke all accounts

After a leak of the token store or the key:

1. Delete the OAuth application at the provider, or revoke all its user tokens there.
2. Delete the stored accounts with the command above.
3. If the key leaked, replace it now, as in [Encryption key](#encryption-key), and restart the service, which reads the key only at start.
4. Register a new application, update the client ID and the Secret, and roll out.
5. Tell students to connect again.

### Read the logs

The `git-proxy` writes one JSON line per push and per request that did not succeed:

```bash
kubectl -n <ns> logs deploy/<cp>-git-proxy --since=24h | jq 'select(.kind == "push")'
```

Fields: `user` (salted id), `session`, `provider`, `repository`, `kind` (`read` or `push`), `result`, `reason` and `status`.
`reason` is `ok`, `anonymous-other`, `push-rule`, `connect`, `not-ready`, `unknown-host` or `unauthorized`. `push-rule` and `connect` are denials. Tokens and bodies are never logged.

The service logs `git repository approved`, `git repository approval removed`, `git account expired`, `git account revoked at the host, deleted it` and the warning `git account revoke failed`.
An error that the rotated refresh token could not be stored means the student must connect again.

### Metrics

The `git-proxy` serves `/metrics`, `/healthz` and `/readyz` on port 9090.

| Metric | Meaning |
|---|---|
| `eduide_gitproxy_requests_total{provider,kind,result}` | `result` is `ok`, `denied` (the service said no), `upstream-denied` (the provider answered 401, 403, 404 or a redirect), `upstream-error` (provider unreachable or 5xx), `unavailable` (the service did not answer) or `aborted` (the transfer was cut after the answer began) |
| `eduide_gitproxy_bytes_total{provider,direction}` | `in` is client to provider (pushes), `out` is provider to client |
| `eduide_gitproxy_upstream_seconds{provider,kind}` | Duration of a forwarded request |

Rising `unavailable` means the service port is unreachable or the proxy token does not match. Rising `upstream-error` for one provider means that host is down or unreachable.
The chart ships no alert for these.

### Limits students can meet

- No Git LFS and no platform API of GitHub or GitLab.
- A repository path has 2 to 10 segments, none of them `.`, `..` or `.git`. The proxy never follows a redirect, so a moved repository needs its new URL.
- A transfer that moves no byte for 5 minutes is cut. A slow transfer that keeps moving finishes.
- 100 requests per second per client IP (burst 400) and 16 at the same time per instance, per `git-proxy` replica. Git commands do not reach them.
- On shutdown a `git-proxy` pod finishes transfers for up to 60 seconds. A longer clone or push during a rollout breaks, and the student retries.
- The commit identity is set when the session starts.
- A new connection takes effect within 3 seconds, a disconnect or a removed approval within 5 seconds.

## Data protection

| Data | Where | Kept |
|---|---|---|
| Token, refresh token, expiry, login, numeric id, display name, no-reply e-mail, connect time | One Secret `git-account-<hash>` per student and provider, as one encrypted blob. Labels hold the provider and the owner hash, an annotation the last use | Until the student disconnects, or the account is unused for `inactivityExpiry` |
| Approvals: repository, access, time | Secret `<session>-git-repos`, owned by the session | Until the session ends |
| Push and denial lines | Logs of the `git-proxy` | What your log stack keeps |
| Approval lines | Logs of the service | Same |
| Request counts, bytes, durations | Prometheus, no user label | Your Prometheus retention |

Tokens never appear in launch data, custom resource specs, logs, traces, metrics or status.
Disconnect revokes the token at the host and deletes the Secret. The expiry sweep runs hourly on every service replica.
The login, id, name and no-reply e-mail are personal data. Mention the feature in the privacy statement of your installation.

## Security summary

| Threat | What prevents it |
|---|---|
| Code in a session steals the Git token | The token never enters the pod, nor does a credential for the proxy |
| Code in a session reads other private repositories of the student | The account serves only the session repository and approved ones. Everything else is read anonymously |
| Code in a session pushes to other repositories | Pushes go only to the session repository and to repositories approved for writing |
| Code in a session approves repositories for itself | Approval needs the student's login on the landing page, which the two OIDC clients keep out of the session |
| A student approves something by accident | The page names session and repository and needs a click. Approvals are per session, limited and logged |
| Stolen token store (etcd backup, `kubectl get secret`) | The values are encrypted with a key in a separate Secret. The inactivity expiry keeps the set small |
| A forged connect flow (login CSRF) | The state names the student who started it, the callback requires the same student, and the flow uses PKCE |
| The proxy as an open relay | Only provider hosts, only Git paths, HTTPS only, no redirects, no private ranges |
| A session reaches the internal port of the service | A separate listener, a policy for the `git-proxy` only, the instance token and the proxy token |

Residual risks:

- Code in the session can read and push the session repository while it runs. That is the purpose of the feature.
- A GitHub token without expiry stays valid until the student or EduIDE revokes it, and the GitHub scope is broad. A compromised `git-proxy` sees tokens in transit.
- The service can list and update every Secret of its namespace while the feature is on.
- A connect state is not single use. The 10 minute expiry, the single-use code of the provider and the owner check bound a replay.

## Exams

The feature is on in every session of an installation with providers, Artemis sessions and exams included.
A switch per template is tracked in [EduIDE-control-plane issue 32](https://github.com/EduIDE/EduIDE-control-plane/issues/32). Until it exists, decide per installation.
