---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# Security

> [!abstract] What this is
> The deep version of [[18 - Security]]. The overview note is the short summary of all of security in a design round. The numbered files go deep on one part of it: **login, tokens and permissions**, plus the TLS and SSH layer they stand on.

---

## Files

| File | What it covers | Read when |
|---|---|---|
| [[18 - Security]] | The overview: AuthN, AuthZ models, encryption and KMS, tenant isolation, edge protection, compliance | You want the whole picture first |
| [[01 - Crypto TLS and SSH]] | Hash vs encrypt vs sign, RSA, certificates, HTTPS, mTLS, SSH | They ask what happens in a TLS handshake, or mTLS vs tokens |
| [[02 - Login Sessions and Browser Security]] | Password storage, MFA, passkeys, cookies, XSS vs CSRF | You own the login page, or they ask where to keep a token |
| [[03 - OAuth Flows and Delegation]] | Code + PKCE, client credentials, scopes, audience, token exchange | An app or a service needs access to an API |
| [[04 - OIDC and Federated Login]] | The three tokens, refresh rotation, logout, "Sign in with Google", account linking | They ask how login or SSO works |
| [[05 - JWT Verification and Revocation]] | JWKS, the verification checklist, revocation, opaque tokens | They ask how an API trusts a token, or how to log someone out everywhere |
| [[06 - Keycloak and Auth Architecture]] | Keycloak, BFF, gateway vs service checks, stale permissions, migration | You're drawing auth on the whiteboard |

---

## Reading Order

Read 01 → 06 in order. Each one uses the words the previous one explained: keys and signatures, then cookies, then OAuth, then OIDC on top of it, then tokens from the API's side, then the full design. File 06 ends with one request that touches every piece, which is a good test of the whole set.

Permission models (RBAC, ABAC, ReBAC) stay in [[18 - Security#Authorization: What You're Allowed to Do|the overview]], with the worked design in [[MD-17 - ReBAC Authorisation Graph and Consistent Cache|MD-17]].

**Left out on purpose:** the maths inside the algorithms, attacking protocols (pen-testing), SAML's XML internals, and compliance audits. Those belong to security engineers.

---

## Related Notes

- [[HLD/Topics/README]]
- [[11 - Security]] (symptom to solution)
- [[03 - Networking and APIs]]
- [[09 - Spring Security]] and [[07 - FastAPI Security and Middleware]] (the same ideas in code)
- [[03 - Tool Engineering and Action Spaces]] (OAuth for MCP servers and agents)
