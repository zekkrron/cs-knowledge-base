---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Problem to Solution Map

> [!abstract] What this is
> One place that maps every recurring design problem in the HLD notes to its standard solutions, with what each costs and when to pick it. The topic notes explain things deeply and repeat them where useful; this folder is the **index in your head**: "I see this symptom, these are my 2–4 moves, and this is the one I'd say first."
>
> Every entry links back to the note that explains it properly. Nothing here is new theory.

---

## How to Use It

Each file groups problems by the **kind of trouble** they are, not by tool, because in an interview you meet the symptom first ("one row gets 10k increments a second") and the tool second. Every problem has the same shape:

- **Heading**: the problem or the question, phrased so it doesn't give the answer away.
- **Signal**: how it shows up in a prompt or in production.
- **Evidence**: how often it is actually asked, with dated sources. `strong` = several independent interview reports; `medium` = one report or consistent guide material; `judgement` = no report found, kept because the design needs it.
- **Answer** (collapsed): the options table (each standard move, what it costs, when to pick it), the **Default** to say first, and **Depth** links that open the exact section of the topic note that explains it.
- **Recalled** (added by the [[Active Recall/README|Active Recall]] queue): the last task that covered it. No such line means it hasn't been recalled yet.

Within each group, entries are ordered `strong` → `medium` → `judgement`, so the top of every group is the highest return per minute. When a problem genuinely belongs to two areas (a hot row is both a scaling and a concurrency problem), it lives in one file and the other points to it.

> [!tip] Revision drill
> Read the heading and the signal, say the options and the default out loud, then open the Answer callout and check. Short on time: do only the `strong` entries.

---

## The Files

| File | What kind of trouble |
|---|---|
| [[01 - Choosing Stores and Modelling Data]] | Which store for which data, SQL vs NoSQL, money, files, document and wide-column modelling, second access paths, expiry |
| [[02 - Query Performance and Indexing]] | Slow queries, index design, planner surprises, N+1, storage-engine maintenance (bloat, vacuum, LSM), DB connections |
| [[03 - Scaling Reads Writes and Data]] | Will one box hold it, read and write ladders, sharding, shard keys, hot shards and hot rows, scatter-gather, IDs, consistent hashing |
| [[04 - Concurrency and Correctness]] | Lost updates, double booking, holds, deadlocks, write skew, isolation levels, locks and leases, job claiming, idempotency |
| [[05 - Replication Consistency and Recovery]] | Consistency per path, replica lag, failover loss, split brain, quorums, conflicts, clocks, consensus, multi-region, DR and backups |
| [[06 - Async Messaging and Workflows]] | Queue choice, outbox, exactly-once, ordering, lag and backpressure, poison messages, Kafka durability, sagas, delayed work |
| [[07 - Caching and the Edge]] | Whether and how to cache, invalidation, stampedes, hot keys, Redis failure modes, CDN behaviour |
| [[08 - Overload and Failure Handling]] | Timeouts, retries, circuit breakers, bulkheads, tail latency, rate limiting, throttling, load shedding, health checks |
| [[09 - APIs Networking and Realtime]] | API style and evolution, pagination, push, WebSockets, webhooks, connections and HTTP versions, load balancers, DNS, file transfer |
| [[10 - Search Geo and Analytics]] | Full-text search and Elasticsearch, vector search, geo queries, OLAP, batch and stream processing, approximate counting |
| [[11 - Security]] | AuthN and AuthZ, tokens, secrets, encryption, tenant isolation, abuse and edge protection, compliance |
| [[12 - Services Deployment and Operations]] | Service boundaries, observability, autoscaling, deploy strategies, feature flags, zero-downtime schema and API changes |

---

## How They Twist It

Interviewers rarely read a textbook title out loud. They describe a symptom; hear the building block underneath.

| They say | You hear | Map entry |
|---|---|---|
| "Notify users when X, only if Y" | Notifications plus a **gate**: a worker reads the current state at send time, then sends or requeues | [[12 - Services Deployment and Operations#Feed or notification fan-out, including celebrities]] |
| "Design our upload" | Presigned URL straight to S3, metadata in the DB | [[09 - APIs Networking and Realtime#Large uploads or downloads through the API servers]] |
| "Live order / location" | SSE or WebSocket plus Redis pub/sub between nodes | [[09 - APIs Networking and Realtime#The server must push updates]] |
| "Don't get DDoS'd" | Edge absorption, then a rate limiter | [[08 - Overload and Failure Handling#One caller floods the API / noisy neighbour]] |
| "Search restaurants / docs" | Elasticsearch with a geo filter, or an inverted index | [[10 - Search Geo and Analytics#Full-text search over a catalogue]] |
| "Double tap on pay" | Idempotency key | [[04 - Concurrency and Correctness#User double-clicks Pay / a retried POST charges twice]] |
| "Celebrity posts" | Hot key and hybrid fan-out | [[07 - Caching and the Edge#Hot key saturates one cache node]], [[12 - Services Deployment and Operations#Feed or notification fan-out, including celebrities]] |
| "Flash sale" | Waiting room, inventory gate, pre-scaling | [[08 - Overload and Failure Handling#A known opening moment (flash sale, Tatkal, ticket drop) brings far more users than checkout can serve]] |
| "What if Redis dies?" | Short timeouts, circuit breaker, degrade | [[07 - Caching and the Edge#Redis down: all traffic falls through to the database]] |
| "Kafka vs Rabbit?" | Log with many groups vs task queue | [[06 - Async Messaging and Workflows#Kafka, RabbitMQ or SQS?]] |

---

## Failure Drill

Run these against whatever you drew; they are where a design shows it was thought through. The last two are the ones you can't skip.

| # | Scenario | Map entry |
|---|---|---|
| 1 | This service instance dies mid-write | [[04 - Concurrency and Correctness#The service instance dies mid-write]] |
| 2 | Redis is unreachable | [[07 - Caching and the Edge#Redis down: all traffic falls through to the database]] |
| 3 | A replica is 30 seconds behind and the user refreshes | [[05 - Replication Consistency and Recovery#User saves, refreshes, and sees old data (read-your-writes)]] |
| 4 | One user is 10% of traffic | [[03 - Scaling Reads Writes and Data#Hot shard / hot key (celebrity user, `country = IN`, `date = today`)]] |
| 5 | Queue lag has grown for 40 minutes | [[06 - Async Messaging and Workflows#Consumer lag keeps growing]] |
| 6 | Deploy flushes the cache | [[07 - Caching and the Edge#Flushing the cache on deploy floods the database]] |
| 7 | Clock skew on two rate-limiter nodes | [[08 - Overload and Failure Handling#Two rate-limiter nodes disagree on the time (clock skew)]] |
| 8 | The search index is 2 minutes stale | [[10 - Search Geo and Analytics#Search index is 2 minutes stale. Is that OK?]] |
| 9 | A worker processes the same Kafka message twice | [[06 - Async Messaging and Workflows#Duplicate processing after a crash before ack/commit]] |
| 10 | The payment succeeds but your DB write fails, or the inverse | [[06 - Async Messaging and Workflows#The payment succeeds but your database write fails (or the inverse)]] |

---

## One-Liners and Red Flags

Default answers you can say without elaborating:

| Say this | Map entry |
|---|---|
| Stateless app, state in the DB or cache | [[03 - Scaling Reads Writes and Data#The app tier can't scale past one box]] |
| Cache-aside, delete on write, TTL as a backstop | [[07 - Caching and the Edge#Stale or wrong value after a database write]] |
| At-least-once plus an idempotent consumer | [[06 - Async Messaging and Workflows#"Process each event exactly once"]] |
| Outbox if you write the DB and publish | [[06 - Async Messaging and Workflows#Write the database and publish an event atomically (dual write)]] |
| 302 for shorteners so analytics still see the click | [[09 - APIs Networking and Realtime#URL shortener: 301 or 302?]] |
| Token bucket in Redis Lua; 429 plus `Retry-After` | [[08 - Overload and Failure Handling#Choosing a rate-limit algorithm]] |
| Postgres until the numbers hurt; shard key = primary query | [[03 - Scaling Reads Writes and Data#Should I shard? (data size)]] |
| Files to S3, metadata in the DB, CDN in front | [[01 - Choosing Stores and Modelling Data#Choosing block, file or object storage]] |
| Fan-out on write except celebrities | [[12 - Services Deployment and Operations#Feed or notification fan-out, including celebrities]] |
| Saga, not 2PC, across services | [[06 - Async Messaging and Workflows#One business action spans several services' databases]] |

Answers interviewers have heard too often (each signals habit over judgement):

| Red flag | Why it hurts | Map entry |
|---|---|---|
| Kafka, Redis and microservices in sentence one | Tech before requirements | [[12 - Services Deployment and Operations#Monolith or microservices?]] |
| "Exactly-once, Kafka has a flag" | Not true end to end | [[06 - Async Messaging and Workflows#"Process each event exactly once"]] |
| Shard the 20 GB database | Fits on one node | [[03 - Scaling Reads Writes and Data#Should I shard? (data size)]] |
| WebSockets for everything realtime | SSE or polling is often enough | [[09 - APIs Networking and Realtime#The server must push updates]] |
| A SQL vs NoSQL speech with no table in mind | The choice depends on the access pattern | [[01 - Choosing Stores and Modelling Data#Which store for which kind of data]] |
| A cache with no invalidation story | Stale data with no plan | [[07 - Caching and the Edge#Stale or wrong value after a database write]] |
| One database shared by five services | Couples every service to one schema | [[12 - Services Deployment and Operations#Monolith or microservices?]] |

---

## What Is Deliberately Not Here

Interview technique (the round script, how to draw) and the practice designs stay in their own notes: [[01 - How the Round Works]], [[12 - Mini Designs]]. Which designs get asked, and in what order, is in [[Interview Question Priority]]. The concept grills that used to live in the Question Bank (since removed), [[05 - Databases/11 - Interview Questions]] and [[08 - Interview Questions]] are folded into the map files above (27 Nov 2026); the Kafka bank's long-form answers are still linked from the Depth lines. Topics we decided not to study are in [[15 - Out of Scope]].

## Related Notes

- [[16 - Estimation and Decision Cheat Sheet]] — the numeric thresholds ("at this number, pick that") that many defaults here rely on
- [[HLD/Topics/README]]
