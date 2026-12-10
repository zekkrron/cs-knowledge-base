---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Async Messaging and Workflows

> [!abstract] What this is
> Problems about **work that happens later or elsewhere**: whether to add a queue and which one, publishing events without losing writes, duplicates and exactly-once, ordering, consumers that can't keep up, failing messages, Kafka durability and operations, schema evolution, and business transactions that span services.

---

## Whether and Which

### Slow work sits on the user's request path

- **Signal:** the HTTP response waits on email, image resizing, fan-out or calls to other teams' services.
- **Evidence:** medium · microservice HLD scenario round (Medium, Feb 2025); Hashnode, *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups* (Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Enqueue it; return first** | Eventual; more moving parts | The user doesn't need the result to continue |
> | **Keep it synchronous with a timeout; queue only the side effects** | Slower request | The user is waiting for the answer (charging the card at checkout) |
> | **202 Accepted + job id, then poll or webhook** | Client handles async completion | Work takes > ~500 ms or "30 seconds" |
>
> - **Watch out:** "add a queue for scale" at 200 QPS is wrong. Say "this is for decoupling, not throughput".
> - **Depth:** [[07 - Async Messaging#Why It Exists]], [[16 - Estimation and Decision Cheat Sheet#Queue — yes or no]]

### Queue, log or pub/sub?

- **Evidence:** medium · PracHub, *Kafka vs RabbitMQ: Architectural Differences* (Oct 2026); Hashnode, *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups* (Nov 2026)

> [!example]- Answer
> | Model | How it works | Costs you | Pick for |
> |---|---|---|---|
> | **Queue** | One competing worker takes each message; deleted on ack | Replay is awkward | Jobs, emails, "do this once" |
> | **Log / stream** | Kept for a retention period; each consumer group tracks its own offset | Disk, retention, lag ops | Events, audit, many readers, reprocessing |
> | **Pub/sub** | A copy to every subscriber | Replay only if log-backed | One event, many independent reactions |
>
> - **Depth:** [[07 - Async Messaging#Queue vs Log vs Pub/Sub]], [[07 - Event-Driven Architecture and System Trade-offs#Pub-Sub vs Event Streaming]]

### Kafka, RabbitMQ or SQS?

- **Evidence:** strong · WheelsEye project deep dive (LeetCode, 2025); Payrails Senior SE, Berlin (LeetCode, ~2024); EA SDE-2 (GeeksforGeeks, Jul 2025)

> [!example]- Answer
> | Option | Strengths | Costs you | Pick when |
> |---|---|---|---|
> | **Kafka** | Replay, many consumer groups, per-key order at scale, CDC, Streams | High ops (less with MSK/Confluent); parallelism capped by partitions | Several systems need the event, you might reprocess, high volume |
> | **RabbitMQ** | Smart broker: per-message ack/NACK, routing, priority, delayed retry | No replay; moderate throughput | Routed work queues, retrying *this* message |
> | **SQS** | Zero ops, visibility timeout, DLQ | No replay; 14-day max retention; FIFO TPS cap | AWS job queue without history |
> | **Redis Streams** | Small, already there | One node, must trim | Small durable queue on existing Redis |
>
> - **Default:** frame it as **smart broker vs smart consumer**: "Kafka is a log with many groups reading one history; Rabbit is a task queue that tracks each message. I pick by the shape of the problem."
> - **Watch out:** Kafka as a job queue (needs NACK, priority, delays; `sleep` in a consumer blocks the partition) → use Rabbit/SQS or a scheduler.
> - **Delayed job for 10 minutes:** not Kafka's job, because Kafka has no native delay. Use a scheduler (with Kafka only as dispatch if you want a log), SQS delay (up to 15 min), or a Rabbit TTL queue with a DLX. Groww built its own delayed-message layer on top of Kafka for this reason (Groww Engineering, Jan 2026).
> - **Depth:** [[RabbitMQ and SQS#Kafka vs RabbitMQ vs SQS]], [[07 - Event-Driven Architecture and System Trade-offs#Smart Broker vs Smart Consumer]], [[08 - Interview Questions#When would you choose RabbitMQ or SQS over Kafka, and vice versa?]] (full trait table), [[MD-10 - Partitioned Time-Bucket Job Scheduler and Leased Worker Pool#Step 3 — Hot tier for precise timing|MD-10]]

### How do Kafka partitions and consumer groups work, and what happens when a consumer dies?

- **Signal:** "explain topics, partitions and consumer groups"; "one consumer group vs two groups?"; "a consumer goes down, then what?"
- **Evidence:** medium · Target India (LeetCode, 2025)

> [!example]- Answer
> | Question | Answer | Watch out |
> |---|---|---|
> | **Ordering** | Only within one partition, never across the topic | Global order means one partition and no scale |
> | **One group** | Partitions are split across its consumers; each partition has one owner | Parallelism = `min(partitions, consumers)`; extra consumers idle |
> | **Two groups** | Each group gets every message and keeps its own offsets | One copy of the bytes on the broker |
> | **A consumer dies** | The group rebalances, its partitions move to the survivors, and they resume from the last committed offset | Work done after the last commit runs again, so consumers must be idempotent |
>
> - **Default:** "Order is per partition. One group splits the work; two groups each see everything. A dead consumer's partitions move and replay from the last commit."
> - **Depth:** [[05 - Consumer Mechanics and Scalability#Consumer Groups and Offsets]], [[05 - Consumer Mechanics and Scalability#Partition vs consumer balancing]], [[07 - Async Messaging#Kafka in One Section]], [[08 - Interview Questions#If I keep increasing partitions, will throughput always increase?]]

### A new consumer needs last month's events

- **Evidence:** medium · PracHub, *Kafka vs RabbitMQ: Architectural Differences* (Oct 2026); Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Kafka with retention; reset the offset** (to 0 or a timestamp) | Replay matters |
> | **Keep your own copy** | Stuck on a queue that deletes on ack |
>
> - **Retention vs compaction (and tombstones):** retention keeps history by time or size; compaction keeps only the latest value per key, and a delete is a tombstone (`value = null`). Full entry in [[01 - Choosing Stores and Modelling Data#Keep every event vs keep only the latest state per key (Kafka)]].
> - **Depth:** [[07 - Event-Driven Architecture and System Trade-offs#Pub-Sub vs Event Streaming]], [[08 - Interview Questions#What is log compaction, and how is it different from retention?]]

### One event must reach many downstreams (fan-out)

- **Evidence:** medium · InterviewBee, *Swiggy Software Engineer Interview Questions* (undated); PracHub, *Kafka vs RabbitMQ: Architectural Differences* (Oct 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Topic + one consumer group per downstream** | Retention ops | Default |
> | **SNS → one SQS queue per subscriber** | AWS only | On AWS; each subscriber gets its own retry and DLQ |
> | **RabbitMQ fanout exchange** | No replay | Broadcast on Rabbit |
> | ~~One worker calls every downstream~~ | Tight coupling; one slow channel blocks the rest | Rarely |
>
> - **Depth:** [[07 - Async Messaging#Fanout]], [[RabbitMQ and SQS#Exchange types]]

### Routing messages by attributes (billing vs shipping, EU vs US)

- **Evidence:** medium · PracHub, *Kafka vs RabbitMQ: Architectural Differences* (Oct 2026)

> [!example]- Answer
> - **RabbitMQ exchanges:** direct (one key per job type), topic (`*`/`#` patterns over several attributes), fanout (broadcast), headers (rare). On Kafka, use separate topics or filter in consumers.
> - **Depth:** [[RabbitMQ and SQS#Exchange types]]

---

## Publishing Reliably

### Write the database and publish an event atomically (dual write)

- **Signal:** the order is saved but the event is lost, or an event goes out for a rolled-back transaction.
- **Evidence:** strong · Kotak Mahindra Bank SDE-2 (LeetCode, Nov 2026); Phenom Senior SWE (Glassdoor, Jul 2026); CDC answer accepted in a design round (LeetCode, Apr 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Transactional outbox + poller** | Business row and outbox row in one transaction; a relay reads with `FOR UPDATE SKIP LOCKED`, publishes, marks sent | Extra queries; relay can publish twice | Default without Kafka Connect |
> | **Outbox + Debezium CDC** | Relay tails the WAL for the outbox table | Kafka Connect to run; outbox needs a cleanup job | Connect already runs |
> | **CDC on the business tables** | Publish every row change | Events mirror table shape | Feeding search, cache, warehouse |
> | ~~Kafka transactions~~ | | Can't include Postgres | Not for this |
>
> - **Default:** "write the DB first, publish via an outbox; consumers are idempotent."
> - **The guarantee to state:** if the row committed, the event **will** be published. Consistency is eventual, and there is no 2PC with the broker.
> - **Depth:** [[07 - Async Messaging#Transactional Outbox]], [[06 - Ecosystem Resilience and Design Patterns#The Outbox Pattern]], [[06 - Ecosystem Resilience and Design Patterns#What you say about consistency]], [[08 - Interview Questions#How would you handle a database write followed by a message publication so both succeed or both fail?]]

### Producer retries create duplicates or reorder records

- **Evidence:** medium · CDC answer accepted in a design round (LeetCode, Apr 2026); Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> | Problem | Fix |
> |---|---|
> | **Same batch appended twice after a timeout** | `enable.idempotence=true` (PID + per-partition sequence) |
> | **Retries reorder a partition** | Keep idempotence on; don't force `max.in.flight` above 5 or disable idempotence with in-flight > 1 |
> | **Zombie producer after restart** | Stable `transactional.id`; `initTransactions()` fences the old epoch |
>
> - **Why reordering happens:** with idempotence off and `max.in.flight` > 1, a retried batch can land after a later batch that succeeded first, so records in that partition swap places.
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#Idempotent producers]], [[04 - Producer Mechanics and Delivery Guarantees#Transactions and the transactional coordinator]], [[08 - Interview Questions#Extra Questions]]

### High produce throughput without saturating the network

- **Evidence:** medium · Uber SDE-2 (LeetCode, Mar 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Batching** (`batch.size`, `linger.ms` 5–20 ms) | Latency | Pipelines |
> | **Compression** (LZ4, Zstd, Snappy) | CPU | Network- or disk-bound |
> | **`linger.ms=0`** | Many tiny requests | Low-volume, latency-sensitive |
>
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#Batching and Compression]]

### Money or a critical write lives only on a fire-and-forget topic

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** the system of record is the database (or outbox in the same transaction); topics carry only the follow-on work, consumed idempotently.
> - **Depth:** [[07 - Event-Driven Architecture and System Trade-offs#What Does Not Go on a Fire-and-Forget Topic]]

### Producer is faster than the brokers

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Built in:** `send()` blocks up to `max.block.ms` when `buffer.memory` fills, pushing pressure into the producing service. **Multi-tenant clusters:** broker quotas delay an over-quota client's responses instead of rejecting.
> - **Depth:** [[07 - Async Messaging#Backpressure]]

---

## Duplicates and Exactly-Once

### "Process each event exactly once"

- **Evidence:** strong · Backend SDE-1, "send each notification exactly once" (LeetCode, 2025); PhonePe/Razorpay fintech rounds (LeetCode, Jul 2026); Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> | Option | Covers | Pick when |
> |---|---|---|
> | **At-least-once + idempotent consumer** ("effectively once") | Everything, if every consumer dedupes | Production default; say this |
> | **Outbox + idempotent producer + idempotent consumer** | DB → Kafka → external system | End-to-end flows |
> | **Kafka EOS** (idempotence + transactions + `read_committed`) | Kafka-to-Kafka only | Streams-style read-process-write |
> | **SQS FIFO dedup id** | 5-minute window | On SQS when order and dedupe matter |
>
> - **Watch out:** EOS stops at Kafka's edge: an email or card charge outside Kafka still needs its own idempotency.
> - **Red flag:** "Exactly-once, Kafka has a flag." It isn't true end to end. The idempotent producer stops retry duplicates and transactions make multi-partition writes atomic, but **your** handler must still dedupe (upsert on `event_id`).
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#Exactly-Once, End to End]], [[04 - Producer Mechanics and Delivery Guarantees#What EOS covers and what it doesn't]], [[07 - Async Messaging#Delivery Semantics]], [[08 - Interview Questions#Explain how Exactly-Once Semantics (EOS) works. Is it truly exactly once?]]

### Duplicate processing after a crash before ack/commit

- **Signal:** "a worker processes the same Kafka message twice"; "the consumer crashes halfway through."
- **Evidence:** medium · Target India (LeetCode, 2025); Hashnode, *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups* (Nov 2026)

> [!example]- Answer
> - **Fixes:** dedupe on `event_id` (`ON CONFLICT DO NOTHING`), an **inbox table** written in the side effect's transaction, upsert by natural key, or a client `Idempotency-Key` on payment intents. Also see [[04 - Concurrency and Correctness]].
> - **Depth:** [[07 - Async Messaging#Idempotency]], [[06 - Ecosystem Resilience and Design Patterns#The other side: inbox]]

### Messages lost because the offset was committed before the work

- **Evidence:** medium · Hashnode, *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups* (Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Manual commit after success** | Duplicates on crash, so pair with idempotency | Default |
> | **Auto-commit** | Can lose work | Loss is acceptable (sampled metrics) |
>
> - **Why auto-commit loses work:** it commits on a timer, which can fire **before** the handler finishes; a crash then skips that record.
> - **Depth:** [[05 - Consumer Mechanics and Scalability#Offsets and commits]], [[08 - Interview Questions#Extra Questions]]

### SQS processes a message twice because the job outlives the visibility timeout

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Timeout > worst-case processing time** | Always |
> | **`ChangeMessageVisibility` heartbeat** | Unpredictable durations |
> | **Idempotent consumer** | Always |
>
> - **Depth:** [[RabbitMQ and SQS#Visibility timeout]]

---

## Ordering

### Events for one entity must stay in order

- **Evidence:** medium · Uber SDE-2 (LeetCode, Mar 2025); InterviewBee, *Swiggy Software Engineer Interview Questions* (undated); Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Kafka partition key** = entity id | Hot-key risk; no cross-key order | Default |
> | **SQS FIFO message group id** | FIFO throughput cap; a hot group is one lane | On SQS |
> | **RabbitMQ single consumer per queue** | No parallelism; requeues break order | One worker suffices |
>
> - **"Global order"**: only with one partition (no scale); push back to per-entity order.
> - **No order needed:** sticky/no-key partitioner for maximum throughput.
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#Order vs scale]], [[08 - Interview Questions#How do you get strict ordering without one-partition suicide?]], [[RabbitMQ and SQS#Message groups in FIFO]]

### Hot partition

- **Evidence:** medium · Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> - **Fixes:** higher-cardinality key; isolate the whale on its own topic; accept one key = one lane; split the key (loses that key's order). More partitions or consumers don't fix it. Same family as hot shards in [[03 - Scaling Reads Writes and Data]].
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#Hot partitions (key skew)]], [[05 - Consumer Mechanics and Scalability#Hot partitions (the consumer view)]]

### Adding partitions later breaks per-key order

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Why:** the key's partition changes while its history stays on the old one; partitions can be added but never removed. **Fix:** size partitions with headroom at creation, choosing counts that divide likely consumer counts (12, 24, 48).
> - **Depth:** [[04 - Producer Mechanics and Delivery Guarantees#How many partitions?]], [[08 - Interview Questions#How do you get strict ordering without one-partition suicide?]], [[07 - Async Messaging#Kafka in One Section]]

---

## Keeping Up

### Consumer lag keeps growing

- **Signal:** "consumption lags production"; "queue lag has been growing for 40 minutes."
- **Evidence:** strong · Zomato SDE-2 (LeetCode, Nov 2025); Trantor backend round (Glassdoor, Aug 2026); 15-minute backpressure deep dive (LeetCode, Feb 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Alert on lag and its growth; autoscale on lag** (KEDA) | Capped at the partition count | Always |
> | **More partitions + more consumers** | One-way door; key mapping changes | Partitions are the limit |
> | **Make the handler faster** (batch inserts, better queries, more CPU) | Effort | Locked at partitions = consumers |
> | **Bigger fetches** (`fetch.min.bytes`, `fetch.max.wait.ms`) | Slightly higher latency per batch | Network-bound or chatty consumer |
> | **Consumer-side fan-out** (thread pool or secondary queue) | Loses per-key order and safe commits unless keyed to threads and committing only finished offsets | Partitions can't grow |
> | **Backpressure upstream** | Producers slow or see 429/503 | The downstream is the ceiling |
>
> - **Lag** is how far the group is behind the head: high watermark minus committed offset, per partition.
> - **Find the bottleneck first:** handler CPU, network chatter, "fake death" (`max.poll.interval.ms` exceeded, so the group keeps rebalancing), or an ordering constraint. Then turn the matching knob.
> - **Lag growing for 40 minutes:** check whether production rose or consumption fell (a slow downstream, a poison record being retried, a rebalance loop), and compare the oldest unread message's age with retention so nothing is deleted before it's read.
> - **Watch out:** extra pods beyond the partition count sit idle.
> - **Depth:** [[07 - Async Messaging#Backpressure]], [[05 - Consumer Mechanics and Scalability#Lag]], [[05 - Consumer Mechanics and Scalability#Fetch wait knobs]], [[08 - Interview Questions#Consumer is constantly lagging. How do you tune?]]

### Scaled-up consumers overwhelm their own downstream

- **Evidence:** medium · 15-minute backpressure deep dive (LeetCode, Feb 2026)

> [!example]- Answer
> - **Fixes:** cap the worker pool; rate-limit calls to the downstream; on rising latency or 429/503, `pause()` the partitions and `resume()` later so lag grows on the broker instead of errors downstream.
> - **Depth:** [[07 - Async Messaging#Backpressure]]

### The queue grows without bound

- **Evidence:** medium · Target India, "what if topic storage is full?" (LeetCode, 2025)

> [!example]- Answer
> - **Fixes:** reject or slow producers when full (429/503); scale workers (the real fix); with pull-based consumers the backlog is just lag on the broker, bounded by retention. A queue only buys time. SQS: alert on message age before retention deletes it.
> - **Depth:** [[07 - Async Messaging#Backpressure]], [[RabbitMQ and SQS#Limits worth naming]]

### Push broker floods a slow consumer

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Prefetch 1** (`basic.qos`) | Slow, uneven jobs |
> | **Prefetch tens–low hundreds** | Fast, uniform handlers |
> | ~~Unlimited prefetch~~ | Never |
>
> - **Depth:** [[RabbitMQ and SQS#Acks and prefetch]]

### Healthy consumer kicked out (poll interval exceeded) or one record takes minutes

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Process faster / smaller `max.poll.records`** | More polls | Batches too big |
> | **Raise `max.poll.interval.ms`** | Slower failure detection | Work slightly too slow |
> | **Hand off to a DB work list** (idempotent insert, workers use `SKIP LOCKED`) | Order lost | Independent long jobs (transcodes, reports) |
> | **Pause the partition while a worker runs, keep polling** | State in the consumer | Order matters, jobs occasional |
>
> - **Depth:** [[05 - Consumer Mechanics and Scalability#Consumer Liveness and Long Work]], [[05 - Consumer Mechanics and Scalability#Long work outside the poll loop]]

### Rebalances stall the whole group

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Cooperative sticky assignor** (revoke only what moves) | Default for new consumers |
> | **Static membership** (`group.instance.id`) | Rolling deploys of stateful consumers / Streams |
>
> - **Why eager hurts:** eager rebalancing revokes every partition and stops the whole group while it reassigns from scratch; cooperative sticky keeps current assignments and hands off only the partitions that must move, so the rest keep polling.
> - **Depth:** [[05 - Consumer Mechanics and Scalability#Rebalance Protocols]], [[05 - Consumer Mechanics and Scalability#Static Group Membership]], [[08 - Interview Questions#How does Cooperative Sticky Rebalancing fix Eager's latency spikes?]]

### Idle SQS consumers burn money

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** long polling (`WaitTimeSeconds` up to 20). **Depth:** [[RabbitMQ and SQS#Long polling]]

---

## Failing Messages

### Transient errors and retry storms

- **Evidence:** medium · Trantor backend round (Glassdoor, Aug 2026); Hashnode, *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups* (Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Exponential backoff + jitter, capped retries** | Slower recovery per message | Always |
> | **Retry topic with backoff** | Another topic; order relative to the main topic changes | Kafka, so the main partition keeps moving |
> | **RabbitMQ delayed retry** (TTL queue whose DLX points back at the work queue) | Rabbit only | Delayed retries on Rabbit |
>
> - **Depth:** [[06 - Ecosystem Resilience and Design Patterns#Error Handling: DLQ and Retry Topics]], [[RabbitMQ and SQS#Dead-letter exchanges]], [[07 - Async Messaging#Retry, Delay, DLQ]]

### Poison message blocks progress or crashes every consumer in turn

- **Evidence:** medium · Trantor backend round, "what is a DLQ, how do you reprocess?" (Glassdoor, Aug 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Don't retry 4xx / validation errors; send straight to the DLQ** | Permanent errors |
> | **Kafka DLQ**: produce to `topic.dlq`, commit the bad offset, continue | Always on Kafka |
> | **SQS redrive** (`maxReceiveCount`; FIFO DLQ must be FIFO) | On SQS |
> | **RabbitMQ reject without requeue → DLX**; quorum-queue delivery limit | On Rabbit |
> | **Alert on the DLQ; never drop silently** | Always |
>
> - **Why it loops on Kafka:** the offset never advances past the failing record, so after each rebalance the next owner of the partition crashes on the same record.
> - **Depth:** [[07 - Async Messaging#Retry, Delay, DLQ]], [[06 - Ecosystem Resilience and Design Patterns#Error Handling: DLQ and Retry Topics]], [[08 - Interview Questions#A consumer deserializes, crashes. Group rebalances. Next consumer crashes on the same record. How do you stop the loop?]], [[RabbitMQ and SQS#Dead-letter queue via redrive policy]]

### Finding events or notifications that were silently missed

- **Signal:** "a bug dropped notifications; the logs on 500 servers only show successes. Find every miss at scale."
- **Evidence:** medium · Atlassian P50 (LeetCode, Jun 2025)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Batch diff** (Spark / MapReduce) | Join the source of truth (for example completed documents) against the delivery log by entity id; output ids with no delivery | A batch job over large logs | One-off cleanup after a bug |
> | **Periodic reconciler** | A scheduled job compares source-of-truth state with delivery state for a recent window | Runs forever; must be idempotent | Ongoing safety net |
> | **Status columns on an outbox** | Each outbox row records `PENDING` / `SENT`; a sweeper re-sends stuck rows | One extra write per message | You already publish through an outbox |
>
> - **Default:** re-send idempotently from the source of truth, then run a scheduled reconciler so the next miss is caught. Logs that record only successes can't show misses, so diff against the source of truth.
> - **Depth:** [[MD-06 - Distributed Saga and Compensating State Machine#Step 4 — Reconciliation|MD-06]], [[MD-05 - Immutable Double-Entry Ledger and Reconciliation Loop#Step 4 — Reconciliation loop|MD-05]]

### A schema change breaks consumers

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Schema Registry with compatibility checks** | Always; it's the contract |
> | **Backward compatibility** (upgrade consumers first) | Default; consumers replay old history |
> | **Forward / full / transitive** | Producers change often / many teams / long retention |
> | **Additive rule**: optional fields with defaults; never reuse a name or number or change a type | Always |
>
> - **Format:** Avro (Kafka-heavy JVM, CDC), Protobuf (polyglot, gRPC), JSON Schema (readability).
> - **Depth:** [[06 - Ecosystem Resilience and Design Patterns#Schema Registry and Schema Evolution]], [[06 - Ecosystem Resilience and Design Patterns#Compatibility modes]]

---

## Kafka Durability and Operations

### Acknowledged writes lost on broker failure

- **Evidence:** medium · Hello Interview, *Kafka Deep Dive* (Feb 2026)

> [!example]- Answer
> | Setting | Costs you | Pick when |
> |---|---|---|
> | **RF 3, `min.insync.replicas=2`, `acks=all`** | `NotEnoughReplicas` with two brokers down | Anything that matters |
> | **`acks=1`** | Lost if the leader dies before followers copy | Low latency, some loss OK |
> | **`acks=0`** | Can lose anything | Droppable metrics |
>
> - **Trap:** `acks=all` with `min.insync.replicas=1` quietly behaves like `acks=1`.
> - **Depth:** [[03 - Replication Durability and Consistency#`min.insync.replicas`]], [[03 - Replication Durability and Consistency#The combination to say]], [[08 - Interview Questions#Relationship between `acks=all` and `min.insync.replicas`. Can you still lose data with `acks=all`?]]

### Moving data between Kafka and databases or search

- **Evidence:** medium · CDC answer accepted in a design round (LeetCode, Apr 2026); WheelsEye project deep dive (LeetCode, 2025)

> [!example]- Answer
> - **Option:** Kafka Connect source/sink connectors (Debezium for CDC). At-least-once, so sinks must be idempotent; monitor connector offsets. Use Kafka Streams only when the product *is* the pipeline; a plain consumer group handles "send an email on order".
> - **Depth:** [[06 - Ecosystem Resilience and Design Patterns#Kafka Connect and Debezium]], [[06 - Ecosystem Resilience and Design Patterns#Kafka Streams]]

### Controller or quorum trouble; clients hit the wrong broker

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Quorum:** 3 or 5 KRaft voters across AZs; combined mode for small clusters, dedicated controllers for large. **Routing:** a load balancer is only for bootstrap discovery; clients follow metadata and advertised listeners.
> - **Depth:** [[01 - Core Architecture and Cluster Consensus#Controller quorum]], [[01 - Core Architecture and Cluster Consensus#Client connection]]

### Broker throughput collapses or GC pauses grow

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** small JVM heap, leave RAM to the OS page cache sized for recent segments. Cross-AZ cost or hot leaders: fetch from follower (`client.rack`).
> - **Why Kafka is normally not GC-bound:** in-flight data sits in the OS page cache, not the JVM heap; writes are sequential; consumer reads use zero-copy `sendfile` from page cache to socket. A large `-Xmx` that starves the page cache breaks this.
> - **Depth:** [[02 - Low-Level Storage and Performance IO#OS Page Cache]], [[02 - Low-Level Storage and Performance IO#Zero-Copy (`sendfile`)]], [[08 - Interview Questions#Kafka is Java / Scala. How is it not GC-bound?]], [[01 - Core Architecture and Cluster Consensus#Read path]]

---

## Workflows Across Services

### One business action spans several services' databases

- **Signal:** reserve stock + charge card + create order, each in its own service; "transactions across two microservices?"
- **Evidence:** medium · microservice HLD scenario round (Medium, Feb 2025); PracHub, *Design a Strongly Consistent, Fault-Tolerant Database* (Oct 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **2PC** | Coordinator: prepare (participants lock and vote), then commit/abort | Blocks with locks held if the coordinator dies; every participant must support prepare | Inside one database system or tightly coupled resources only |
> | **Orchestrated saga** | Orchestrator sends commands step by step, runs compensations in reverse on failure | Central component; compensations to design | Many steps, branching, timeouts, money (Temporal, Step Functions) |
> | **Choreographed saga** | Services react to each other's events | Flow written down nowhere; hard to trace; cycles | 2–3 steps, loosely coupled teams |
> | **Design it away** | Put the rows one transaction touches in one service/shard | Boundary constraints | Whenever possible |
>
> - **Default:** "a saga with compensations and idempotency keys, not 2PC."
> - **Depth:** [[10 - Distributed Building Blocks#Cross-Service Transactions: 2PC vs Saga]], [[10 - Distributed Building Blocks#2PC in detail]], [[07 - Event-Driven Architecture and System Trade-offs#Choreography vs Orchestration]], [[MD-06 - Distributed Saga and Compensating State Machine#Orchestration vs choreography|MD-06]]

### The payment succeeds but your database write fails (or the inverse)

- **Signal:** the payment provider charged the card but the order row never committed, or the order says paid while the charge failed or timed out.
- **Evidence:** medium · PhonePe/Razorpay fintech rounds (LeetCode, Jul 2026); microservice HLD scenario round (Medium, Feb 2025)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Record intent first** | Insert the order as `PENDING` with an idempotency key **before** calling the provider | One extra write | Always |
> | **Idempotency key on the provider call** | A retry with the same key never charges twice | The provider must support keys (most do) | Always |
> | **Webhook + status update** | The provider's callback moves `PENDING` to `PAID` or `FAILED`; the handler is idempotent | A webhook endpoint to verify and secure | The provider sends webhooks |
> | **Reconciliation job** | Compare stuck `PENDING` rows with the provider's records; complete them or mark them failed | A scheduled job | Always, as the safety net |
> | **Compensate** | Refund when the order can't be completed after the charge | A refund flow the user sees | The order truly can't be fulfilled |
>
> - **Default:** "`PENDING` row with an idempotency key, then the provider call with that key, then update on the response or webhook. A reconciler settles anything left `PENDING`."
> - **Depth:** [[MD-06 - Distributed Saga and Compensating State Machine#Step 1 — Status column + webhook|MD-06]], [[MD-05 - Immutable Double-Entry Ledger and Reconciliation Loop#Step 2 — Idempotency and two-phase transfers|MD-05]], [[MD-05 - Immutable Double-Entry Ledger and Reconciliation Loop#Reconciliation|MD-05 reconciliation]], [[08 - Reliability#Idempotency]]

### Making a saga safe

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Rule | Why |
> |---|---|
> | **Idempotent steps and compensations** | Messages arrive at least once |
> | **Publish via outbox** | Otherwise the saga silently stalls |
> | **Explicit states** (`PENDING` / `CONFIRMED` / `CANCELLED`) + timeouts | Other readers can see in-between states; sagas aren't ACID |
> | **Irreversible steps last** (emails) | They can't be compensated |
> | **Retry compensations until they succeed** | A refund that gives up leaves the system inconsistent |
> | **Correlation ids and tracing** | "Where is order 42?" in choreography |
> | **Durable orchestrator** | Resumes from saved state after a crash |
>
> - **Depth:** [[10 - Distributed Building Blocks#Making sagas safe in practice]], [[07 - Event-Driven Architecture and System Trade-offs#Choreography vs Orchestration]]

## Sources

- LeetCode Discuss, *fintech system design interviews are different… phonepe, razorpay, stripe* (Jul 2026). https://leetcode.com/discuss/post/8420715/
- LeetCode Discuss, *Zomato SDE-2 interview experience* (Nov 2025). https://leetcode.com/discuss/post/7573378/
- LeetCode Discuss, *Kotak Mahindra Bank SDE-2 interview, 3.3 YOE* (Nov 2026). https://leetcode.com/discuss/post/8614053/
- LeetCode Discuss, *Atlassian Interview Experience P50 Senior Engineer Offer* (Jun 2025). https://leetcode.com/discuss/post/6817408/
- LeetCode Discuss, *Uber SDE-2 March 2025 [Offer]* (Mar 2025). https://leetcode.com/discuss/post/6958450/
- LeetCode Discuss, *Feb 2026 [Selected]* (Feb 2026). https://leetcode.com/discuss/post/7710904
- LeetCode Discuss, *[Rejected] interview experience* (Apr 2026). https://leetcode.com/discuss/post/7825802/
- LeetCode Discuss, *Software Engineer - Backend (SDE 1)* (2025). https://leetcode.com/discuss/interview-experience/7341660
- LeetCode Discuss, *Target Interview Experience* (2025). https://leetcode.com/discuss/post/6780233
- LeetCode Discuss, *WheelsEye Interview Experience* (2025). https://leetcode.com/discuss/interview-experience/6689706/
- LeetCode Discuss, *Senior Software Engineer, Payrails Berlin* (~late 2024). https://leetcode.com/discuss/post/6051233/
- GeeksforGeeks, *Electronic Arts (EA) Interview Experience SDE-2* (Jul 2025). https://www.geeksforgeeks.org/interview-experiences/electronic-arts-ea-interview-experience-sde-2/
- Glassdoor, *Trantor Interview Questions* (Aug 2026). https://www.glassdoor.com/Interview/Trantor-Interview-Questions-E510564.htm
- Glassdoor, *Phenom Senior Software Engineer Interview Questions* (Jul 2026). https://www.glassdoor.com/Interview/Phenom-Senior-Software-Engineer-Interview-Questions-EI_IE799020.0,6_KO7,31.htm
- Medium (Ankush Kunwar), *Some scenario-based questions for microservice HLD* (Feb 2025). https://ankushkunwar7777.medium.com/some-scenario-based-question-for-microservice-hld-270f4277d47c
- PracHub, *Design a Strongly Consistent, Fault-Tolerant Database for Fleet Validation Data* (Oct 2026). https://prachub.com/interview-questions/design-a-strongly-consistent-fault-tolerant-database-for-fleet-validation-data
- PracHub, *Kafka vs RabbitMQ: Architectural Differences for System Design Interviews* (Oct 2026). https://prachub.com/resources/kafka-vs-rabbitmq-architectural-differences-for-system-design-interviews
- Hello Interview, *Kafka Deep Dive for System Design Interviews* (Feb 2026). https://www.hellointerview.com/learn/system-design/deep-dives/kafka
- InterviewBee, *Swiggy Software Engineer Interview Questions* (undated). https://interviewbee.ai/resources/interview-questions/swiggy/software-engineer
- Hashnode (devinterviewmasterhq), *Kafka vs RabbitMQ vs SQS, Delivery Guarantees, and the Follow-ups Interviewers Ask* (Nov 2026). https://devinterviewmasterhq.hashnode.dev/message-queues-in-system-design-interviews-kafka-vs-rabbitmq-vs-sqs-delivery-guarantees-and-the-follow-ups-interviewers-ask
- Groww Engineering, *Building a Production-Grade Delayed Message System on Kafka* (Jan 2026). https://tech.groww.in/building-a-production-grade-delayed-message-system-on-kafka-dbb2490ec582

## Related Notes

- [[25 - Problem to Solution Map]]
- [[07 - Async Messaging]] · [[RabbitMQ and SQS]] · [[HLD/Topics/07 - Async Messaging/Kafka/README]] · [[10 - Distributed Building Blocks]]
