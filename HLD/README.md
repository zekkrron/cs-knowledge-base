# HLD

High Level Design notes.

> [!tip] **Interview tomorrow, few hours?** Read [[16 - Estimation and Decision Cheat Sheet]], then walk [[06 - Seat Booking]] or [[13 - URL Shortener]] out loud.

> [!tip] **Revision entry point:** [[25 - Problem to Solution Map]]. Every entry has a dated evidence label, the answer in a collapsed callout, and Depth links to the exact section of the topic note. Short on time: do only the `strong` entries.

## Structure

```
HLD/
  README.md                  this map
  Audio Prompts.md           NotebookLM Audio Overview prompts
  Topics/                    concepts: one numbered folder per topic
  Mini Designs/              building blocks: reusable sub-systems, MD-01 … MD-22
  Problem to Solution Map/   revision entry point: symptom → options → default
  Problems/                  interview walks, the procedure and the priority list
  bundles/                   generated NotebookLM bundles (ignored by Git)
```

## Topics (concepts)

[[Topics/README|HLD Topics]] — one folder per topic. Kafka lives under [[07 - Async Messaging]].

| Note | Purpose |
|---|---|
| [[Topics/README]] | 7-day plan and map |
| [[01 - How the Round Works]] | Round script |
| [[02 - Fundamentals]] | CAP, nines, estimates |
| [[03 - Networking and APIs]] | HTTP, realtime, auth |
| [[04 - Load Balancing CDN and Gateway]] | LB, CDN, gateway |
| [[05 - Databases]] | SQL/NoSQL HLD slice. Depth: [[05 - Databases/README]] |
| [[06 - Caching]] | Redis patterns |
| [[07 - Async Messaging]] | Kafka, idempotency |
| [[08 - Reliability]] | Timeouts, rate limit |
| [[09 - Storage Search and Geo]] | S3, ES, geohash |
| [[10 - Distributed Building Blocks]] | Hash ring, IDs, quorum |
| [[11 - Services and Observability]] | Monolith vs MS, telemetry |
| [[13 - Question Bank]] | Grill + prompts (folded into the map, Nov 2026) |
| [[14 - Coordination and Concurrency]] | Locks, leases, fencing, SKIP LOCKED |
| [[15 - Out of Scope]] | Named, not taught this week |
| [[16 - Estimation and Decision Cheat Sheet]] | **Maths + the thresholds that pick the tech** |

## Mini Designs and the Map

| Note | Purpose |
|---|---|
| [[12 - Mini Designs]] | Reusable sub-systems (MD-01 … MD-22) |
| [[25 - Problem to Solution Map]] | **Symptom → options → default, with evidence; the revision entry point** |

## Problems (interview walks)

[[HLD/Problems/README]] — the procedure and the list. Order of work: [[Interview Question Priority]]; this sprint's schedule: [[LLD and HLD Tracker]].

| # | Note |
|---|---|
| 6 | [[06 - Seat Booking]] |
| 13 | [[13 - URL Shortener]] |

New problems are added only after the research in [[HLD/Problems/README]] → *Researching and Prioritising a Problem*.

## Audio Overview Prompts

NotebookLM prompts for topic notes, mini designs and problems: [[Audio Prompts]].
