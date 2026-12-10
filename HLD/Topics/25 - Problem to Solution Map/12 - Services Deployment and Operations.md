---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Services, Deployment and Operations

> [!abstract] What this is
> Problems about **running the system over time**: how to split services and how they talk, seeing what's happening (logs, metrics, traces, alerts, SLOs), where code runs and how it scales, shipping changes safely, and changing schemas, APIs and whole systems without downtime.

---

## Service Boundaries

### Feed or notification fan-out, including celebrities

- **Evidence:** strong · JioHotstar Staff SDE (LeetCode Discuss, Nov 2026); Flipkart SDE-2 offer (LeetCode Discuss, Nov 2024); DesignGurus, *What to expect in the Razorpay system design interview* (Sep 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Fan-out on write** (push into each follower's timeline) | Reads ≫ writes, small follower counts |
> | **Fan-out on read** (merge at read time) | Celebrities |
> | **Hybrid with a named threshold** (e.g. > 10k followers → read-time) | Real systems |
>
> - **"Notify users when X, only if Y":** publish an event when X happens; a worker picks it up, reads the **current** state and checks Y at send time, then sends, or requeues with a delay if Y may still become true (drops it if Y can no longer hold). Checking Y when the event is published goes stale by the time the message is sent.
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Fanout (feeds, notifications)]], [[11 - Services and Observability]], [[25 - Problem to Solution Map#How They Twist It]]

### Monolith or microservices?

- **Evidence:** medium · Morgan Stanley backend (LeetCode Discuss, Dec 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Monolith** | No independent scaling | Small system or team |
> | **Modular monolith** | Still one deploy | The grown-up default; keeps the option to split |
> | **Microservices** (each owns its data) | Network failures, harder debugging, eventual data sharing | Different scale, lifecycle or hard isolation (payments vs feed) |
> | **Split out only the odd component** (transcoding, notification fan-out) | One extra service | One part scales differently |
>
> - **Watch out:** a **distributed monolith**: services sharing one database or deploying in lockstep. Each service owns its data. A database shared by five services couples all of them to one schema, so one migration needs every team.
> - **Red flag:** "Kafka + Redis + microservices" in the first sentence is tech before requirements. Name the requirement (scale, lifecycle, isolation) that forces each split or component first.
> - **Depth:** [[11 - Services and Observability#Monolith vs Microservices vs Modular Monolith]], [[01 - How the Round Works#Red Flags]], [[25 - Problem to Solution Map#One-Liners and Red Flags]]

### Sync or async between services?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Sync** (REST/gRPC) with timeout + circuit breaker | Caller coupled to callee latency and failures | The caller needs the result to respond |
> | **Async events** | Eventual; more moving parts | "Someone else should know" |
>
> - **Depth:** [[11 - Services and Observability#How Services Talk]]

### Reads need a different shape or scale than writes

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **CQRS**: separate denormalised read model (timelines, caches) | Eventual sync between models | Reads differ in shape or scale |
> | **Event sourcing**: events are the source of truth, state is a replay | Replay and schema evolution are heavy | Full history is required (ledger, audit); don't lead with it |
>
> - **Depth:** [[11 - Services and Observability#CQRS and Event Sourcing]]

### Every service needs the same mTLS, retries and metrics

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Service mesh** (Envoy sidecars + Istio/Linkerd) | Two extra hops; complex control plane | Dozens of polyglot services, strict security |
> | **Shared libraries + platform DNS/LB** | Per-language config | A handful of services |
>
> - **Depth:** [[11 - Services and Observability#Service mesh]], [[04 - Load Balancing CDN and Gateway#Service Mesh and Sidecars]]

---

## Observability

### Debugging one request across many services

- **Evidence:** strong · New Relic backend (LeetCode Discuss, 2026); Amazon HLD/LLD questions (LeetCode Discuss, Jun 2025)

> [!example]- Answer
> - **Fix:** a request/correlation id minted at the gateway and logged on every line, plus distributed tracing (W3C `traceparent` propagated through HTTP *and* message headers, OpenTelemetry auto-instrumentation).
> - **Depth:** [[11 - Services and Observability#Distributed Tracing]], [[11 - Services and Observability#Context propagation]]

### Which signal answers which question?

- **Evidence:** medium · Amazon HLD/LLD questions (LeetCode Discuss, Jun 2025)

> [!example]- Answer
> | Pillar | Answers |
> |---|---|
> | **Logs** (with request id) | What happened to this one request |
> | **Metrics** (QPS, p99, error %, saturation, queue lag) | Alerts, SLOs, dashboards |
> | **Traces** | Where the time went across services |
>
> - **Golden signals:** latency, traffic, errors, saturation (including pool and thread exhaustion).
> - **Depth:** [[11 - Services and Observability#The Three Pillars of Observability]], [[11 - Services and Observability#Golden signals]]

### Defining reliability targets and release risk

- **Evidence:** medium · PracHub, *Google SRE interview experience* (Aug 2026)

> [!example]- Answer
> - **SLI** = what you measure, **SLO** = the internal target, **SLA** = the looser customer contract. The **error budget** (100% − SLO) decides when to slow risky releases.
> - **Depth:** [[11 - Services and Observability#SLIs, SLOs and SLAs]]

### Tracing everything costs too much

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Head sampling** (~1%, decided at the first service) | Blind to rare failures | High volume, overall latency picture |
> | **Tail sampling** (decide after the trace ends) | Collector buffers every span | Outliers and errors matter |
> | **Always keep errors** | Storage | Alongside head sampling |
>
> - **Depth:** [[11 - Services and Observability#Sampling]]

### Alerts are noisy or miss real outages

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Fix | Why |
> |---|---|
> | **Alert on symptoms** (error rate, latency SLO), not causes (CPU > 80%) | Users feel symptoms |
> | **Multi-window burn-rate alerts** | Page only when it's significant *and* still happening |
> | **Page vs ticket vs dashboard** | Fast burn pages; slow burn tickets; CPU, GC, queue depth on dashboards |
> | **Runbook per page; delete unactionable alerts** | Alert fatigue |
>
> - **Depth:** [[11 - Services and Observability#Alerting Design]]

---

## Compute and Scaling

### Where should code run?

- **Evidence:** medium · Amazon SDE-II (GeeksforGeeks, May 2024)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Containers** (Kubernetes/ECS) | Medium ops | Default for long-running services at scale |
> | **Serverless** | Cold starts, time limits, connection storms (put a pooler/proxy in front of the DB) | Spiky or low traffic, event glue, cron |
> | **Managed PaaS** | Less control | Small teams, standard web apps |
> | **VMs** | Slow boots, high ops | Special hardware, licensed software |
>
> - **Depth:** [[19 - Deployment and Infrastructure#Compute Options]]

### Which signal to autoscale on?

- **Evidence:** medium · JioHotstar SDE-2 backend (LeetCode Discuss, Jan 2026); PracHub, *Kubernetes autoscaling interview questions* (Oct 2026)

> [!example]- Answer
> | Signal | Pick when |
> |---|---|
> | **CPU** | Truly CPU-bound services |
> | **Request rate / concurrency** | Latency-sensitive APIs, after load-testing one pod |
> | **Queue depth / consumer lag** | Workers on Kafka, SQS or job queues |
> | **Custom business metric** | Nothing standard fits |
>
> - **Also:** a pod autoscaler needs a cluster autoscaler behind it (node boot delay leaves pods pending); use cooldowns (scale up fast, down slowly) to stop flapping; scale to zero only for internal tools and batch.
> - **Depth:** [[19 - Deployment and Infrastructure#Picking the signal]], [[19 - Deployment and Infrastructure#Node scaling vs pod scaling]], [[19 - Deployment and Infrastructure#Cooldowns and flapping]], [[19 - Deployment and Infrastructure#Scale to zero]]

### How much capacity, and when do we run out?

- **Evidence:** medium · JioHotstar SDE-2 backend (LeetCode Discuss, Jan 2026)

> [!example]- Answer
> - **Plan for peak** (2–3× average, 10× if spiky) with headroom; load-test one pod for a per-unit number, then the whole path (the bottleneck is often the database or a downstream that doesn't autoscale).
> - **Depth:** [[19 - Deployment and Infrastructure#Capacity Planning]], [[16 - Estimation and Decision Cheat Sheet#Ballpark capability (for "will it hold?")]]

### Pods OOM-killed, throttled or overpacked

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** set **requests** (what the scheduler reserves) and **limits** (CPU over limit is throttled, memory over limit is killed) deliberately; requests too low overpack nodes, memory limits too tight cause restart loops.
> - **Depth:** [[19 - Deployment and Infrastructure#Requests vs limits]]

---

## Shipping Changes

### Releasing risky behaviour separately from the deploy

- **Evidence:** strong · PracHub, *Design a feature flag service* (Oct 2026); Codemia feature-flag prompts tagged Oracle (Dec 2025) and Visa (Feb 2026)

> [!example]- Answer
> - **Fix:** **feature flags**: kill switch (faster than any rollback), gradual rollout hashed on user id, targeting (staff, region, customer). Give every flag an owner and a removal date.
> - **Depth:** [[19 - Deployment and Infrastructure#Feature Flags]]

### Deploying without downtime and with fast rollback

- **Evidence:** medium · PracHub, *Design secure Kubernetes with CI/CD* (Mar 2026); PracHub, CI/CD blue-green, canary and rollback concept (Jul 2026)

> [!example]- Answer
> | Strategy | Costs you | Pick when |
> |---|---|---|
> | **Rolling** | A bad version spreads gradually | Default for stateless services |
> | **Canary** with automated rollback on SLO metrics (1% → 10% → 50% → 100%) | Small extra cost | High-traffic user-facing services |
> | **Blue-green** | Double capacity | Instant rollback by flipping back |
> | **Shadow / mirroring** | Full duplicate load; mirror writes only to a sandbox | Testing a rewrite or new engine |
> | **Recreate** | Downtime | Dev, or versions can't coexist |
>
> - **Every strategy needs:** readiness failing first, then connection draining before `SIGTERM` (see [[08 - Overload and Failure Handling#Health Checks]]).
> - **Also:** a deploy that flushes the cache sends every read to the database at once; see [[07 - Caching and the Edge#Flushing the cache on deploy floods the database]].
> - **Depth:** [[19 - Deployment and Infrastructure#Deploy Strategies]], [[19 - Deployment and Infrastructure#Canary with automated rollback]]

### Pods drop requests during a deploy

- **Evidence:** medium · PracHub, CI/CD blue-green, canary and rollback concept (Jul 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Readiness probe separate from liveness** | Readiness removes the pod from the endpoints; liveness only restarts a stuck process | Two endpoints to get right | Always |
> | **Fail readiness on `SIGTERM`, drain, then exit** | Stop taking new requests, finish in-flight ones, then shut down | Slower deploys; needs a grace period longer than the longest request | Every stateless service |
> | **`preStop` delay** | Wait a few seconds before shutdown so the load balancer has removed the pod | Adds that delay to every pod stop | The LB or endpoint list updates slower than the pod stops |
>
> - **Default:** readiness gate + connection draining + graceful `SIGTERM` handling.
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Connection draining during deploys]], [[04 - Load Balancing CDN and Gateway#Liveness vs readiness]], [[19 - Deployment and Infrastructure#Probes]]

### A config push breaks every region at once

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** config as code (reviewed, revertable), validated runtime reloads, and staged config rollout (one cell or region first). **Depth:** [[19 - Deployment and Infrastructure#Config and Secrets]]

---

## Zero-Downtime Change

### Renaming or changing a column with old code still running

- **Evidence:** medium · PracHub, *Zero-downtime database migration interview questions* (Oct 2026)

> [!example]- Answer
> - **Fix:** **expand–migrate–contract**: add the new column → dual-write → backfill (in batches) → switch reads → stop writing the old one → drop it, each shipped separately (about six deploys). Also works for table splits and moving data to a new store.
> - **Depth:** [[12 - Schema Changes and Backups#Expand–Migrate–Contract]], [[19 - Deployment and Infrastructure#Expand–migrate–contract for schemas]]

### Changing an API or event schema while old and new versions are live

- **Evidence:** medium · PracHub, API versioning and backward compatibility concept (Oct 2026); PracHub, *Design and secure a REST inference API* (Mar 2026)

> [!example]- Answer
> - **Fix:** additive-only changes with tolerant readers; version the API and run both versions until old clients drain; enforce event-schema compatibility in a schema registry. Details in [[09 - APIs Networking and Realtime#The API must change without breaking old clients]] and [[06 - Async Messaging and Workflows#A schema change breaks consumers]].
> - **Depth:** [[19 - Deployment and Infrastructure#Backward-compatible APIs]], [[19 - Deployment and Infrastructure#Message and event schemas]]

### A DDL statement stalls the whole table

- **Signal:** an `ALTER` queues behind a long query, and every new query queues behind the `ALTER`.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** `SET lock_timeout = '2s'` and retry; avoid long transactions before migrations; run heavy changes off-peak.
> - **Depth:** [[12 - Schema Changes and Backups#Why Schema Changes Are Dangerous]]

### Expensive schema operations on big tables

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Operation | Safe way |
> |---|---|
> | **Add an index** (Postgres) | `CREATE INDEX CONCURRENTLY` (not in a transaction; drop and retry an `INVALID` index on failure) |
> | **Add an index** (MySQL) | Online `INPLACE` DDL |
> | **Change a column type** | Expand–migrate–contract with a new column (widening `varchar` is metadata-only) |
> | **Add `NOT NULL`** | `CHECK … NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` |
> | **Add a column with a default** | Constant default is metadata-only (PG 11+); volatile defaults rewrite |
> | **Busy MySQL table the engine can't change online** | `gh-ost` (binlog-driven, throttled) or `pt-online-schema-change` (triggers) |
> | **Bloated Postgres table** | `pg_repack` |
>
> - **Depth:** [[12 - Schema Changes and Backups#Cheap vs Expensive Operations]], [[12 - Schema Changes and Backups#Online DDL Tools]]

### Backfilling millions of rows without hurting the primary

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** small primary-key-range batches, throttled (pause on replica lag or CPU), resumable (store the last key), idempotent (`WHERE col IS NULL`). Turn on dual-writes **before** the backfill starts, or rows are missed.
> - **Depth:** [[12 - Schema Changes and Backups#Backfills]]

### Migrating from an old system to a new one

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** dual write → backfill → shadow reads (compare results) → cut over behind a switch you can roll back. A rewrite without this plan is a red flag.
> - **Depth:** [[01 - How the Round Works#What Senior and SDE-3 interviewers add]], [[01 - How the Round Works#Red Flags]], [[12 - Schema Changes and Backups#Expand–Migrate–Contract]]

## Sources

- LeetCode Discuss, *Morgan Stanley backend interview* (Dec 2025). https://leetcode.com/discuss/post/7372939/
- LeetCode Discuss, *JioHotstar Staff SDE interview* (Nov 2026). https://leetcode.com/discuss/post/8599973/
- LeetCode Discuss, *Flipkart SDE-2 offer* (Nov 2024). https://leetcode.com/discuss/post/6229138/
- DesignGurus, *What to expect in the Razorpay system design interview* (Sep 2026). https://www.designgurus.io/answers/detail/what-to-expect-in-the-razorpay-system-design-interview
- LeetCode Discuss, *New Relic backend interview* (2026). https://leetcode.com/discuss/post/8527432/
- LeetCode Discuss, *Amazon HLD LLD DSA questions* (Jun 2025). https://leetcode.com/discuss/post/6906753/
- PracHub, *Google SRE interview experience: coding, networking and a distributed rate limiter* (Aug 2026). https://prachub.com/interview-experiences/google-sre-interview-experience-coding-networking-and-a-distributed-rate-limiter
- GeeksforGeeks, *Amazon SDE-II interview experience* (May 2024). https://www.geeksforgeeks.org/interview-experiences/amazon-sde-ii-interview-experience-3/
- LeetCode Discuss, *JioHotstar SDE-2 backend interview* (Jan 2026). https://leetcode.com/discuss/post/7578581/
- PracHub, *Kubernetes autoscaling interview questions* (Oct 2026). https://prachub.com/resources/kubernetes-autoscaling-interview-questions-hpa-metrics-pending-pods-and-oscillation
- PracHub, *Design key management service* and *Design secure Kubernetes with CI/CD* (Jul and Mar 2026). https://prachub.com/interview-questions/design-key-management-service
- PracHub, *Zero-downtime database migration interview questions* and CI/CD blue-green, canary and rollback concept (Oct and Jul 2026). https://prachub.com/resources/zero-downtime-database-migration-interview-questions-expand-backfill-and-contract
- PracHub, *Design a feature flag service* (Oct 2026), plus Codemia prompts tagged Oracle (Dec 2025) and Visa (Feb 2026). https://prachub.com/interview-questions/design-a-feature-flag-service-with-percentage-rollouts-and-allow-block-lists
- PracHub, *API versioning and backward compatibility* (Oct 2026). https://prachub.com/concepts/api-versioning-and-backward-compatibility
- PracHub, *Design and secure a REST inference API* (Mar 2026). https://prachub.com/interview-questions/design-and-secure-a-rest-inference-api

## Related Notes

- [[25 - Problem to Solution Map]]
- [[11 - Services and Observability]] · [[19 - Deployment and Infrastructure]] · [[12 - Schema Changes and Backups]]
