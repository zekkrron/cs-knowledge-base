---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Caching and the Edge

> [!abstract] What this is
> Problems about **serving repeated reads from somewhere faster than the database**: whether to cache, which pattern, keeping the cache correct, stampedes and hot keys, what happens when Redis itself fails, and how the CDN caches, invalidates and leaks.

---

## Whether and How

### Should this be cached at all?

- **Evidence:** medium · Caching follow-ups, candidate account (dev.to, Oct 2026); KodeKloud, *Interview: Two Caching Questions* (Jul 2026)

> [!example]- Answer
> | Cache it when | Don't cache when |
> |---|---|
> | Read:write above ~10:1 | Every request is unique |
> | A small set of keys is hot (size the cache to the working set, ~20% of data) | Stale would be a bug (money, stock at checkout) |
> | Seconds of staleness are acceptable | The value changes on every read |
>
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Cache — yes or no]], [[06 - Caching#Why It Exists]]

### Which caching pattern?

- **Evidence:** strong · Caching follow-ups, candidate account (dev.to, Oct 2026); PracHub, *Design a scalable URL shortener with expiration and security* (Mar 2026); PracHub, *Distributed Cache System Design Interview* (Oct 2026)

> [!example]- Answer
> | Pattern | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Cache-aside** | Read cache; on miss read DB and fill with TTL | First read after a change is slow | Default |
> | **Write-through** | Write cache and DB together | Slower writes | You own the write path and want it always warm |
> | **Write-behind** | Write cache, flush to DB later | Data loss if the cache dies first | Almost never |
> | **Refresh-ahead** | Refresh hot keys before expiry | Background work | A few very hot keys that must never miss |
> | **In-process cache** (Caffeine) | Per-instance memory | Lost on restart; per-instance staleness | Tiny hot data: config, flags, top keys |
>
> - **Depth:** [[06 - Caching#Read and Write Patterns]]

### Where can a cache live?

- **Evidence:** medium · Microsoft SDE2 (Blind, Oct 2025)

> [!example]- Answer
> - Browser → CDN → API gateway → in-process → Redis → database buffer pool. Private data belongs only in places you can delete instantly (Redis), never in a shared CDN or browser cache you can't recall.
> - **CDN vs Redis:** the CDN caches public, same-for-everyone content (HTML, assets); Redis caches private per-user JSON such as a profile.
> - **Depth:** [[06 - Caching#Where a Cache Can Live]], [[04 - Load Balancing CDN and Gateway#Where Caching Lives]]

### Redis vs Memcached, and one Redis structure that is not a string

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Redis** | Typed structures (hashes, lists, sets, sorted sets, streams), optional persistence, built-in replication | Single-threaded command execution | Cache plus locks, counters, leaderboards, pub/sub, a small queue |
> | **Memcached** | Opaque blobs, multi-threaded, no persistence or replication | Nothing beyond get/set | Only a simple, high-throughput blob cache |
>
> - **Default:** Redis. Name a sorted set for a leaderboard as the non-string structure.
> - **Depth:** [[21 - Redis#Redis vs Memcached]], [[21 - Redis#Data Types and What They're Actually For]]

---

## Keeping It Correct

### Stale or wrong value after a database write

- **Evidence:** strong · PracHub, *Design a scalable URL shortener with expiration and security* (Mar 2026); Caching follow-ups, candidate account (dev.to, Oct 2026); PracHub, *Design scalable LRU cache and backtracking API* (May 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Delete the key after commit** (don't update it) | Next read is a miss | Default; avoids the race where two writers leave the older value cached |
> | **TTL only** | Stale for up to the TTL | Profiles, product pages |
> | **Delete on write + TTL safety net** | Name the stale window | The standard answer; required when stale means wrong |
> | **CDC-driven invalidation** | Pipeline | Many writers you don't control |
>
> - **Default:** delete on write, TTL as a safety net. Every cache you draw needs this invalidation story said out loud; a cache with no invalidation story is a red flag interviewers name.
> - **Stale-fill race:** a reader misses, reads the old value, the writer updates and deletes, then the reader sets the old value. The TTL bounds it; delete twice (again after a short delay) or versioned values close it.
> - **Depth:** [[06 - Caching#Keeping the Cache Correct]], [[06 - Caching#Cache-aside (the default)]], [[MD-19 - Baseline Scaling Path#Cache-aside read and write|MD-19]], [[20 - Data Processing and Analytics#Batch dumps vs CDC]] (CDC fan-out to caches)

### Cache memory fills up

- **Evidence:** medium · Caching follow-ups, candidate account (dev.to, Oct 2026); KodeKloud, *Interview: Two Caching Questions* (Jul 2026)

> [!example]- Answer
> | Policy | Pick when |
> |---|---|
> | **LRU** (`allkeys-lru`) | Default for a pure cache |
> | **LFU** | Some keys are always hot |
> | **`volatile-*`** (evict only TTL'd keys) | Redis also holds locks or counters without TTLs |
> | **`noeviction`** | Redis is the primary store (queue, leaderboard); alert well before the cap |
>
> - **Depth:** [[06 - Caching#Eviction]], [[21 - Redis#Memory and Eviction]]

---

## Load Spikes on the Cache

### Stampede: a hot key expires and thousands of misses hit the database

- **Evidence:** strong · Caching follow-ups, candidate account (dev.to, Oct 2026); Redis and Kafka questions, candidate account (dev.to, Aug 2026); DesignGurus, *The Redis Failure Modes Every System Design Candidate Should Know* (Jun 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Single-flight / request coalescing** | One request refills (in-process, or a short Redis `SET NX` lock across machines); others wait and re-check | Waiters' latency | Hot keys |
> | **Jittered TTLs** | Spread expiries | Nothing | Many keys filled at the same time |
> | **Serve stale while revalidating** | Return the old value while one request refreshes | Brief staleness | Staleness acceptable |
> | **Refresh-ahead** | Refresh before expiry | Background work | Keys that must never miss |
>
> - **Default:** single-flight + jitter.
> - **Depth:** [[06 - Caching#Failure Modes]], [[14 - Coordination and Concurrency#Single-Flight (Request Coalescing)]], [[MD-11 - Multi-Tier Hot-Key Shield#Step 1 — TTL jitter and request coalescing|MD-11]]

### Hot key saturates one cache node

- **Signal:** a celebrity profile; a single key over ~1k QPS; one Redis node maxed inside a cluster.
- **Evidence:** strong · "What happens when X fails" loops (LeetCode Discuss, 2026); PracHub, *Design a scalable URL shortener with expiration and security* (Mar 2026); PracHub, *Design scalable LRU cache and backtracking API* (May 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **In-process cache in front** (short TTL, jitter) | Per-instance staleness | Read-hot keys |
> | **Replicate the key** (copies on several nodes) | More writes | Read-heavy |
> | **Split into several keys** (`key#0..#N`) | Readers merge | Write-hot keys |
> | **Rebalance slots / change the key scheme** | Migration | Several busy keys share a node |
>
> - **Depth:** [[06 - Caching#Failure Modes]], [[21 - Redis#Redis Cluster (Sharding)]], [[MD-11 - Multi-Tier Hot-Key Shield#Step 4 — Replicate the hot key, split hot counters|MD-11]]

### Requests for keys that don't exist hit the database every time (cache penetration)

- **Signal:** high miss rate on ids that are not in the database; scrapers enumerating ids; a lookup that never fills the cache.
- **Evidence:** medium · LeetCode Discuss, *High-Level System Design* topic list (undated)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Negative caching** | Cache "not found" with a short TTL | A newly created key looks missing until the TTL expires | Default |
> | **Bloom filter in front of the lookup** | "Definitely not there" skips the cache and DB | Memory; false positives still hit the DB; must be updated on insert | Very high miss rates on a large key space |
> | **Validate input and rate-limit enumeration** | Reject malformed ids; limit callers walking the id space | Needs an id format to check | Misses come from scrapers or attacks |
>
> - **Default:** negative caching with a short TTL; add a Bloom filter at very high miss rates.
> - **Depth:** [[MD-19 - Baseline Scaling Path#Cache-aside read and write|MD-19]], [[10 - Distributed Building Blocks#Probabilistic Structures]]

### Flushing the cache on deploy floods the database

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** never `FLUSHALL` in production; version keys, warm the cache, or let keys expire naturally. **Depth:** [[06 - Caching#Failure Modes]]

---

## When Redis Itself Fails

### Redis down: all traffic falls through to the database

- **Evidence:** strong · "What happens when X fails" loops (LeetCode Discuss, 2026); PracHub, *Design scalable LRU cache and backtracking API* (May 2026); dev.to, *Redis for SDE interviews: the guide I wish I'd had* (Sep 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Short timeouts** (~50 ms) on cache calls | Always |
> | **Circuit breaker** to a fallback | Cache is a dependency |
> | **Serve stale in-process data** | Some staleness acceptable |
> | **Shed non-critical traffic** | DB can't take the full load |
>
> - **Default:** short timeouts and a circuit breaker, then degrade: the system stays alive in a degraded mode instead of sending all cache traffic to the database.
> - **Depth:** [[06 - Caching#Failure Modes]], [[08 - Overload and Failure Handling#A slow dependency hangs every thread]], [[08 - Reliability#Circuit Breaker]]

### Recent writes lost on Redis failover

- **Evidence:** medium · Hello Interview, *Redis Deep Dive for System Design Interviews* (Jun 2026)

> [!example]- Answer
> - **Accept it** for a cache; keep the database as the source of truth (never money only in Redis). `WAIT` narrows the window but isn't consensus. Choose persistence by what a restart may lose: none (pure cache), RDB (minutes), AOF every second (~1 s), or both.
> - **Depth:** [[21 - Redis#Persistence]], [[21 - Redis#Replication]]

### One command freezes every Redis client

- **Evidence:** medium · Zomato SDE-2 (LeetCode Discuss, Nov 2025); Redis and Kafka questions, candidate account (dev.to, Aug 2026)

> [!example]- Answer
> | Culprit | Fix |
> |---|---|
> | `KEYS *` | `SCAN` |
> | `DEL` of a huge key | `UNLINK` (frees in the background) |
> | `HGETALL`/`SMEMBERS` on a huge collection | `HSCAN`/`SSCAN`, or split the key into buckets |
> | Long Lua scripts | Keep them short |
> | `FLUSHALL` | `ASYNC`, and disable/rename dangerous commands in prod |
> | Fork for RDB/AOF on a big write-heavy instance | RAM headroom; persistence only on a replica |
>
> - **Depth:** [[21 - Redis#What blocks the server]], [[21 - Redis#Persistence]]

---

## CDN

### Far-away users pay full round trips for static content

- **Evidence:** medium · InterviewBee, *Microsoft Software Engineer Interview Questions* (undated)

> [!example]- Answer
> - **Fix:** a CDN (CloudFront, Cloudflare) in front of S3, with freshness via `Cache-Control`/TTL. Always for static assets; sometimes public GETs with a TTL; usually not per-request HTML.
> - **Depth:** [[04 - Load Balancing CDN and Gateway#CDN]]

### Users see an old file after a deploy

- **Evidence:** medium · InterviewBee, *Microsoft Software Engineer Interview Questions* (undated)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Versioned filenames + long TTL + `immutable`** | Build step | Default for build assets |
> | **Purge by path** | Slow to reach every edge, rate-limited or billed; browsers keep their copy | A fixed URL had to change |
> | **Purge by tag** | Same purge costs | Many URLs depend on one entity |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Invalidation]]

### A known spike will miss every edge at once

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Pull CDN** (fill on first miss) | Default |
> | **Push / pre-warm edges** | A known file is about to get huge traffic (launch, live event) |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Push vs pull]]

### CDN hit rate collapses and floods the origin

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Cause | Fix |
> |---|---|
> | Tracking params (`utm_*`) in the cache key | Cache key = path only, or path + the params that matter |
> | `Vary: Cookie` / `Vary: User-Agent` | `Vary: Accept-Encoding` only; mark personal responses `Cache-Control: private` |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Cache keys and Vary]]

### One user's private data served to another

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** cache only public content at the edge; personal responses get `Cache-Control: private` (or `no-store`) and are cached, if at all, in Redis where you can delete them.
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Failure Modes]], [[04 - Load Balancing CDN and Gateway#Cache keys and Vary]], [[06 - Caching#Where a Cache Can Live]]

### Private files served through a CDN (paid video, course content)

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Option:** CDN signed URLs or signed cookies, checked at the edge, so cached content stays cacheable. An S3 presigned URL is different (checked by S3, unique per request, defeats caching).
> - **Depth:** not yet in a topic note; presigned URLs themselves are in [[09 - Storage Search and Geo#Upload with a presigned URL]].

## Sources

- LeetCode Discuss, *Zomato SDE-2 interview experience* (Nov 2025). https://leetcode.com/discuss/post/7573378/
- LeetCode Discuss, *I failed system design because I couldn't answer 'what happens when X fails'* (2026). https://leetcode.com/discuss/post/8419295/
- LeetCode Discuss, *High-Level System Design* topic list (undated). https://leetcode.com/discuss/post/8193878/
- Blind, *Microsoft SDE2/Senior Software Engineer Interview experience* (Oct 2025). https://www.teamblind.com/post/microsoft-sde2senior-software-engineer-interview-experience-g70vklcp
- dev.to (sarah23), *Every design round asked me about caching. Few of them asked directly.* (Oct 2026). https://dev.to/sarah23/every-design-round-asked-me-about-caching-few-of-them-asked-directly-5cib
- dev.to (moyuping), *The Redis & Kafka Interview Questions I Got Asked 23 Times* (Aug 2026). https://dev.to/moyuping/the-redis-kafka-interview-questions-i-got-asked-23-times-and-how-i-finally-answered-them-2ho
- dev.to (shogun_the_grt), *Redis for SDE interviews: the guide I wish I'd had* (Sep 2026). https://dev.to/shogun_the_grt/redis-for-sde-interviews-the-guide-i-wish-id-had-132j
- PracHub, *Distributed Cache System Design Interview: Sharding, Eviction, and Hot Keys* (Oct 2026). https://prachub.com/resources/distributed-cache-system-design-interview-sharding-eviction-and-hot-keys
- PracHub, *Design a scalable URL shortener with expiration and security* (Mar 2026). https://prachub.com/interview-questions/design-a-scalable-url-shortener-with-expiration-and-security
- PracHub, *Design scalable LRU cache and backtracking API* (May 2026). https://prachub.com/interview-questions/design-scalable-lru-cache-and-backtracking-api
- Hello Interview, *Redis Deep Dive for System Design Interviews* (Jun 2026). https://www.hellointerview.com/learn/system-design/deep-dives/redis
- InterviewBee, *Microsoft Software Engineer Interview Questions* (undated). https://interviewbee.ai/resources/interview-questions/microsoft/software-engineer
- DesignGurus Substack, *The Redis Failure Modes Every System Design Candidate Should Know* (Jun 2026). https://designgurus.substack.com/p/hot-keys-cache-stampedes-and-thundering
- KodeKloud notes, *Interview: Two Caching Questions* (Jul 2026). https://notes.kodekloud.com/docs/System-Design-For-Beginners/Data-Reads-and-Writes/Interview-ByteTwo-Caching-Questions/page

## Related Notes

- [[25 - Problem to Solution Map]]
- [[06 - Caching]] · [[21 - Redis]] · [[04 - Load Balancing CDN and Gateway]]
