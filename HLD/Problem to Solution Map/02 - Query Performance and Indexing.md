---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Query Performance and Indexing

> [!abstract] What this is
> Problems where **one database is slow** for reasons inside the box: missing or wrong indexes, bad plans, N+1 patterns, storage-engine maintenance (bloat, vacuum, wraparound, LSM compaction) and connection handling. If the box itself is too small, go to [[03 - Scaling Reads Writes and Data]].

---

## Diagnosing

### "The database is slow" and nobody knows why

- **Signal:** latency complaints with no diagnosis; someone wants to add a cache or shard.
- **Evidence:** medium · Hello Interview, *Scaling Reads* (Jul 2025); PracHub, *Database Design Interview Questions* (May 2026)

> [!example]- Answer
> | Step | What to look at | What it tells you |
> |---|---|---|
> | **`EXPLAIN ANALYZE`** the slow query | Plan shape, estimated vs actual rows | Bad plan, missing index, or bad estimates |
> | **Seq scan on a selective `WHERE`** | Missing index | Add one |
> | **Nested loop with a huge inner side** | Missing join index or bad estimate | Index the join key or fix stats |
> | **Estimate 10 rows, actual 10M** | Stale or missing statistics | `ANALYZE`, extended stats |
> | **Hundreds of tiny identical queries** | N+1 from the ORM | Batch or join |
> | **Buffer hit ratio collapses** | Working set > RAM, or a big scan flushed the pool | Size RAM, move scans to a replica |
>
> - **Default:** measure with `EXPLAIN ANALYZE` before changing architecture.
> - **Depth:** [[05 - Query Execution and Optimization#Reading EXPLAIN]]

---

## Indexes

### How does an index work, and what does it cost? (B+ tree, clustered vs secondary, unique)

- **Signal:** a concept question in a DB or HM round: "how does indexing happen?", "pros and cons of indexes", "what does a unique index give you?"
- **Evidence:** strong · Dream11 SDE-2 (LeetCode, Sep 2024); PayPay SDE-2 (LeetCode, Feb 2026); Zepto SDE-2 (GeeksforGeeks, Jul 2025)

> [!example]- Answer
> | Piece | How it works | Costs you |
> |---|---|---|
> | **What an index is** | A sorted structure that avoids a full scan | Every write maintains it; extra disk |
> | **B+ tree** | Keys and child pointers in internal nodes, rows or row pointers in linked leaves; `O(log n)` descent, then walk the leaf chain for ranges, `ORDER BY` and `LIMIT` | Page splits on inserts into a full leaf |
> | **Hash index** | Exact-match lookup only | No ranges, no ordering, no prefix scan |
> | **Clustered** (InnoDB PK) | The row lives in the PK leaf, so the table's physical order is the PK | A random PK scatters inserts across the tree |
> | **Secondary** | Maps key → PK (InnoDB) or → heap `(page, slot)` (Postgres) | A second hop to fetch the row, unless the index covers the query |
> | **Unique index** | Rejects a second row with the same key | Write cost; it doubles as the cheapest duplicate check |
>
> - **Default:** index the predicates and sort columns of the top queries, as composite indexes that follow the leftmost-prefix rule; use unique indexes to enforce invariants.
> - **Depth:** [[02 - Indexing#B+ Trees]], [[02 - Indexing#Clustered vs Non-Clustered]], [[11 - Interview Questions#Indexes]]

### A hot query does a full table scan

- **Evidence:** strong · PayPay SDE-2 (LeetCode, Feb 2026); Zepto SDE-2 (GeeksforGeeks, Jul 2025); DesignGurus, *Shopee System Design Interview* (Oct 2026)

> [!example]- Answer
> - **Fix:** index the filter column(s), plus the sort column if there's an `ORDER BY`. Costs write speed and disk. Index what you **query**, not every column.
> - **Depth:** [[02 - Indexing#Why It Exists]], [[05 - Databases#Indexes]]

### Composite index not used, or "latest posts for user" scans and sorts

- **Signal:** index on `(user_id, created_at)` but the query filters only `created_at`; or the columns are in the wrong order.
- **Evidence:** medium · PracHub, *Database Design Interview Questions* (May 2026); GoLinuxCloud, *40+ MongoDB Interview Questions 2026* (Sep 2026)

> [!example]- Answer
> | Rule | Why |
> |---|---|
> | **Leftmost prefix** | The tree is sorted by the first column, then the next; you can't start from the middle |
> | **Equality columns first** (higher cardinality first among them) | Descent lands on a narrow run of leaves |
> | **`ORDER BY` columns next** | Leaves are already sorted within the equality run, so no in-memory sort |
> | **Range columns last** | Descent stops at the first range; later columns are only filtered during the scan |
> | **Skip scan** (MySQL 8.0.13+, Postgres 18) | Partly rescues a missing low-cardinality leading column |
>
> - **What `(a, b)` serves:** `WHERE a = ?`, `WHERE a = ? AND b = ?`, and `ORDER BY b` within one `a`. Not `WHERE b = ?` alone. If the select list holds only those columns, it can be an index-only scan (covering).
> - **Default:** design the composite from the hot query: `WHERE` equalities → `ORDER BY` → range. In Mongo the same rule is called **ESR** (Equality, Sort, Range).
> - **Depth:** [[02 - Indexing#Composite indexes and the leftmost prefix]], [[23 - MongoDB#Indexes]]

### Too many indexes; writes slow and disk fills

- **Evidence:** medium · PayPay SDE-2 (LeetCode, Feb 2026); PracHub, *Database Design Interview Questions* (May 2026)

> [!example]- Answer
> - **Fix:** drop unused indexes; every index is maintained on every write. **Depth:** [[02 - Indexing#Failure Modes]]

### Random UUID primary key on a clustered (InnoDB) table

- **Signal:** page splits everywhere, fat secondary indexes, cold second-hop lookups.
- **Evidence:** medium · DesignGurus, *ID Generation Strategies* (Nov 2026)

> [!example]- Answer
> - **Fix:** time-ordered ids (Snowflake, ULID, UUID v7, `bigserial`) so inserts go to the right edge and secondary indexes carry a small PK. Hurts less in Postgres, where secondaries point at a heap `(page, slot)`.
> - **Depth:** [[02 - Indexing#Why a random UUID PK hurts in InnoDB]]

### "I added an index but the planner ignores it"

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Situation | What happens | Pick when |
> |---|---|---|
> | ~40% of rows match | Seq scan is genuinely cheaper | Accept it |
> | Medium selectivity | **Bitmap index scan** reads each page once | Planner chooses it |
> | Stats are stale | Wrong estimate | `ANALYZE` |
> | Query skips the leading column | Leftmost-prefix miss; the index can't be descended | Reorder the composite or add one that matches |
>
> - **Default:** the planner is a cost model, not a bug. Run `EXPLAIN ANALYZE` and compare estimated rows to actual rows.
> - **Depth:** [[05 - Query Execution and Optimization#Access Paths]], [[05 - Query Execution and Optimization#When the plan is stupid]]

### Hot query reads a few columns but pays for heap / clustered-row fetches

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Covering index / index-only scan** | Bigger index | Hot query touching a few columns |
> | **Keep tables vacuumed** (Postgres visibility map) | Vacuum health | Index-only scans only skip the heap for all-visible pages |
>
> - **Depth:** [[02 - Indexing#Covering / index-only scan]]

### Page-split storms on a busy B+ tree

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Fill factor ~70–90%** | Some wasted space | Busy OLTP indexes; slack absorbs inserts before splitting |
> | **Pack tight (~100%)** | Splits on later writes | Bulk-loaded, read-only data |
>
> - **Depth:** [[02 - Indexing#Fill factor]], [[02 - Indexing#Insert and split]]

### Range or order query on a hash index

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** B+ tree (the leaf chain gives order: find the left edge, then walk, which serves ranges, `ORDER BY` and `LIMIT`). Hash indexes are only for pure key lookups, usually in memory. **Depth:** [[02 - Indexing#Hash Indexes]]

---

## Plans and Query Shape

### Deep pagination is slow

- **Evidence:** medium · PracHub, *API Pagination Interview Questions* (Oct 2026)

> [!example]- Answer
> - **Fix:** cursor (keyset) pagination on an indexed `(timestamp, id)`; `OFFSET` scans every skipped row. Full trade-offs in [[09 - APIs Networking and Realtime#Feed pagination shows duplicates or skips; deep pages are slow]] (SQL) and [[10 - Search Geo and Analytics#Deep pagination in Elasticsearch]] (Elasticsearch).

### Planner picks a bad plan

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Cause | Fix | Costs you |
> |---|---|---|
> | **Stale statistics** (table grew 10×) | `ANALYZE` / healthy autovacuum | Background work |
> | **Correlated columns** (city and zip) | Extended statistics, or rewrite | Effort |
> | **Generic prepared plan vs skewed parameter** | Re-plan for hot values, or split the hot case into its own query | Planning cost / code complexity |
>
> - **Depth:** [[05 - Query Execution and Optimization#When the plan is stupid]]

### A join explodes or spills

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Index nested loop** (index on the join key) | Small outer side |
> | **Hash join** (fix estimates so it's chosen) | Both sides large, equality join; build the hash on the smaller side |
> | **Sort-merge** | Inputs already ordered |
> | **More work memory / filter the build side first** | Hash join spilling to disk |
>
> - **Watch out:** a nested loop with a seq-scan inner side is `O(N×M)`; that is the usual explosion.
> - **Depth:** [[05 - Query Execution and Optimization#Join Algorithms]]

### Top-N / `ORDER BY … LIMIT` forces a full sort

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** an index whose order matches the `ORDER BY` (after the equality columns), so the scan stops after N rows. **Depth:** [[05 - Query Execution and Optimization#Access Paths]]

### N+1 queries from the ORM

- **Signal:** one list query plus one query per row; hundreds of round trips.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **One `JOIN`** | Wider result rows | Relational data |
> | **`WHERE id IN (…)`** batch | Two queries | Batch-fetching children |
> | **Dataloader / batching layer** | Extra library | GraphQL resolvers, lazy-loading ORMs |
>
> - **Depth:** [[05 - Query Execution and Optimization#N+1 Queries]]

---

## Storage Engine and Maintenance

### "Committed" data disappears after a crash

- **Recalled:** task 13
- **Evidence:** medium · PracHub, *Storage Engine Internals* (Jul 2026)

> [!example]- Answer
> - **Fix:** keep `fsync` on and use disks that honour flushes; a commit is only durable once its WAL record is on disk. If a replica took over instead of a restart, it may simply have been behind ([[05 - Replication Consistency and Recovery#Async failover loses the last committed writes|async failover]]). **Depth:** [[01 - Storage Engine and Disk IO#The Life of a Write]], [[01 - Storage Engine and Disk IO#Write-Ahead Logging (WAL)]], [[01 - Storage Engine and Disk IO#ARIES (Crash Recovery)]]
> - **Why it normally survives:** commit means "the log is on disk up to the COMMIT record", not "the data page is on disk". Dirty pages (buffer-pool pages newer than disk) are lost in a power cut; ARIES **redo** applies every logged change the pages are missing, and **undo** rolls back uncommitted work that was stolen onto disk.
> - **Why WAL instead of `fsync`-ing every dirty page:** WAL writes are sequential and data pages are random, so one log `fsync` covers many page changes that flush later (no-force). Steal plus no-force is why recovery needs both redo and undo.

### A write firehose overwhelms B-tree in-place updates

- **Evidence:** medium · Amazon SDE-2 (LeetCode, Jun 2025); Hello Interview, *Scaling Writes* (Jul 2025); PracHub, *Storage Engine Internals* (Jul 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **LSM store** (Cassandra, RocksDB) | Slower reads; compaction write amplification | Write-heavy, key-based reads |
> | **Kafka → warehouse** | Not queryable as OLTP | Analytics events |
> | **Batch inserts / `COPY`, fewer indexes, time partitions** | Some latency | Postgres at 1–5k writes/s |
>
> - **LSM vs B+ tree in one line:** LSM appends and compacts later; a B+ tree updates pages in place. LSM for write-heavy, B+ tree for point-read transactional work.
> - **Depth:** [[02 - Indexing#LSM Trees]], [[10 - Engine Choice#B+ Tree vs LSM]], [[16 - Estimation and Decision Cheat Sheet#Write QPS → storage shape]]

### LSM reads slow down (many SSTables per lookup)

- **Evidence:** medium · Amazon SDE-2 (LeetCode, Jun 2025); PracHub, *Storage Engine Internals* (Jul 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Bloom filters** | Memory | Always |
> | **Leveled compaction** (LCS) | More write I/O | Read-heavy or frequently updated |
> | **Size-tiered compaction** (STCS) | Reads touch more files; needs spare disk | Write-heavy, few updates |
> | **Time-window compaction** (TWCS) | Time-ordered data only | Time series with TTL |
>
> - **Depth:** [[02 - Indexing#Reads and tombstones]], [[24 - Cassandra and DynamoDB#Read path]], [[24 - Cassandra and DynamoDB#Compaction strategies]]

### Working set doesn't fit in RAM

- **Recalled:** task 13
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Size the buffer pool** (Postgres `shared_buffers` ~25% + OS cache; InnoDB most of RAM) | RAM | First move |
> | **Shrink the working set** with better indexes, smaller rows | Index cost | Scans dominate |
> | **Bigger box** | Money | Before sharding |
>
> - **Depth:** [[01 - Storage Engine and Disk IO#Buffer Pool]]

### One big scan wipes out the buffer pool

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Scan-resistant eviction** (ring buffers, midpoint insertion) | Built into the engine |
> | **Run big scans on a replica** | Reports and analytics |
>
> - **Depth:** [[01 - Storage Engine and Disk IO#Eviction]]

### Table and index bloat (Postgres)

- **Signal:** a 100 GB table holding 10 GB of live rows; update-heavy; seq scans slow down.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Tune autovacuum** | More aggressive thresholds, less throttling | Background I/O | High write rate |
> | **HOT updates via lower fill factor** | Spare room lets updates stay on the page, no new index entry | Wasted space per page | Frequent updates to non-indexed columns |
> | **`pg_repack`** | Online rebuild into a compact copy | Extra disk during the rebuild | Bloat already exists |
> | **`VACUUM FULL`** | Rewrites the table | Exclusive lock for the whole rewrite | Maintenance windows only |
> | **Short transactions** | Lets vacuum's cleanup horizon move | Discipline | Always |
>
> - **Depth:** [[01 - Storage Engine and Disk IO#Postgres: dead tuples and vacuum]]

### A long or idle-in-transaction session blocks cleanup everywhere

- **Signal:** autovacuum runs but bloat keeps growing; InnoDB history list length climbs; a stale replication slot exists.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **`statement_timeout` / `idle_in_transaction_session_timeout`** | Some queries get killed | Always |
> | **Analytics on a replica** | Replica lag | Long reads |
> | **Drop stale replication slots** | Consumer must resync | Dead CDC consumers or replicas |
>
> - **Depth:** [[01 - Storage Engine and Disk IO#Postgres: dead tuples and vacuum]], [[01 - Storage Engine and Disk IO#InnoDB: undo logs and purge]], [[08 - Replication#Replication slots]], [[05 - Replication Consistency and Recovery]]

### Transaction ID wraparound (Postgres refuses writes)

- **Signal:** XID age rising toward the limit.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Causes and fixes:** never disable autovacuum; kill long or abandoned transactions; loosen autovacuum throttling for high write rates; avoid long exclusive locks (`ALTER`, `VACUUM FULL`) that make autovacuum skip the table. Monitor XID age.
> - **Depth:** [[01 - Storage Engine and Disk IO#Transaction ID wraparound]]

### LSM tombstone pile-up (table used as a queue)

- **Signal:** read latency climbs; Cassandra fails queries past 100,000 tombstones.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Model write-once-read-many** | Always the design goal |
> | **TTL + TWCS instead of explicit deletes** | Expiring data |
> | **Use a real queue** | It *is* a queue |
> | **Tune compaction** | Deletes are unavoidable |
>
> - **Depth:** [[02 - Indexing#Reads and tombstones]], [[24 - Cassandra and DynamoDB#Tombstones and `gc_grace_seconds`]]

### Working set exceeds the cache in Mongo or Elasticsearch

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Mongo:** more RAM, better indexes, smaller documents (WiredTiger cache). **Elasticsearch:** keep fast-changing fields out of the search document (merge churn), and don't aggregate on `text` fields (fielddata eats heap; use `keyword` with doc values).
> - **Depth:** [[23 - MongoDB#Joins, Aggregation and the Storage Engine]], [[22 - Elasticsearch#Updates, Segments and Durability]], [[22 - Elasticsearch#Querying]]

---

## Connections

### A new database connection per request

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** an app-side pool (Hikari, pgxpool), small N (5–20) sized with Little's law (in-flight = QPS × latency). Each Postgres connection is a process, so connections are scarce.
> - **Depth:** [[06 - Connections and Network IO#Why a Connection Is Expensive]], [[06 - Connections and Network IO#App pool (Hikari, SQLAlchemy, pgxpool)]]

### Too many connections from many pods

- **Signal:** 200 pods × pool 50 = 10,000 backends; `too many connections` or swapping. Serverless functions do the same thing faster.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Shrink per-instance pools** | More queueing in the app | First move |
> | **PgBouncer in transaction mode** | Breaks session features (`SET`, temp tables, some prepared statements) | Many services or instances |
> | **Session mode** | Pins one backend per warm client connection, so little multiplexing | Clients that need session state |
> | **Fewer, bigger pods** | Capacity planning | Over-provisioned app tier |
> | **Managed DB proxy** (RDS Proxy) | Cost | Serverless callers |
>
> - **Default:** "small pools per app, PgBouncer in transaction mode in front."
> - **Depth:** [[06 - Connections and Network IO#The melt formula]], [[06 - Connections and Network IO#External pooler (PgBouncer)]], [[19 - Deployment and Infrastructure#Capacity Planning]]

### Pool exhaustion: requests wait for a connection

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fixes:** a checkout timeout (fail fast), shorter transactions, and never holding a transaction across a network call. **Depth:** [[06 - Connections and Network IO#Connection Pooling]], [[06 - Connections and Network IO#Failure Modes]]

### Holding tens of thousands of mostly idle clients

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Model | Costs you | Pick when |
> |---|---|---|
> | **Event loop** (`epoll`/`kqueue`) | One slow handler stalls every client on the loop, so heavy work goes to worker threads | Gateways, WebSockets, poolers, Redis |
> | **Thread/process per connection** | Memory and context switches per client | Few clients doing heavy work (DB backends) |
>
> - **Watch out:** an event-driven proxy in front doesn't raise how many **active** queries Postgres can run; backends and cores still cap that.
> - **Depth:** [[06 - Connections and Network IO#I/O Models on the Server Side]], [[06 - Connections and Network IO#Idle is the key word]]

## Sources

- LeetCode Discuss, *Amazon SDE-2 interview experience* (Jun 2025). https://leetcode.com/discuss/post/6841317/amazon-sde-2-interview-experience-by-cla-9dxb/
- LeetCode Discuss, *PayPay SDE-2 interview experience Feb 2026* (Feb 2026). https://leetcode.com/discuss/post/7603671/paypay-sde-2-interview-experience-feb-20-uelh/
- LeetCode Discuss, *Dream11 SDE-2 2024 Interview Experience* (Sep 2024). https://leetcode.com/discuss/post/5841084/
- GeeksforGeeks, *Zepto Interview Experience for SDE-2 FTE* (Jul 2025). https://www.geeksforgeeks.org/interview-experiences/zepto-interview-experience-for-sde-2-fte/
- DesignGurus, *What to Expect in the Shopee System Design Interview* (Oct 2026). https://www.designgurus.io/answers/detail/what-to-expect-in-the-shopee-system-design-interview
- DesignGurus (Grokking SD II), *ID Generation Strategies* (Nov 2026). https://www.designgurus.io/course-play/grokking-system-design-interview-ii/doc/unique-id-generation-strategies
- Hello Interview, *Scaling Reads* (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/scaling-reads
- Hello Interview, *Scaling Writes* (Jul 2025). https://www.hellointerview.com/learn/system-design/patterns/scaling-writes
- PracHub, *Database Design Interview Questions (2026)* (May 2026). https://prachub.com/topic/system-design-interview/database-design
- PracHub, *API Pagination Interview Questions* (Oct 2026). https://prachub.com/resources/api-pagination-interview-questions-cursors-consistency-and-rate-limits
- PracHub, *Storage Engine Internals* (Jul 2026). https://prachub.com/concepts/storage-engine-internals
- GoLinuxCloud, *40+ MongoDB Interview Questions 2026* (Sep 2026). https://www.golinuxcloud.com/mongodb-interview-questions/

## Related Notes

- [[25 - Problem to Solution Map]]
- [[02 - Indexing]] · [[05 - Query Execution and Optimization]] · [[01 - Storage Engine and Disk IO]] · [[06 - Connections and Network IO]]
