---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# JWT Verification and Revocation

> [!abstract] What this is
> The view from the API: a request arrives with a token, so **do I trust it?** A JWT lets the API answer without calling anyone, which is why it scales. The price is that nobody can take it back before it expires.
>
> So there are two halves here: checking a token properly, and the ways to get revocation back when you need it.

---

## Why It Exists

With a server-side session, every request needs a lookup in a shared store. With 40 services and thousands of requests a second, that store becomes something every service depends on.

A **JWT** (JSON Web Token) moves the answer into the token itself. The identity provider writes down who the caller is and what they may do, then **signs** it. Any service with the public key can verify it locally, in well under a millisecond, with no network call.

---

## Anatomy

A JWT is three base64url strings joined by dots: `header.payload.signature`.

```json
// header
{ "alg": "RS256", "typ": "at+jwt", "kid": "key-2026-12" }

// payload
{
  "iss": "https://auth.shop.com/realms/shop",
  "sub": "asha-9482",
  "aud": "orders-api",
  "scope": "orders:read orders:write",
  "client_id": "shop-web",
  "iat": 1798200000,
  "exp": 1798200600,
  "jti": "7f3a…"
}
```

The signature covers the header and the payload, so changing one character of either breaks it.

**Base64 isn't encryption.** Paste any JWT into a decoder and you can read it all, so never put secrets or sensitive personal data inside. The signed form is called **JWS**, and it's what people normally mean by JWT. An encrypted form, **JWE**, exists but is rarely needed on top of HTTPS.

---

## Who Can Sign: HS256 vs RS256 and ES256

The algorithm decides **who can create tokens**, and that's an architecture choice, not a detail.

| | HS256 | RS256 / ES256 |
|---|---|---|
| Key | One shared secret | Private key signs, public key verifies |
| Who can verify | Anyone with the secret | Anyone |
| Who can **create** tokens | **Anyone who can verify** | Only the identity provider |
| Pick when | One service signs and verifies its own tokens | More than one service, or any external IdP |

With HS256 and 40 services, every one of them holds the secret, so hacking the least important one lets an attacker mint an admin token for all of them. With RS256, a hacked service has only the public key, which is already public.

`ES256` does the same job as `RS256` with much smaller signatures. See [[01 - Crypto TLS and SSH#RSA vs ECDSA vs Ed25519|RSA vs ECDSA vs Ed25519]].

---

## JWKS and Key Rotation

The API needs the IdP's public key, and that key changes over time. So the IdP publishes its current public keys at a URL, as a **JWKS** (JSON Web Key Set). Each has an id, the `kid`, and each token's header says which `kid` signed it.

```mermaid
flowchart TD
    T[Token arrives] --> K{kid in cache?}
    K -->|yes| V[Verify signature]
    K -->|no| F[Fetch JWKS once]
    F --> K2{kid there now?}
    K2 -->|yes| V
    K2 -->|no| X[Reject: 401]
```

The API caches the keys and fetches again only when it sees an unknown `kid`. **Limit how often that can happen**, or an attacker sending random `kid` values makes your API flood the IdP.

**Rotating a key without breaking anyone** takes an overlap:

1. **Publish** the new public key next to the old one, and wait for caches to pick it up.
2. **Sign** new tokens with the new key.
3. **Keep the old key published** until the last token signed with it has expired.
4. **Remove** the old key.

If the private key has *leaked*, skip the overlap: remove the key immediately and accept that everyone has to get new tokens.

---

## The Verification Checklist

Every API that accepts tokens does all of these. Skipping any one of them is a known way to get breached.

| # | Check | If you skip it |
|---|---|---|
| 1 | **Algorithm** is on *your* list | The attacker picks it: `alg: none` means no signature at all |
| 2 | **Signature** matches a key from *your configured* issuer | Anyone can write a token |
| 3 | **`iss`** is exactly your IdP | Tokens from another IdP or environment are accepted |
| 4 | **`aud`** includes this API | A token for another service works here |
| 5 | **`exp`** (and `nbf`) with a small allowance for clock differences | Old stolen tokens work forever |
| 6 | **Token type** is access token (`typ: at+jwt`) | An ID token gets accepted as an access token |
| 7 | **Scope** allows this endpoint | The app does more than it was allowed |
| 8 | **This user may touch this object** | IDOR: change the id, read someone else's order |

The first seven belong in a well-known library or in the framework's configuration, not in your own code. The eighth can only be your code, because only your service knows who owns order 981. See [[18 - Security#Where checks live|Where checks live]].

Two notes on the table:

- **Never take the key or its URL from the token itself.** Headers such as `jku` or `jwk` can carry them, and trusting those means the attacker supplies both the lock and the key.
- **`typ: at+jwt`** is the standard marker for JWT access tokens (RFC 9068), but not every IdP sends it. If yours doesn't, `aud` has to do this job: ID tokens carry the client id there, not your API.

Framework versions of this: [[09 - Spring Security#JWT Resource Server|Spring Security]] and [[07 - FastAPI Security and Middleware|FastAPI]].

---

## Getting Revocation Back

An employee is fired at 10:00. Their access token, issued at 09:58, is valid until it expires. Signature, issuer and audience are all fine. How do you stop it?

There's no free answer. Every option brings back some of the shared state that JWTs removed, so choose by **how long you can tolerate a dead token working**.

| Option | How it works | Delay | Cost | Pick when |
|---|---|---|---|---|
| **Short lifetime + revoke the refresh token** | Do nothing to the access token; it dies in minutes | Up to its lifetime (5–15 min) | None | The default for most systems |
| **Denylist** | Store revoked token ids (`jti`) in Redis until they expire; every request checks | Near instant | One Redis read per request | You must kill **specific tokens**, e.g. on logout |
| **Valid-after time per user** | Store "ignore Asha's tokens issued before 10:00" and compare with `iat` | Near instant | One small cached read per request | Kill **all** of a user's tokens: password change, ban |
| **Opaque token + introspection** | The API asks the IdP about each token | Instant, or your cache time | A network call per request | Few APIs, or strict control |
| **Check at sensitive endpoints only** | Normal reads trust the JWT; payments do a live check | Instant where it matters | Small | A good middle ground |

> [!example] How big does a denylist get?
> Entries can be dropped once the token would have expired anyway. With 10,000 revocations an hour and 15-minute tokens, only about 10,000 × 0.25 = **2,500** are live at once. Size is never the problem. The extra read on every request, and what happens when Redis is down, are.

Decide that last part in advance. If Redis is unreachable, **failing open** (accept the token) keeps the site up but lets revoked tokens through. **Failing closed** is safer but turns a Redis problem into a full outage. A common split is to fail open for normal reads and closed for money and admin actions.

You can remove the per-request read by **pushing** revocations: publish an event, and each gateway keeps the short list in memory.

---

## Opaque Tokens and the Phantom Token Pattern

An **opaque token** is just a random string. It means nothing by itself, so the API sends it to the IdP's **introspection** endpoint (RFC 7662), which replies `{"active": true, "sub": …, "scope": …}` or `{"active": false}`.

| | JWT | Opaque + introspection |
|---|---|---|
| Check | Local | Network call |
| Revocation | Waits for expiry | Immediate, unless cached |
| What the client can see | All claims | Nothing |
| If the IdP is down | Existing tokens still work | **Every request fails** |
| Pick when | Many internal services | Public clients, strict revocation |

The **phantom token** pattern takes the best of both. Outside, clients hold an opaque token. The gateway swaps it for a JWT, and services inside verify that JWT locally.

```mermaid
flowchart LR
    C[Client] -->|opaque token| G[Gateway]
    G -->|introspect, cached| I[IdP]
    I -->|JWT| G
    G -->|JWT| A[orders-api]
    G -->|JWT| P[payments-api]
```

You get one place to revoke, no claims leaking to clients, and no network calls between services. The cost is that the gateway cache decides your revocation delay, so keep it short.

---

## Keep Tokens Small

It's tempting to put every permission in the token so that services never look anything up. Two things go wrong.

- **Size.** The token travels on every request. Many servers limit headers to around 8 KB by default, and a user in 300 groups can go past that. The result is a confusing error (often `431` or `400`) that hits only your biggest customers.
- **Staleness.** Permissions in a token are a snapshot. Remove someone's admin role, and their token still says admin until it expires.

So put **identity and coarse facts** in the token (user, tenant, scopes, maybe one or two roles), and look up **detailed permissions** in the service or a policy engine. More in [[06 - Keycloak and Auth Architecture#Keeping Permissions Fresh|Keeping Permissions Fresh]].

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **`alg` taken from the token** | Forged tokens accepted | Fixed list of allowed algorithms |
| **`aud` not checked** | One service's token works on all | Each API checks for its own name |
| **Key rotated without overlap** | Sudden 401s everywhere | Publish first, sign later, remove last |
| **JWKS endpoint down** | New `kid` values can't be verified | Keep using cached keys; alert |
| **Unknown `kid` flood** | Your API overloads the IdP | Limit JWKS refetches |
| **Clocks out of sync** | Fresh tokens rejected as "not valid yet" | NTP, plus a small allowance (up to a minute or so) |
| **Long-lived access tokens** | A stolen token works for days | Minutes, plus refresh |
| **Tokens in logs** | Anyone who can read logs can act as users | Redact the `Authorization` header |

---

## Interview Lines

> [!tip] Say it like this
> - "With HS256, anyone who can verify can also forge. With several services I use RS256 or ES256."
> - "Services fetch public keys from JWKS, cache them by `kid`, and rotation overlaps the old and new keys."
> - "I check algorithm, signature, issuer, audience, expiry and scope. Then the service checks that the user owns the object."
> - "JWTs trade revocation for scale. My default is a short lifetime plus a revocable refresh token, and a live check on payments."
> - "For 'log out everywhere' I store a valid-after time per user instead of listing every token."
> - "Outside opaque, inside JWT: the gateway swaps them."

## Sources

- RFC 8725, *JSON Web Token Best Current Practices*. https://www.rfc-editor.org/rfc/rfc8725
- RFC 9068, *JWT Profile for OAuth 2.0 Access Tokens*. https://www.rfc-editor.org/rfc/rfc9068
- RFC 7662, *OAuth 2.0 Token Introspection*. https://www.rfc-editor.org/rfc/rfc7662

## Related Notes

- [[18 - Security]]
- [[01 - Crypto TLS and SSH]]
- [[04 - OIDC and Federated Login]]
- [[06 - Keycloak and Auth Architecture]]
