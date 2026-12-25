---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# Login, Sessions and Browser Security

> [!abstract] What this is
> What happens when *you* own the login: how to store a password, add a second factor, remember the user with a cookie, and stop other websites from abusing that cookie. Even if you hand login to Google or Keycloak, your app still ends up with a **session in a browser**, so the second half of this note always applies.
>
> Most OAuth rules that look strange later exist because of the browser behaviour explained here.

---

## Why It Exists

HTTP has no memory. Every request arrives as if from a stranger, so after checking a password once, you need something the browser can show on each later request to say "still me". That something is worth as much as the password itself: whoever holds it **is** the user.

So there are two problems to solve. First, check who the user is without becoming the company whose password database leaked. Second, hand the browser a proof of login that scripts can't steal and other sites can't misuse.

---

## Storing Passwords

Assume your database will leak one day. The goal is that the leak still doesn't reveal the passwords.

You never store the password, and you never **encrypt** it either, because whoever steals the key gets all of them. You store a **slow, salted hash**. At login you hash what the user typed and compare.

| Piece | What it does |
|---|---|
| **Slow, memory-hard hash** | Your server does it once per login and barely notices. An attacker must do it for every guess, so billions of guesses become impractical |
| **Salt** | A random value per user, stored next to the hash. Two users with the same password get different hashes, and precomputed tables are useless. Libraries add it for you |
| **Pepper** (optional) | One secret for the whole system, kept in a secret manager and **not** in the database. A stolen database alone can't be cracked |

OWASP's current advice on which algorithm to use:

| Algorithm | Minimum settings | Pick when |
|---|---|---|
| **Argon2id** | 19 MiB memory, 2 iterations, 1 thread | The default for anything new |
| **scrypt** | N = 2^17, r = 8, p = 1 | Argon2id isn't available |
| **bcrypt** | Work factor 10 or more | Existing systems. It only reads the first **72 bytes** of the password |
| **PBKDF2-HMAC-SHA256** | 600,000 iterations | FIPS compliance is required |

To move from an old algorithm to a new one, you can't convert the hashes, because you don't have the passwords. Instead, **rehash at the next login**: check against the old hash, and if it matches, save a new hash of the password the user just typed. Store the algorithm name with each hash so both can exist together.

### Password rules that help

Many familiar rules make passwords worse. NIST's current guidance (SP 800-63B-4) says to do this instead:

- **Length over symbols:** at least 15 characters when the password is the only factor, or 8 when there's a second one. Allow at least 64.
- **No forced mixtures** ("one capital, one symbol") and **no periodic resets**. Force a change only when there's evidence of a leak.
- **Check new passwords against a list** of common and breached ones. This helps far more than symbols.

### The login endpoint itself

A good hash doesn't help if the endpoint can be hammered. Attackers replay leaked email and password pairs from other sites (**credential stuffing**), so limit attempts per account **and** per IP, and add bot checks when failures spike.

Return the same message for "no such user" and "wrong password", and take about the same time for both, otherwise the endpoint tells attackers which emails have accounts. The same goes for signup and password reset.

A **reset link** is a temporary password, so treat it like one: random, single-use, expiring in minutes, stored hashed, and sent only to the address on file. After a reset, end the user's other sessions.

---

## Second Factors and Passkeys

A password is something you know, and it can be phished: a convincing fake page collects it and logs in as you. A second factor adds something you **have**. The important question is whether that factor can *also* be typed into the fake page.

| Factor | How it works | Phishable? | Pick when |
|---|---|---|---|
| **SMS code** | Server texts a code | Yes, and numbers can be hijacked (SIM swap) | Reach matters most; better than nothing |
| **Authenticator app (TOTP)** | Phone and server share a secret; both compute a code from the current 30-second window | Yes, if relayed quickly | A free, offline second factor |
| **Push approval** | Tap approve on your phone | Partly: users approve spam prompts. Matching a number helps | Workforce login |
| **Passkey / security key** (WebAuthn) | Your device signs a challenge with a private key | **No** | The best option for new systems |

### Why passkeys can't be phished

A **passkey** is a key pair made for one website. The site stores only the public key. To log in, the site sends a random challenge, you unlock your device with a fingerprint or PIN, and the device signs the challenge.

```mermaid
sequenceDiagram
    participant U as Device
    participant B as Browser
    participant S as shop.com
    B->>S: I want to log in
    S-->>B: Random challenge
    B->>U: Sign this for shop.com
    U->>U: Fingerprint or PIN
    U-->>B: Signature
    B->>S: Signature
    S->>S: Verify with stored public key
```

The browser, not the user, decides which site the signature is for. On `sh0p.com`, the browser looks for a passkey belonging to `sh0p.com` and finds none. There's nothing for the user to type into the wrong place, and nothing secret on the server to leak.

The hard part is **recovery**. If losing the phone means losing the account, support will add a weak bypass, and attackers will use that instead. Plan for synced passkeys, more than one registered device, and recovery codes.

---

## Sessions and Cookies

After login, the simplest safe design is a **server-side session**: a long random id in a cookie, and the real data (user id, login time, device) in Redis or the database under that id. The comparison with JWTs is in [[18 - Security#Sessions vs JWT|Sessions vs JWT]].

The cookie's attributes do most of the security work, so know what each one stops.

| Attribute | What it does | Stops |
|---|---|---|
| `HttpOnly` | JavaScript can't read the cookie | A script stealing the session id |
| `Secure` | Sent only over HTTPS | Reading it on open Wi-Fi |
| `SameSite=Lax` | Not sent on cross-site requests, except when the user follows a link (top-level GET) | Most CSRF |
| `SameSite=Strict` | Never sent on any cross-site request | More CSRF, but a user arriving from an email link looks logged out |
| `SameSite=None` | Sent everywhere; requires `Secure` | Nothing. Only for real cross-site embedding |
| `__Host-` name prefix | Browser insists on `Secure`, `Path=/` and no `Domain` | A subdomain planting a fake cookie |

```http
Set-Cookie: __Host-session=9f2c…; Secure; HttpOnly; SameSite=Lax; Path=/
```

Four rules for the session's life:

1. **New id at login.** Otherwise an attacker can plant an id they know before you log in, then use it afterwards. This is **session fixation**.
2. **Two timeouts:** an idle one (no activity) and an absolute one (however active).
3. **Logout deletes it on the server**, not just the cookie.
4. **Ask again for sensitive actions.** Changing the email or adding a payee should need a fresh login or second factor (**step-up authentication**).

Listing a user's sessions, with "log out this device", is easy when sessions are rows you own. Index them by `user_id`.

---

## XSS vs CSRF

These two get mixed up because both abuse a logged-in user. The difference is **where the attacker's code runs**.

| | XSS | CSRF |
|---|---|---|
| Where the attacker is | **Inside** your page: their script runs as your site | **Outside**: a different site makes the browser send you a request |
| What they can do | Anything the user can, and read the responses | Trigger an action, but not read the response |
| Why it works | You put user input into the page without encoding it | Browsers attach your cookies automatically |
| Main fix | Encode output (frameworks do it by default), sanitise rich text, add a **Content Security Policy** | `SameSite` cookies, CSRF tokens, checking where the request came from |

**`HttpOnly` doesn't stop XSS.** It stops the script from *stealing* the cookie, but the script can still send requests from the victim's page while it's open. That's a real improvement (the attack ends when the tab closes), but the actual fix is not having XSS.

### Layering CSRF defences

`SameSite=Lax` covers most cases, but it has gaps:

- It allows top-level GET requests, so **a GET must never change anything**.
- "Same site" means the same registrable domain. A hacked `blog.shop.com` counts as same-site with `shop.com`.

So add one more layer for cookie-based apps:

| Defence | How it works | Pick when |
|---|---|---|
| **CSRF token** | Server puts a random token in the page and requires it on every change; other sites can't read it | Server-rendered apps; most frameworks have it built in |
| **`Sec-Fetch-Site` check** | The browser says whether the request is cross-site; reject cross-site changes, falling back to `Origin` for old browsers | Modern apps; needs no client changes |
| **Custom header** | Require a header such as `X-Requested-With`; other origins can't add it without passing CORS | JSON APIs called only by your own frontend |

APIs that read an `Authorization` header instead of a cookie don't have this problem, because browsers don't attach that header by themselves.

---

## Where a Browser App Keeps Its Tokens

If your frontend holds tokens, they have to live somewhere, and every option is a trade between the two attacks above.

| Place | XSS can steal it? | CSRF risk? | Pick when |
|---|---|---|---|
| `localStorage` | **Yes**, and use it later from anywhere | No | Avoid for tokens |
| JavaScript memory | Harder, but a script in the page can still get at it | No | Short-lived access token only; it's lost on refresh |
| `HttpOnly` cookie | No, but XSS can still send requests | Yes, so add the defences above | The default |
| **Not in the browser at all** (BFF) | No token to steal | Yes, it's a cookie session | Anything sensitive. See [[06 - Keycloak and Auth Architecture#Backend for Frontend (BFF)\|Backend for Frontend]] |

CORS is the other browser rule people expect to protect them, and it doesn't protect your API. See [[18 - Security#CORS|CORS]].

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **Database leak with fast hashes** | Most passwords cracked, then tried on other sites | Argon2id, salt, optional pepper |
| **Credential stuffing** | Real accounts opened with passwords leaked elsewhere | Limits per account and IP, breached-password check, second factor |
| **Session fixation** | Attacker shares the victim's session after login | New session id at login |
| **XSS with a token in `localStorage`** | Token stolen and used from another machine | `HttpOnly` cookie or a BFF, plus fixing the XSS |
| **State change on GET** | A link or image triggers it, even with `SameSite=Lax` | Only POST, PUT, PATCH, DELETE change data |
| **Weak recovery flow** | Attacker skips the strong login and resets it | Treat recovery as a login: short-lived, single-use, notify the user |
| **Redis session store down** | Everyone appears logged out | Replicated Redis; decide in advance whether to fail closed |
| **Password reset leaves old sessions alive** | The attacker stays logged in | End all other sessions on reset |

---

## Interview Lines

> [!tip] Say it like this
> - "Passwords are hashed with Argon2id and a per-user salt. SHA-256 is too fast, which helps the attacker."
> - "I can't convert old hashes, so I rehash with the new algorithm when the user next logs in."
> - "Passkeys are phishing-resistant because the browser ties the signature to the real domain. The user has nothing to type into a fake page."
> - "The session cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, and I issue a new id at login."
> - "XSS runs inside my page, CSRF comes from outside it. `HttpOnly` limits the first, `SameSite` plus a CSRF token handles the second."

## Sources

- OWASP, *Password Storage Cheat Sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP, *Session Management Cheat Sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP, *Cross-Site Request Forgery Prevention Cheat Sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- NIST, *SP 800-63B-4, Authentication and Authenticator Management*. https://pages.nist.gov/800-63-4/sp800-63b.html

## Related Notes

- [[18 - Security]]
- [[01 - Crypto TLS and SSH]]
- [[03 - OAuth Flows and Delegation]]
- [[08 - Reliability]] (rate limiting)
