---
tags: [hld/topics/security, status/draft]
created: 2026-12-25
updated: 2026-12-25
---
# Crypto, TLS and SSH

> [!abstract] What this is
> The ground floor under every login system. JWTs, HTTPS, mTLS and SSH look like four different topics, but all of them are built from the same few operations: **hash**, **encrypt**, **sign**. Once you know which operation is being used and **who holds which key**, the rest is detail.
>
> The maths inside RSA or elliptic curves is out of scope. You only need to know what each tool proves and when to pick it.

---

## Why It Exists

When your browser talks to `shop.com`, the bytes pass through Wi-Fi routers, ISPs and cloud networks you don't control. Three things can go wrong on the way: someone **reads** the data, someone **changes** it, or the machine on the other end **isn't really** `shop.com`.

Cryptography gives you one answer for each: encryption for secrecy, MACs and signatures for tamper detection, and certificates for identity. Everything in this note is one of those three.

---

## The Four Operations

People say "encrypted" for all of these, and that's where the confusion starts. They do different jobs, and the quickest way to tell them apart is to ask what key is involved.

| Operation | Key | What it gives you | Can you get the input back? | Pick when |
|---|---|---|---|---|
| **Hash** (SHA-256) | None | A fingerprint: change one bit and the output changes completely | No | Checking a file is unchanged, PKCE's `code_challenge` |
| **MAC** (HMAC-SHA256) | One shared secret | Proof that someone **holding the secret** made this message | No, you recompute and compare | Webhook signatures, `HS256` JWTs |
| **Symmetric encryption** (AES-GCM, ChaCha20) | One shared secret | Secrecy, and tamper detection in modern modes | Yes, with the same key | Bulk data: TLS traffic, disks, database fields |
| **Asymmetric** (RSA, ECDSA, Ed25519) | A **pair**: private and public | Signatures, and agreeing on a secret with a stranger | Depends on use | Certificates, `RS256`/`ES256` JWTs, SSH keys |

Symmetric crypto is fast but has one problem: both sides need the same key, so how do you send it safely the first time? Asymmetric crypto solves that but is far slower. So real systems use both: **asymmetric to start the conversation, symmetric to carry it**. TLS works exactly like this.

> [!warning] Passwords are the exception
> SHA-256 is a *fast* hash, which is exactly wrong for passwords: an attacker with your database can try billions of guesses. Passwords need a deliberately slow hash such as Argon2id. See [[02 - Login Sessions and Browser Security#Storing Passwords|Storing Passwords]].

---

## Public and Private Keys: Two Different Jobs

A key pair can be used in two directions, and mixing them up is the most common mistake here.

| Job | Who uses which key | What it proves |
|---|---|---|
| **Encrypt to someone** | Anyone encrypts with the **public** key; only the owner decrypts with the **private** key | Only the owner can read it |
| **Sign something** | The owner signs with the **private** key; anyone verifies with the **public** key | Only the owner could have written it, and it wasn't changed |

Almost everything in login systems is the **second** job. A JWT signed with `RS256` isn't hidden from anyone. It's readable by all, but only the identity provider could have produced that signature.

To sign, you hash the message and run the private key over the hash. To verify, you hash the message yourself and check it against the signature with the public key. That's why signing a 1 GB file is still quick: only the small hash goes through the slow maths.

### RSA vs ECDSA vs Ed25519

These are different algorithms for the same job. The practical difference is size, speed and how easy they are to misuse.

| Algorithm | Key and signature size | Notes | Pick when |
|---|---|---|---|
| **RSA** (2048+ bits) | Large: a 2048-bit key gives a 256-byte signature | Oldest, supported everywhere; verifying is very fast, signing is slow | You need the widest compatibility (`RS256` is the default for OIDC ID tokens) |
| **ECDSA** (P-256) | Small: 64-byte signature in a JWT | Needs a good random number per signature; reusing one leaks the private key | Smaller tokens and certificates (`ES256`) |
| **Ed25519** | Small: 32-byte public key, 64-byte signature | No per-signature randomness needed, so harder to get wrong | SSH keys, and new systems where both sides support it |

---

## Certificates: Why You Trust a Public Key

A public key on its own proves nothing. If a server says "here's my public key, I'm `shop.com`", an attacker can say the same with *their* key. You need someone you already trust to vouch for it.

That voucher is an **X.509 certificate**: a small signed document saying "this public key belongs to `shop.com`, valid until this date", signed by a **Certificate Authority** (CA). Your browser and operating system ship with a list of trusted **root CAs**.

```mermaid
flowchart LR
    R[Root CA<br/>in your OS] -->|signs| I[Intermediate CA]
    I -->|signs| L[shop.com cert]
    L --> K[shop.com public key]
```

When your browser gets the certificate, it checks four things:

1. **Chain:** each certificate is signed by the one above, ending at a root it trusts.
2. **Name:** the hostname in the URL matches a name in the certificate.
3. **Dates:** it's valid right now.
4. **Possession:** the server proves, by signing part of the handshake, that it holds the matching private key. A certificate is public, so anyone can copy it. Only the real owner can sign with it.

Public certificates are getting much shorter lives. The CA/Browser Forum voted in 2025 to cut the maximum from 398 days to **47 days by March 2029**, in steps that began in March 2026. In practice that means renewal must be **automated** (ACME, cert-manager, or the cloud provider's managed certificates).

---

## TLS and HTTPS

**HTTPS is ordinary HTTP inside a TLS connection.** TLS first proves the server's identity and agrees on a secret key, then encrypts everything with that key.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello + my temporary public key
    S->>C: ServerHello + my temporary public key
    Note over C,S: Both compute the same session key
    S->>C: Certificate + signature + Finished (encrypted)
    Note over C: Check chain, name, dates, signature
    C->>S: Finished + first HTTP request (encrypted)
    S->>C: HTTP response (encrypted)
```

The clever part is the **key exchange** (ECDHE). Each side makes a temporary key pair, sends only the public half, and combines the other's public half with its own private half. Both arrive at the same secret, which never crossed the network. Someone recording the traffic sees both public halves and still can't compute it.

Because those keys are temporary, TLS 1.3 always has **forward secrecy**: if the server's private key leaks next year, traffic recorded today still can't be decrypted. The certificate's key is only used to **sign** the handshake, never to encrypt your data.

How many round trips this costs, and how connection reuse avoids them, is in [[03 - Networking and APIs#Handshake Cost and Connection Reuse|Handshake Cost and Connection Reuse]].

### What HTTPS does and doesn't protect

| HTTPS protects | HTTPS doesn't protect |
|---|---|
| The path, headers, cookies, tokens and body in transit | The **hostname**, which is usually visible through DNS and the TLS handshake |
| Against someone changing the response on the way | Data once it reaches the server, its logs or its database |
| Against a fake server without a valid certificate | Against a real, valid site that happens to be a phishing site |
| | Against a **client** you don't trust: TLS says nothing about who the caller is |

The last row is the reason the rest of this folder exists. HTTPS tells the client who the server is. The server still has no idea who the *user* is, and that's the job of sessions, OAuth and OIDC.

### Where TLS ends

TLS usually ends (**terminates**) at the load balancer or gateway, which then talks to your services. What happens on that inner hop is a design choice.

| Option | Cost | Pick when |
|---|---|---|
| **Plain HTTP inside** the private network | Anyone inside the network can read tokens | Small setups that accept that risk |
| **Re-encrypt** from the gateway to services | Certificates to manage internally | Sensitive data, or a compliance requirement |
| **mTLS everywhere** through a service mesh | A mesh to run ([[04 - Load Balancing CDN and Gateway#Service Mesh and Sidecars\|Service Mesh and Sidecars]]) | Many services, and you don't want to trust the network |

---

## mTLS: Both Sides Show a Certificate

In normal TLS only the server proves its identity. In **mutual TLS**, the server also asks the client for a certificate, and the client proves it holds the matching private key. If it can't, the connection fails **before any HTTP request is read**.

This gives you service identity with no password or API key to leak. The payments service accepts connections only from callers whose certificate says "I'm the orders service", signed by your company's **private CA**.

mTLS proves **which service** is calling. It doesn't say **which user** the call is for, so user-facing requests normally carry a token as well.

| | mTLS | OAuth client credentials |
|---|---|---|
| Proves identity with | A certificate and private key | A client id and secret (or signed assertion), swapped for a token |
| Works at | The connection | Each HTTP request |
| Carries permissions? | No, only identity | Yes: scopes and audience |
| Main pain | Issuing and rotating certificates | Storing and rotating secrets; the auth server must be up |
| Pick when | Internal calls, especially with a mesh doing the rotation | Calls across teams or companies, or when you need scopes |

> [!tip] They work together
> A common strong setup is mTLS for "this really is the orders service" plus a token for "it's acting for user 42 with `payments:write`". A token can even be **tied** to the client's certificate (RFC 8705), so a stolen token is useless without the key.

---

## SSH: Same Maths, Different Trust

SSH is how you get a shell on a remote machine, copy files, tunnel ports, and push to GitHub. It has nothing to do with web login, but it uses the same key pairs, so it's worth two minutes.

There are **two** identity checks, one in each direction.

**1. Is this the right server?** SSH normally uses no CAs. The first time you connect, it shows you the server's key fingerprint and asks if you trust it. Your answer is saved in `~/.ssh/known_hosts`. This is called **trust on first use**. If the key is different next time, SSH refuses and warns loudly, because either the server was rebuilt or someone is in the middle.

**2. Are you allowed in?** Your **public** key sits in the server's `~/.ssh/authorized_keys`. Your machine signs data that includes this connection's unique **session id** with your private key, and the server checks the signature. The private key never leaves your laptop, and because the session id is different every time, a captured signature can't be reused.

```bash
ssh-keygen -t ed25519                        # make a key pair
ssh -J bastion.shop.com app-7.internal       # reach a private box through a bastion
ssh -L 5433:db.internal:5432 bastion.shop.com  # localhost:5433 now reaches the private DB
```

A **bastion** (jump host) is the one machine exposed to SSH; everything else stays on the private network. The last command is **port forwarding**, the usual way to reach a private database from your laptop.

| | TLS / HTTPS | SSH |
|---|---|---|
| How you trust the server | A CA vouches for it | You accept it the first time |
| How the user proves identity | Not part of TLS; done above it | Key pair, inside the protocol |
| Pick when | Browsers, APIs, anything public | Admin access, tunnels, Git |

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **Expired certificate** | Every client refuses to connect; full outage with healthy servers | Automated renewal, plus an alert well before expiry |
| **Certificate checks turned off** (`verify=false`) | The connection is encrypted, but possibly to an attacker | Never in production; add your private CA to the trust store instead |
| **Missing intermediate certificate** | Works in your browser, fails in `curl` or mobile apps | Serve the full chain |
| **Private key leaked** | Attacker can impersonate the server or sign as you | Revoke and reissue; forward secrecy protects old recorded traffic |
| **Fast hash for passwords** | A leaked database is cracked quickly | Argon2id |
| **mTLS certificates not rotated** | All internal calls fail at once on expiry | Short-lived certificates rotated by the mesh |
| **Ignoring the SSH host key warning** | You may be typing into an attacker's machine | Confirm the new fingerprint through another channel |

---

## Interview Lines

> [!tip] Say it like this
> - "Encryption hides data, a signature proves who wrote it. A JWT is signed, not encrypted."
> - "TLS uses asymmetric crypto only to verify the server and agree on a key, then switches to symmetric because it's much faster."
> - "The certificate's private key signs the handshake. The session key comes from a temporary key exchange, so recorded traffic stays safe even if the private key leaks later."
> - "TLS proves the server to the client. mTLS also proves the calling service, but never the user, so I still pass a token."
> - "SSH trusts the server key on first use, and the client logs in by signing the session id with its private key."

## Sources

- RFC 8446, *TLS 1.3*. https://www.rfc-editor.org/rfc/rfc8446
- RFC 4251 and RFC 4252, *SSH Architecture* and *SSH Authentication Protocol*. https://www.rfc-editor.org/rfc/rfc4252
- RFC 8705, *OAuth 2.0 Mutual-TLS and Certificate-Bound Access Tokens*. https://www.rfc-editor.org/rfc/rfc8705
- CA/Browser Forum, *Ballot SC-081v3* (April 2025), certificate lifetimes. https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/

## Related Notes

- [[18 - Security]]
- [[02 - Login Sessions and Browser Security]]
- [[03 - Networking and APIs]]
- [[04 - Load Balancing CDN and Gateway]]
