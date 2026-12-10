---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Replication, Consistency and Recovery

> [!abstract] What this is
> Problems that come from **having more than one copy**: choosing consistency per path, stale reads from replicas, losing writes on failover, split brain, quorum tuning, conflicting writes, ordering events across machines, consensus, multi-region writes, and recovering from disasters and bad writes.

---

## Choosing Consistency

### Which consistency does each path need?

- **Signal:** "strong or eventual?"; or one model forced on everything.
- **Evidence:** strong · Atlassian P50 (LeetCode, Jun 2025); Atlassian P40 India (LeetCode, Aug 2025); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026)

> [!example]- Answer
> | Model | Costs you | Pick for |
> |---|---|---|
> | **Linearizable / strong** | Majority coordination; minority side stops | Money, stock, unique seats, locks, unique usernames, leader election |
> | **Sequential** | Global order but reads may lag | Config and coordination data (ZooKeeper) |
> | **Causal** | Track dependencies | Comment replies, chat threads |
> | **Session guarantees** (read-your-writes, monotonic reads) | Sticky routing or version tokens | User-facing CRUD on async replicas |
> | **Eventual** | Stale reads; name the lag | Feeds, counts, search indexes, analytics |
>
> - **Default:** choose **per path**: "the seat row is CP, the view counter is AP."
> - **Depth:** [[17 - Consistency Time and Consensus#The Consistency Ladder]], [[02 - Fundamentals#Consistency Words]]

### Network partition: refuse or serve stale?

- **Evidence:** strong · Kotak Mahindra Bank HLD round (LeetCode, 2026); Google SWE onsite (PracHub, Mar 2026); System Design Handbook, *CAP Theorem Interview Questions* (Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **CP**: refuse on the minority side | Availability | "Rather reject than double-book" |
> | **AP**: keep answering | Stale or conflicting answers | Feeds, counters |
> | **PACELC, healthy network**: wait for coordination vs read nearest copy | Latency vs staleness | Per query (Cassandra `QUORUM`, DynamoDB strong reads, primary vs replica) |
>
> - **Default:** when asked for a CP and an AP example, give both **in the same product**: seat booking is CP (refuse rather than double-book), the event listing is AP (serve a slightly stale list).
> - **Depth:** [[17 - Consistency Time and Consensus#CAP, Stated Correctly]], [[17 - Consistency Time and Consensus#PACELC: the part that matters every day]], [[02 - Fundamentals#CAP and PACELC]]

---

## Replica Reads

### User saves, refreshes, and sees old data (read-your-writes)

- **Evidence:** strong · PracHub, *Design a scalable URL shortener* (Mar 2026); 1mg EM round (LeetCode, ~2023); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Sticky to primary briefly** | Session flag routes this user to the primary for a few seconds after a write | Primary load | Simple default |
> | **Read-after-write from primary** for known flows | Profile, settings always read the primary | Per-flow routing | A few known flows |
> | **Causal token** | Client carries the write's WAL position/timestamp; read only from a caught-up replica | Complexity | Heavy read offload |
> | **Mongo causally consistent session** + `w:majority` + majority reads | Secondary waits until caught up | Latency | MongoDB |
> | **Accept lag** | Nothing | Staleness | Other people's data |
>
> - **Default:** "After UPDATE I GET the old value" means the read hit a lagging replica. Read from the primary for a short window after a write; accept staleness only for *other* users' data.
> - **Replica 30 seconds behind:** a fixed few-second sticky window is now too short. Use the causal token (or route this user to the primary until the replica passes the write's position), and pull the lagging replica out of the read endpoint.
> - **Depth:** [[08 - Replication#Read-Your-Writes]], [[17 - Consistency Time and Consensus#The four session guarantees]], [[23 - MongoDB#Write and read tuning]]

### Replica lag reaches seconds under load

- **Evidence:** strong · 1mg EM round (LeetCode, ~2023); Google SWE onsite (PracHub, Mar 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> - **Fixes:** monitor lag; route read-your-writes paths to the primary; throttle backfills on lag; drop lagging replicas from the read endpoint. A **sync** replica doesn't guarantee fresh reads either (`synchronous_commit = on` waits for flush, not apply; only `remote_apply` does).
> - **Depth:** [[08 - Replication#Async (the default you draw)]], [[08 - Replication#Sync]], [[08 - Replication#Failure Modes]]

### Routing reads to replicas and writes to the primary

- **Evidence:** strong · DB-concepts round, *My Job Switch Journey* (LeetCode, Nov 2026); 1mg EM round (LeetCode, ~2023); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> - **Write endpoint:** a name that follows the primary (DNS updated on failover, HAProxy + Patroni health check, `target_session_attrs=read-write`). **Read endpoint:** round-robin / least-connections across replicas with health and lag checks. Routing is **per connection**, so read-your-writes stays the app's job.
> - **Depth:** [[08 - Replication#Failover and Data Loss]], [[MD-19 - Baseline Scaling Path#Read routing|MD-19]], [[03 - Networking and APIs]]

### Values go backwards between refreshes / writes land out of order

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Problem | Fix |
> |---|---|
> | **Monotonic reads** violated | Pin the session to one replica |
> | **Monotonic writes** violated | Route a session's writes through one leader, or sequence them |
> | **Reply visible before its comment** | Causal consistency: attach the version you read to the write |
>
> - **Depth:** [[17 - Consistency Time and Consensus#The four session guarantees]]

### How is a read replica built, and how is replication different from sharding?

- **Signal:** "how are read replicas created?" in a DB-concepts or resume round.
- **Evidence:** medium · DB-concepts round, *My Job Switch Journey* (LeetCode, Nov 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Base backup + log streaming** (Postgres base backup + WAL, MySQL snapshot + binlog position) | Copy the primary's data as of one log position, then stream the WAL/binlog from that position | Load on the primary and network during the initial copy | Default way to build a replica |
> | **Disk snapshot + catch-up** | Restore a volume snapshot, then replay the log from the snapshot's position | Provider-tied | Large databases on cloud volumes |
> | **Replication** | Every replica holds the **same** data | Scales reads and failover, not writes | Reads or availability are the problem |
> | **Sharding** | Each node holds a **different** slice of the keys | Cross-shard joins and transactions are gone | Writes or disk don't fit one primary |
>
> - **Default:** "Snapshot the primary, then stream its log from that snapshot's position. Replicas copy the same data for reads and failover; shards split the data for writes."
> - **Then say sync vs async:** writes go to the primary and stream to replicas; async is faster but lags and can lose recent writes on failover.
> - **Depth:** [[08 - Replication#Why It Exists]], [[08 - Replication#Topologies]], [[08 - Replication#Sync vs Async]], [[MD-19 - Baseline Scaling Path#Step 4 — Read replicas|MD-19]]

---

## Failover

### Async failover loses the last committed writes

- **Signal:** "we cannot lose the last payment"; RPO ≈ replication lag.
- **Evidence:** strong · "The primary DB dies" follow-up in six design rounds (LeetCode, 2026); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Sync replica** (one, for durability) | Commit waits for the replica; writes block if it dies | Zero-loss data |
> | **Two sync candidates / quorum commit** | More hardware | Durability *and* availability |
> | **Degrade to async when the sync replica dies** | Brief loss window | Availability over durability |
> | **Accept RPO ≈ lag** | Some loss | Most data |
> | **Mongo `w:"majority"`** | Higher write latency | Writes must survive failover (`w:1` can be rolled back) |
> | **Kafka `acks=all` + `min.insync.replicas=2` + RF 3** | `NotEnoughReplicas` when two brokers are down | Anything that matters |
> | **Redis `WAIT` / `min-replicas-to-write`** | Narrows the window, isn't consensus | Redis only; keep truth in a DB |
>
> - **Watch out:** Kafka `acks=all` alone can still lose data. It waits for the replicas **currently in the ISR**, and with `min.insync.replicas=1` the ISR can shrink to just the leader, so `acks=all` silently behaves like `acks=1`.
> - **Depth:** [[08 - Replication#Failover and Data Loss]], [[08 - Replication#Sync]], [[23 - MongoDB#Write and read tuning]], [[03 - Replication Durability and Consistency#`min.insync.replicas`]], [[08 - Interview Questions#Relationship between `acks=all` and `min.insync.replicas`. Can you still lose data with `acks=all`?]], [[21 - Redis#Replication]]

### Who promotes the new primary?

- **Evidence:** strong · "The primary DB dies" follow-up in six design rounds (LeetCode, 2026); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> - **Postgres:** nothing built in. Patroni + etcd (leader key with TTL), or the managed service's control plane. **Mongo:** Raft-like elections inside the replica set (odd voters; prefer data-bearing members over arbiters). **Kafka:** the controller (KRaft quorum) promotes an ISR member. **Redis:** Sentinel (3+ on separate machines, quorum).
> - **Depth:** [[08 - Replication#Failover and Data Loss]], [[23 - MongoDB#Elections]], [[01 - Core Architecture and Cluster Consensus#Leader dies, and how many of each]], [[21 - Redis#Replication]]

### Split brain: two primaries accept writes

- **Signal:** the old primary comes back after a partition or GC pause and keeps writing.
- **Evidence:** medium · Google SWE onsite (PracHub, Mar 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | How it works | Pick when |
> |---|---|---|
> | **Majority-only elections** (Raft terms, Patroni via etcd) | Only the side with a majority can elect | Always |
> | **Fencing tokens / epochs** checked by storage | Storage rejects writes from an older term | A stale leader may still act |
> | **STONITH** | Power off or isolate the old node before promoting | Storage can't check tokens |
> | **Refuse writes when isolated** (Redis `min-replicas-to-write`, Kafka unclean election off) | Old primary stops on its own | Bound the damage |
>
> - **Depth:** [[17 - Consistency Time and Consensus#Split-Brain and Fencing]], [[17 - Consistency Time and Consensus#Fencing tokens and epochs]], [[08 - Replication#Failover and Data Loss]]

### The old primary comes back after failover

- **Signal:** "what happens when the old leader returns?"; a node that was primary before a crash or partition rejoins with writes the new primary never saw.
- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Fence by term / epoch** | The new leader has a higher term; storage and peers reject writes stamped with the old one | Every write path must carry and check the term | Always |
> | **Rewind and rejoin** (`pg_rewind`) | Rewind the old primary's diverged WAL to the fork point, then follow the new primary | Its unreplicated writes are discarded | Postgres, small divergence |
> | **Reseed from a snapshot** | Discard its data and rebuild it from a fresh base backup | Time and network for a full copy | Rewind fails or the divergence is unknown |
> | **Mongo rollback** | The rejoining node undoes writes that never reached a majority and saves them to rollback files | Someone must inspect the files | MongoDB; `w:"majority"` writes are never rolled back |
>
> - **Default:** fence it, rewind or reseed it, rejoin it as a follower, and make client retries idempotent so writes re-sent after failover don't apply twice.
> - **Depth:** [[17 - Consistency Time and Consensus#Fencing tokens and epochs]], [[23 - MongoDB#Rollback]], [[08 - Replication#Failover and Data Loss]]

### A replica falls too far behind to catch up

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Store | Problem | Fix |
> |---|---|---|
> | **Postgres** | Primary recycled WAL the replica needs | Replication slot (but monitor it; cap with `max_slot_wal_keep_size`) |
> | **Postgres** | Stale slot fills the primary's disk | Alert on slot lag; drop slots for dead consumers |
> | **Mongo** | Secondary is outside the oplog window | Size the oplog for the longest outage; alert on window and lag |
> | **Kafka** | Follower dropped out of the ISR | Alert on ISR shrink; fix that broker |
>
> - **Depth:** [[08 - Replication#Replication slots]], [[23 - MongoDB#The oplog]], [[03 - Replication Durability and Consistency#Replica Sets and In-Sync Replicas (ISR)]]

### Kafka: every in-sync replica is dead

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **`unclean.leader.election.enable=false`** | Partition stays offline | Orders, payments |
> | **`true`** | Stale replica leads; recent writes silently lost | Metrics/logs where gaps beat outages |
>
> - **Depth:** [[03 - Replication Durability and Consistency#Unclean Leader Election]]

---

## Leaderless Replication and Conflicts

### Quorum tuning in a leaderless store

- **Evidence:** strong · PracHub, *Design a replicated key-value store with quorums* (Mar 2026); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026); Google SWE onsite (PracHub, Mar 2026)

> [!example]- Answer
> | Setting | Behaviour | Pick when |
> |---|---|---|
> | **N=3, W=2, R=2** (R + W > N) | Reads overlap the latest write; tolerates one node down | Default |
> | **W=3, R=1** | Writes fail if any node is down | Read-heavy |
> | **W=1, R=3** | Reads fail if any node is down | Write-heavy ingestion |
> | **W=1, R=1** | Stale reads are normal | Freshness doesn't matter |
> | **Cassandra `LOCAL_QUORUM`** | Quorum within the local DC | Multi-region without cross-region latency |
>
> - **Watch out:** quorums aren't linearizable: sloppy quorums, LWW on concurrent writes, clock skew and partial failures can all return old values. For "definitely latest", use a leader-based or consensus store.
> - **Depth:** [[10 - Distributed Building Blocks#Quorum]], [[17 - Consistency Time and Consensus#Why R + W > N is not linearizable on its own]], [[24 - Cassandra and DynamoDB#Consistency levels]]

### Two replicas or regions write the same key concurrently

- **Evidence:** strong · PracHub, *Design a scalable URL shortener* (Mar 2026); shopping-cart design round (Medium, Dec 2024); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Avoid it: single writer per key** | One region or leader owns each key | Cross-region write latency | Default; money and inventory |
> | **Last-write-wins** | Newest timestamp wins | Silently drops a real write; skew picks the winner | Losing an update is acceptable |
> | **Compare-and-set / version checks** | Reject stale writes | Retries | Needs a leader (Dynamo conditions, Cassandra LWT for rare cases) |
> | **Keep siblings, app merges** | Version vectors detect concurrency; app merges on read and writes back | Merge code; deleted items resurrect unless deletes are recorded | Carts, documents (Riak, CouchDB) |
> | **CRDTs** | G-counter, PN-counter, OR-set merge automatically | Only mergeable shapes; can't enforce "never below zero" | Counters, sets, presence, collaborative state |
>
> - **Depth:** [[08 - Replication#Multi-Leader]], [[10 - Distributed Building Blocks#Vector clocks and conflicts]], [[10 - Distributed Building Blocks#CRDTs]], [[17 - Consistency Time and Consensus#Resolving conflicts when two regions write the same key]]

### Replicas drift apart

- **Evidence:** medium · Google SWE onsite (PracHub, Mar 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Mechanism | Fixes | Limits |
> |---|---|---|
> | **Hinted handoff** | Writes during short outages | Hints kept a few hours; sloppy quorum breaks R + W > N until handed off |
> | **Read repair** | Rows that get read | Cold rows never repaired |
> | **Anti-entropy repair** (Merkle trees) | Everything else | Scheduled, heavy; must run within `gc_grace_seconds` or deleted data comes back |
>
> - **Depth:** [[10 - Distributed Building Blocks#Dynamo-Style Repair]], [[24 - Cassandra and DynamoDB#Repair]], [[24 - Cassandra and DynamoDB#Tombstones and `gc_grace_seconds`]]

---

## Time and Agreement

### Exactly one leader / one owner must exist

- **Evidence:** strong · Google SWE onsite (PracHub, Mar 2026); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Rent consensus**: etcd, ZooKeeper, KRaft | Operate or depend on a cluster | Leader election, small critical metadata |
> | **Consensus-backed database** (CockroachDB, Spanner) | Write latency | Linearizable SQL |
> | **Lease + fencing** | Renewal logic | Workers, schedulers |
>
> - **Rule:** keep only small metadata in consensus ("who leads shard 7"), never hot-path data.
> - **Depth:** [[17 - Consistency Time and Consensus#Where you meet consensus in practice]], [[17 - Consistency Time and Consensus#Raft, at concept level]], [[10 - Distributed Building Blocks#Leader election]]

### Ordering events across machines

- **Evidence:** medium · Uber SDE-2 (LeetCode, Mar 2025); Google SWE onsite (PracHub, Mar 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Version numbers per entity** | Need one writer per entity | Interview default |
> | **Wall clock (NTP)** | Skew, backward jumps | Logs, TTLs, "roughly" |
> | **Lamport clock** | Total order, can't detect concurrency | One agreed order, don't care who wins |
> | **Vector clock** | Grows with writers | Must detect conflicts (Dynamo, Riak) |
> | **Hybrid logical clock** | Relies on bounded skew | Time-based MVCC (CockroachDB, Yugabyte) |
> | **TrueTime + commit-wait** | Special hardware, wait per commit | Spanner-style external consistency |
>
> - **Depth:** [[17 - Consistency Time and Consensus#Why physical clocks lie]], [[17 - Consistency Time and Consensus#Logical and hybrid clocks]], [[17 - Consistency Time and Consensus#TrueTime and commit-wait, at intuition level]]

### Detecting dead nodes (slow and dead look the same)

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Fixed heartbeat timeout** | Short = false failovers, long = slow detection | Simple, stable networks |
> | **Phi accrual** | More complex | Variable latency; different actions need different confidence |
> | **SWIM-style gossip** | Eventual views | Large clusters |
> | **Fencing on writes** | Storage must check | Because any detector can be wrong |
>
> - **Depth:** [[10 - Distributed Building Blocks#Failure detection]]

### Sizing a consensus cluster

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Size | Tolerates | Pick when |
> |---|---|---|
> | **3** | 1 failure | Default |
> | **5** | 2 failures | Survive planned + unplanned outages |
> | **Even numbers** | Same as one fewer; 2–2 split has no majority | Never |
>
> - **Also:** spread members across AZs; a lost majority stalls everything that depends on it.
> - **Depth:** [[17 - Consistency Time and Consensus#Why 2f + 1 nodes tolerate f failures]]

### Every node must know cluster membership

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Option:** gossip: each node swaps state with a few random peers per round, reaching everyone in ~O(log N) rounds, with briefly inconsistent views (Cassandra, Consul).
> - **Depth:** [[10 - Distributed Building Blocks#Gossip protocols]]

---

## Multi-Region and Disaster Recovery

### Writes from several regions

- **Evidence:** strong · PracHub, *Design a scalable URL shortener* (Mar 2026); shopping-cart design round (Medium, Dec 2024); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Active-passive** (one write region, async replicas elsewhere) | Far users pay write latency; failover loses unreplicated writes | Default, including most payment systems |
> | **Active-active with a home region per key** | Routing must know each key's home | Users mostly touch their own data |
> | **Active-active, any region writes any key** | Conflicts guaranteed | Availability beats a single answer; data is mergeable |
> | **Multi-region consensus** (Spanner, CockroachDB) | Majority-of-regions RTT per write | Global linearizable data |
> | **DynamoDB global tables / Cassandra multi-DC + `LOCAL_QUORUM`** | LWW across regions by default | Low-latency multi-region writes on those stores |
>
> - **Depth:** [[17 - Consistency Time and Consensus#Multi-Region Data]], [[11 - Services and Observability#Multi-Region in Brief]], [[24 - Cassandra and DynamoDB#Other features worth naming]], [[MD-21 - Multi-Region Replication and Disaster Recovery#Step 5 — Geo-partitioned writes (home region per record)|MD-21]]

### A whole region goes down

- **Evidence:** medium · PracHub, *Design a scalable URL shortener* (Mar 2026); PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Strategy | What runs in region B | RPO / RTO | Cost | Pick when |
> |---|---|---|---|---|
> | **Backup and restore** | Only backups | Hours / hours–day | Lowest | Internal, non-critical |
> | **Pilot light** | Live DB replica; compute off | Minutes / tens of minutes–hours | Low | Important, can tolerate downtime |
> | **Warm standby** | Small full copy, scaled up on failover | Seconds–minutes / minutes | Medium | Customer-facing, tight RTO |
> | **Active-active** | Full capacity serving | Near zero / near zero | Highest (2× + conflicts) | Payments, core flows |
>
> - **Routing:** DNS/GSLB failover (short TTLs) or anycast. **Depth:** [[08 - Reliability#DR strategies]], [[08 - Reliability#Regional failover]], [[MD-21 - Multi-Region Replication and Disaster Recovery#Failover runbook (active-passive)|MD-21]]

### Defining how much loss and downtime is acceptable

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> - **RPO** = how much recent data you can lose; **RTO** = how long you can be down. Continuous WAL archiving cuts RPO; more frequent base backups and warm standbys cut RTO.
> - **Depth:** [[08 - Reliability#RPO and RTO]], [[12 - Schema Changes and Backups#Point-in-time recovery]]

### A bad `DELETE` or migration replicated everywhere in milliseconds

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Point-in-time recovery** (base backup + archived WAL replayed to just before the mistake) | Storage; restore time | Default for important OLTP |
> | **Delayed replica** | Extra replica | An extra safety margin |
> | **Backups in another account/region** | Cost | Always |
>
> - **Rule:** replicas are not backups. When asked "replicas exist, why backups?", answer: a bad `DELETE` replicates everywhere, PITR takes you back to before it, and restore drills prove the backup works.
> - **Depth:** [[12 - Schema Changes and Backups#Point-in-time recovery]], [[08 - Reliability#Disaster Recovery]], [[08 - Replication#What Replication Is Not]]

### Backups that silently don't work

- **Evidence:** medium · PracHub, *Database Replication Interview Questions* (Aug 2026)

> [!example]- Answer
> - **Fixes:** alert on WAL-archiving failures; scheduled, timed **restore drills** into a separate environment (that time is your real RTO); game days for regional failover.
> - **Depth:** [[12 - Schema Changes and Backups#Restore drills]], [[08 - Reliability#Backup types]], [[08 - Reliability#Chaos Engineering]]

### Choosing a backup kind

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Kind | Costs you | Pick when |
> |---|---|---|
> | **Logical** (`pg_dump`) | Slow restore, no PITR | Small DBs, version migrations, one table |
> | **Physical base backup + WAL** | Same major version; whole cluster | The main production backup |
> | **Disk snapshots** | Crash-consistent; provider-tied | Fast recovery path alongside physical |
>
> - **Depth:** [[12 - Schema Changes and Backups#Backups]], [[08 - Reliability#Backup types]]

## Sources

- LeetCode Discuss, *got asked 'design a system' 6 times this year, the SAME follow-up* (2026). https://leetcode.com/discuss/post/8430827/
- LeetCode Discuss, *My Job Switch Journey* (Nov 2026). https://leetcode.com/discuss/post/8617905/
- LeetCode Discuss, *Kotak Mahindra bank Interview experience* (2026). https://leetcode.com/discuss/post/7655645
- LeetCode Discuss, *Atlassian Interview Experience P50 Senior Engineer Offer* (Jun 2025). https://leetcode.com/discuss/post/6817408/
- LeetCode Discuss, *Atlassian P40 India [Offer]* (Aug 2025). https://leetcode.com/discuss/post/7070747/
- LeetCode Discuss, *Uber SDE-2 March 2025 [Offer]* (Mar 2025). https://leetcode.com/discuss/post/6958450/
- LeetCode Discuss, *1mg Engineering Manager, total waste of time* (~2023). https://leetcode.com/discuss/post/2962733/
- Medium (halilural5), *Top 5 key lessons from a system design interview on shopping cart* (Dec 2024). https://halilural5.medium.com/top-5-key-lessons-from-a-system-design-interview-on-shopping-cart-challenges-15c9df5b92c3
- PracHub, *Database Replication Interview Questions: Leaders, Quorums, Lag, and Failover* (Aug 2026). https://prachub.com/resources/database-replication-interview-questions-leaders-quorums-lag-and-failover
- PracHub, *Design a Strongly Consistent, Fault-Tolerant Database for Fleet Validation Data* (Oct 2026). https://prachub.com/interview-questions/design-a-strongly-consistent-fault-tolerant-database-for-fleet-validation-data
- PracHub, *Diagnose distributed database inconsistency* (Google SWE onsite, Mar 2026). https://prachub.com/interview-questions/diagnose-distributed-database-inconsistency
- PracHub, *Design a replicated key-value store with quorums* (Mar 2026). https://prachub.com/interview-questions/design-a-replicated-key-value-store-with-quorums
- PracHub, *Design a scalable URL shortener with expiration and security* (Mar 2026). https://prachub.com/interview-questions/design-a-scalable-url-shortener-with-expiration-and-security
- System Design Handbook, *CAP Theorem Interview Questions (2026)* (Nov 2026). https://www.systemdesignhandbook.com/blog/cap-theorem-interview-questions/

## Related Notes

- [[25 - Problem to Solution Map]]
- [[08 - Replication]] · [[17 - Consistency Time and Consensus]] · [[10 - Distributed Building Blocks]] · [[08 - Reliability]] · [[12 - Schema Changes and Backups]]
