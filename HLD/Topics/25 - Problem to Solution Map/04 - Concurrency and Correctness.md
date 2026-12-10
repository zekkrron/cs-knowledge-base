---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Concurrency and Correctness

> [!abstract] What this is
> Problems where **two things happen at once and the result is wrong**: lost updates, double booking, holds while a human pays, deadlocks, write skew and phantoms, picking an isolation level, locks and leases across machines, claiming jobs, and duplicates from retries. Hot rows (a throughput problem caused by contention) are in [[03 - Scaling Reads Writes and Data]]; transactions spanning services are in [[06 - Async Messaging and Workflows]].

---

## The Ladder

### "Two requests can act on the same thing at once": which tool?

- **Evidence:** strong · Flipkart SDE-2 (takeUforward, ~Oct 2026); Nielsen MTS-2 (LeetCode, Oct 2025); Hello Interview, *Dealing with Contention* (Jun 2026)

> [!example]- Answer
> - **Rule:** use the **cheapest tool that makes the database decide**, and climb only when it can't express the rule.
>
> | Rung | Tool | Costs you | Pick when |
> |---|---|---|---|
> | 1 | **Unique constraint** (`INSERT … ON CONFLICT`) | Needs a natural unique key | One-per-thing rules (one booking per seat, one account per email) |
> | 2 | **Atomic conditional `UPDATE … WHERE`** | Only for expressible updates | Counters, stock, claiming a row |
> | 3 | **Optimistic `version` column** (CAS) | Retries under contention | Profiles, carts, issues; conflicts are rare |
> | 4 | **Pessimistic `SELECT … FOR UPDATE`** | Blocking; deadlock risk; milliseconds only | Short transaction that must read, branch, then write |
> | 5 | **State machine + expiry column** (`held_until`) | A sweeper / expiry logic | The "lock" must span time or a human |
> | 6 | **Redis `SET NX EX` + fencing token** | No safety without fencing | Only when the critical section isn't inside one DB |
>
> - **Correctness lives in the database**, not in an `if` in application code.
> - **Optimistic or pessimistic?** Optimistic `version` when conflicts are rare; `FOR UPDATE` when they are frequent, because most optimistic attempts would fail and retry. A Redis lock is the wrong answer when correctness must survive a Redis failover; guard the row in the database instead.
> - **Depth:** [[14 - Coordination and Concurrency#The Decision Tree]], [[14 - Coordination and Concurrency#Optimistic vs Pessimistic]], [[16 - Estimation and Decision Cheat Sheet#Concurrency control ladder]]

---

## Lost Updates and Races

### Lost update: read, modify in the app, write back

- **Signal:** two tabs both read `qty = 5` and both write `4`; stock drifts.
- **Evidence:** strong · Flipkart SDE-2 (takeUforward, ~Oct 2026); Swiggy SDE-2 (LeetCode, Jun 2026); Hello Interview, *Dealing with Contention* (Jun 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Atomic SQL** | `UPDATE … SET qty = qty - 1 WHERE qty > 0` | Simple arithmetic only | Default for counters and stock |
> | **Optimistic version** | `WHERE id = ? AND version = 3`, bump to 4; 0 rows → 409 or retry | Retries | Richer entities, low contention |
> | **`SELECT … FOR UPDATE`** | Exclusive row lock from read to commit | Writers queue; deadlock risk | Must read, decide, then write, under high contention |
> | **Redis `WATCH`/Lua, ES `if_seq_no`, Dynamo condition** | The store's own compare-and-set | Retries | Same problem in those stores |
>
> - **Default:** atomic SQL if the change is arithmetic; optimistic version otherwise. If you use `FOR UPDATE`, keep the transaction tiny and never hold it across a payment call.
> - **Depth:** [[03 - Concurrency Control#Lost Update]], [[14 - Coordination and Concurrency#Optimistic vs Pessimistic]]

### Check-then-act race: two users click the last seat

- **Signal:** `SELECT status` then `UPDATE` in the app lets both see "available".
- **Evidence:** strong · Flipkart SDE-2 (takeUforward, ~Oct 2026); Swiggy SDE-2 (LeetCode, Jun 2026); Hello Interview, *Design Ticketmaster* (Feb 2026)

> [!example]- Answer
> | Option | How it works | Pick when |
> |---|---|---|
> | **Condition inside one `UPDATE … WHERE`** | Check and claim are one step; a blocked writer re-checks the `WHERE` after the first commits and updates 0 rows | Any claim |
> | **Unique constraint** | Second insert fails | A natural unique key exists |
> | **Pessimistic lock** | Lock, then decide | Complex decisions under contention |
>
> - **Depth:** [[08 - Reliability#Distributed Lock (pointer)]], [[14 - Coordination and Concurrency#Database Concurrency]]

### Reserve something while a human pays (seat, ticket, inventory hold)

- **Signal:** checkout takes 30 seconds to 10 minutes; someone proposes a 10-minute Redis lock or an open transaction.
- **Evidence:** strong · Flipkart SDE-2 (takeUforward, ~Oct 2026); inventory-hold report (LeetCode, Jun 2025); Hello Interview, *Design Ticketmaster* (Feb 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Row state + expiry** | `UPDATE seats SET status='held', held_by=?, hold_until=now()+10m WHERE seat_id=? AND (available OR expired)`; 1 row = you got it | Final "book" must re-check holder and expiry; refund if lapsed | Default |
> | **Sweeper** | Background job releases expired holds | A job to run | When expired holds must visibly free up |
> | ~~Redis lock for 10 minutes~~ | | TTL is a guess, lost on failover, invisible | Don't |
> | ~~`FOR UPDATE` held during payment~~ | | Blocks everyone, ties up a connection | Don't |
>
> - **Key idea:** the row lock lasts milliseconds; the 10-minute hold is **data** on the row, not a lock.
> - **Default:** "free → held (with `hold_until`) → sold, as a compare-and-set in the database."
> - **Depth:** [[08 - Reliability#Distributed Lock (pointer)]], [[14 - Coordination and Concurrency#The Decision Tree]], [[HLD/Problems/06 - Seat Booking#5. V0 — Simplest Design That Works|06 - Seat Booking]], [[MD-04 - High-Contention Reservation and TTL Lease Sweeper#Step 1 — Expiry: sweeper plus lazy expiry|MD-04]]

### Two threads in a machine-coding solution claim the last slot (thread safety)

- **Evidence:** strong · Flipkart SDE-2 (takeUforward, ~Oct 2026); PhonePe (LeetCode, Oct 2025); Zepto SDE-3 (LeetCode, ~Oct 2024)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **One `synchronized` method or a global lock** | Every call runs one at a time | Serialises everything, even unrelated keys | Tiny scope, or the first correct version |
> | **Per-key atomic ops** | `ConcurrentHashMap.compute`, `AtomicReference.compareAndSet`; the loser retries or tries the next slot | The update must fit one key; CAS retries under contention | Default |
> | **Per-entity locks** | One lock per slot, vehicle or account | Lock ordering when two entities are touched, or you deadlock | Multi-step updates on one entity |
>
> - **Default:** per-key CAS or `compute`. Then say how the same invariant moves to a database conditional update (`UPDATE … WHERE status = 'free'`) once several app servers share the state.
> - **Asked in:** machine-coding review rounds ("is this thread-safe? where would you add locks?") as often as in HLD.
> - **Depth:** [[LLD/Problems/01 - Parking Lot#E2 — "There are several entry and exit gates working at the same time."|Parking Lot E2]], [[LLD/Problems/02 - Rate Limiter#Concurrency, across all extensions|Rate Limiter concurrency]], [[14 - Coordination and Concurrency#Optimistic vs Pessimistic]]

### Holding a DB lock or transaction across a third-party call

- **Evidence:** medium · Flipkart SDE-2 (takeUforward, ~Oct 2026)

> [!example]- Answer
> - **Fix:** commit, make the call, then update in a new transaction (with idempotency on the call). Never hold row locks or a transaction open across network calls or user think-time.
> - **Depth:** [[03 - Concurrency Control#Lost Update]], [[16 - Estimation and Decision Cheat Sheet#Concurrency control ladder]]

---

## Deadlocks

### Two transactions each hold what the other needs

- **Signal:** `deadlock detected`; T1 locks seat 1 then 2, T2 locks 2 then 1.
- **Evidence:** medium · Hello Interview, *Dealing with Contention* (Jun 2026); Zepto SDE-3 (LeetCode, ~Oct 2024)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Lock in sorted id order** | Discipline in every code path | Always; makes cycles impossible |
> | **Tiny transactions** | More orchestration | Always |
> | **`lock_timeout`** | Fails instead of waiting | Backstop, not a substitute |
> | **Retry the whole transaction on deadlock error** | Wasted work | Always alongside the above |
> | **Conservative 2PL** (all locks up front) | Impractical; you rarely know rows in advance | Textbook only |
>
> - **Depth:** [[03 - Concurrency Control#Deadlock]], [[03 - Concurrency Control#2PL variations]]

### What are intention locks?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Lock | Taken when | Conflicts with |
> |---|---|---|
> | **IS** (intention shared) | On the table, before taking shared row locks | A table-level X lock |
> | **IX** (intention exclusive) | On the table, before taking exclusive row locks | Table-level S and X locks |
>
> - **Default answer:** table-level "I will lock some rows" markers, so a `LOCK TABLE` can see a conflict at once instead of scanning every row lock. IS and IX don't conflict with each other.
> - **Depth:** [[03 - Concurrency Control#Lock modes]], [[03 - Concurrency Control#Granularity]]

---

## Isolation Anomalies

### Picking an isolation level

- **Evidence:** strong · PayPay SDE-2 (LeetCode, Feb 2026); Dream11 SDE-2 (LeetCode, Apr 2024); DesignGurus, *What to Expect in the Shopee System Design Interview* (~Oct 2026)

> [!example]- Answer
> | Level | Still allows | Pick when |
> |---|---|---|
> | **Read Committed** (Postgres default) | Non-repeatable reads, phantoms, write skew | Most CRUD |
> | **Repeatable Read** | Write skew (and range-invariant phantoms) | Reports that must not see a row change mid-transaction |
> | **Serializable** | Nothing; aborts instead | Money invariants, set rules |
>
> Which level prevents which anomaly (the "name the anomalies" form of the question):
>
> | Anomaly | What happens | Prevented at |
> |---|---|---|
> | **Dirty read** | You read another transaction's uncommitted write | Read Committed |
> | **Non-repeatable read** | The same row read twice gives two values | Repeatable Read |
> | **Phantom** | The same range query returns a new row | Serializable (Postgres / InnoDB RR stop it only for plain re-reads) |
> | **Write skew** | Two transactions read a set, each updates a different row, the rule breaks | True Serializable, or lock the invariant |
>
> - **Rules:** raise isolation **per transaction**, not globally ("Serializable everywhere" means an abort storm); wrap Serializable transactions in a retry loop on `40001`; strict 2PL / Read Committed is what prevents dirty reads and cascading rollbacks.
> - **Depth:** [[04 - Isolation and Anomalies#The Four Levels]], [[04 - Isolation and Anomalies#The Anomalies]], [[04 - Isolation and Anomalies#What You Pick on the Board]], [[03 - Concurrency Control#2PL variations]]

### Range invariant broken by phantom inserts ("no overlapping bookings")

- **Signal:** two transactions check a range, both see nothing, both insert.
- **Evidence:** medium · Flipkart SDE-2 machine coding (LeetCode, Jul 2025); PracHub, *MySQL Gap Lock Interview Questions* (~Oct 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Serializable** | Range invariants in Postgres |
> | **Exclusion constraint** (GiST) | Overlap rules on ranges in Postgres |
> | **Locking reads** (InnoDB next-key/gap locks via `FOR UPDATE`) | InnoDB |
> | **Roster/parent row lock** | You can't lock rows that don't exist yet |
>
> - **Watch out:** Repeatable Read stops phantoms for *repeated plain reads* in Postgres and InnoDB, not for range invariants (and InnoDB mixes snapshot and current reads).
> - **Depth:** [[04 - Isolation and Anomalies#Repeatable Read and phantom reads]], [[04 - Isolation and Anomalies#Phantom]]

### Write skew: a rule across rows breaks ("at least one doctor on call")

- **Signal:** each transaction reads a set, updates a *different* row; both commit; the invariant breaks. Allowed under snapshot isolation / Repeatable Read.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Serializable** (Postgres SSI) for that transaction | Detects the dangerous pattern, aborts one with `40001` | Retries, tracking overhead | The rule is hard to express as one row and you can retry |
> | **`SELECT … FOR UPDATE` on the rows the rule reads** | Blocks the second transaction | Every enforcing path must use it | You want blocking, not aborts |
> | **Lock one "roster" / parent row** | Acts as a mutex for the rule | Serialises that rule | The rule spans many rows or involves inserts |
> | **Constraint** (`CHECK`, unique, exclusion) | Database enforces it | Rarely expressible for set rules | When it fits |
>
> - **Depth:** [[04 - Isolation and Anomalies#Write Skew]], [[04 - Isolation and Anomalies#What kills it]]

---

## Locks Across Machines

### A critical section spans machines and no DB row can guard it

- **Signal:** cron on several boxes, one indexer per shard, a cache refill.
- **Evidence:** medium · Swiggy SDE-2 (LeetCode, Jun 2026); Hello Interview, *Redis* (Jun 2026); PracHub, *Explain Redis design, persistence, and scaling* (~Mar 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Redis lock** | `SET key token NX EX 30`; release with a Lua compare-and-delete | No safety without fencing; can vanish on failover | Cron, stampede refill, best-effort exclusion |
> | **ZooKeeper / etcd / Consul** | Ephemeral node or lease + watch | Run a consensus cluster | The lock *is* the product (primary election) |
> | **Postgres advisory lock** | `pg_advisory_lock` | Invisible state | Rare; prefer a visible row |
> | ~~Redlock~~ | | Controversial | Name-drop only, never for money |
>
> - **Depth:** [[14 - Coordination and Concurrency#Distributed Lock: The Recipe]], [[21 - Redis#Distributed lock]]

### A lock holder pauses past its TTL and two holders write

- **Signal:** GC pause or long work; the lock expired; the old holder wakes up and writes.
- **Evidence:** medium · Hello Interview, *Redis* (Jun 2026); PracHub, *Explain Redis design, persistence, and scaling* (~Mar 2026)

> [!example]- Answer
> | Option | How it works | Pick when |
> |---|---|---|
> | **Fencing token** | Each grant carries an increasing number; the storage rejects lower numbers | Money, anything correctness-critical |
> | **Lease with heartbeat renewal** | Stop writing if you can't renew | Long-held roles |
> | **Shorter work** | Finish well inside the TTL | When possible |
>
> - **Depth:** [[14 - Coordination and Concurrency#Fencing tokens]], [[17 - Consistency Time and Consensus#Why physical clocks lie]]

### Other lock bugs

- **Evidence:** medium · Hello Interview, *Redis* (Jun 2026)

> [!example]- Answer
> | Bug | Fix |
> |---|---|
> | **Holder dies, lock stranded forever** | Always set a TTL; for inventory use `hold_until` + sweeper |
> | **Blind `DEL` removes someone else's lock** | Random token value + compare-and-delete in Lua |
> | **Clocks disagree on expiry** | Use Redis server-side TTL, never app clocks |
> | **Lock key evicted under memory pressure** | `volatile-*` eviction with TTLs only on cache keys, or a separate Redis for coordination |
> | **Two independent Redis nodes both grant** | Don't build the lock service from independent nodes; put truth in the DB with fencing |
>
> - **Depth:** [[14 - Coordination and Concurrency#What they will poke]], [[21 - Redis#Distributed lock]], [[21 - Redis#Memory and Eviction]]

### Lock or lease?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Lock** (acquire, work, release) | One-off critical section: one cron run, one cache refill |
> | **Lease** (renewed by heartbeat, lost if not renewed) | Ongoing ownership: leader, shard owner, partition leader |
>
> - **Depth:** [[14 - Coordination and Concurrency#Lease vs Lock]]

### At most N workers may use a resource

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Option:** a **semaphore** (capped counter or token list in Redis). A lock is the N = 1 case; a rate limit caps per *time*, not concurrency.
> - **Depth:** [[14 - Coordination and Concurrency#Semaphore]]

---

## Claiming Work

### Wait hours before acting ("remind in 6 hours")

- **Evidence:** medium · Dream11 SDE-2 (LeetCode, Apr 2024)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Durable timer row + poller with `SKIP LOCKED`** | Default |
> | **Redis sorted set** (score = due time) | Redis already in use, loss tolerable |
> | **Workflow engine timer** (Temporal, Step Functions) | It's part of a saga |
> | ~~`sleep` in a pod or consumer~~ | Never |
>
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Part 3 — Trigger → Answer]], [[MD-10 - Partitioned Time-Bucket Job Scheduler and Leased Worker Pool#Step 3 — Hot tier for precise timing|MD-10]], [[21 - Redis#Data Types and What They're Actually For]]

### Many workers polling one jobs table grab the same job

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** `SELECT … FOR UPDATE SKIP LOCKED LIMIT 1`: each worker skips rows another has locked. Pair with a lease (`claimed_until`) so a dead worker's job returns to `pending` and someone else claims it.
> - **Lease expiry:** if the lease runs out while the first worker is still busy, a second worker can start the same job. So the job's writes carry a fencing token (`WHERE fence = :mine`) and the stale worker's writes are rejected.
> - **Depth:** [[14 - Coordination and Concurrency#Database Concurrency]], [[MD-10 - Partitioned Time-Bucket Job Scheduler and Leased Worker Pool#Step 1 — Leases and heartbeats|MD-10 leases]], [[MD-10 - Partitioned Time-Bucket Job Scheduler and Leased Worker Pool#Step 2 — Fencing|MD-10 fencing]]

### Only one instance should run a scheduled job

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Cloud scheduler hitting one endpoint** | Platform-dependent | Available; cheapest |
> | **Jobs table + `SKIP LOCKED`** | DB-backed | Many jobs |
> | **Redis lock + token** | No fencing | Single job, Redis already present |
> | **Lease in etcd/ZooKeeper + fencing** | Run the cluster | Already running one |
>
> - **Depth:** [[14 - Coordination and Concurrency#Leader Election for Cron and Schedulers]]

---

## Duplicates and Idempotency

### User double-clicks Pay / a retried POST charges twice

- **Evidence:** medium · DesignGurus, *What to Expect in the Razorpay System Design Interview* (~Sep 2026); PhonePe SDE-2 HLD (LeetCode, ~2026)

> [!example]- Answer
> - **Fix:** an **`Idempotency-Key`** on every mutating API: the client generates one per logical operation; the server stores key → response under a unique constraint and returns the stored result on a repeat.
> - **Depth:** [[08 - Reliability#Idempotency]], [[03 - Networking and APIs#HTTP Methods, Status Codes, Idempotency]], [[MD-05 - Immutable Double-Entry Ledger and Reconciliation Loop#Step 2 — Idempotency and two-phase transfers|MD-05]]

### A consumer applies a side effect twice (at-least-once delivery)

- **Evidence:** medium · DesignGurus, *What to Expect in the Razorpay System Design Interview* (~Sep 2026); Hello Interview, *Redis* (Jun 2026)

> [!example]- Answer
> | Option | How it works | Pick when |
> |---|---|---|
> | **Dedupe on `event_id`** | `INSERT … ON CONFLICT DO NOTHING` | Any event with a stable id |
> | **Inbox table** | Insert `event_id` in the **same transaction** as the side effect | Consumers with DB side effects |
> | **Upsert by natural key** | A repeat sets the same value | The effect is "set", not "add" |
> | **State check** | Already `PAID`? no-op | Webhooks, state machines |
>
> - **Depth:** [[07 - Async Messaging#Idempotency]], [[14 - Coordination and Concurrency#Inbox (Pair with Outbox)]]

### The service instance dies mid-write

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Where it died | What is left | Fix |
> |---|---|---|
> | **Inside one DB transaction** | Nothing; the database rolls back uncommitted work | Keep the whole change in one transaction |
> | **After commit, before replying** | The write is done, the client sees a timeout and retries | `Idempotency-Key`, so the retry returns the first result |
> | **Between the DB write and publishing an event** | Row saved, event lost | Transactional outbox in the same transaction |
> | **Midway through a multi-step flow** (several services, a third-party call) | Some steps done, a row stuck in `PENDING` | Persisted state machine; a sweeper or reconciler resumes or compensates; every step idempotent |
> | **While holding a claimed job or lock** | Job stuck as claimed | Lease with expiry so another worker reclaims it; fencing so the old one can't write later |
>
> - **Default:** every write is either one transaction or an idempotent step of a persisted state machine, so a retry or a sweeper can finish it.
> - **Depth:** [[04 - Isolation and Anomalies#ACID]], [[08 - Reliability#Idempotency]], [[07 - Async Messaging#Transactional Outbox]], [[10 - Distributed Building Blocks#Making sagas safe in practice]], [[MD-10 - Partitioned Time-Bucket Job Scheduler and Leased Worker Pool#Step 1 — Leases and heartbeats|MD-10]]

Exactly-once across systems is in [[06 - Async Messaging and Workflows]]; webhook dedupe and signatures are in [[09 - APIs Networking and Realtime]].

## Sources

- takeUforward, *Flipkart SDE-2 Interview Experience (September 2026) | Selected* (~Oct 2026). https://takeuforward.org/community/interview-experiences/flipkart-sde-2-interview-experience-september-2026-selected
- LeetCode Discuss, *Swiggy SDE 2* (Jun 2026). https://leetcode.com/discuss/post/8314817/swiggy-sde-2-by-anonymous_user-izkb/
- LeetCode Discuss, *Rejected* (inventory hold, post 6850486) (Jun 2025). https://leetcode.com/discuss/post/6850486/
- LeetCode Discuss, *PayPay SDE-2 interview experience Feb 2026* (Feb 2026). https://leetcode.com/discuss/post/7603671/paypay-sde-2-interview-experience-feb-20-uelh/
- LeetCode Discuss, *SDE-2 Dream11 Mumbai, Not Selected* (Apr 2024). https://leetcode.com/discuss/post/5088540/sde-2-dream11-mumbai-not-selected-by-ano-jyyw/
- LeetCode Discuss, *Zepto SDE-3 Reject* (~Oct 2024). https://leetcode.com/discuss/post/5933728/zepto-sde-3-reject-by-anonymous_user-pb5y/
- LeetCode Discuss, *Nielsen Interview Experience (MTS-2), Oct 2025* (Oct 2025). https://leetcode.com/discuss/post/7291991/
- LeetCode Discuss, *Cleared my PhonePe HLD round* (~2026). https://leetcode.com/discuss/post/8359466/
- LeetCode Discuss, *PhonePe Interview Experience* (Oct 2025). https://leetcode.com/discuss/post/6910974/
- LeetCode Discuss, *Flipkart SDE-2 interview experience* (machine coding) (Jul 2025). https://leetcode.com/discuss/post/7560534/flipkart-sde-2-interview-experience-by-a-tzl5/
- DesignGurus, *What to Expect in the Razorpay System Design Interview* (~Sep 2026). https://www.designgurus.io/answers/detail/what-to-expect-in-the-razorpay-system-design-interview
- DesignGurus, *What to Expect in the Shopee System Design Interview* (~Oct 2026). https://www.designgurus.io/answers/detail/what-to-expect-in-the-shopee-system-design-interview
- Hello Interview, *Dealing with Contention* (Jun 2026). https://www.hellointerview.com/learn/system-design/patterns/dealing-with-contention
- Hello Interview, *Redis* deep dive (Jun 2026). https://www.hellointerview.com/learn/system-design/deep-dives/redis
- Hello Interview, *Design Ticketmaster* (Feb 2026). https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster
- PracHub, *MySQL Gap Lock Interview Questions* (~Oct 2026). https://prachub.com/resources/mysql-gap-lock-interview-questions-next-key-locks-range-queries-and-insert-blocking
- PracHub, *Explain Redis design, persistence, and scaling* (~Mar 2026). https://prachub.com/interview-questions/explain-redis-design-persistence-and-scaling

## Related Notes

- [[25 - Problem to Solution Map]]
- [[03 - Concurrency Control]] · [[04 - Isolation and Anomalies]] · [[14 - Coordination and Concurrency]] · [[08 - Reliability]]
