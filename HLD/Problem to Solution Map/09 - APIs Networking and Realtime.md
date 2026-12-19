---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# APIs, Networking and Realtime

> [!abstract] What this is
> Problems at the **boundary between clients and services**: API style and evolution, errors and pagination, pushing updates to clients, WebSockets at scale, webhooks, connection cost and HTTP versions, load balancers and DNS, and moving large files.

---

## API Design

### Which API style?

- **Evidence:** medium · DesignGurus, *REST vs GraphQL vs gRPC in system design* (Aug 2026)

> [!example]- Answer
> | Style | Costs you | Pick when |
> |---|---|---|
> | **REST** | Over- or under-fetching | Default public API; cacheable, CDN-friendly |
> | **GraphQL** | Expensive "join the world" queries; hard to cache | Many clients needing different shapes |
> | **gRPC** | Browsers don't speak it natively | Service-to-service inside the datacenter |
>
> - **Default:** "REST at the edge, gRPC inside." GraphQL when many clients need flexible shapes assembled from several sources.
> - **Depth:** [[03 - Networking and APIs#REST vs GraphQL vs gRPC]]

### The API must change without breaking old clients

- **Evidence:** strong · API versioning guide and DoorDash prep (PracHub, Oct–Nov 2026); REST inference API records (PracHub, Mar 2026); tagging system REST API record (PracHub, Mar 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **URL versioning** (`/v1`, `/v2`) | Two code paths | Public APIs; interview default |
> | **Header / dated versioning** (Stripe-style) | Harder to test; caches must vary on the header | Stable URLs, fine-grained versions |
> | **Additive-only changes** + tolerant readers | Old fields live forever | Internal APIs you control; protobuf with reserved field numbers |
> | **Deprecation window** | Running both for a while | Any breaking change |
>
> - **Also:** clients ignore unknown fields and treat new enum values carefully; during rolling deploys old and new pods coexist, so only additive changes are safe mid-rollout.
> - **Depth:** [[03 - Networking and APIs#Versioning strategies]], [[03 - Networking and APIs#Compatible vs breaking changes]], [[19 - Deployment and Infrastructure#Backward-compatible APIs]]

### Clients can't handle errors consistently or don't know when to retry

- **Evidence:** strong · REST inference API records (PracHub, Mar 2026); OpenAI chatbot screen (PracHub, Jun 2026); Visa interview (LeetCode, ~Oct 2026)

> [!example]- Answer
> - **Fix:** one error body (`code`, `message`, `request_id`; RFC 9457 problem+json) and a stated retry policy: retry 5xx, 429 and timeouts, and only idempotent or keyed requests, honouring `Retry-After`.
> - **Depth:** [[03 - Networking and APIs#Error model]], [[08 - Reliability#Retries]]

### A retried POST creates a duplicate

- **Evidence:** strong · Visa interview (LeetCode, ~Oct 2026); fintech design post on PhonePe, Razorpay and Stripe (LeetCode, Jul 2026); tagging system REST API record (PracHub, Mar 2026)

> [!example]- Answer
> - **Fix:** `Idempotency-Key` on mutating endpoints (see [[04 - Concurrency and Correctness#User double-clicks Pay / a retried POST charges twice]]), or naturally idempotent `PUT`/`DELETE` when the client knows the full new state.
> - **Depth:** [[03 - Networking and APIs#HTTP Methods, Status Codes, Idempotency]], [[08 - Reliability#Idempotency]]

### Feed pagination shows duplicates or skips; deep pages are slow

- **Evidence:** medium · tagging system REST API record (PracHub, Mar 2026); API versioning and REST API guides (PracHub, Oct–Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Offset** (`LIMIT/OFFSET`) | Duplicates/skips when rows are inserted; scans every skipped row | Small, stable lists; admin tables with page numbers |
> | **Cursor / keyset** (`WHERE (ts, id) < (?, ?)` on an index) | No jumping to page N | Default for feeds and anything large or changing |
>
> - **Depth:** [[03 - Networking and APIs#Pagination]]

### Long-running request ("takes 30 seconds")

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** return **202 Accepted** with a job id; the client polls or gets a webhook.
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Latency budget]], [[16 - Estimation and Decision Cheat Sheet#Part 3 — Trigger → Answer]]

### URL shortener: 301 or 302?

- **Evidence:** judgement · no interview report found (the URL shortener is asked, but no report asks 301 vs 302)

> [!example]- Answer
> | Code | Effect | Pick when |
> |---|---|---|
> | **301** | Browsers cache it; fewer hits, no analytics | Permanent, analytics don't matter |
> | **302** | Every click reaches you | You need click analytics or may change the target |
>
> - **Depth:** [[03 - Networking and APIs#HTTP Methods, Status Codes, Idempotency]]

---

## Pushing Updates to Clients

### The server must push updates

- **Evidence:** strong · Snapchat onsite (PracHub, Jan 2026); Zomato SDE (Glassdoor, ~Oct 2025); OpenAI chatbot screen (PracHub, Jun 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Short polling** | Wasted requests | Infrequent checks (once a minute), small N |
> | **Long polling** | Held requests | Fallback when streaming isn't available |
> | **SSE** (one long HTTP response, auto-reconnect) | Server → client only | Order status, live scores, notifications |
> | **WebSocket** | Persistent connections need a gateway/L4 LB and cross-node delivery | Both sides talk continuously (chat, presence, cursors) |
> | **APNs / FCM** | Provider dependency | Mobile app closed |
>
> - **Default:** "realtime ≠ WebSockets": SSE unless the client also streams. "Live order / location" means SSE or WebSocket plus Redis pub/sub between nodes.
> - **Red flag:** answering "WebSockets" for every realtime feature. SSE or polling is often enough; name the direction and frequency first.
> - **Depth:** [[03 - Networking and APIs#Realtime: Pick the Simplest Thing That Works]], [[16 - Estimation and Decision Cheat Sheet#Realtime transport]]

### Client missed pushes while disconnected

- **Evidence:** strong · former interviewer comment (AlgoMaster, Sep 2026); Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **SSE `Last-Event-ID`** | The browser sends the last event id on reconnect; the server replays everything after it | The server needs a replay store, not just a live stream | SSE streams |
> | **Per-entity sequence number** | Each message is stored with an increasing seq; the client asks "give me everything after seq N" | A durable store keyed by entity and seq | Chat, order status, any WebSocket channel |
>
> - **Default:** store, then notify. The message is written to its store first; the push is only a fast path. The client resumes from its last sequence on reconnect.
> - **Depth:** [[MD-01 - Stateful Connection and Realtime Push Mesh#Connection lifecycle|MD-01]]

### A message must reach the node holding a user's WebSocket

- **Evidence:** medium · Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Pub/sub between nodes** (Redis pub/sub) | Fire-and-forget; one more component | Default; any node can deliver |
> | **Sticky routing** (consistent hashing on user) | Rebalancing on scale; design to avoid if you can | Some in-memory per-user state |
> | **Durable channel** (Redis Streams, Kafka) | More infra | Messages must survive a subscriber being offline |
>
> - **Depth:** [[03 - Networking and APIs#Realtime: Pick the Simplest Thing That Works]], [[21 - Redis#Pub/sub]]

### A WebSocket node dies and drops all its users

- **Evidence:** medium · former interviewer comment (AlgoMaster, Sep 2026)

> [!example]- Answer
> - **Fix:** clients reconnect with backoff (and jitter, or they stampede); pub/sub means any node can serve them after reconnecting.
> - **Depth:** [[03 - Networking and APIs#Failure Modes]], [[MD-01 - Stateful Connection and Realtime Push Mesh#Step 4 — Surviving deploys and failures|MD-01]]

### Show who is online (presence)

- **Evidence:** medium · Microsoft WhatsApp design (Roundz, Jul 2025)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Heartbeat + TTL key in Redis** | The client pings; each ping refreshes a key that expires when pings stop | A user shows "online" until the TTL lapses | Default |
> | **Derive from the session directory** | The connection gateway's `user → gateway` entry, refreshed by heartbeats, doubles as presence | Tied to the connection layer | You already run a session directory for delivery |
> | **Fan out only to interested contacts** | Push presence changes only to contacts who are online or have the chat open | Subscription bookkeeping | Large contact lists |
>
> - **Default:** TTL-based and eventually consistent; accept short stale "online" windows.
> - **Depth:** [[MD-01 - Stateful Connection and Realtime Push Mesh#Connection lifecycle|MD-01]], [[MD-01 - Stateful Connection and Realtime Push Mesh#Step 2 — Session directory and a real backbone|MD-01]]

---

## Webhooks

### Webhook forgery, replay or duplicates

- **Signal:** a public endpoint; providers retry; "isn't HTTPS enough?" (no: TLS secures the pipe, anyone can open one).
- **Evidence:** strong · HighLevel SDE-3 webhook design (LeetCode, ~Jun 2026); webhook delivery guide and records (PracHub, Mar–Nov 2026)

> [!example]- Answer
> | Defence | Stops |
> |---|---|
> | **HMAC signature** with a shared secret, constant-time compare; rotate the secret | Forged senders |
> | **Signed timestamp**, reject events older than a few minutes | Replays |
> | **Dedupe on `event_id`** (unique constraint) + state check | Retries and duplicates |
> | **Return 2xx fast, process from a queue** | Provider timeouts and retry storms |
>
> - **Rule:** for payments, the webhook (processed idempotently) is the source of truth, not the browser redirect.
> - **Depth:** [[03 - Networking and APIs#Webhooks]]

### Delivering webhooks reliably to many customer endpoints (sender side)

- **Evidence:** strong · HighLevel SDE-3 webhook design (LeetCode, ~Jun 2026); webhook delivery guide and records (PracHub, Mar–Nov 2026); fintech design post on PhonePe, Razorpay and Stripe (LeetCode, Jul 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Outbox** | The event row commits in the same transaction as the business change; a relay publishes it | An outbox table and relay | Always; no event is lost if the process crashes |
> | **Per-tenant / per-endpoint queues** | Each merchant endpoint has its own queue or concurrency limit | More queues to run | One slow merchant must not block the rest |
> | **Exponential backoff with jitter, then a DLQ** | Failed sends are rescheduled further apart; after the last attempt the event goes to a dead-letter queue for replay | Late delivery to a broken endpoint | Endpoint down or returning 5xx |
> | **HMAC over the raw body + timestamp, stable event id** | Receivers verify the sender and dedupe on the id | Secret management and rotation | Always |
>
> - **Default:** durable outbox, then per-merchant queues with their own backoff. Delivery is at-least-once; receivers dedupe on the event id.
> - **Depth:** [[MD-09 - Multi-Lane Priority Queue Retry and Vendor Failover Hub#Webhooks to many merchants|MD-09]], [[MD-09 - Multi-Lane Priority Queue Retry and Vendor Failover Hub#Step 3 — Delay queues and DLQ|MD-09]], [[03 - Networking and APIs#Webhooks]]

---

## Connections and Transport

### Walk a request from typing a URL to your database and back

- **Evidence:** medium · Akamai technical interview (LeetCode, ~2025); Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Step | What happens | Costs you |
> |---|---|---|
> | **DNS** | Turns the name into an IP; cached by browser, OS and resolver for the record's TTL | A lookup on a cold cache; TTL delays changes |
> | **TCP** | 3-way handshake opens an ordered, reliable connection | One round trip |
> | **TLS** | Encrypts the pipe; the certificate proves the server's identity. HTTPS is HTTP over TLS | One round trip with TLS 1.3 |
> | **HTTP** | The request reaches the CDN or LB / gateway, then a stateless app, then cache, then DB, and back | Each hop adds latency |
>
> - **Default:** say the path in one breath (DNS → TCP + TLS → LB / gateway → stateless app → cache → DB), then wait for "go deeper on X".
> - **Depth:** [[03 - Networking and APIs#What Happens When You Type a URL]], [[03 - Networking and APIs#A Request Through Your System]]

### Cold connections are slow

- **Signal:** new TCP + TLS per call, about three round trips before the first byte.
- **Evidence:** medium · Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Option | Watch out | Pick when |
> |---|---|---|
> | **Keep-alive + connection pools** | Size with Little's law | Always: service → DB, service → service, gateway → backends |
> | **TLS session resumption / 0-RTT** | 0-RTT data can be replayed | Repeat clients; idempotent requests only |
> | **Terminate TLS at the edge** (CDN/LB near users) | Edge keeps warm origin connections | Global users |
>
> - **Depth:** [[03 - Networking and APIs#Handshake Cost and Connection Reuse]]

### Head-of-line blocking and lossy networks

- **Evidence:** medium · Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Version | Costs you | Pick when |
> |---|---|---|
> | **HTTP/1.1** (~6 connections per host) | HOL at HTTP and TCP level | Simple internal traffic, legacy clients |
> | **HTTP/2** (multiplexed streams, HPACK) | Still TCP-level HOL on packet loss | Default; required by gRPC |
> | **HTTP/3 / QUIC** (UDP, per-stream loss, connection migration) | Some networks block UDP | Mobile on lossy networks; enable at the CDN |
>
> - **Depth:** [[03 - Networking and APIs#HTTP/1.1 vs HTTP/2 vs HTTP/3]]

### Late data is useless (voice, video, games)

- **Evidence:** medium · Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> - **Option:** UDP with app-level handling of loss; TCP stays the default for request/response.
> - **TCP vs UDP:** TCP is ordered and reliable with a handshake; UDP is fire-and-forget, used where late data is useless.
> - **Depth:** [[03 - Networking and APIs#TCP vs UDP]]

---

## Load Balancers, Gateways and DNS

### Where auth, rate limits, TLS and WAF live

- **Evidence:** strong · Zomato SDE (Glassdoor, ~Oct 2025); Oracle PMTS (LeetCode, Jul 2025); Amazon SDE-II (GeeksforGeeks, May 2024)

> [!example]- Answer
> - **Default:** one **API gateway** box (auth, rate limiting, routing, request ids, TLS termination, WAF) behind a managed LB; internal calls go service-to-service directly. Add a **service mesh** only for dozens of polyglot services needing mTLS, retries and metrics uniformly.
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Reverse Proxy vs LB vs API Gateway]], [[11 - Services and Observability#Service mesh]]

### L4 or L7?

- **Evidence:** medium · API Gateway vs Load Balancer guide (PracHub, Oct 2026); Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **L7** | Slower; terminates HTTP | Almost every HTTP API (path routing, auth, retries) |
> | **L4** | Can't inspect requests | WebSockets at scale, non-HTTP traffic, TLS passthrough |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#L4 vs L7]]

### Uneven load across servers

- **Evidence:** medium · Atlassian P40 Karat round (LeetCode, ~Feb 2025)

> [!example]- Answer
> | Algorithm | Pick when |
> |---|---|
> | **Round robin** | Default, similar request costs |
> | **Least connections** | Mixed request costs |
> | **Weighted** | Different server sizes |
> | **Consistent hashing / sticky** | WebSockets or in-memory sessions (avoid if possible) |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Algorithms]]

### Sessions in process memory block horizontal scaling

- **Evidence:** medium · Snapchat onsite (PracHub, Jan 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Externalise sessions** (Redis/DB), stateless app | Default |
> | **Sticky sessions** | Unavoidable in-memory state |
>
> - **Depth:** [[02 - Fundamentals#Vertical vs Horizontal Scaling]], [[04 - Load Balancing CDN and Gateway#Algorithms]]

### Services can't find each other as instances come and go

- **Evidence:** medium · Spring Cloud interview questions (GeeksforGeeks, Jul 2026)

> [!example]- Answer
> - **Fix:** service discovery: Kubernetes DNS, or a registry like Consul, with health checks and deregistration.
> - **Depth:** [[11 - Services and Observability#Service discovery]]

### The load balancer is a single point of failure

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** active-passive or active-active LB pairs, or (the default) a managed multi-AZ load balancer.
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Removing the LB as a single point of failure]]

### Routing users to the nearest or healthy region

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Failover speed | Pick when |
> |---|---|---|
> | **GeoDNS** | Limited by DNS TTL (minutes) | Simple multi-region |
> | **Anycast** | Seconds | CDNs, edge, DNS, DDoS absorption |
> | **GSLB** (Route 53, Cloudflare LB) with health checks | Fast, health-based | Active-active multi-region |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Global Traffic Routing]]

### Clients keep hitting a dead instance because of DNS caching

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fixes:** short TTLs on records you may move; fail over at the load balancer where possible; make sure clients re-resolve (JVMs and pools that cache DNS too long keep hitting the old IP). Internal names (VPC resolver, Kubernetes DNS) follow the same rules.
> - **Depth:** [[03 - Networking and APIs#What Happens When You Type a URL]], [[03 - Networking and APIs#Failure Modes]]

---

## Moving Files

### Large uploads or downloads through the API servers

- **Evidence:** strong · file upload, large files and device sync interview (LeetCode, Jun 2025); Hello Interview, *Large Blobs* pattern (Jul 2025)

> [!example]- Answer
> | Option | How it works | Pick when |
> |---|---|---|
> | **Presigned PUT to S3** | Pending row → client uploads directly → S3 event marks it ready (optionally virus scan) | Always for files; the DB stores only key and metadata |
> | **Multipart upload** | Parts retried and uploaded in parallel | Big files, flaky networks |
> | **Presigned GET** | Short-lived signed link straight to S3 | Private files |
> | **Public object behind a CDN** (bucket private, CDN-only access) | Edge serves cached copies | Public content |
>
> - **Presigned flow in one line:** the app signs a short-lived URL, the client uploads straight to S3, then the client confirms to the app (or the S3 event fires) and the app saves the metadata. "Design our upload" means this.
> - **Cleanup:** expire pending rows and use S3 lifecycle rules for orphaned uploads.
> - **Depth:** [[09 - Storage Search and Geo#Upload with a presigned URL]], [[09 - Storage Search and Geo#Large files and dedup]], [[MD-03 - Presigned Direct-to-Blob Multipart and Chunk Sync Engine#Step 1 — Presigned single PUT|MD-03]]

## Sources

- PracHub, *Compare WebSocket, SSE, and long polling* (Snapchat onsite, Jan 2026). https://prachub.com/interview-questions/compare-websocket-sse-and-long-polling
- Glassdoor, *Zomato Software Development Engineer interview review* (~Oct 2025). https://www.glassdoor.com/Interview/Zomato-Software-Development-Engineer-Interview-Questions-EI_IE515676.0,6_KO7,36.htm
- LeetCode Discuss, *Akamai technical interview* (~2025). https://leetcode.com/discuss/post/7128883/
- LeetCode Discuss, *Visa interview update* (~Oct 2026). https://leetcode.com/discuss/post/8606869/
- LeetCode Discuss, *Oracle PMTS interview* (Jul 2025). https://leetcode.com/discuss/post/6921902/
- LeetCode Discuss, *HighLevel SDE-3 webhook system design* (~Jun 2026). https://leetcode.com/discuss/post/8351448/
- LeetCode Discuss, *Atlassian P40 Karat round* (~Feb 2025). https://leetcode.com/discuss/post/6483337/
- LeetCode Discuss, *Fintech system design interviews are different* (Jul 2026). https://leetcode.com/discuss/post/8420715/
- LeetCode Discuss, *Interview post 6850486: file upload, large files, device sync* (Jun 2025). https://leetcode.com/discuss/post/6850486/
- PracHub, *Design a chatbot* (OpenAI technical screen, Jun 2026). https://prachub.com/interview-questions/design-ai-chat-bot-system
- PracHub, *Design a tagging system and REST APIs* (Mar 2026). https://prachub.com/interview-questions/design-a-tagging-system-and-rest-apis
- PracHub, *API versioning and backward compatibility* concept page, DoorDash prep guide and REST API guide (Oct–Nov 2026). https://prachub.com/concepts/api-versioning-and-backward-compatibility
- PracHub, *Design and secure a REST inference API* and *Design robust web APIs for ML inference* (Mar 2026). https://prachub.com/interview-questions/design-and-secure-a-rest-inference-api
- PracHub, webhook delivery guide and *Design webhooks and metric aggregation* records (Mar–Nov 2026). https://prachub.com/interview-questions/design-webhooks-and-metric-aggregation
- PracHub, *API Gateway vs Load Balancer* (Oct 2026). https://prachub.com/resources/api-gateway-vs-load-balancer
- Hello Interview, *Large Blobs* pattern (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/large-blobs
- AlgoMaster, *Real-time communication patterns* (Sep 2026). https://blog.algomaster.io/p/real-time-communication-patterns/comments
- Roundz, *Interview Experience 136: Microsoft* (Jul 2025). https://roundz.substack.com/p/interview-experience-136-microsoft
- GeeksforGeeks, *Amazon SDE-II interview experience* (May 2024). https://www.geeksforgeeks.org/interview-experiences/amazon-sde-ii-interview-experience-3/
- GeeksforGeeks, *Spring Cloud interview questions* (Jul 2026). https://www.geeksforgeeks.org/advance-java/adqad/
- DesignGurus, *REST vs GraphQL vs gRPC in system design* (Aug 2026). https://designgurus.io/blog/REST-GraphQL-gRPC-system-design

## Related Notes

- [[25 - Problem to Solution Map]]
- [[03 - Networking and APIs]] · [[04 - Load Balancing CDN and Gateway]] · [[09 - Storage Search and Geo]]
