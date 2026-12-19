---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Overload and Failure Handling

> [!abstract] What this is
> Problems where **a dependency is slow or down, or there's more traffic than capacity**: timeouts, retries and retry storms, circuit breakers and bulkheads, tail latency, rate limiting, throttling and load shedding, health checks, and degrading gracefully.

---

## Slow or Failing Dependencies

### A slow dependency hangs every thread

- **Signal:** a call goes from 30 ms to 30 s; the pool is exhausted; you become the slow dependency for your callers. Little's law: 10× latency means 10× in-flight requests.
- **Evidence:** strong · Innova Solutions backend (Glassdoor, Aug 2026); Shopping-cart interview lessons (Medium, Dec 2024); PracHub, *Design overload protection with load shedding* (Mar 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Timeout on every outbound call** | Max wait per DB/Redis/HTTP/Kafka call, shorter than your caller's | Too short gives false failures | Always |
> | **Deadline propagation** | Pass "800 ms left" down the chain | Every hop must honour it | Multi-hop call chains |
> | **Bounded pools** sized with Little's law | `L = λ × W` | Undersized pools queue | Thread, connection, worker pools |
> | **Circuit breaker** | Open after repeated failures; fail fast; half-open probe after cooldown. The pause also gives the dependency room to recover | Callers need a fallback | Any remote dependency |
> | **Bulkhead** | Separate pool per dependency | Less sharing; more pools to size | Dependencies of different importance in one process |
>
> - **Default:** "timeouts everywhere, circuit breakers on remote calls, bulkheads around the non-critical ones."
> - **Depth:** [[08 - Reliability#Timeouts]], [[08 - Reliability#Circuit Breaker]], [[08 - Reliability#Bulkhead]], [[02 - Fundamentals#Little's Law]]

### Transient failures reach users

- **Evidence:** medium · Innova Solutions backend (Glassdoor, Aug 2026)

> [!example]- Answer
> | Rule | Detail |
> |---|---|
> | **Retry only retryable errors** | Timeouts, 503, connection resets; 429 after `Retry-After`; never 400/401/404 |
> | **Retry `POST` only if idempotent or keyed** | Otherwise you double-charge |
> | **Cap retries (2–3)** | Then fail or degrade |
> | **Exponential backoff + jitter** | Otherwise clients retry in lockstep waves |
>
> - **Depth:** [[08 - Reliability#Retries]], [[03 - Networking and APIs#HTTP Methods, Status Codes, Idempotency]]

### Retries amplify an outage (retry storm)

- **Signal:** 3 retries at each of 3 layers = up to 64 attempts for one user action.
- **Evidence:** medium · Innova Solutions backend (Glassdoor, Aug 2026); dev.to, *Design a Rate Limiter: Algorithms, Redis and Failure Modes* (Nov 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Retry at one layer only**; inner layers fail fast | One decision point | Simple default |
> | **Retry budget** (~10% extra traffic) | Mesh/client support | Many services, high traffic |
> | **Honour `Retry-After` with jitter** | Slower recovery for some | Always |
>
> - **Depth:** [[08 - Reliability#Retry Budgets and Amplification]], [[08 - Reliability#Throttling and retries]]

### Fan-out request is slow because one backend is slow (tail at scale)

- **Signal:** an aggregator calls 100 backends; most requests hit someone's p99.
- **Evidence:** medium · DesignGurus, *Load Balancing: Algorithms, Health Checks, and Failure Modes* (May 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Hedged requests** (send a second copy after ~p95, take the first answer) | ~5% extra load | Idempotent reads only, with a retry budget |
> | **Per-call timeouts + partial results** | Page missing a section | The page is still useful without it |
> | **Less fan-out** (pre-aggregate, partition so fewer shards are touched) | Data reshaping | Data can be pre-computed |
> | **Fewer serial hops** (merge, cache, parallelise) | Refactoring | Always look for them |
> | **Headroom** on each backend | Cost | Keep off the steep part of the latency curve |
>
> - **Depth:** [[02 - Fundamentals#Tail Latency Under Fan-Out]], [[08 - Reliability#Hedged Requests]]

### Hitting a p99 target across several hops

- **Evidence:** medium · DesignGurus, *Load Balancing: Algorithms, Health Checks, and Failure Modes* (May 2026)

> [!example]- Answer
> - **Budget it:** e.g. 200 ms ≈ LB 5 + app 20 + DB 5–30 + cache 1–2 + slack. Max 2–3 serial dependencies on the hot path; fan out in parallel (you pay the slowest, not the sum); no N+1 per list item.
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Latency budget]]

### A non-critical feature takes the site down

- **Evidence:** medium · Microservice HLD scenarios (Medium, Feb 2025)

> [!example]- Answer
> - **Fix:** **graceful degradation** with predefined fallbacks: search down → browse; recommendations down → popular items; Redis down → DB behind a circuit breaker.
> - **Depth:** [[08 - Reliability#Graceful Degradation]]

---

## Too Much Traffic

### One caller floods the API / noisy neighbour

- **Evidence:** strong · Zomato SDE (Glassdoor, Oct 2025); Microsoft SDE2 (Blind, Oct 2025); "What happens when X fails" loops (LeetCode Discuss, 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Rate limit at the gateway** per user / API key / IP / endpoint, 429 + `Retry-After` | Callers must handle 429 | Always, at the edge |
> | **Per-tenant static quotas** | Don't track capacity changes | Fairness between customers |
> | **Fair queueing** (queue per tenant, served in turn) | More machinery | Even sharing inside the global limit |
> | **Adaptive limits partitioned per tenant/priority** | Complexity | Fairness *and* self-protection |
> | **Keep quotas small relative to capacity** | Big tenants limited | Otherwise an 80%-of-cluster quota crowds everyone out legally |
>
> - **"Don't get DDoS'd":** the same rate limiter, placed first at the CDN/edge for volumetric abuse so it is dropped before it costs you anything. Behind it, limit by user or API key; IP limits stay a loose outer layer because carrier NAT puts many real users behind one IP.
> - **Depth:** [[08 - Reliability#Rate Limiting]], [[08 - Reliability#Fairness]], [[08 - Reliability#Why Adaptive Limits are Not Good For Customer Fairness]], [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Which layer|MD-02]]

### Choosing a rate-limit algorithm

- **Evidence:** strong · Uber SDE-2 (LeetCode Discuss, Mar 2025); Microsoft SDE2 (Blind, Oct 2025); Zomato SDE (Glassdoor, Oct 2025)

> [!example]- Answer
> | Algorithm | Watch out | Pick when |
> |---|---|---|
> | **Token bucket** (refill R, burst B) | Two parameters | The default answer |
> | **Fixed window** | Up to 2× burst at the window edge | Simple quotas |
> | **Sliding window log** | Memory grows with traffic | Low volume, exact limits |
> | **Sliding window counter** | Approximate | Good compromise at scale |
> | **Leaky bucket** | Delays requests | A downstream needs a steady rate |
>
> - **Default:** token bucket in a Redis Lua script (the counter must be shared across nodes); reject with 429 + `Retry-After`.
> - **Depth:** [[08 - Reliability#Algorithms]], [[08 - Reliability#The Six Algorithms in Redis]], [[21 - Redis#Rate limiting]], [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Response contract|MD-02]]

### Rate limit counted in each gateway's local memory

- **Signal:** the real limit becomes limit × number of gateway nodes, and changes with autoscaling.
- **Evidence:** medium · Zomato SDE (Glassdoor, Oct 2025); dev.to, *Design a Rate Limiter: Algorithms, Redis and Failure Modes* (Nov 2026)

> [!example]- Answer
> - **Fix:** one shared counter in Redis, checked and incremented atomically (`INCR` + TTL in a Lua script; token bucket state in the script). Approximate local limits (`limit / nodes`) only where precision doesn't matter.
> - **Depth:** [[08 - Reliability#Distributed limiting]], [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Step 1 — Central counters in Redis|MD-02]]

### The rate limiter's own store (Redis) is down: fail open or fail closed?

- **Signal:** the limiter's Redis times out; every request either blocks or passes unchecked.
- **Evidence:** medium · dev.to, *Design a Rate Limiter: Algorithms, Redis and Failure Modes* (Nov 2026); "What happens when X fails" loops (LeetCode Discuss, 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Fail open** (allow) | Skip the check while Redis is down | Abuse gets through for a while | Normal APIs, where an outage hurts more than abuse |
> | **Fail closed** (deny) | Reject when the check can't run | You cause your own outage | Costly or dangerous actions (OTP SMS, payouts) |
> | **Fall back to local per-pod limits** | Each pod enforces its own share | Limits loosen by the pod count | Keeps some protection without a hard dependency |
>
> - **Default:** local per-pod fallback, with short timeouts on limiter calls; fail closed only for costly actions such as OTP SMS or payouts.
> - **Depth:** [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Fail open vs fail closed when Redis is down|MD-02]], [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#7. Failure Modes|MD-02 failure modes]]

### Service overloaded regardless of who's calling (latency death spiral)

- **Evidence:** medium · PracHub, *Design overload protection with load shedding* (Mar 2026); Feb 2026 loop, backpressure deep dive (LeetCode Discuss, Feb 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Load shedding**: refuse early with 503 | Some users rejected | Already overloaded |
> | **Shed by priority** (analytics before checkout) | Traffic must be classified | Mixed-importance traffic |
> | **Concurrency cap** on in-flight requests | Must be sized | Protecting the service; a rate limit alone lets in-flight work grow when latency rises |
> | **Adaptive concurrency limit** (AIMD, like TCP) | Blind to caller identity | Capacity changes (deploys, slow dependencies) |
> | **Queue backpressure** | Producers slow down | Async pipelines |
>
> - **Default:** "a concurrency limit and priority shedding protect the service; per-tenant rate limits at the gateway protect fairness."
> - **Depth:** [[08 - Reliability#Load Shedding and Backpressure]], [[08 - Reliability#Static vs adaptive limits]]

### What to do with the excess

- **Evidence:** medium · PracHub, *Design overload protection with load shedding* (Mar 2026); Flipkart SDE-2 (LeetCode Discuss, Sep 2026)

> [!example]- Answer
> | Strategy | Costs you | Pick when |
> |---|---|---|
> | **Reject** (429 / 503) | Caller handles it | Default |
> | **Delay / pace** (leaky bucket) | Latency and memory | Smoothing short bursts |
> | **Degrade** (cached, fewer results, features off) | Worse experience | Read paths |
> | **Shed by priority** | Classification | Overload |
>
> - **If you delay:** the queue must be **bounded** (max wait < client timeout), requests carry **deadlines** so expired ones are dropped, and under extreme overload a LIFO queue serves the clients still waiting.
> - **Depth:** [[08 - Reliability#What happens to the excess]]

### How "slow down" is signalled

- **Evidence:** medium · PracHub, *Design overload protection with load shedding* (Mar 2026)

> [!example]- Answer
> | Layer | Signal |
> |---|---|
> | HTTP | 429 or 503 + `Retry-After` |
> | gRPC | `RESOURCE_EXHAUSTED` / `UNAVAILABLE` |
> | Transport | TCP / HTTP/2 flow-control windows |
> | Kafka | Broker quota delays the response (`throttle_time_ms`) |
> | Pull consumers | The consumer asks for more only when ready |
>
> - **Depth:** [[08 - Reliability#How "slow down" is signalled]]

### A spike arrives faster than autoscaling

- **Evidence:** medium · Flipkart SDE-2 (LeetCode Discuss, Sep 2026); PracHub, *Design scalable LRU cache and backtracking API* (May 2026)

> [!example]- Answer
> - **Fixes:** headroom above normal peak; pre-scale before known events; load shedding while capacity arrives; scale on request rate or queue depth rather than CPU. See [[12 - Services Deployment and Operations#Which signal to autoscale on?]].
> - **Depth:** [[19 - Deployment and Infrastructure#Scale-up lag means you still need headroom]], [[19 - Deployment and Infrastructure#Picking the signal]]

### A known opening moment (flash sale, Tatkal, ticket drop) brings far more users than checkout can serve

- **Signal:** a 15-minute flash sale under massive traffic; everyone arrives in the opening second; no overselling or underselling allowed.
- **Evidence:** medium · Flipkart SDE-2 (LeetCode Discuss, Sep 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Pre-scale and pre-warm** | Add capacity and warm caches before the opening | Cost; capacity is still finite | Always for a known event |
> | **Virtual waiting room** | The edge holds users with a signed queue ticket and admits them at the booking path's measured capacity; admitted users get a short-lived signed admission token that the service checks on every request | Users wait; the token must be enforced in the service, not only the UI | Demand far exceeds what checkout can serve |
> | **Per-user purchase caps** | Limit units or holds per account, device and payment instrument | Needs verified identity | Bots and resellers |
> | **Inventory gate** in Redis or the DB | Atomic decrement (Redis `DECRBY` in Lua) or a conditional DB update decides who gets a unit | A Redis gate must be reconciled with the DB | One hot stock counter |
>
> - **Default:** waiting room plus pre-scaling, with the DB as the record for stock.
> - **Celebrity posts** (the other half of the "celebrity posts / flash sale" twist) are a hot-key and fan-out problem: see [[07 - Caching and the Edge#Hot key saturates one cache node]].
> - **Depth:** [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Step 5 — Virtual waiting room|MD-02]], [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Waiting room mechanics|MD-02 mechanics]], [[MD-04 - High-Contention Reservation and TTL Lease Sweeper#Step 4 — Admission control|MD-04]], [[MD-04 - High-Contention Reservation and TTL Lease Sweeper#Hot counter gate in Redis|MD-04 gate]]

### Two rate-limiter nodes disagree on the time (clock skew)

- **Signal:** pods compute window boundaries or token refills from their own clocks; a pod whose clock runs ahead refills buckets early, and a clock that jumps back breaks the refill maths.
- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **One time source per key: Redis `TIME` inside the Lua script** | Every check for a key uses the clock of the Redis shard that owns it | A Redis round trip you already pay | Default for a shared Redis limiter |
> | **Pass `now` from the caller** | The pod sends its timestamp | Skewed pods disagree | Clocks are tightly synced, or one caller per key |
> | **Clamp elapsed time** | Treat negative elapsed time as zero in the refill | Slightly approximate | Always, as a guard |
> | **Watch NTP offset** | Alert when a node drifts | Ops work | Always |
>
> - **Default:** one source of time per key (Redis `TIME` in the script), plus a clamp on negative elapsed time.
> - **Depth:** [[MD-02 - Traffic Shaper Rate Limiter and Waiting Room#Token bucket in Redis Lua (atomic)|MD-02]], [[17 - Consistency Time and Consensus#Why physical clocks lie]]

### Rejecting requests itself saturates the server

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Client-side throttling** (own limiter, backoff, retry budget, circuit breaker) | Always alongside server-side |
> | **Adaptive client-side throttling** (reject locally when accepts ≪ requests) | Heavy overload |
> | **Throttle at the edge/gateway**, where rejection is cheapest | Always |
> | **Throttle first in the handler**, before auth/DB work | Always |
>
> - **Depth:** [[08 - Reliability#Who throttles: the victim, the caller, or the middle]], [[08 - Reliability#Failure Modes]]

---

## Health Checks

### The load balancer keeps sending traffic to broken servers

- **Evidence:** medium · DesignGurus, *Load Balancing: Algorithms, Health Checks, and Failure Modes* (May 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Active health checks** (`/healthz`) | Default; catches servers with no traffic |
> | **Passive checks** (eject after repeated real errors) | Addition: servers that pass `/healthz` but fail real requests |
>
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Active vs passive checks]]

### A database blip restarts every pod

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** **liveness** checks only the process; **readiness** checks dependencies and warm-up (failing readiness removes the pod from rotation without killing it).
> - **Depth:** [[04 - Load Balancing CDN and Gateway#Liveness vs readiness]], [[19 - Deployment and Infrastructure#Probes]]

### Health checks get throttled and healthy nodes are marked dead

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** exempt health checks from rate limits and shedding. **Depth:** [[08 - Reliability#Failure Modes]]

### Do the failure mechanisms actually work?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Chaos engineering** (steady-state hypothesis, inject failure, limit blast radius, abort switch) | Validating resilience continuously |
> | **Game days** (end-to-end scenario including people and runbooks) | Regional failover, major incidents |
>
> - **Depth:** [[08 - Reliability#Chaos Engineering]]

## Sources

- LeetCode Discuss, *Flipkart SDE2 Interview Experience (September 2026)* (Sep 2026). https://leetcode.com/discuss/post/8567797/
- LeetCode Discuss, *I failed system design because I couldn't answer 'what happens when X fails'* (2026). https://leetcode.com/discuss/post/8419295/
- LeetCode Discuss, *Uber SDE-2 March 2025 [Offer]* (Mar 2025). https://leetcode.com/discuss/post/6958450/
- LeetCode Discuss, *Feb 2026 [Selected]* (Feb 2026). https://leetcode.com/discuss/post/7710904
- Glassdoor, *Zomato Software Development Engineer interview review* (Oct 2025). https://www.glassdoor.com/Interview/Zomato-Software-Development-Engineer-Interview-Questions-EI_IE515676.0,6_KO7,36.htm
- Glassdoor, *Innova Solutions interview questions* (Aug 2026). https://www.glassdoor.com/Interview/Innova-Solutions-Interview-Questions-E959839.htm
- Blind, *Microsoft SDE2/Senior Software Engineer Interview experience* (Oct 2025). https://www.teamblind.com/post/microsoft-sde2senior-software-engineer-interview-experience-g70vklcp
- Medium (halilural5), *Top 5 key lessons from a system design interview on shopping cart* (Dec 2024). https://halilural5.medium.com/top-5-key-lessons-from-a-system-design-interview-on-shopping-cart-challenges-15c9df5b92c3
- Medium (Ankush Kunwar), *Some scenario-based questions for microservice HLD* (Feb 2025). https://ankushkunwar7777.medium.com/some-scenario-based-question-for-microservice-hld-270f4277d47c
- PracHub, *Design overload protection with load shedding* (Mar 2026). https://prachub.com/interview-questions/design-overload-protection-with-load-shedding
- PracHub, *Design scalable LRU cache and backtracking API* (May 2026). https://prachub.com/interview-questions/design-scalable-lru-cache-and-backtracking-api
- DesignGurus, *Load Balancing: Algorithms, Health Checks, and Failure Modes* (May 2026). https://www.designgurus.io/system-design-interview/concepts/load-balancing
- dev.to (Gautam Gupta), *Design a Rate Limiter: Algorithms, Redis and Failure Modes* (Nov 2026). https://dev.to/gautam_gupta_0c13c8486c70/design-a-rate-limiter-algorithms-redis-and-failure-modes-for-system-design-interviews-28p8

## Related Notes

- [[25 - Problem to Solution Map]]
- [[08 - Reliability]] · [[02 - Fundamentals]] · [[04 - Load Balancing CDN and Gateway]]
