---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Choosing Stores and Modelling Data

> [!abstract] What this is
> Problems about **where data should live and what shape it should take**: which store fits which data, when NoSQL is right, how to model documents and wide-column tables, and what to do when a second query shows up that the key wasn't designed for. Scaling those stores is in [[03 - Scaling Reads Writes and Data]]; making their queries fast is in [[02 - Query Performance and Indexing]].

---

## Picking the Store

The rule underneath every entry here: **one Postgres is the default** until a specific property of the data (write rate, shape, size, lifetime, query type) forces something else. Name that property when you leave Postgres.

### Which store for which kind of data

- **Signal:** the prompt lists several kinds of data (users, orders, sessions, chat, events, files, search) and you need to place each.
- **Evidence:** strong · Amazon SDE-2 (LeetCode, Jun 2025); Nielsen MTS-2 (LeetCode, Oct 2025); Aced, *Uber System Design Interview* (Nov 2026)

> [!example]- Answer
> | Data | Store | Costs you | Pick when |
> |---|---|---|---|
> | Users, orders, bookings, money | **Postgres / MySQL** | One write primary | Default; needs transactions, constraints, ad-hoc queries |
> | Sessions, cache, counters, leaderboards | **Redis** | Can lose data on failover | Losable or rebuildable, read on every request |
> | Chat messages, events, IoT, logs (huge append rate) | **Cassandra / DynamoDB** | Queries must be known up front | Write firehose, key-based reads |
> | Analytics events | **Kafka → warehouse** (ClickHouse, BigQuery) | Pipeline to run, not OLTP-queryable | Aggregates over many rows |
> | Files, images, video | **S3**, URL/key in Postgres | Two systems | Anything over a few KB of bytes |
> | Full-text / fuzzy search | **Elasticsearch**, fed async | Eventual, extra cluster | Relevance, facets, big corpus |
> | Metrics, traces, logs | **Prometheus / TSDB / ClickHouse**, ELK or Loki, Jaeger | Separate ops | Time-stamped append-only points |
> | Document-shaped aggregates | **MongoDB** | Weak at cross-document queries | You always load the whole aggregate |
>
> - **Default:** Postgres for the system of record, plus exactly the extra stores the data forces, each with its reason. Answer "SQL or NoSQL?" per table: name that table's access pattern first, keep relational with transactions by default, and pick key-value or wide-column when the access is one key at huge scale.
> - **Watch out:** a SQL-vs-NoSQL speech with no table in mind is a red flag. The choice depends on the access pattern, so start from the table.
> - **Depth:** [[10 - Engine Choice#Drill Table]], [[05 - Databases#Picking in One Sentence]], [[07 - Data Modelling#Store Types]]

### Money or a ledger

- **Signal:** payments, wallets, balances; someone proposes Cassandra "because it scales" or multi-leader writes across regions.
- **Evidence:** strong · PhonePe SDE-2 wallet design (LeetCode, 2026); Flipkart SDE-2 (takeUforward, Sep 2026); PracHub, *Database Design Interview Questions* (May 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Append-only ledger + balance in the same transaction** (Postgres) | Every movement is an immutable row; the balance updates in the same ACID txn | Single-primary write ceiling | Always the default for money |
> | **DynamoDB with condition expressions / transactions** | `version = :expected` checks, `TransactWriteItems` | ~2× capacity per transactional write | You're on AWS and need Dynamo's scale |
> | **One writer region** | Money writes go to one region only | Far users pay cross-region latency | Multi-region products |
> | ~~Cassandra LWT / LWW store~~ | Paxos per partition, LWW otherwise | Slow, and LWW silently drops writes | Never as the basis of a ledger |
>
> - **Default:** "Ledger rows plus balance in one Postgres transaction, integers not floats, one writer region."
> - **Depth:** [[10 - Engine Choice#The Pick]], [[24 - Cassandra and DynamoDB#Conditional writes and transactions]], [[MD-05 - Immutable Double-Entry Ledger and Reconciliation Loop#Step 1 — Cached balances with optimistic versioning|MD-05]]

### ACID in one minute: what each letter promises, and what dirty reads and lost updates are

- **Signal:** a concept check in a DB or HM round ("what are the DB properties?"), often before isolation levels.
- **Evidence:** medium · Nielsen MTS-2 (LeetCode, Oct 2025); PayPay SDE-2 (LeetCode, Feb 2026)

> [!example]- Answer
> | Letter | What it promises | What it does not mean |
> |---|---|---|
> | **Atomic** | The transaction applies all of its changes or none | Not about concurrency |
> | **Consistent** | Constraints hold before and after (unique, FK, `CHECK`) | Not the "C" in CAP |
> | **Isolated** | Concurrent transactions don't see each other's half-done work, to the degree the isolation level allows | Not serial execution unless you ask for Serializable |
> | **Durable** | Once committed, it survives a crash (the WAL is on disk) | Not "replicated to another box" |
>
> - **Dirty read:** you read a value another transaction wrote but hasn't committed; if it rolls back, you acted on a value that never existed. Read Committed and above prevent it.
> - **Lost update:** two writers read the same value, both write back, and the last commit silently overwrites the first. Fix with an atomic `UPDATE … SET qty = qty - 1`, a version check, or `FOR UPDATE`; see [[04 - Concurrency and Correctness]].
> - **Default:** say the four letters in one line each, then name the anomaly that would break your invariant.
> - **Depth:** [[04 - Isolation and Anomalies#ACID]], [[04 - Isolation and Anomalies#Dirty read]], [[03 - Concurrency Control#Lost Update]], [[05 - Databases#Transactions and Isolation]]

### ACID vs BASE: transactional or partition-tolerant semantics

- **Signal:** "should this be SQL or NoSQL?", or a requirement that mixes per-row correctness with huge write volume.
- **Evidence:** medium · Microsoft SDE-2 (takeUforward, Sep 2026); PracHub, *Database Design Interview Questions* (May 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **ACID store** (Postgres) | Transactions, constraints, one primary | Write ceiling of one box (until you shard) | Orders, money, bookings, anything with an invariant |
> | **BASE store** (Cassandra, Dynamo-style) | Replicas accept writes, converge later | No single global "current value"; LWW conflicts | Partition survival and write throughput matter more than per-row truth |
> | **Distributed SQL** (Spanner, CockroachDB, Yugabyte, TiDB) | Consensus per range, SQL on top, serializable transactions across nodes | Consensus latency per write, cross-region round trips, ops cost; hot keys still hit one range | Relational writes outgrow one primary *and* still need cross-entity transactions |
>
> - **Default:** ACID for the system of record; BASE only for data whose correctness is "roughly right, eventually".
> - **"Postgres or Cassandra?":** don't say "NoSQL scales". Postgres for transactions, joins, money and ad-hoc queries; Cassandra for a firehose with **one** key-shaped query where eventual or quorum consistency is fine. Money stays in Postgres.
> - **Depth:** [[02 - Fundamentals#ACID vs BASE]], [[10 - Engine Choice#The Pick]], [[10 - Engine Choice#Distributed SQL (NewSQL)]]

### Picking the right Redis data type

- **Signal:** "we'll put it in Redis" with no structure named.
- **Evidence:** medium · Dream11 SDE-2 (LeetCode, Apr 2024); Hello Interview, *Redis* deep dive (Jun 2026); PracHub, *Explain Redis design, persistence, and scaling* (Mar 2026)

> [!example]- Answer
> | Need | Type | Watch out |
> |---|---|---|
> | Cache value, counter, simple rate limit | **String** (`GET/SET`, `INCR`) | Opaque bytes |
> | Cached object without JSON round-trips | **Hash** | One object per key |
> | Simple queue, recent-activity feed | **List** (`LPUSH`/`BRPOP`, capped) | No ack |
> | Dedupe, tags, "friends in common" | **Set** | Unordered |
> | Leaderboard, delayed jobs, sliding-window limit | **Sorted set** | Memory per member |
> | Small durable queue with acks and replay | **Stream** + consumer groups | One key lives on one node |
> | Daily active users by dense id | **Bitmap** | Needs dense ids |
> | Unique counts in a few KB | **HyperLogLog** | Approximate |
> | "Drivers near me" | **Geo** (`GEOADD`/`GEOSEARCH`) | Ephemeral |
>
> - **Depth:** [[21 - Redis#Data Types and What They're Actually For]], [[21 - Redis#Queues: lists vs Streams]]

### Redis vs Memcached

- **Signal:** picking an in-memory store.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Redis** | Single-threaded command execution | Cache *plus* locks, counters, leaderboards, pub/sub, small queues |
> | **Memcached** | No types, persistence or replication | Only a simple, very high-throughput blob cache |
>
> - **Default:** Redis. **Depth:** [[21 - Redis#Redis vs Memcached]]

### Cassandra vs DynamoDB

- **Signal:** you've decided on a wide-column store.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Cassandra** | You run it; LWW conflicts; slow LWT | Very high write volume, multi-DC control, avoiding lock-in |
> | **DynamoDB** | AWS lock-in, per-partition throughput limits | On AWS, zero ops, known access patterns; needs conditional writes |
>
> - **Depth:** [[24 - Cassandra and DynamoDB#Cassandra vs DynamoDB]]

---

## Modelling Relational Data

### Design the schema for X (tables, keys, relationships, constraints)

- **Signal:** "design the DB schema for Uber / BookMyShow", "walk me through your project's schema". In Indian loops this often comes in the LLD or machine-coding round, not the HLD round.
- **Evidence:** strong · Zepto SDE-2 (GeeksforGeeks, Jul 2025); Dream11 SDE-2 (LeetCode, Apr 2024); PracHub, *Database Design Interview Questions* (May 2026)

> [!example]- Answer
> | Step | What you decide | Why |
> |---|---|---|
> | **Entities and PKs** | One table per entity (users, drivers, trips, payments); surrogate `bigint` or time-ordered ids | Each fact stored once |
> | **Relationships** | FKs for 1:N; a join table for M:N | The database keeps references valid |
> | **Constraints for invariants** | `UNIQUE (show_id, seat_id)`, `NOT NULL`, `CHECK (balance >= 0)`, a status enum | The schema rejects bad states, not just the app |
> | **Indexes for the top queries** | Composite indexes on the hot filters and sorts | Reads the design depends on stay fast |
> | **Denormalise last** | Copy one field only for a measured hot read | Write amplification and drift are the price |
>
> - **Default:** normalised Postgres/MySQL, with constraints that enforce the invariants (for example a unique key on `(show_id, seat_id)` so a seat can't be sold twice), then indexes for the top queries.
> - **Depth:** [[07 - Data Modelling#Start Normalised]], [[05 - Databases#Data Modelling]], [[02 - Indexing#Unique, partial, GIN, GiST]]

### A hot read needs a join on every request

- **Signal:** a feed card or comment list joins `users` for a `username` on every render.
- **Evidence:** strong · Atlassian P50 (LeetCode, Jun 2025); Atlassian P40 India (LeetCode, Aug 2025); Hello Interview, *Scaling Reads* (Jul 2025)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Stay normalised + index** | Join on an indexed FK | Join cost per read | The join is measured to be fine (usually) |
> | **Denormalise** | Copy `username` onto the comment row | Write amplification; copies drift | Only after measuring the join is the bottleneck |
>
> - **Default:** normalise; denormalise one field for one hot path when numbers say so.
> - **Depth:** [[07 - Data Modelling#Denormalise a Hot Read]]

### A denormalised copy drifts (user renames)

- **Evidence:** medium · Atlassian P50 (LeetCode, Jun 2025); Atlassian P40 India (LeetCode, Aug 2025); Hello Interview, *Sharding* (undated)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Fan-out update in the same transaction** | Update every copy with the source | Slow, heavy writes | Stale copy would be *wrong* |
> | **Async fan-out via CDC/events** | Consumers update copies | Brief staleness | Many copies, correctness can lag |
> | **Accept staleness explicitly** | Leave old copies | Stale display | Cosmetic data |
>
> - **Depth:** [[07 - Data Modelling#The pain you must name]], [[09 - Sharding#The Key Is the Design]]

### Searching inside JSONB, arrays or full text in Postgres; "within 15 km"

- **Evidence:** medium · Anakin SDE-2 (LeetCode, Apr 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **GIN** (inverted index) | Write cost | Search inside documents/arrays, `tsvector` |
> | **GiST** (bounding-box tree; PostGIS) | Write cost | Geo, range overlap, exclusion constraints |
> | **Partial index** | Used only when the query implies its condition | Every query carries the same filter (`deleted_at IS NULL`) |
> | **Unique index** | Write cost | A value must never repeat; it's also the fastest duplicate check |
>
> - **Depth:** [[02 - Indexing#Unique, partial, GIN, GiST]]

---

## Modelling Documents (MongoDB)

### Embed or reference? Unbounded arrays

- **Signal:** comments embedded in a post, growing toward the 16 MB document limit.
- **Evidence:** medium · GoLinuxCloud, *40+ MongoDB Interview Questions 2026* (Sep 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Embed** | Document grows with every child | Always read together, and the child list is bounded |
> | **Reference by id** | Extra query or `$lookup` | Children are queried alone or grow without bound |
>
> - **Default:** embed bounded, read-together data; reference anything unbounded.
> - **Depth:** [[23 - MongoDB#The Document Model, Briefly]]

### Hot path needs joins in Mongo

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **`$lookup`** in the aggregation pipeline | Slower than SQL joins, hard across shards | Occasional queries |
> | **Embed what you keep joining** | Duplication | The data is document-shaped |
> | **Move it to Postgres** | Migration | The data is really relational |
>
> - **Depth:** [[23 - MongoDB#Joins, Aggregation and the Storage Engine]]

### Atomic change across several Mongo documents

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Reshape so one document holds it** | Modelling effort | Default; single-document writes are atomic |
> | **Multi-document transactions** | Locks, cross-shard round trips | Deliberate exceptions |
>
> - **Depth:** [[23 - MongoDB#Transactions]]

### A document store meets a cross-aggregate query

- **Signal:** orders embedded per customer, then "all order lines for SKU X".
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Second collection / table for that query** | Duplication and sync | As soon as the query appears |
> | **Relational model from the start** | Less schema flexibility | You can foresee cross-aggregate queries |
>
> - **Depth:** [[07 - Data Modelling#Document vs relational]]

### Schema drift in a schemaless collection

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Options:** schema validation rules in Mongo, or strict application-level discipline about each collection's shape. **Depth:** [[23 - MongoDB#Failure Modes]]

---

## Modelling Wide-Column Data (Cassandra, DynamoDB)

The rule: **the partition key is the design**. There's no optimizer to rescue a bad query, so you design one table per query and pay in duplication.

### Designing the key

- **Signal:** a new Cassandra/DynamoDB table.
- **Evidence:** medium · Hello Interview, *Cassandra* and *DynamoDB* deep dives (Sep 2024, Feb 2026); Amazon SDE-2 (LeetCode, Jun 2025)

> [!example]- Answer
> | Step | What you decide | Why |
> |---|---|---|
> | **Start from the #1 query** | Which query must be one partition read | No scans on the hot path |
> | **Partition key** | Which rows live together on one node | Decides placement and hot-spotting |
> | **Clustering / sort key** | Order within the partition | Range reads like "latest 50 messages" |
> | **Bound the partition** | Add a time bucket, e.g. `(chat_id, month)` | Keeps partitions well under ~100 MB |
>
> - **Depth:** [[24 - Cassandra and DynamoDB#The Partition Key Is the Design]], [[07 - Data Modelling#NoSQL: The Key Is the Design]]

### Second access path ("every message this user sent", "posts by hashtag")

- **Signal:** Cassandra demands `ALLOW FILTERING`, DynamoDB needs a `Scan`.
- **Evidence:** medium · Hello Interview, *Cassandra* and *DynamoDB* deep dives (Sep 2024, Feb 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Second table keyed by the new path** | App writes both tables | Write amplification; app keeps them in sync | Default in Cassandra |
> | **DynamoDB GSI** | Engine maintains a re-keyed copy | Eventually consistent; extra write capacity; a throttled GSI throttles base writes | Any attribute, can be added later |
> | **DynamoDB LSI** | Same partition key, alternate sort key | Creation time only; 10 GB per partition key | Need strongly consistent reads on an alternate sort |
> | **Cassandra SAI** | Storage-attached secondary index | Newer; still not free | Moderate-selectivity filters |
> | ~~Built-in secondary index / materialized views~~ | | Queries every node / consistency history | Avoid |
>
> - **Default:** "Duplicate the data into a table keyed for that query." Never "we'll scan the first table".
> - **Depth:** [[24 - Cassandra and DynamoDB#Second access paths]], [[24 - Cassandra and DynamoDB#Secondary indexes: GSI vs LSI]], [[07 - Data Modelling#NoSQL: The Key Is the Design]]

### Unbounded partition

- **Signal:** one chat's partition grows for years; reads, compaction and repair slow down.
- **Evidence:** medium · Hello Interview, *Cassandra* and *DynamoDB* deep dives (Sep 2024, Feb 2026)

> [!example]- Answer
> - **Fix:** time-bucket the partition key (`(chat_id, month)`); scroll-back reads span several buckets. On a table with an LSI, the 10 GB item-collection cap makes this mandatory.
> - **Depth:** [[24 - Cassandra and DynamoDB#Keep partitions bounded]]

### Fetch related entities in one DynamoDB query

- **Evidence:** medium · Hello Interview, *DynamoDB* deep dive (Feb 2026)

> [!example]- Answer
> - **Option:** single-table design (`PK = USER#42`, `SK = PROFILE` / `ORDER#2026-10-01`), so one `Query` returns the user and their orders. Costs you: hard to evolve; access patterns must be known up front.
> - **Depth:** [[24 - Cassandra and DynamoDB#Other features worth naming]]

### DynamoDB item over 400 KB / message too big for a broker

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** **claim check**: put the payload in S3, store or send only the pointer. Extra fetch per read.
> - **Depth:** [[24 - Cassandra and DynamoDB#Limits worth naming]], [[RabbitMQ and SQS#Limits worth naming]]

---

## Data Lifetime

### Short-lived data must expire on its own

- **Signal:** sessions, tokens, OTPs, short logs piling up.
- **Evidence:** medium · Inventory-hold report (LeetCode, Jun 2025); Hello Interview, *Redis* deep dive (Jun 2026)

> [!example]- Answer
> | Option | Watch out | Pick when |
> |---|---|---|
> | **Redis `EXPIRE`** | In memory | Session- and cache-shaped data |
> | **Mongo TTL index** on a date field | Background deletes, not exact | Sessions, tokens, logs in Mongo |
> | **DynamoDB TTL** | Deletion is not to-the-second; filter expired items on read | Sessions, tokens on AWS |
> | **Cassandra TTL + TWCS** | Time-ordered data only | Time series |
> | **Expiry column + sweeper** | A job to run | Holds and reservations in SQL |
>
> - **Depth:** [[21 - Redis#Session store]], [[23 - MongoDB#Indexes]], [[24 - Cassandra and DynamoDB#Other features worth naming]], [[24 - Cassandra and DynamoDB#Compaction strategies]]

### Keep every event vs keep only the latest state per key (Kafka)

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Retention** (`retention.ms`/`bytes`) | Old history dropped after the window | Audit, replay, "every event" topics |
> | **Log compaction** (+ tombstones to delete) | History lost on purpose; compaction is eventual | Changelogs, current state per key |
>
> - **Depth:** [[02 - Low-Level Storage and Performance IO#Log Compaction Strategies]]

---

## Files and Blobs

### Choosing block, file or object storage

- **Evidence:** medium · PhonePe SDE-2 (takeUforward, Sep 2026); Amazon SDE-2 (LeetCode, Jun 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Block** (EBS) | Attached to one machine | A database's data directory |
> | **File** (EFS/NFS) | Network and locking overhead | Many servers sharing files by path; legacy apps |
> | **Object** (S3) | HTTP access only | Uploads, media, backups, data lake. The default for files |
>
> - **Default:** bytes in object storage, metadata (key, size, owner, status) in the database. "Why not put videos in Postgres?": large blobs bloat the database, its backups and its replication stream.
> - **Depth:** [[09 - Storage Search and Geo#Block vs File vs Object Storage]], [[09 - Storage Search and Geo#Object / Blob Storage (S3)]]

### Same file stored many times

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Option:** **content-addressed storage**: hash the bytes (SHA-256), store one blob per hash, keep names/owners in a metadata table pointing at the hash. Enables instant uploads and chunk-level sync. Costs you: reference counting or a sweep for deletes, and a small privacy leak ("someone already has this file").
> - **Depth:** [[09 - Storage Search and Geo#Large files and dedup]]

Uploading and serving the bytes themselves (presigned URLs, multipart, CDN) is in [[09 - APIs Networking and Realtime]].

## Sources

- takeUforward, *Flipkart SDE-2 Interview Experience (September 2026) | Selected* (Oct 2026). https://takeuforward.org/community/interview-experiences/flipkart-sde-2-interview-experience-september-2026-selected
- LeetCode Discuss, *Rejected* (inventory held for 5 minutes) (Jun 2025). https://leetcode.com/discuss/post/6850486/
- LeetCode Discuss, *Amazon SDE-2 interview experience* (Jun 2025). https://leetcode.com/discuss/post/6841317/amazon-sde-2-interview-experience-by-cla-9dxb/
- LeetCode Discuss, *Atlassian interview experience P50 Senior* (Jun 2025). https://leetcode.com/discuss/post/6817408/atlassian-interview-experience-p50-senio-t1zu/
- LeetCode Discuss, *Atlassian P40 India [Offer]* (Aug 2025). https://leetcode.com/discuss/post/7070747/atlassian-p40-india-offer-by-anonymous_u-6mbf/
- LeetCode Discuss, *PayPay SDE-2 interview experience Feb 2026* (Feb 2026). https://leetcode.com/discuss/post/7603671/paypay-sde-2-interview-experience-feb-20-uelh/
- LeetCode Discuss, *SDE-2 Dream11 Mumbai, Not Selected* (Apr 2024). https://leetcode.com/discuss/post/5088540/sde-2-dream11-mumbai-not-selected-by-ano-jyyw/
- GeeksforGeeks, *Zepto Interview Experience for SDE-2 FTE* (Jul 2025). https://www.geeksforgeeks.org/interview-experiences/zepto-interview-experience-for-sde-2-fte/
- LeetCode Discuss, *Nielsen Interview Experience (MTS-2), Oct 2025* (Oct 2025). https://leetcode.com/discuss/post/7291991/
- takeUforward, *Microsoft Interview Experience, 3+ Years* (Sep 2026). https://takeuforward.org/community/interview-experiences/microsoft-interview-experience-3-years-experience
- takeUforward, *PhonePe SDE-2 Backend Interview Experience | 4 Rounds* (Sep 2026). https://takeuforward.org/community/interview-experiences/phonepe-sde-2-backend-interview-experience-4-rounds
- LeetCode Discuss, *Cleared my PhonePe HLD round* (2026). https://leetcode.com/discuss/post/8359466/
- LeetCode Discuss, *Anakin (YC21) SDE-2 Interview Experience* (Apr 2025). https://leetcode.com/discuss/post/6641375/anakin-yc21-sde-2-interview-experience-b-yrzv/
- Aced (formerly Exponent), *Uber System Design Interview (2026 Guide)* (Nov 2026). https://www.tryexponent.com/blog/uber-system-design-interview
- Hello Interview, *Scaling Reads* (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/scaling-reads
- Hello Interview, *Redis* deep dive (Jun 2026). https://www.hellointerview.com/learn/system-design/deep-dives/redis
- Hello Interview, *Sharding* (undated, read Nov 2026). https://www.hellointerview.com/learn/system-design/core-concepts/sharding
- Hello Interview, *Cassandra* deep dive (Sep 2024). https://www.hellointerview.com/learn/system-design/deep-dives/cassandra
- Hello Interview, *DynamoDB* deep dive (Feb 2026). https://www.hellointerview.com/learn/system-design/deep-dives/dynamodb
- PracHub, *Database Design Interview Questions (2026)* (May 2026). https://prachub.com/topic/system-design-interview/database-design
- PracHub, *Explain Redis design, persistence, and scaling* (Mar 2026). https://prachub.com/interview-questions/explain-redis-design-persistence-and-scaling
- GoLinuxCloud, *40+ MongoDB Interview Questions 2026* (Sep 2026). https://www.golinuxcloud.com/mongodb-interview-questions/

## Related Notes

- [[25 - Problem to Solution Map]]
- [[10 - Engine Choice]] · [[07 - Data Modelling]] · [[24 - Cassandra and DynamoDB]] · [[23 - MongoDB]] · [[21 - Redis]]
