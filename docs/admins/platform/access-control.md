---
title: Access Control
description: Identity provider setup with generic OIDC, Keycloak as the worked example, the two clients and the admin role.
---

# Access Control

EduIDE authenticates with any OIDC provider that issues signed tokens and publishes a discovery document. Keycloak is the example here.
EduIDE stores no users. The identity comes from the token, and every session and workspace has exactly one owner.

## Who may do what

| Who | May |
|---|---|
| Any signed-in user | Start sessions from listed templates and from Artemis links, open, stop and delete their own sessions and workspaces |
| The owner of a session | Open its URL. Everyone else gets 403 |
| A user with the admin role | Read the admin panel and the admin API. Read-only |
| Cluster admins | Everything in Kubernetes. EduIDE adds no second admin layer |

## Two OIDC clients

| Client | Value | Type | Redirect URIs |
|---|---|---|---|
| Landing page (for example `eduide`) | `oidc.clientIDs` | Public, standard flow only, PKCE method `S256` required | `https://<service host>/*` and nothing else |
| Gateway (for example `eduide-gateway`) | `oidc.gatewayClientID`. Its secret is in the Secret that `oidc.clientSecretName` names, key `client-secret` | Confidential, standard flow only | Exactly `https://<instance host>/oauth2/callback`, no wildcard. The webview host needs no entry |

For both clients, direct access grants, implicit flow and service accounts are off.
Never list the gateway client in `oidc.clientIDs`.

Why two: the API trusts a token of a client in `oidc.clientIDs` as the user.
Code in a session runs on the instance or webview host. With one public client that has a redirect URI there, that code can run its own login and call the API as the student, for example to approve repositories for [Git accounts](git-accounts.md).
A confidential gateway client needs a secret that only the gateway holds, and the API rejects its tokens.

The TUM installations still share one public client for both uses, which the control plane does not reject. Split such a client as below, at the latest before you turn on Git accounts.

:::danger Never switch the landing page client to confidential
The landing page is a browser app and has no secret. Its client must stay public: **Client authentication** off.
If you switch it on, every landing page login fails with `unauthorized_client`. This happened on two production installations on 2026-11-25.
Keycloak ignores the gateway's secret for a public client, so that error never means "turn Client authentication on". The confidential client is always a new one.
:::

### Split a shared client

This procedure is not yet tested on a real installation. Try it on a test realm first, and never change **Client authentication** of the existing client.

1. Create a new client, for example `eduide-gateway`: **Client authentication** on, only **Standard flow**, the one redirect URI from the table. Give it the same mappers as the existing client ([Setting Up Keycloak](../install/keycloak.md#6-mappers-on-the-client)).
2. Store its secret (tab **Credentials**) in the Secret that `oidc.clientSecretName` names, key `client-secret`. Create it from a file or a pipe, never print it.
3. Set `oidc.gatewayClientID` to the new client and deploy. Keep `oidc.clientIDs` as it is. Every open IDE tab signs in once more, because the old gateway cookies carry the old audience. Running sessions keep running. Pick a quiet time.
4. Verify in a private browser window: sign in on the landing page, start a session, open the IDE.
5. Only now remove the instance host redirect URI and web origin (and a webview host entry, if any) from the old client. Keep `https://<service host>/*`.

To go back before step 5, set `oidc.gatewayClientID` to the old client, restore the old secret value and deploy. After step 5, first restore the old client's redirect URIs.
More screenshots: [Separate gateway client](../install/keycloak.md#separate-gateway-client).

The claim in `oidc.userClaim` (default `preferred_username`) is the owner name. If it differs from what a user sees in the identity provider, sessions show 403 for their owner, see the [authz runbook](../operations/incident-response.md#authz-errors).

## Admin role

The admin API is off until you configure a role. Without it every admin route answers 404. With it, users without the role get 403.
[Setting Up Keycloak](../install/keycloak.md#3-create-the-admin-role) shows the steps with screenshots.

1. Create the role in Keycloak. Realm role: Realm roles, Create role, name `eduide-admin`. Client role: Clients, the landing page client, Roles, Create role, name `eduide-admin`.
2. Assign it to users, or to a group and add users to the group.
3. Make it appear in the access token. A realm role is in `realm_access.roles` by default. A client role is in `resource_access.<client>.roles` once the client scope `roles` is assigned to the landing page client with the "client roles" mapper enabled for access tokens, or once the client has its own "User Client Role" mapper ([lean tokens](../install/keycloak.md#6-mappers-on-the-client)). Decode a token to check.
4. Set it in the values:

```yaml
eduide-control-plane:
  config:
    oidc:
      admin: {rolePath: resource_access.eduide.roles, role: eduide-admin}
```

`rolePath` is exactly `realm_access.roles` or `resource_access.<client>.roles`. Anything else (for example `groups`) makes the control plane refuse to start.
More in [Admin Access](../security/admin-access.md).

## Access review

Every quarter:

1. List the users with the admin role in Keycloak and remove those who left.
2. Check that only the expected clients exist and their redirect URIs are exact.
3. Check who has `kubectl` rights in the namespace. They can read launch data Secrets and instance tokens.
4. Check the `allowedHosts` list ([Templates and Pools](templates-and-pools.md#launch-data-and-allowed-hosts)).
