---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Security

> [!abstract] What this is
> Problems about **who can do what, and keeping data and systems safe**: authenticating users and services, tokens and their pitfalls, authorization models and where checks live, encryption and secrets, tenant isolation, abuse at the edge, and compliance-shaped constraints.

---

## Authentication

### How should callers authenticate?

- **Evidence:** strong · Akamai technical interview (LeetCode Discuss, 2025); Visa interview (LeetCode Discuss, Oct 2026); PracHub, *Design signup and login service* (Jun 2026)

> [!example]- Answer
> | Caller | Option | Costs you | Pick when |
> |---|---|---|---|
> | Web users | **Server-side session** (id in cookie, state in Redis/DB) | Shared store; CSRF to handle | One web app; instant logout/revocation matters |
> | Many services / mobile | **JWT** (signed claims, verified locally) | Hard to revoke; payload readable | Stateless verification across services |
> | Third-party login | **OAuth2 + OIDC** via a managed IdP | Redirects, provider dependency | "Log in with Google", enterprise SSO |
> | External developers | **API keys** | Leak in logs; rotate; pair with rate limits | Public APIs |
> | Service to service | **OAuth2 client credentials** | Secret storage and rotation | Across teams or companies, with scopes |
> | Internal services | **mTLS** (usually via a mesh) | Certificate issuance and rotation | Internal traffic in scope |
>
> - **Placement:** authenticate once at the gateway; authorize in the service that owns the data.
> - **Depth:** [[18 - Security#Sessions vs JWT]], [[18 - Security#OAuth2 and OIDC]], [[18 - Security#Machine identity]], [[03 - Networking and APIs#Authentication and Authorization]]

### Revoking access with stateless JWTs

- **Evidence:** strong · PracHub, *Design signup and login service* (Jun 2026); PracHub, *Design a scalable product authentication platform* (Jul 2026)

> [!example]- Answer
> | Option | Effect |
> |---|---|
> | **Short-lived access tokens (minutes) + revocable refresh token** | A ban takes effect within one access-token lifetime |
> | **Refresh-token rotation** | Reuse of an old refresh token signals theft |
> | **Denylist** | Instant, but reintroduces a lookup |
>
> - **Default:** short access tokens plus rotated, revocable refresh tokens; add a denylist only when a ban must apply instantly. If every service needs instant revocation, a server-side session (or opaque token) is the simpler answer.
> - **Depth:** [[18 - Security#Sessions vs JWT]]

### Explain OAuth 2.0 vs OIDC and the token types

- **Evidence:** strong · Visa interview (LeetCode Discuss, Oct 2026); Oracle PMTS (LeetCode Discuss, Jul 2025); IDFC First Bank senior developer (LeetCode Discuss, Jun 2026)

> [!example]- Answer
> | Token | For | What it says | Lifetime |
> |---|---|---|---|
> | **Access token** (OAuth 2.0) | The API | What the app may do on the user's behalf (scopes) | Short (minutes) |
> | **ID token** (OIDC, a JWT) | The client app | Who the user is | Short; never send it to an API |
> | **Refresh token** | The authorization server only | Trades for a new access token | Long-lived, stored server-side, rotated on each use |
>
> - **OAuth 2.0** is delegated authorization: a user lets an app call an API for them without sharing the password. **OIDC** is a thin layer on top that adds login, by returning an ID token.
> - **Default:** "OAuth says what the app may do, OIDC says who the user is. Auth code + PKCE for public clients; short access tokens, rotated refresh tokens."
> - **Depth:** [[18 - Security#OAuth2 and OIDC]], [[18 - Security#Authorization code + PKCE]]

### JWT validation mistakes

- **Evidence:** medium · Akamai technical interview (LeetCode Discuss, 2025)

> [!example]- Answer
> - **Rules:** pin the algorithm server-side (no `alg: none`), validate `iss`, `aud` and `exp`, put no secrets in the payload (signed, not encrypted), and avoid `localStorage` if XSS is possible (`HttpOnly` cookies move the risk to CSRF).
> - **Depth:** [[18 - Security#Sessions vs JWT]]

### Secure login for SPAs and mobile apps

- **Evidence:** medium · PracHub, *Design a chatbot* (OpenAI screen, Jun 2026)

> [!example]- Answer
> - **Fix:** authorization code flow + **PKCE** (an intercepted code is useless without the verifier). Send the ID token to the client, the access token to the API, never the ID token to an API.
> - **Depth:** [[18 - Security#Authorization code + PKCE]], [[18 - Security#OAuth2 and OIDC]]

### Credential stuffing on login

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fixes:** rate limit per account and per IP, bot detection, MFA, breached-password checks. **Depth:** [[18 - Security#Abuse and Edge Protection]]

---

## Authorization

### Choosing an authorization model

- **Evidence:** medium · PracHub, *Design a secure Copilot API* (Microsoft, Jun 2026)

> [!example]- Answer
> | Model | Costs you | Pick when |
> |---|---|---|
> | **RBAC** (roles) | Roles multiply when rules depend on context | Internal tools, a few fixed roles |
> | **ABAC** (attributes) | Hard to reason about and audit | Rules depend on department, region, amount, time |
> | **ReBAC** (relationship tuples, Zanzibar / SpiceDB / OpenFGA) | A dedicated service | Sharing models: docs, folders, repos |
>
> - **Depth:** [[18 - Security#Authorization: What You're Allowed to Do]]

### Where permission checks live (and IDOR)

- **Signal:** `GET /invoices/1234` checks login but not ownership.
- **Evidence:** medium · PracHub, *Design an authenticated online shopping service* (Aug 2026)

> [!example]- Answer
> - **Fix:** coarse checks at the gateway (token, route, scope) **plus** an ownership/permission check on every by-id read and write in the owning service. A policy engine (OPA) keeps rules consistent across many services.
> - **Depth:** [[18 - Security#Where checks live]]

---

## Data Protection

### Encryption in transit and at rest

- **Evidence:** medium · Akamai technical interview (LeetCode Discuss, 2025); PracHub, *Design and secure a REST inference API* (Mar 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **TLS at the edge, plain HTTP inside the VPC** | Internal traffic unencrypted | Common default |
> | **TLS everywhere / mTLS via mesh** | More ops | Internal traffic is in scope |
> | **Encryption at rest** | Doesn't stop anyone with valid DB credentials | Stolen disks and backups |
>
> - **HTTPS** is HTTP over TLS: TLS encrypts the connection, and the server's certificate proves you reached the right host. A cold connection pays one round trip for TCP and one for TLS 1.3 before the request; keep-alive and pooling avoid paying it per request.
> - **Depth:** [[18 - Security#In transit and at rest]], [[03 - Networking and APIs#What Happens When You Type a URL]], [[03 - Networking and APIs#Handshake Cost and Connection Reuse]]

### Encrypting lots of data with centrally controlled keys

- **Evidence:** medium · PracHub, *Design key management service* (Jul 2026)

> [!example]- Answer
> - **Fix:** **envelope encryption**: a local data key (DEK) encrypts the data, a KMS master key (KEK) encrypts the DEK, both stored together. Rotating the master key re-encrypts only DEKs. Least-privilege IAM on KMS, audited decrypts, separate keys per service or tenant.
> - **Depth:** [[18 - Security#KMS and envelope encryption]]

### Storing secrets

- **Evidence:** medium · PracHub, *Design key management service* (Jul 2026); PracHub, *Design a chatbot* (OpenAI screen, Jun 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | ~~Hard-coded or `.env` in git~~ | Leaked forever in history | Never |
> | **Env vars injected from a secret manager at deploy** | Readable by anything that reads the env | Acceptable default |
> | **Fetched from a secret manager at runtime** (Vault, cloud managers) | Manager must be up at startup | Preferred; rotation and audit |
> | **Dynamic secrets** (short-lived per-service DB credentials) | Vault setup | Auto-revoked credentials |
>
> - **Also:** pre-commit secret scanning; rotate immediately on a leak.
> - **Depth:** [[18 - Security#Secrets management]], [[19 - Deployment and Infrastructure#Config and Secrets]]

### Untrusted input reaching SQL, HTML or a shell

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** parameterised queries, allow-list validation at the boundary, context-aware output encoding. **Depth:** [[18 - Security#Input validation and injection]]

---

## Multi-Tenancy

### Keeping SaaS tenants isolated

- **Evidence:** strong · HighLevel SDE-3 (LeetCode Discuss, Jun 2026); PracHub, *Design a secure Copilot API* (Microsoft, Jun 2026); PracHub, *Design a tagging system and REST APIs* (Mar 2026)

> [!example]- Answer
> | Model | Costs you | Pick when |
> |---|---|---|
> | **Silo** (DB or stack per tenant) | Expensive; many deploys | Large enterprise or compliance-driven tenants |
> | **Pool** (shared tables, `tenant_id` on every row) | One query bug leaks data; noisy neighbours | Many small tenants; SaaS default |
> | **Bridge** (pool small, silo big; schema per tenant) | A routing layer | Mixed tenant sizes |
>
> - **Pool safety:** take the tenant from the token, never the request; one shared data-access layer; Postgres row-level security; tenant in every cache key and search filter; per-tenant rate limits and quotas.
> - **Depth:** [[18 - Security#Multi-Tenant Isolation]]

---

## Abuse and the Edge

### Scraping, bad bots, abusive clients

- **Evidence:** medium · PracHub, *Design a chatbot* (OpenAI screen, Jun 2026); PracHub, *Design search autocomplete* (May 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Token bucket per user/key/IP at the gateway**, 429 + `Retry-After` | Every public API |
> | **WAF** (managed rules, IP/geo blocks) | Public web apps; a filter, not a fix |
> | **Bot protection** (CAPTCHA, fingerprinting, behaviour scoring) | Login, signup, checkout, ticket and flash-sale flows |
>
> - **Depth:** [[18 - Security#Abuse and Edge Protection]], [[08 - Overload and Failure Handling#One caller floods the API / noisy neighbour]]

### Cross-origin browser access (CORS) and forged requests (CSRF)

- **Evidence:** medium · PracHub, *Design a chatbot* (OpenAI screen, Jun 2026); LeetCode Discuss offer post (early 2025)

> [!example]- Answer
> | Problem | Fix |
> |---|---|
> | **SPA on another origin** | CORS allow-list of trusted origins; never `*` with credentials or a reflected origin. CORS protects browsers, not your API |
> | **CSRF with cookie sessions** | `SameSite=Lax/Strict`, CSRF tokens, check `Origin` on state-changing requests; or bearer tokens in a header (moves risk to XSS) |
>
> - **Depth:** [[18 - Security#CORS]], [[18 - Security#CSRF]]

### DDoS and volumetric floods

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** absorb at the CDN/edge (Cloudflare, AWS Shield, CloudFront), WAF + rate limits, and never expose the origin IP. You can't out-provision a flood.
> - **Depth:** [[18 - Security#Abuse and Edge Protection]]

---

## Compliance-Shaped Constraints

### Handling PII

- **Evidence:** medium · PracHub, *Design and secure a REST inference API* (Mar 2026)

> [!example]- Answer
> - **Rules:** store only what's needed in a few owned stores; scrub logs; pseudonymise downstream; mask PII before it lands in the warehouse (ETL rather than ELT for those fields).
> - **Depth:** [[18 - Security#Compliance-Shaped Constraints]], [[20 - Data Processing and Analytics#ETL vs ELT]]

### Tamper-proof record of sensitive actions

- **Evidence:** medium · PracHub, *Design key management service* (Jul 2026); PracHub, *Design a feature flag service* (Oct 2026)

> [!example]- Answer
> - **Fix:** an append-only audit log in a store separate from the app database, retained per policy (admin access, permission changes, exports).
> - **Depth:** [[18 - Security#Compliance-Shaped Constraints]]

### Right to deletion across every copy

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Registry of PII stores + a deletion event every store consumes** | Replicas, caches, search, warehouse, Kafka |
> | **Crypto-shredding** (per-user key; delete the key) | Backups you can't edit |
>
> - **Depth:** [[18 - Security#Compliance-Shaped Constraints]]

### Card payments without PCI scope

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** the card form posts straight to the provider (Stripe, Adyen), which returns a token you store and charge; raw card numbers never touch your servers.
> - **Depth:** [[18 - Security#Compliance-Shaped Constraints]]

## Sources

- LeetCode Discuss, *Akamai technical interview* (2025). https://leetcode.com/discuss/post/7128883/
- LeetCode Discuss, *Visa interview update* (Oct 2026). https://leetcode.com/discuss/post/8606869/
- LeetCode Discuss, *Oracle PMTS interview* (Jul 2025). https://leetcode.com/discuss/post/6921902/
- LeetCode Discuss, *IDFC First Bank senior developer interview* (Jun 2026). https://leetcode.com/discuss/post/8443285/
- LeetCode Discuss, *Offer post 6436205* (early 2025). https://leetcode.com/discuss/post/6436205/
- LeetCode Discuss, *HighLevel SDE-3 webhook system design deep dive* (Jun 2026). https://leetcode.com/discuss/post/8351448/
- PracHub, *Design signup and login service* (Jun 2026). https://prachub.com/interview-questions/design-signup-and-login-service
- PracHub, *Design a scalable product authentication platform* (Jul 2026). https://prachub.com/interview-questions/design-a-scalable-product-authentication-platform
- PracHub, *Design a chatbot* (OpenAI technical screen, Jun 2026). https://prachub.com/interview-questions/design-ai-chat-bot-system
- PracHub, *Design a secure Copilot API* (Microsoft, Jun 2026). https://prachub.com/interview-questions/design-a-secure-copilot-api
- PracHub, *Design an authenticated online shopping service* (Aug 2026). https://prachub.com/interview-questions/design-an-authenticated-online-shopping-service
- PracHub, *Design a tagging system and REST APIs* (Mar 2026). https://prachub.com/interview-questions/design-a-tagging-system-and-rest-apis
- PracHub, *Design and secure a REST inference API* (Mar 2026). https://prachub.com/interview-questions/design-and-secure-a-rest-inference-api
- PracHub, *Design key management service* (Jul 2026). https://prachub.com/interview-questions/design-key-management-service
- PracHub, *Design search autocomplete* (May 2026). https://prachub.com/interview-questions/design-search-autocomplete
- PracHub, *Design a feature flag service* (Oct 2026). https://prachub.com/interview-questions/design-a-feature-flag-service-with-percentage-rollouts-and-allow-block-lists

## Related Notes

- [[25 - Problem to Solution Map]]
- [[18 - Security]] · [[03 - Networking and APIs]] · [[04 - Load Balancing CDN and Gateway]]
