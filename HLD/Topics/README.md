---
tags: [hld/topics, status/draft]
created: 2026-09-18
updated: 2026-09-29
---
# HLD Topics

> [!abstract] What this is
> The concept layer of HLD: one **folder** per topic, so a topic can grow deeper files underneath it (Databases and Kafka already have). Full system walks live in [[HLD/Problems/README]]. Mini designs and the map sit beside this folder, in `HLD/Mini Designs/` and `HLD/Problem to Solution Map/`; they stay in the tables below because they are part of the reading order.
>
> Folders are numbered in the order they were written, not the order to read them. Use the groups below.

---

## How the Folders Are Grouped

The numbers are stable because every note links to folders by name. Renumbering would break those links, so grouping is done here instead.

Gaps in the numbers are expected, and a freed number is not reused: 12 and 25 moved up to `HLD/`, and 13 (Question Bank) was folded into the map and [[Interview Question Priority]].

| Group | Folder | What it covers |
|---|---|---|
| **Interview technique** | [[01 - How the Round Works]] | The script, what each level is graded on, red flags |
| | [[16 - Estimation and Decision Cheat Sheet]] | Back-of-envelope maths and the "at this number, pick that" tables |
| **Foundations** | [[02 - Fundamentals]] | Latency, availability, queueing, tail latency, CAP in brief |
| | [[03 - Networking and APIs]] | DNS, TCP/TLS, HTTP versions, REST/gRPC, API contracts, webhooks |
| **Components** | [[04 - Load Balancing CDN and Gateway]] | L4/L7, global routing, health checks, CDN, service mesh |
| | [[05 - Databases]] | Storage engines through sharding, schema changes, backups. Index: [[05 - Databases/README]] |
| | [[06 - Caching]] | Cache patterns, invalidation, eviction, Redis internals |
| | [[07 - Async Messaging]] | Queues vs logs, Kafka in depth, RabbitMQ and SQS. Index: [[HLD/Topics/07 - Async Messaging/README]] |
| | [[09 - Storage Search and Geo]] | Object storage, search internals, vector search, geo indexes |
| **Tools** | [[21 - Redis]] | Data structures, persistence, replication, Cluster, locks and rate limits |
| | [[22 - Elasticsearch]] | Cluster topology, mappings, Query DSL, bulk indexing, cluster health |
| | [[23 - MongoDB]] | Replica sets, oplog, elections, write/read concern, sharding |
| | [[24 - Cassandra and DynamoDB]] | Partition keys, no-leader writes, LSM/tombstones, hinted handoff, GSI vs LSI |
| **Distributed systems** | [[10 - Distributed Building Blocks]] | Hashing, IDs, probabilistic structures, gossip, CRDTs, repair |
| | [[14 - Coordination and Concurrency]] | Locks, leases, fencing, `SKIP LOCKED`, leader election |
| | [[17 - Consistency Time and Consensus]] | Consistency models, clocks, Raft, quorums, multi-region data |
| **Running in production** | [[08 - Reliability]] | Timeouts, retries, circuit breakers, rate limiting, disaster recovery |
| | [[11 - Services and Observability]] | Service boundaries, tracing, SLOs, alerting |
| | [[18 - Security]] | AuthN, AuthZ, encryption and keys, tenant isolation, edge protection. Login, OAuth, OIDC and TLS in depth: [[HLD/Topics/18 - Security/README]] |
| | [[19 - Deployment and Infrastructure]] | Compute, Kubernetes, autoscaling, rollouts, zero-downtime changes |
| **Data at scale** | [[20 - Data Processing and Analytics]] | OLTP vs OLAP, warehouses, batch and stream processing |
| **Problem → solution map** | [[25 - Problem to Solution Map]] | Every recurring design problem across the notes, mapped to its standard solutions, trade-offs and when to pick each |
| **Mini designs** | [[12 - Mini Designs]] | Reusable sub-systems (MD-01 … MD-22) that problems are assembled from, plus a problem → MD map |
| **Out of scope** | [[15 - Out of Scope]] | Topics we decided not to study for now, each with a one-liner if asked |

---

## Suggested Reading Order

Read **aloud**. Silent reading does not survive a whiteboard. Each step ends with something to say or draw without notes.

| Step | Read | Then do |
|---|---|---|
| 1 | [[01 - How the Round Works]] · [[02 - Fundamentals]] · [[03 - Networking and APIs]] | Draw a request: browser → DNS → TLS → LB → service → DB. Speak it. |
| 2 | [[04 - Load Balancing CDN and Gateway]] · [[05 - Databases]] | Pick SQL vs NoSQL for: users, sessions, chat messages, analytics events. Depth: [[05 - Databases/README]]. |
| 3 | [[06 - Caching]] · [[07 - Async Messaging]] | Add a cache and a queue. Name invalidation and idempotency. Kafka depth: [[Kafka/README]]. |
| 4 | [[08 - Reliability]] · [[14 - Coordination and Concurrency]] · [[09 - Storage Search and Geo]] · [[10 - Distributed Building Blocks]] | 429, `SET NX EX`, `SKIP LOCKED`, fencing, snowflake. |
| 5 | [[17 - Consistency Time and Consensus]] | Say, for one product, which path is linearizable and which is eventual. Draw a 3-node Raft commit. |
| 6 | [[11 - Services and Observability]] · [[18 - Security]] | Put the auth checks and the trace id on the diagram from step 1. |
| 7 | [[19 - Deployment and Infrastructure]] · [[20 - Data Processing and Analytics]] | Walk a column rename with zero downtime. Say where analytics runs and why not on the primary. |
| 8 | [[21 - Redis]] · [[22 - Elasticsearch]] · [[23 - MongoDB]] · [[24 - Cassandra and DynamoDB]] | For each tool, say how it fails over, how you'd pick its key, and what it can't do. |
| 9 | [[25 - Problem to Solution Map]] | Read each heading and signal, say the options and the default out loud, then open the Answer callout. Start with the `strong` entries. |
| 10 | [[12 - Mini Designs]] | Learn MD-19, MD-20 and MD-21 first (they appear in almost every problem), then the MDs of the next problem you'll do. Practise with [[13 - URL Shortener]] and [[06 - Seat Booking]]. |
| 11 | [[25 - Problem to Solution Map#Failure Drill]] · [[25 - Problem to Solution Map#One-Liners and Red Flags]] | Concept grill out loud. |

---

## Quick Revision Before an Interview

When there are hours rather than days, these three give the most back.

1. [[16 - Estimation and Decision Cheat Sheet]]: the arithmetic and the "at this number, pick that" tables.
2. One full problem walk: [[06 - Seat Booking]] or [[13 - URL Shortener]], read aloud from V0 up the ladder.
3. [[01 - How the Round Works]]: the script, five minutes before you walk in.

## Related Notes

- [[HLD/README]]
- [[HLD/Problems/README]]
