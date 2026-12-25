---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# Keycloak and Auth Architecture

> [!abstract] What this is
> Where all the earlier pieces go on the whiteboard: which component logs people in, who holds the tokens, **which boxes verify them**, and where permissions are decided.
>
> The default to start from: one identity provider, a BFF for browser apps, coarse checks at the gateway, and every service verifying the token and checking its own data. Keycloak is the example provider, but the design is the same with any other.

---

## Why It Exists

One app with one database can keep a `users` table and a login page. Then a second app arrives, then a mobile app, then a partner API, then a big customer who wants its staff to log in with their own company accounts. If every app does its own login, you have several password stores, several logout behaviours and several chances to get it wrong.

An **identity provider** (IdP) pulls that into one place. Apps stop handling passwords and only learn to trust one issuer. That solves login, but it leaves the design questions this note is about.

---

## Build, Run or Buy

You need an OIDC provider. The real choice is who operates it.

| Option | You get | You pay with | Pick when |
|---|---|---|---|
| **Managed** (Auth0, Okta, Cognito, Entra ID) | Login, MFA and uptime handled for you | A price that usually grows with users; less control | A small team, or login isn't special to you |
| **Self-hosted** (Keycloak) | Full control, data stays with you, no per-user fee | You run a critical service: upgrades, scaling, on-call | Many users, data residency needs, custom flows, a platform team |
| **Your own** | Exactly what you want | Years of security edge cases | Almost never. A simple session login for one app is fine; writing your own OAuth server isn't |

---

## Keycloak's Building Blocks

**Keycloak** is an open-source identity provider that speaks OIDC, OAuth 2.0 and SAML. If you know the protocols, it's mostly new names for things you've already met.

| Keycloak term | What it is | In our shop |
|---|---|---|
| **Realm** | An isolated space with its own users, clients, keys and settings. Its URL is the `iss` | `shop` |
| **Client** | An app or API registered in the realm, either public or confidential | `shop-web`, `orders-api` |
| **Service account** | The identity a confidential client uses for client credentials | `nightly-billing` |
| **Realm role** | A role that means the same everywhere | `support-agent` |
| **Client role** | A role that belongs to one client | `orders-api: refund-approver` |
| **Group** | A set of users that share roles | `Bengaluru warehouse` |
| **Client scope** | A reusable bundle of claims a client can request | `orders:read` |
| **Protocol mapper** | A rule that puts something in the token: a role, an attribute, an audience | Adds `orders-api` to `aud` |

> [!warning] The audience isn't automatic
> A Keycloak access token doesn't necessarily contain your API in `aud`. You usually have to add an **audience mapper**. If verification fails with "invalid audience", fix the mapper. Don't switch off the check.

### Outside users: brokering vs federation

Both let people log in with accounts that live somewhere else, and they're easy to confuse. Ask **whose login page the user sees**.

| | Identity brokering | User federation |
|---|---|---|
| Login page | The **other** provider's (Google, the customer's Okta) | **Keycloak's** own |
| Who checks the password | The other provider | Keycloak, by asking LDAP, Active Directory or your old database |
| Your apps see | One Keycloak token either way | One Keycloak token either way |
| Pick when | Social login, or a customer's company login | You have an existing user directory |

Brokering is why an IdP pays off in B2B. Fifteen customers can bring fifteen different SSO setups, and your services still see one issuer and one token format.

### One realm per customer, or one for all?

| Option | Good | Bad | Pick when |
|---|---|---|---|
| **Realm per tenant** | Strong separation; each tenant has its own settings and keys | Every service must trust many issuers; hundreds of realms are painful to manage | A few large tenants that need isolation |
| **One realm + Organizations** | One issuer; each organization can have its own members, email domains and identity provider | Softer separation, so your services must check the tenant claim | Many tenants: normal B2B SaaS |

Either way, the tenant comes from the **verified token**, never from the request. See [[18 - Security#Multi-Tenant Isolation|Multi-Tenant Isolation]].

---

## Backend for Frontend (BFF)

PKCE protects the *code* on its way to the browser app. It does nothing for the *tokens* once they arrive, and any XSS can take them. A **BFF** solves this by never sending tokens to the browser.

The BFF is a small backend that belongs to one frontend. **It** is the OAuth client. It does the login, keeps the tokens on the server, and gives the browser an ordinary `HttpOnly` session cookie.

```mermaid
flowchart LR
    B[Browser] -->|session cookie| F[BFF]
    F -->|code + PKCE| K[Keycloak]
    F --> R[(Sessions + tokens<br/>Redis)]
    F -->|access token| G[Gateway]
    G --> O[orders-api]
```

On each call, the BFF finds the session, refreshes the access token if needed, swaps the cookie for the token, and forwards the request.

| Pattern | Tokens live | XSS can | Pick when |
|---|---|---|---|
| **BFF** | On the server only | Send requests while the page is open, but steal nothing | Business apps, anything with money or personal data |
| **Token-mediating backend** | Refresh token on the server, access token in the browser | Steal a short-lived access token | You need the browser to call APIs directly |
| **Browser-only client** | In the browser | Steal tokens, or quietly get new ones | Low-risk apps with no backend |

The IETF's guidance for browser apps lists them in this order, from most to least secure. The BFF brings back cookies, so it needs CSRF protection ([[02 - Login Sessions and Browser Security#Layering CSRF defences|Layering CSRF defences]]) and a shared session store so that any instance can serve any user.

**Mobile apps** don't need a BFF for this reason. They use Authorization Code + PKCE through the system browser and keep the refresh token in the phone's secure storage (Keychain or Keystore).

---

## Who Verifies the Token?

The request passes the gateway and then several services. Checking everywhere sounds wasteful, and checking only at the edge is a risk.

| Pattern | How it works | Risk | Pick when |
|---|---|---|---|
| **Gateway only** | Gateway verifies, then passes on `X-User-Id` in plain headers | Anything that reaches a service directly can claim to be anyone | Small system on a locked-down network |
| **Every service verifies** | The JWT travels along; each service checks it locally | A bit of repeated work; a shared library or sidecar keeps it consistent | **The default** for microservices |
| **Gateway swaps the token** | Gateway turns the outside token into a short-lived **internal JWT** | The gateway becomes more important | Large systems, or opaque tokens outside |
| **mTLS + token** | The mesh proves the calling service; the token carries the user | A mesh to run | Zero trust between services |

Verifying a signature costs far less than a millisecond, so speed isn't a reason to skip it. If you do use plain headers, the gateway must **remove** any `X-User-Id` that came from outside, and services must accept traffic only from the gateway.

When a service calls another for the user, decide between forwarding and exchanging the token: [[03 - OAuth Flows and Delegation#Token Exchange: Calling a Service for a User|Token Exchange]].

### Work that happens later

A Kafka consumer may process Asha's order an hour after she clicked, when her token has expired. Don't store the token in the message: it's a credential, and it will be dead anyway. Put **who and what** in the event (`user_id`, `tenant_id`, `order_id`), let the consumer act with its own service identity, and check permission **when the action is accepted**. Check again at execution if access may have changed and the action is sensitive.

---

## Where Permissions Are Decided

The IdP knows who Asha is. It doesn't know that order 981 is hers. So permissions are split by **who has the facts**.

| Question | Decided by | Based on |
|---|---|---|
| Is the token valid? | Gateway **and** service | Signature, `iss`, `aud`, `exp` |
| May this app call this kind of endpoint? | Gateway or service | Scope |
| Is she a support agent? | Service | Role claim in the token |
| May she refund **this** order? | **Service only** | Its own database: owner, tenant, amount, status |

How to choose between RBAC, ABAC and ReBAC is in [[18 - Security#Authorization: What You're Allowed to Do|Authorization]], and the design for "share this folder with that team" at scale is [[MD-17 - ReBAC Authorisation Graph and Consistent Cache|MD-17]].

One habit keeps RBAC healthy: **check permissions in code, not role names**. Write `can(user, "order.refund")` and map roles to permissions in one place. If you write `if role == "admin"` in 60 places, adding a "refund manager" role means changing 60 places.

### Keeping Permissions Fresh

Roles inside a token are a snapshot from when it was issued. Decide how stale each kind of fact may be.

| Fact | Where to read it | Delay after a change | Pick when |
|---|---|---|---|
| Identity, tenant | Token | Doesn't change | Always |
| Coarse role, scope | Token | Up to the token's lifetime | A few minutes' delay is fine |
| Detailed permissions | Service DB or policy engine, cached briefly | Seconds | Most product permissions |
| Money, admin and security actions | Live check, no cache | None | A stale "yes" would be costly |

A shared policy engine such as OPA helps when many services need the same rules. It evaluates them next to the service, so a check doesn't cost a network hop.

---

## Running the Identity Provider

The IdP is now something everything depends on, so ask what happens when it goes down.

- **Existing access tokens keep working**, because services verify them with cached keys. That's the big availability win of JWTs.
- **New logins fail**, and so do refreshes, so users drop off gradually as their tokens expire.
- **Client credentials callers** fail once their cached token expires.

So the token lifetime is a two-sided choice: shorter means faster revocation, longer means you survive a longer IdP outage. Around **5–15 minutes** is a common middle.

To keep it healthy: run several instances across zones on a replicated database, rate-limit the login endpoints, and load-test the **morning login peak** rather than the average. Password hashing is deliberately heavy, so logins use far more CPU than refreshes do. Upgrade it like the critical service it is.

---

## Migrating Old Login to an IdP

You have a million users in your own `users` table and want to move to Keycloak **without downtime or a forced password reset**. The trick is to accept both systems for a while.

1. **Add the mapping.** Put `(iss, sub)` in an identities table that points to your existing `user_id`. Your own ids never change, so no other table has to.
2. **Accept both.** Add middleware that takes the old session **or** a new token and turns either into the same internal user object. The rest of the code can't tell which was used.
3. **Move the users.** See the table below.
4. **Move the clients** one at a time, starting with an internal app, using a percentage rollout.
5. **Watch the old path** until almost nobody uses it, then stop issuing old sessions, let the remaining ones expire, and delete the code and the old hashes.

| How to move passwords | How it works | Pick when |
|---|---|---|
| **Import the hashes** | Load them into the IdP, if it supports your algorithm (Keycloak can be extended for others) | Hashes are strong and the format is supported |
| **Move on login** | The IdP checks the old database at first login, then saves its own hash | Unsupported or weak hashes; inactive users can wait |
| **Reset by email** | Everyone sets a new password | The old hashes can't be trusted |

Keep a way back at every step. Because both systems are accepted, rolling back means sending clients to the old login again, not restoring data.

---

## The Whole Picture

Every piece from this folder, in one request.

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as BFF
    participant K as Keycloak
    participant G as Gateway
    participant O as orders-api
    participant P as payments-api
    B->>F: Click login
    F->>K: Redirect: code + PKCE
    K-->>F: ID, access and refresh tokens
    F-->>B: HttpOnly session cookie
    B->>F: Refund order 981 (cookie)
    F->>G: Same request + access token
    G->>G: Valid token? Scope? Rate limit?
    G->>O: Forward with token
    O->>O: Verify token, does Asha own 981?
    O->>K: Exchange token for payments-api
    K-->>O: Narrow token
    O->>P: Refund + narrow token
    P->>P: Verify aud = payments-api
```

If you can walk through this and say what each step protects against, you know the topic.

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **Service trusts `X-User-Id` from anyone** | Any internal caller becomes any user | Verify the token in each service, or allow only the gateway and strip outside headers |
| **Gateway check treated as enough** | IDOR in every service behind it | Ownership checks in the service |
| **IdP down** | No logins, gradual sign-outs | Several zones, cached keys, sensible token lifetime |
| **Role removed but still works** | A stale token keeps the old role | Short lifetime; live checks for sensitive actions |
| **Everything in one shared client** | Can't revoke or audit one service | One client per app and service |
| **Realm per tenant at large scale** | Slow admin, many issuers to trust | One realm with organizations |
| **BFF sessions kept in memory** | Users logged out on each deploy | Shared store such as Redis |
| **Big-bang login migration** | Everyone locked out if it goes wrong | Accept both, move gradually |

---

## Interview Lines

> [!tip] Say it like this
> - "One identity provider issues tokens. Apps never see passwords, and services trust one issuer."
> - "For browser apps I use a BFF: tokens stay on the server and the browser gets an `HttpOnly` cookie."
> - "The gateway does the coarse check. Each service verifies the token again and checks that the user owns the object, because only it has that data."
> - "Brokering sends you to the other provider's login page. Federation keeps ours and checks against your directory."
> - "If the IdP goes down, existing tokens still verify with cached keys. New logins stop."
> - "To migrate, I accept both logins, map `(iss, sub)` to our existing user id, and move clients one by one."

## Sources

- Keycloak, *Server Administration Guide* (26.8). https://www.keycloak.org/docs/latest/server_admin/
- IETF, *OAuth 2.0 for Browser-Based Applications* (RFC 10017). https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/
- RFC 9700, *Best Current Practice for OAuth 2.0 Security*. https://www.rfc-editor.org/rfc/rfc9700

## Related Notes

- [[18 - Security]]
- [[03 - OAuth Flows and Delegation]]
- [[04 - OIDC and Federated Login]]
- [[05 - JWT Verification and Revocation]]
- [[MD-17 - ReBAC Authorisation Graph and Consistent Cache]]
