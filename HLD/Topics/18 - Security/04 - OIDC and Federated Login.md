---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# OIDC and Federated Login

> [!abstract] What this is
> **OpenID Connect** (OIDC) is the thin layer on top of OAuth that answers "**who just logged in?**" It adds one new thing, the **ID token**, and standardises everything around it. "Sign in with Google" is OIDC.
>
> The protocol part is small. The harder part is what your app does next: matching that login to a row in your database, keeping the user signed in, and logging them out properly.

---

## Why It Exists

OAuth gives an app a token to call an API. People quickly started using that as a login: "if I got a token, the user must be here". That's unsafe.

An access token says what its holder may do. It doesn't say who logged in, when, or **which app they logged in to**. Suppose a shady quiz app also gets Google access tokens for its users. If your app accepts "a valid Google access token" as proof of login, the quiz app's owner can send you *their user's* token and be logged in as that person.

OIDC fixes this with a token made for exactly this purpose. The ID token says who the user is, who vouched for them, when, and, most importantly, **which app it was issued to**.

OIDC uses its own names for the OAuth roles: your app is the **Relying Party** (RP) and the authorization server is the **OpenID Provider** (OP), often just called the **identity provider** (IdP).

---

## The Three Tokens

Each token has one intended reader. Most OIDC bugs come from sending a token to the wrong one.

| | ID token | Access token | Refresh token |
|---|---|---|---|
| Says | Who logged in, and how | What the holder may do | "Give me new tokens" |
| Meant for | **Your app** | **The API** | **The IdP only** |
| Format | Always a JWT | JWT or a random string | Usually a random string |
| Typical life | Used once at login | Minutes | Hours to weeks |
| Never | Send it to an API as a credential | Read it in the client to find out who the user is | Send it to an API |

> [!warning] Why not read the access token in the client?
> It isn't addressed to you. The IdP can change its format, or make it an opaque string, without telling you. If your app needs the user's name, read the ID token or call `/userinfo`.

---

## The Login Flow

OIDC login is the same [[03 - OAuth Flows and Delegation#Authorization Code + PKCE|Authorization Code + PKCE]] flow with two additions: the `openid` scope, which turns OIDC on, and a `nonce`.

```http
GET /authorize?response_type=code
  &client_id=shop-web
  &redirect_uri=https://shop.com/callback
  &scope=openid profile email
  &state=af0ifjsldkj
  &nonce=n-0S6_WzA2Mj
  &code_challenge=…&code_challenge_method=S256
```

The token response now has an `id_token` next to the access token. Decoded, its payload looks like this:

```json
{
  "iss": "https://auth.shop.com/realms/shop",
  "sub": "248289761001",
  "aud": "shop-web",
  "exp": 1798200300,
  "iat": 1798200000,
  "auth_time": 1798199990,
  "nonce": "n-0S6_WzA2Mj",
  "email": "asha@example.com",
  "email_verified": true
}
```

| Claim | Meaning |
|---|---|
| `iss` | Who issued it |
| `sub` | The user's permanent id **at that issuer** |
| `aud` | The app it was issued to: your `client_id` |
| `exp` / `iat` | When it expires, and when it was issued |
| `auth_time` | When the user actually logged in, which may be hours before `iat` if they already had a session at the IdP |
| `nonce` | The random value your app sent |
| `email_verified` | Whether the IdP checked that the user controls this address |

Which claims you get depends on the scopes: `profile` for name and picture, `email` for the address, and `offline_access` for a refresh token that keeps working after the user leaves.

### Validating the ID Token

Your library does this, but you should know the list, because misconfiguring it is how it breaks:

1. **Signature** is valid, using the IdP's public keys.
2. **`iss`** is exactly the IdP you expect.
3. **`aud`** contains your `client_id`. This is the check that stops the quiz app attack.
4. **`exp`** hasn't passed.
5. **`nonce`** equals the one you stored for this browser, so an ID token from another login can't be slipped in.

After that, the ID token has done its job. Create **your own session** and forget it. It isn't a session token, and its expiry isn't your session's expiry.

---

## Discovery: How Apps Configure Themselves

You don't hard-code the IdP's URLs. Every provider publishes a JSON document at a fixed path under its issuer:

```
https://auth.shop.com/realms/shop/.well-known/openid-configuration
```

It lists the endpoints below plus the supported algorithms and scopes. That's why most libraries need only an issuer URL and a client id.

| Endpoint | Used for |
|---|---|
| `/authorize` | Starting a login in the browser |
| `/token` | Swapping a code or refresh token for tokens |
| `/userinfo` | Fetching profile claims with an access token |
| `/jwks` | The public keys that verify signatures. See [[05 - JWT Verification and Revocation#JWKS and Key Rotation\|JWKS and Key Rotation]] |
| `/end_session` | Logging out at the IdP |

The exact paths differ between providers, which is the reason to read them from the document.

---

## Refresh Tokens and Rotation

Access tokens are short-lived so that a stolen one dies quickly. A **refresh token** saves the user from logging in again every few minutes. It's the most valuable thing the client holds, because it can keep creating access tokens for weeks.

**Rotation** limits the damage. Every use returns a **new** refresh token and cancels the old one. If a cancelled one ever shows up again, two parties have a copy, so the server cancels the whole **family**, and both must log in again.

```mermaid
sequenceDiagram
    participant T as Thief
    participant A as Real app
    participant AS as IdP
    Note over T: Steals refresh token R1
    A->>AS: Refresh with R1
    AS-->>A: Access token + R2 (R1 cancelled)
    T->>AS: Refresh with R1
    AS->>AS: R1 used twice!
    AS-->>T: Denied, whole family revoked
    A->>AS: Refresh with R2
    AS-->>A: Denied, log in again
```

The server can't tell which one is the thief, so it stops both. The real user sees one extra login.

For public clients this isn't optional: their refresh tokens must be rotated, or tied to a key (RFC 9700).

> [!warning] Rotation's classic bug
> Two browser tabs refresh at the same moment with the same token. The second one looks like theft, and the user is logged out at random. Fix it by letting only **one** refresh run at a time per session, or by allowing a few seconds of grace for the previous token.

---

## Logout: Three Sessions, Not One

"Log out" is harder than it looks, because a single login creates state in three places:

1. **Your app's session:** the cookie your app set.
2. **The IdP's session:** a cookie on `auth.shop.com`. This is what makes **single sign-on** (SSO) work: the second app sends you to the IdP, which already knows you.
3. **Tokens already issued**, which stay valid until they expire.

If you clear only the first, the user clicks "Log in" and is instantly back in without a password, because the IdP session is still alive. On a shared computer that's a real problem.

| Method | How it works | Weakness | Pick when |
|---|---|---|---|
| **Local logout** | Delete your app's session only | The IdP session survives | "Sign in with Google": users don't expect your app to log them out of Google |
| **RP-initiated** | Then redirect the browser to `/end_session` | Other apps may stay logged in | You own the IdP, and logout should mean logout |
| **Front-channel** | The IdP loads each app's logout URL in a hidden iframe | Breaks when browsers block third-party cookies, or the tab closes | Legacy only |
| **Back-channel** | The IdP sends each app's server a signed **logout token** | Each app must map it to its own sessions | Reliable logout across many apps |

Back-channel logout is the reliable one because it doesn't involve the browser. To support it, store the IdP's session id (`sid`) and the user's `sub` with each of your sessions, so you can find the right ones to delete.

---

## Sign In with Google: Mapping to Your Database

The token says `sub = 248289761001` from Google. Your database has never heard of it. Turning one into the other is where most real bugs are.

### Key on `(iss, sub)`, never on email

`sub` is only unique **within one issuer**, so the pair `(iss, sub)` is the identity. Emails change, and companies reassign them: the next `rahul@acme.com` would inherit the old one's account. The OIDC spec says plainly that `email` must not be used as a unique identifier.

Keep identities in their own table, so that one user can have several ways to log in:

```sql
users(id PK, display_name, email, created_at)

user_identities(
  user_id   REFERENCES users(id),
  iss       text,
  sub       text,
  linked_at timestamptz,
  PRIMARY KEY (iss, sub)
)
```

### First login: create the user on the spot

Creating the local user at their first login is called **just-in-time (JIT) provisioning**. Look up `(iss, sub)`. If it exists, log that user in. If not, create the `users` row and the `user_identities` row **in one transaction**. Two parallel first logins can race, and the primary key settles it: the loser gets a conflict and reads the winner's row.

### Account linking: the trap

Asha signed up with email and a password. A month later she clicks "Sign in with Google" using the same email. Merging the two feels helpful, but doing it blindly allows an account takeover, in two ways:

- **Unverified email at the IdP:** an attacker registers `asha@example.com` at a provider that doesn't verify addresses, signs in to your app with it, and lands in Asha's account.
- **Pre-hijacking:** the attacker signs up in *your* app with Asha's email and their own password *before she does*. Later Asha signs in with Google, you merge, and now the attacker's password opens her account.

| Situation | Safe action |
|---|---|
| `email_verified` is false or missing | Never link on it |
| Verified, but an account with that email exists | Ask the user to log in to the existing account first, then link |
| The existing account never verified its email | Don't trust its password: remove it, or make the user prove control of the email first |
| User is already logged in and clicks "Connect Google" | Link. They've proved both sides |

---

## Stronger Login for Sensitive Actions

An SSO session might be eight hours old when the user tries to change a payout account. OIDC lets the app ask for more, without building its own login screens.

| Parameter or claim | Use |
|---|---|
| `max_age=300` | "The login must be at most 5 minutes old." Then check `auth_time` yourself |
| `prompt=login` | Always show the login screen |
| `acr_values` / `acr` | Ask for a stronger level, then check the level you got |
| `amr` | Which methods were used, such as password or OTP |

The request can be tampered with in the browser, so **always verify the claim that comes back**. Asking isn't enough.

---

## Enterprise Words in One Line Each

These come up when you sell to companies. Knowing what problem each one solves is enough.

- **SAML 2.0:** the older, XML-based way to do SSO. Let the IdP translate it to OIDC so your code never sees the XML.
- **SCIM:** an API the customer's IdP uses to create, update and **remove** users in your app. SSO alone won't tell you that someone was fired.
- **Home realm discovery:** the user types `asha@acme.com`, and the domain decides which company's IdP to send them to.

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **Access token used as proof of login** | A token issued to another app logs its owner in to yours | Use the ID token and check `aud` |
| **Users keyed by email** | A changed or reassigned email opens the wrong account | Key on `(iss, sub)` |
| **Blind account linking** | Account takeover | Verified email **and** proof of owning the existing account |
| **Refresh race between tabs** | Random logouts | One refresh at a time, or a short grace window |
| **Logout clears only the app cookie** | One click and the user is back in | RP-initiated logout at your own IdP |
| **Employee leaves the customer's company** | Existing sessions and refresh tokens keep working | SCIM, back-channel logout, short refresh lifetimes |
| **IdP is down** | Nobody can log in; existing sessions keep working | See [[06 - Keycloak and Auth Architecture#Running the Identity Provider\|Running the Identity Provider]] |

---

## Interview Lines

> [!tip] Say it like this
> - "OAuth says what an app may do. OIDC adds an ID token that says who logged in, and to which app."
> - "ID token for my app, access token for the API, refresh token only for the IdP."
> - "I key users on issuer plus subject. Email is just an attribute, because it can change and be reassigned."
> - "I never auto-link accounts on a matching email. The user has to prove they own the existing one."
> - "With rotation, a reused refresh token means it was copied, so I revoke the whole family."
> - "Logout has three layers: my session, the IdP's session, and tokens already issued."

## Sources

- OpenID Foundation, *OpenID Connect Core 1.0*. https://openid.net/specs/openid-connect-core-1_0.html
- OpenID Foundation, *Back-Channel Logout 1.0*. https://openid.net/specs/openid-connect-backchannel-1_0.html
- OpenID Foundation, *Front-Channel Logout 1.0*. https://openid.net/specs/openid-connect-frontchannel-1_0.html
- RFC 9700, *Best Current Practice for OAuth 2.0 Security* (refresh token protection). https://www.rfc-editor.org/rfc/rfc9700

## Related Notes

- [[18 - Security]]
- [[03 - OAuth Flows and Delegation]]
- [[05 - JWT Verification and Revocation]]
- [[06 - Keycloak and Auth Architecture]]
