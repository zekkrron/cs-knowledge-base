---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Scaling Reads, Writes and Data

> [!abstract] What this is
> Problems where **one box isn't enough**: sizing, the order to try things in, read and write scaling ladders, sharding and shard keys, hot shards, hot keys and hot rows, queries that fan out to every shard, and placing keys on nodes. The numbers behind the thresholds are in [[16 - Estimation and Decision Cheat Sheet]].

---

## Sizing First

### Will one box hold this?

- **Signal:** "will it scale?", or a design that proposes Kafka and 16 shards for 200 writes/s.
- **Evidence:** medium · Hello Interview, *Sharding* (read Nov 2026); Hello Interview, *Scaling Writes* (Jul 2025)

> [!example]- Answer
> | Quantity | Formula / ballpark |
> |---|---|
> | **Average QPS** | DAU × actions per day ÷ ~10⁵ |
> | **Peak QPS** | 2–3× average (10× if spiky) |
> | **Storage** | row bytes × rows × retention × ~2 (indexes) × replicas |
> | **In-flight requests** | QPS × latency (Little's law): 200 QPS × 2 s = 400 concurrent |
> | **Ballpark per node** | Redis 100k+ ops/s · Postgres point read 1–5 ms, tens of k cached QPS · Postgres inserts low thousands/s (more batched) · Kafka broker 100k+ msg/s · ES thousands of docs/s · app pod thousands of RPS |
>
> - **Default:** do the arithmetic, say "ballpark", and only add components the numbers force. Skip the estimate when no decision depends on the number.
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#The five formulas]], [[16 - Estimation and Decision Cheat Sheet#Ballpark capability (for "will it hold?")]], [[02 - Fundamentals#Back-of-Envelope Estimation]]

### The app tier can't scale past one box

- **Evidence:** medium · Microsoft SDE-2 (takeUforward, ~Sep 2026); Arrise Solutions SDE-2 (LeetCode, Jul 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Horizontal: stateless servers behind a load balancer** | State must live outside (sessions in Redis/DB) | App servers, almost always |
> | **Vertical: bigger box** | Hardware ceiling; usually a restart | Early stage; a DB primary you don't want to shard yet |
>
> - **Default:** stateless app servers behind a load balancer. Stateless means any box can serve any request, so the balancer can route anywhere and losing a box loses no state.
> - **Depth:** [[02 - Fundamentals#Vertical vs Horizontal Scaling]], [[19 - Deployment and Infrastructure#Horizontal vs vertical]]

### Latency vs throughput: what is the difference?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Term | What it measures | Improved by |
> |---|---|---|
> | **Latency** | How long one request takes (quote p50 and p99) | Caching, fewer serial hops, less queueing |
> | **Throughput** | How many requests you finish per second | More parallel capacity: more boxes, partitions, workers |
>
> - **Default:** say which one a component is for. A cache is a latency argument; adding boxes is a throughput argument. They are linked through Little's law (in-flight = throughput × latency), and near full utilisation more throughput costs a lot of latency (next entry).
> - **Depth:** [[02 - Fundamentals#Latency, Throughput, Bandwidth, Scalability]], [[02 - Fundamentals#Little's Law]]

### p99 spikes on small traffic bumps (running hot)

- **Signal:** "we're at 85% CPU, we have room."
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** plan for ~60–70% utilisation, because queueing delay grows like 1/(1 − utilisation); autoscale on latency or queue depth rather than CPU alone.
> - **Depth:** [[02 - Fundamentals#Queueing: Why Latency Explodes Near Full Utilization]], [[19 - Deployment and Infrastructure#Picking the signal]]

### What is the single point of failure in the diagram you just drew?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Box | How to make it redundant | Costs you |
> |---|---|---|
> | **DB primary** | Replica plus automated failover | Async replicas can lose the last writes on failover |
> | **Single Redis** | Replicas with Sentinel, or Redis Cluster; app degrades to the DB on a miss | More nodes; failover can drop recent writes |
> | **Load balancer** | Managed multi-AZ LB, or an active-passive pair | Cost |
> | **Shard directory or config service** | Replicate it and cache it in the router | Cache to keep consistent |
> | **Accept it** | Name it, cache around it, say why the risk is fine | An outage when it dies |
>
> - **Default:** walk the diagram box by box. Any box with one instance and no failover is a SPOF, most often the DB primary or a single Redis. For each one, say how it is made redundant or why you accept it.
> - **Depth:** [[02 - Fundamentals#Availability and the Nines]], [[08 - Replication#Failover and Data Loss]], [[09 - APIs Networking and Realtime#The load balancer is a single point of failure]]

---

## Scaling Reads

### Read QPS too high for the primary

- **Evidence:** strong · Atlassian P50 (LeetCode, Jun 2025); Atlassian P40 India (LeetCode, Aug 2025); Hello Interview, *Scaling Reads* (Jul 2025)

> [!example]- Answer
> | Read rate (ballpark) | Move | Costs you |
> |---|---|---|
> | Under ~1k/s | Primary is fine | Nothing |
> | 1k–10k/s | **Read replicas + cache-aside** | Replica lag (name it) |
> | >10k/s on a few keys | **Redis + in-process cache** for the top keys | Staleness, invalidation |
> | >50k/s | **CDN / edge** if cacheable, else a **denormalised read model** (CQRS) | Eventual consistency |
>
> - **Default:** "primary + replicas + Redis cache-aside, CDN for media; revisit when writes pass ~5k/s or the working set outgrows Redis."
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Read QPS]], [[08 - Replication#Async (the default you draw)]], [[06 - Caching#Cache-aside (the default)]]

### Analytics or long scans load the primary

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Run them on a read replica** | Still row-oriented; heavy queries cause lag | Light reporting, first step |
> | **Columnar store fed by CDC** | A pipeline to run | Real analytics |
>
> - **Depth:** [[20 - Data Processing and Analytics#OLTP vs OLAP]], [[20 - Data Processing and Analytics#Batch dumps vs CDC]]

---

## Scaling Writes and Data Size

### Sharding vs partitioning vs replication: which solves what?

- **Evidence:** strong · Arrise Solutions SDE-2 (LeetCode, Jul 2025); Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> | Option | How it works | Scales | Costs you | Pick when |
> |---|---|---|---|---|
> | **Replication** | Full copies of all the data on several nodes | Reads and availability; not writes or size | Replica lag; failover can lose async writes | Reads are the problem, or you need HA |
> | **Partitioning** | Split one table into parts inside one instance (by time or tenant) | Pruning, cheap archive and drop of old parts | Queries must include the partition key to prune | Big tables on one node, time-ordered data |
> | **Sharding** | Split the data across machines by a shard key | Writes and data size | Cross-shard joins and transactions, rebalancing, hot shards | Writes or disk no longer fit one primary |
>
> - **Default:** replicas and a cache first, partitions for big time-ordered tables, then shard only when write QPS or data size forces it.
> - **Depth:** [[09 - Sharding#Why It Exists]], [[08 - Replication#Why It Exists]], [[16 - Estimation and Decision Cheat Sheet#Data size]], [[05 - Databases/11 - Interview Questions#Replication and Sharding]]

### Should I shard? (data size)

- **Evidence:** strong · Amazon SDE-2 (LeetCode, Jun 2025); Arrise Solutions SDE-2 (LeetCode, Jul 2025); Microsoft SDE-2 (takeUforward, ~Sep 2026)

> [!example]- Answer
> | Data size | Move |
> |---|---|
> | Under ~100 GB | One node. Say "I will not shard this." |
> | 100 GB–1 TB | One node, right indexes, maybe time partitions |
> | 1–10 TB | Declarative partitioning by time/tenant + archive to S3 |
> | Over ~10 TB | Shard by tenant/user, or columnar for analytics |
>
> - **Default ladder before sharding:** indexes and query fixes → cache → read replicas → bigger box → **then** shard. Sharding costs cross-shard joins and transactions, rebalancing and hot shards; "sharding at 50 GB" is a red flag, and so is "shard the 20 GB database", which fits on one node.
> - **Shard for writes or disk, not reads:** "we have 50k users and reads are slow" is solved by replicas and a cache. Shard when the writes or the data no longer fit one primary.
> - **Depth:** [[09 - Sharding#When you shard]], [[09 - Sharding#What you try first]], [[16 - Estimation and Decision Cheat Sheet#Data size]]

### Write QPS decides the storage shape

- **Evidence:** medium · Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview, *Scaling Writes* (Jul 2025)

> [!example]- Answer
> | Sustained writes | Move |
> |---|---|
> | Under ~1k/s | One Postgres primary; "not a scale problem" |
> | 1k–5k/s | Same primary with batch inserts, `COPY`, fewer indexes, time partitions |
> | 5k–20k/s | Partition and archive cold data, or buffer through Kafka and batch-write |
> | Over ~20k/s | Cassandra / DynamoDB / ClickHouse / TSDB, or shard by tenant |
> | Over ~100k/s | Kafka in front is mandatory |
>
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Write QPS → storage shape]]

### Relational writes outgrow one primary but need cross-entity transactions

- **Evidence:** medium · Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Sharded Postgres** (hand-rolled, Citus, Vitess) | No cross-shard joins/transactions unless co-located; resharding is yours | A clean shard key keeps transactions on one shard |
> | **Distributed SQL** (Spanner, CockroachDB, Yugabyte, TiDB) | Consensus latency per write; ops cost | Cross-entity or multi-region strong writes |
> | **Stay single primary** | One write box | Writes still fit |
>
> - **Depth:** [[10 - Engine Choice#Distributed SQL (NewSQL)]], [[09 - Sharding#The Key Is the Design]]

---

## Shard Keys

### Picking the shard key

- **Evidence:** strong · Microsoft SDE-2 (takeUforward, ~Sep 2026); Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> - **Rule:** pick it from the **#1 query** (and the most frequent joins), so that query hits one shard. A bad key is one that creates hot shards or puts cross-shard queries on the main path.
>
> | Key | Good for | Pain | Pick when |
> |---|---|---|---|
> | **`user_id`** | All of a user's rows together | Global queries hit every shard | Most queries are scoped to one user |
> | **`hash(key)`** | Even spread | Range queries on the key scatter | Point lookups, uniform load |
> | **Range (`date`, `id`)** | Range scans stay local | Today's shard eats every write | Range scans dominate and writes aren't sequential |
> | **Geo / tenant** | Regional or B2B | One whale tenant is a hot shard | Data belongs to a region or customer |
> | **Compound** (high-cardinality first) | Spread + locality | Query must include the prefix | Mongo / Cassandra keys |
>
> - **Depth:** [[09 - Sharding#The Key Is the Design]], [[23 - MongoDB#Shard key strategies]]

### Monotonic shard key sends every new write to one shard

- **Signal:** sharding by `created_at` or an auto-increment id; one shard at 100%.
- **Evidence:** medium · Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> - **Fixes:** hash the key; use a compound key starting with something high-cardinality (`user_id`); in Cassandra/Dynamo add a bucket or shard suffix to the partition key.
> - **Depth:** [[23 - MongoDB#Shard key strategies]], [[24 - Cassandra and DynamoDB#Capacity and hot partitions]]

### The wrong shard key was chosen

- **Evidence:** medium · Hello Interview, *Scaling Writes* (Jul 2025)

> [!example]- Answer
> | Option | Costs you |
> |---|---|
> | **Mongo `reshardCollection`** (5.0+) | Rewrites the whole collection |
> | **Expand–migrate–contract into a new layout** | Several deploys, dual writes, backfill |
> | **Directory / lookup table** going forward | Extra hop, see below |
>
> - **Depth:** [[23 - MongoDB#Targeted vs scatter-gather queries]], [[12 - Schema Changes and Backups#Expand–Migrate–Contract]]

### Tenants must be movable one at a time

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Option:** a **directory** (`tenant_id → shard_id`) instead of a formula. Move a whale by copying its data and updating one row. Costs you an extra hop, a single point of failure (replicate it), and a cached copy to keep consistent (the old shard rejects data it no longer owns, the router refreshes and retries).
> - **Default:** not the first answer; use it when hashing is too blunt to place tenants individually.
> - **Depth:** [[09 - Sharding#Directory / Lookup Table]]

---

## Hot Spots

### Hot row: one counter or row takes thousands of writes per second

- **Signal:** likes on a viral post; every `+1` queues on one row lock; faster hardware doesn't help.
- **Evidence:** strong · Swiggy SDE-2 (LeetCode, Jun 2026); Atlassian P50 (LeetCode, Jun 2025); Atlassian P40 India (LeetCode, Aug 2025)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Sharded counter** | N bucket rows, increment a random one, `SUM` on read | Reads cost N rows; awkward for "never below zero" | Exact count, write-heavy (likes, views, votes) |
> | **Redis `INCR` + periodic flush to the DB** | Redis absorbs increments, DB reconciled later | Durability window; Redis isn't the source of truth | Real-time feedback needed |
> | **Append events and sum (event sourcing + CQRS)** | One row per event, a background job aggregates into a read model | Eventual totals, more rows | Very high write rate, or you want the audit trail |
> | **Redis `DECR` gate + async reconcile** | Redis decides admission, DB catches up | Reconciliation logic | Hot stock in a flash sale |
> | **Atomic `UPDATE … WHERE qty > 0` on one row** | Serialised on the row lock | Caps at one row's rate | Write rate fits one row |
>
> - **Default:** sharded counter for exact counts, Redis `INCR` when near-real-time and approximate durability is fine.
> - **Depth:** [[03 - Concurrency Control#Hot Row]], [[14 - Coordination and Concurrency#Database Concurrency]], [[09 - Sharding#Hot Shard and Hot Key]]

### Hot stock level split across buckets must never go negative

- **Evidence:** medium · Swiggy SDE-2 (LeetCode, Jun 2026)

> [!example]- Answer
> - **Option:** decrement only a bucket that still has stock (fall back to another bucket when one is empty), or keep a single row with an atomic conditional `UPDATE` if its rate fits. No single bucket knows the real total.
> - **Depth:** [[09 - Sharding#Hot Shard and Hot Key]]

### Hot shard / hot key (celebrity user, `country = IN`, `date = today`)

- **Signal:** one shard or partition at 100% while the others idle; adding shards or partitions changes nothing, because one key always lives on one shard.
- **Evidence:** medium · Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview, *Scaling Writes* (Jul 2025); Hello Interview, *Redis* (Jun 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Higher-cardinality key** | Many evenly used values (`user_id` not `country`) | Redesign | Designing up front |
> | **Isolate the whale** | Dedicated shard, table, topic or index for the giant | Ops overhead | A few known giants |
> | **Split / salt the key** | `item_42#0..#9`, read all and merge | Read fan-out; per-key ordering lost | Viral item, write-hot key |
> | **Cache the hot reads** | In-process cache, Redis, DAX | Staleness | Read-hot key |
> | **Adaptive capacity** (DynamoDB, automatic) | Splits a hot partition | One key is still capped (~1k WCU / 3k RCU) | Mild skew |
>
> - **Default:** first say whether the key is read-hot or write-hot. Read-hot: cache it in-process in front of Redis. Write-hot: split the key or isolate the whale. This is also the answer to the failure question "one user is 10% of traffic."
> - **Depth:** [[09 - Sharding#Hot Shard and Hot Key]], [[24 - Cassandra and DynamoDB#Capacity and hot partitions]], [[04 - Producer Mechanics and Delivery Guarantees#Hot partitions (key skew)]]

---

## Cross-Shard Queries

### Query on a non-shard-key column (look up by email when sharded by `user_id`)

- **Signal:** the router sends the query to every shard (**scatter-gather**); p99 is set by the slowest shard.
- **Evidence:** medium · Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Put the shard key in the query** | API or flow carries `user_id` | Constrains the API | Whenever possible |
> | **Lookup table** `email → user_id`, sharded by email | One extra point lookup | Extra hop; keep it in sync | Exact-match secondary keys |
> | **Elasticsearch as a global secondary index** (via CDC) | Search ES, get the id, single-shard read | Eventual; extra cluster | Search and fuzzy matching |
> | **Local secondary index** | Index per shard | Only helps once the shard key is known | Combined with the shard key |
> | **GSI** (DynamoDB) | Engine-maintained re-keyed copy | Eventual, extra write cost | On DynamoDB |
> | **Accept scatter-gather** | Broadcast and merge | Every shard works every request | Rare queries only |
>
> - **Depth:** [[02 - Indexing#Secondary Indexes on a Sharded DB]], [[09 - Sharding#The Key Is the Design]], [[23 - MongoDB#Targeted vs scatter-gather queries]]

### A cross-shard JOIN is needed

- **Evidence:** medium · Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Co-locate**: shard both tables on the same key | Key constraints | The hot joins share a key (`users` and `orders` by `user_id`) |
> | **Reference tables** copied to every shard | Updates go everywhere | Small, rarely changing tables |
> | **Join in the app** | Extra round trips you own | Small fan-out |
> | **Denormalise** the needed fields | Sync cost | Hot query |
> | **Analytics store via CDC** | Lag | Cross-cutting reports |
> | ~~Network shuffle join~~ | Rows stream between machines | Avoid on the hot path |
>
> - **Depth:** [[09 - Sharding#The Key Is the Design]]

### Cross-shard aggregation or top-N

- **Evidence:** medium · Aced, *Uber System Design Interview (2026 Guide)* (~Nov 2026); Hello Interview, *Sharding* (read Nov 2026)

> [!example]- Answer
> - **Option:** push the work down: each shard returns a sub-total or its local top N, and the coordinator merges (Citus, Vitess do this). Deep pagination across shards stays expensive.
> - **Depth:** [[09 - Sharding#The Key Is the Design]]

### Uniqueness across shards

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Mongo:** a unique index must start with the shard key. **Elsewhere:** a lookup/uniqueness table sharded by the unique value, or a conditional insert in that table's shard (`INSERT … ON CONFLICT`, DynamoDB `attribute_not_exists`, Cassandra LWT for rare cases).
> - **Depth:** [[23 - MongoDB#Targeted vs scatter-gather queries]], [[24 - Cassandra and DynamoDB#Lightweight transactions]], [[24 - Cassandra and DynamoDB#Conditional writes and transactions]]

### Added shards but throughput didn't improve (or p99 got worse)

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | What happened | Fix |
> |---|---|
> | Writes concentrate on one key | Hot-key fixes above; more shards don't split a key |
> | Every read is scatter-gather | Make the #1 query single-shard; fan-out to more shards is slower |
> | Real bottleneck is elsewhere | Throughput ≈ min(app, network, hottest shard, coordinator) |
> | 64 tiny primaries | Pick an operable N (start 2–8) |
> | Resharding with `hash % N` moved almost every key | Consistent hashing or fixed slots if N will change (see Placing Keys on Nodes) |
>
> - **Same question for Kafka:** "if I keep increasing partitions, will throughput always increase?" No. Throughput is `min(producer, broker, consumer)` and group parallelism is `min(partitions, consumers)`, so it plateaus and then gets worse (smaller batches, more producer memory, longer rebalances). A hot key still lands on one partition; see [[06 - Async Messaging and Workflows#Hot partition]].
> - **Depth:** [[09 - Sharding#More Shards ≠ More Throughput]], [[04 - Producer Mechanics and Delivery Guarantees#More Partitions ≠ Always More Throughput]], [[08 - Interview Questions#If I keep increasing partitions, will throughput always increase?]]

---

## Placing Keys on Nodes

### Adding or removing a node remaps almost every key

- **Signal:** `hash(key) % N`; cache hit rate collapses after scaling.
- **Evidence:** strong · Amazon SDE-2 (LeetCode, Jun 2025); PracHub, *Design consistent hashing for sharding* (~Mar 2026); Hello Interview, *Consistent Hashing* (Feb 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **`hash % N`** | Modulo | Changing N moves ~all keys | N never changes |
> | **Consistent hashing + virtual nodes** | Keys and nodes on a ring; a key belongs to the next node clockwise | Ring/routing table; `O(log N)` lookup | Large, changing clusters (Cassandra, cache clients) |
> | **Rendezvous (HRW)** | Highest `hash(key, node)` wins | `O(N)` per lookup | Small–medium node sets; natural top-k replicas |
> | **Fixed slots** (Redis Cluster's 16,384) | Hash into slots, assign slot ranges to nodes | Move slots on resize | Redis Cluster |
> | **Range splits** | Split a hot range in two | Hot-range risk | Range-sharded stores |
>
> - **Default:** consistent hashing with virtual nodes.
> - **Depth:** [[10 - Distributed Building Blocks#Placing Keys on Nodes]], [[21 - Redis#Redis Cluster (Sharding)]]

### One node owns a huge arc, or a failed node dumps its load on one neighbour

- **Evidence:** medium · PracHub, *Design consistent hashing for sharding* (~Mar 2026); Hello Interview, *Consistent Hashing* (Feb 2026)

> [!example]- Answer
> - **Fix:** virtual nodes (many ring positions per box, weighted by capacity), so load and failover spread evenly. Remember that a balanced ring needs **high-cardinality keys**; one hot key is still one position.
> - **Depth:** [[10 - Distributed Building Blocks#Consistent hashing]]

### Multi-key command rejected in Redis Cluster

- **Evidence:** medium · Hello Interview, *Redis* (Jun 2026)

> [!example]- Answer
> - **Fix:** hash tags (`{user:42}:cart`, `{user:42}:profile`) so related keys share a slot. Costs you: can concentrate load on one node.
> - **Depth:** [[21 - Redis#Redis Cluster (Sharding)]]

---

## IDs

### Globally unique IDs across shards

- **Evidence:** strong · Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview community, *Design a Unique Identifier System for Customers* (undated); DesignGurus, *ID Generation Strategies* (~Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Snowflake** (time + worker id + sequence, 64-bit) | Needs worker ids; must refuse ids if the clock goes backwards | High-volume, time-sortable (orders, tweets) |
> | **UUID v7 / ULID** | 128-bit | Sortable without a service |
> | **UUID v4** | Random inserts into B-trees; unsortable | Opaque, unguessable ids in URLs |
> | **Range allocator** (hand out blocks of 1,000) | Gaps on crash | Short numeric ids (URL shortener) |
> | **Redis `INCR`** | Redis on the write path | Low volume |
> | ~~Auto-increment per shard~~ | Collides across shards | Never across shards |
>
> - **Depth:** [[10 - Distributed Building Blocks#Unique IDs]]

## Sources

- takeUforward, *Microsoft Interview Experience, 3+ Years* (~Sep 2026). https://takeuforward.org/community/interview-experiences/microsoft-interview-experience-3-years-experience
- LeetCode Discuss, *Swiggy SDE 2* (Jun 2026). https://leetcode.com/discuss/post/8314817/swiggy-sde-2-by-anonymous_user-izkb/
- LeetCode Discuss, *Amazon SDE-2 interview experience* (Jun 2025). https://leetcode.com/discuss/post/6841317/amazon-sde-2-interview-experience-by-cla-9dxb/
- LeetCode Discuss, *Atlassian interview experience P50 Senior* (Jun 2025). https://leetcode.com/discuss/post/6817408/atlassian-interview-experience-p50-senio-t1zu/
- LeetCode Discuss, *Atlassian P40 India [Offer]* (Aug 2025). https://leetcode.com/discuss/post/7070747/atlassian-p40-india-offer-by-anonymous_u-6mbf/
- LeetCode Discuss, *Arrise Solutions SDE-2 interview experience July 2025* (Jul 2025). https://leetcode.com/discuss/post/7560440/arrise-solutions-sde-2-interview-experie-bca5/
- Aced (formerly Exponent), *Uber System Design Interview (2026 Guide)* (~Nov 2026). https://www.tryexponent.com/blog/uber-system-design-interview
- Hello Interview, *Scaling Reads* (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/scaling-reads
- Hello Interview, *Scaling Writes* (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/scaling-writes
- Hello Interview, *Redis* deep dive (Jun 2026). https://www.hellointerview.com/learn/system-design/deep-dives/redis
- Hello Interview, *Sharding* (undated, read Nov 2026). https://www.hellointerview.com/learn/system-design/core-concepts/sharding
- Hello Interview, *Consistent Hashing* (Feb 2026). https://www.hellointerview.com/learn/system-design/core-concepts/consistent-hashing
- PracHub, *Design consistent hashing for sharding* (~Mar 2026). https://prachub.com/interview-questions/design-consistent-hashing-for-sharding
- DesignGurus, *ID Generation Strategies* (~Nov 2026). https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/unique-id-generation-strategies
- Hello Interview community, *Design a Unique Identifier System for Customers* (undated). https://www.hellointerview.com/community/questions/customer-id-system/cm8ezj1h1024fkosmqoo87oqv

## Related Notes

- [[25 - Problem to Solution Map]]
- [[09 - Sharding]] · [[16 - Estimation and Decision Cheat Sheet]] · [[10 - Distributed Building Blocks]] · [[08 - Replication]]
