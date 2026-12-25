---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# OAuth Flows and Delegation

> [!abstract] What this is
> OAuth answers one question: **how does an app get limited access to an API without ever seeing the user's password?** The app gets an **access token** instead, which says what it may do, where, and for how long.
>
> There are three flows to know well: **Authorization Code + PKCE** when a person logs in, **Client Credentials** when a service calls a service, and **Token Exchange** when a service calls another service *on behalf of* a user.

---

## Why It Exists

Suppose a budgeting app wants to read your bank transactions. Before OAuth, you gave it your bank password. Now it can do *everything* you can, forever, and the only way to stop it is to change your password, which breaks every other app too.

OAuth replaces the password with a token that is **limited** (read transactions only), **temporary** (minutes), and **separately revocable** (cancel this app only). It's like giving a hotel guest a key card for one room for two nights, instead of the master key.

OAuth is about **access**, not identity. It never promises to tell the app who the user is. That's what OIDC adds in [[04 - OIDC and Federated Login]].

> [!info] OAuth 2.0 or 2.1?
> OAuth 2.1 is still an IETF draft (draft 18, December 2026). It isn't a new protocol: it's OAuth 2.0 with the security lessons built in and the unsafe parts removed. Its main rules already apply today through RFC 9700, the official security best practice, so design to 2.1.

---

## The Four Roles

Every OAuth diagram has the same four parties. The names are formal, but each maps to something simple.

| Role | Plain meaning | In our shop example |
|---|---|---|
| **Resource owner** | The user who owns the data | Asha |
| **Client** | The app that wants access | The shop's web app |
| **Authorization server** (AS) | Logs the user in and issues tokens | Keycloak at `auth.shop.com` |
| **Resource server** (RS) | The API that accepts tokens | `orders-api` |

### Public and confidential clients

The AS treats clients differently depending on one question: **can this app keep a secret?**

| Client type | Examples | How it proves itself |
|---|---|---|
| **Confidential** | A backend server | A client secret, a signed assertion, or a certificate |
| **Public** | Single-page app, mobile app, desktop CLI | It can't. Anyone can open the bundle or the binary and read a "secret" inside |

A secret shipped inside a mobile app isn't a secret. That's the problem PKCE was invented to solve.

### Front channel and back channel

Messages travel in two ways, and most OAuth rules are about not putting valuable things in the first one.

- **Front channel:** through the browser, using redirects. It can end up in browser history, logs and extensions, and the user can edit it.
- **Back channel:** a direct HTTPS call from the app to the AS. Nobody in between sees it.

So the design is: send only a short-lived, one-time **code** through the front channel, then swap it for the real tokens on the back channel.

---

## Authorization Code + PKCE

This is the flow whenever a person is involved: web, mobile or single-page app. **PKCE** (say "pixie") proves that the app redeeming the code is the same one that started the login.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Shop app
    participant AS as Keycloak
    participant API as orders-api
    A->>A: verifier = random, challenge = SHA256(verifier)
    A->>B: Redirect to /authorize with challenge + state
    B->>AS: Log in and approve
    AS->>B: Redirect back with code + state
    B->>A: code + state
    A->>A: state matches this browser?
    A->>AS: POST /token with code + verifier
    AS->>AS: SHA256(verifier) = challenge?
    AS-->>A: Access token (+ refresh token)
    A->>API: Authorization: Bearer token
```

**Step 1: send the user to the AS** (front channel).

```http
GET /authorize?response_type=code
  &client_id=shop-web
  &redirect_uri=https://shop.com/callback
  &scope=orders:read
  &state=af0ifjsldkj
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

**Step 2: swap the code for tokens** (back channel).

```http
POST /token
grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
&client_id=shop-web
```

If someone steals the code from the redirect, it's useless: they don't have the `code_verifier`, which never went through the browser's address bar.

### What each safety value stops

These values look like duplicates but guard against different things. Interviewers like to ask why you need more than one.

| Value | Stops | How |
|---|---|---|
| **PKCE** | A **stolen code** being redeemed by someone else | Only the app that started the login has the verifier. **The AS checks it** |
| **`state`** | **Login CSRF**: an attacker's callback link logging you into *their* account | The app checks the returned value against this browser. PKCE also covers this if the AS supports it; `state` is still useful for remembering which page to return to |
| **Exact `redirect_uri`** | The code being sent to an attacker's page | The AS compares the full string with the registered one. No wildcards |
| **`nonce`** (OIDC) | An ID token from another login being injected | Covered in [[04 - OIDC and Federated Login#Validating the ID Token\|Validating the ID Token]] |

PKCE is a **must** for public clients and **recommended** for confidential ones (RFC 9700). OAuth 2.1 makes it the default for everyone, with a narrow exception for confidential clients that use the OIDC `nonce` properly. In practice, just always use it, with `S256`.

---

## Client Credentials: No User Involved

When a nightly job calls the billing API, there's no person to log in. The service authenticates **as itself** and gets a token.

```http
POST /token
Authorization: Basic base64(client_id:client_secret)

grant_type=client_credentials&scope=invoices:read
```

Three things to get right:

- **Cache the token** until shortly before it expires. Asking for a new one on every call turns the AS into a bottleneck and a single point of failure.
- **One client per service.** A shared client means you can't tell who did what, or revoke one without breaking the rest.
- **There's no refresh token.** The service simply asks again, since it still has its credentials.

The remaining weakness is the stored secret. Stronger options are a signed assertion (`private_key_jwt`), mTLS, or a platform-issued workload identity. mTLS is compared in [[01 - Crypto TLS and SSH#mTLS: Both Sides Show a Certificate|mTLS]].

---

## Scopes and Audience

A token carries two different limits, and forgetting the second one is a common and serious bug.

| | Scope | Audience (`aud`) |
|---|---|---|
| Question | **What** may the holder do? | **Where** is this token valid? |
| Example | `orders:read` | `orders-api` |
| Checked by | The API, per endpoint | The API, before anything else |
| If ignored | The caller does more than it should | A token for one service works on another |

**Scopes limit the app, not the user.** `orders:write` means "this app may write orders for Asha". Whether Asha may edit *order 981* is a separate check in the service that owns the order. A scope never replaces it.

The client can name the API it wants a token for with the `resource` parameter (RFC 8707). The AS then issues a token for that API only. MCP makes this mandatory for its clients: see [[03 - Tool Engineering and Action Spaces]].

### 401 or 403?

| Status | Meaning | What the client should do |
|---|---|---|
| **401** `invalid_token` | The token is missing, expired or invalid | Get a new token and retry once |
| **403** `insufficient_scope` | The token is fine but doesn't allow this | Don't retry. Ask the user to approve more access (**step-up**) |

Tokens go in the `Authorization: Bearer` header, never in the URL, because URLs end up in logs, history and `Referer` headers.

---

## Token Exchange: Calling a Service for a User

Asha's request reaches `orders-api`, which must call `payments-api` **for Asha**. What token does it send?

| Option | Problem | Pick when |
|---|---|---|
| **Forward Asha's token** | Its audience is `orders-api`, so `payments-api` should reject it. If you loosen the audience to make it work, one leaked token opens every service | A small group of services you treat as one trust zone |
| **Use the service's own token** | `payments-api` no longer knows it's for Asha and has to trust whatever `orders-api` says. That's the **confused deputy** problem | Work that isn't tied to a user |
| **Token exchange** | One more call to the AS (cache the result) | Crossing a trust boundary: payments, other teams, AI agents |

In **token exchange** (RFC 8693), `orders-api` gives the AS Asha's token and its own credentials, and gets back a **new, narrower** token.

```http
POST /token
grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<Asha's access token>
&subject_token_type=urn:ietf:params:oauth:token-type:access_token
&audience=payments-api
&scope=payments:create
```

```json
{
  "sub": "asha-9482",
  "aud": "payments-api",
  "scope": "payments:create",
  "act": { "sub": "orders-api" },
  "exp": 1798200000
}
```

### Delegation vs impersonation

The `act` (actor) claim is what makes the difference.

- **Delegation:** the token says "`orders-api`, acting for Asha". The next service can check both, and the audit log shows both.
- **Impersonation:** the token says only "Asha". Nobody downstream can tell that a service was involved. Keep it for rare, audited cases such as a support "view as user" tool.

Delegation matters even more with AI agents, where "the user did it" and "the agent did it for the user" must not look the same in the logs. The agent side is in [[03 - Tool Engineering and Action Spaces]].

> [!warning] Check what your server really supports
> Keycloak's standard token exchange is fully supported and handles changing the audience and narrowing scopes. As of version 26.8, though, `act`-style delegation is a **preview** feature that's off by default, and the `resource` parameter isn't supported in its token exchange yet.

---

## Flows You Only Need to Recognise

You won't design with these, but you should know what each is and why it's rare or gone.

| Flow or term | One line |
|---|---|
| **Implicit** | Returned the access token directly in the URL. Removed in 2.1, because URLs leak |
| **Password grant** (ROPC) | The app collected the user's password itself. Removed, because that defeats the point of OAuth |
| **Device flow** | A TV or CLI shows a code, and you approve it on your phone |
| **DPoP** and **mTLS-bound tokens** | Tie a token to the client's private key, so a stolen token can't be used. A normal **bearer** token works for anyone who holds it |

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **Loose `redirect_uri` matching** | Codes sent to an attacker's page | Exact string match against registered URIs |
| **`aud` not checked** | A token for a low-value service opens a high-value one | Every API rejects tokens not issued for it |
| **One broad token used everywhere** | A leak in one service exposes all of them | Token exchange, narrow scopes, short lifetime |
| **Secret inside a mobile or browser app** | Extracted and used to impersonate the app | Treat it as a public client and use PKCE |
| **Scope treated as permission** | Any user with `orders:read` can read everyone's orders | Ownership check in the service |
| **New token on every service call** | The AS is overloaded, and an AS blip stops everything | Cache until shortly before expiry |
| **Token in a URL** | Leaks through logs and `Referer` | `Authorization` header only |

---

## Interview Lines

> [!tip] Say it like this
> - "OAuth gives an app limited access without the password. It's authorization, not login. OIDC adds login."
> - "Authorization code with PKCE for people, client credentials for services, token exchange when a service acts for a user."
> - "The code goes through the browser, the tokens don't. PKCE makes a stolen code useless."
> - "Scope says what, audience says where. Every API checks both."
> - "I don't forward the user's token across trust boundaries. I exchange it for a narrower one that names both the user and the calling service."
> - "401 means get a new token, 403 means this token will never be enough."

## Sources

- IETF, *The OAuth 2.1 Authorization Framework*, draft 18 (December 2026). https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
- RFC 9700, *Best Current Practice for OAuth 2.0 Security*. https://www.rfc-editor.org/rfc/rfc9700
- RFC 7636, *PKCE*. https://www.rfc-editor.org/rfc/rfc7636
- RFC 8693, *OAuth 2.0 Token Exchange*. https://www.rfc-editor.org/rfc/rfc8693
- RFC 8707, *Resource Indicators for OAuth 2.0*. https://www.rfc-editor.org/rfc/rfc8707
- RFC 9449, *DPoP*. https://www.rfc-editor.org/rfc/rfc9449
- Keycloak, *Configuring and using token exchange*. https://www.keycloak.org/securing-apps/token-exchange

## Related Notes

- [[18 - Security]]
- [[02 - Login Sessions and Browser Security]]
- [[04 - OIDC and Federated Login]]
- [[05 - JWT Verification and Revocation]]
- [[03 - Tool Engineering and Action Spaces]] (OAuth for MCP servers and agents)
