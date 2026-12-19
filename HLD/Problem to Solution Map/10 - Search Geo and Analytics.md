---
tags: [hld/topics, hld/map, status/draft]
created: 2026-10-11
updated: 2026-11-27
---
# Search, Geo and Analytics

> [!abstract] What this is
> Problems about **specialised queries the OLTP database is bad at**: full-text and fuzzy search (and running Elasticsearch), semantic/vector search, "near me" geo queries, analytics and reporting, batch and stream processing, and approximate counting at scale.

---

## Text Search

### Full-text search over a catalogue

- **Signal:** `LIKE '%foo%'` scans and can't rank; relevance, facets, typos.
- **Evidence:** strong · Goldman Sachs Associate (LeetCode, ~2026); LinkedIn IC2 systems infra (LeetCode, ~Dec 2025); LIKE vs search engine question (LeetCode, Apr 2025)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Postgres `tsvector` + GIN / trigram** | Basic ranking; facets need heavy `GROUP BY`; hard to distribute | Under ~1M rows, low query volume |
> | **Elasticsearch / OpenSearch** (inverted index, analyzers, BM25) | A separate cluster kept in sync; eventual | Large corpus, relevance tuning, facets, high QPS |
>
> - **Why not `LIKE`:** `LIKE '%term%'` can't use a normal index and has no ranking; an inverted index maps each term to the documents that contain it and ranks by relevance.
> - **Default:** ES as a derived index, a couple of seconds stale, rebuildable from the database. "Search restaurants" is ES text plus a geo filter; "search docs" is an inverted index.
> - **Depth:** [[09 - Storage Search and Geo#Search Basics]], [[09 - Storage Search and Geo#Building the inverted index]], [[22 - Elasticsearch]]

### Autocomplete is too slow to rank live

- **Evidence:** strong · typeahead and autocomplete records (PracHub, Mar–May 2026)

> [!example]- Answer
> - **Fix:** a prefix structure (trie or ES completion suggester) with the top-K suggestions per prefix computed offline.
> - **Depth:** [[09 - Storage Search and Geo#Search Basics]]

### Keeping the search index in sync with the database

- **Evidence:** medium · Hello Interview, *Change Data Capture* deep dive (Nov 2026); Amazon SDE-2 (LeetCode, Feb 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **CDC** (Debezium → Kafka → indexer) | Pipeline to run | Default |
> | **Outbox → Kafka → indexer** | Outbox table | The app emits domain events |
> | **Mongo change streams** (resume token) / **DynamoDB Streams** (24 h) | Store-specific | Those sources |
> | ~~Dual write in the request~~ | Drifts on partial failure | Never |
>
> - **Idempotent indexer:** use the event's stable id as the ES `_id` (never let ES mint ids), and **external versioning** (`version_type=external`) so a late or replayed event can't overwrite a newer document.
> - **Depth:** [[22 - Elasticsearch#Feeding it from the source of truth]], [[22 - Elasticsearch#Concurrency and out-of-order sync]], [[10 - Distributed Building Blocks#Change Data Capture (CDC)]], [[20 - Data Processing and Analytics#Batch dumps vs CDC]], [[MD-12 - CDC-to-Inverted-Index and Real-Time Sidecar Merger#Step 2 — CDC pipeline|MD-12]]

### Ranking favours keyword-stuffed or long documents

- **Evidence:** medium · Goldman Sachs Associate (LeetCode, ~2026)

> [!example]- Answer
> - **Fix:** BM25 (term-frequency saturation + length normalisation) rather than raw TF-IDF, then mix in popularity and recency. Put hard constraints (tenant, status, price range) in `filter` (not scored, cached), and relevance in `must`.
> - **Depth:** [[09 - Storage Search and Geo#Relevance: TF-IDF, then BM25]], [[22 - Elasticsearch#Querying]]

### A just-saved item doesn't show up in search

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Accept ~1 s refresh** (near real-time) | Default |
> | **Read your own item from the database** | The user must see what they just saved |
>
> - **Depth:** [[09 - Storage Search and Geo#Sharding, replicas, and refresh]]

### Search index is 2 minutes stale. Is that OK?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Situation | Answer |
> |---|---|
> | **Browse and discovery search** (catalogue, listings) | Usually acceptable if the product agrees; state the target lag and alert long before it reaches minutes |
> | **A user searching for what they just saved** | Not acceptable; read their own items from the database (read-your-writes) |
> | **Price, stock or permissions taken from the index** | Not acceptable; join live values from the source or a sidecar at query time, and recheck at checkout |
>
> - **Default:** name the freshness target per path. CDC lag plus the ~1 s refresh is normally seconds (MD-12 quotes sub-second to a few seconds), so 2 minutes means the pipeline is unhealthy (stalled connector, indexing rejections). Alert on consumer lag and replication slot growth.
> - **Depth:** [[MD-12 - CDC-to-Inverted-Index and Real-Time Sidecar Merger#7. Failure Modes|MD-12]], [[MD-12 - CDC-to-Inverted-Index and Real-Time Sidecar Merger#Step 3 — Sidecar for fast-changing fields|MD-12]], [[16 - Estimation and Decision Cheat Sheet#Consistency — per path, never per system]], [[09 - Storage Search and Geo#Keeping search in sync]]

### A field needs full-text search *and* exact match, sort and aggregation

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** map it as `text` with a `.keyword` sub-field at index creation; aggregate and sort on `keyword`/numeric/date fields (doc values), never on `text` (fielddata eats heap).
> - **Depth:** [[22 - Elasticsearch#Index, Mapping, and Shards]], [[22 - Elasticsearch#Querying]]

### Mapping explosion from dynamic mapping

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** `"dynamic": "strict"` in production, or route unknown fields into one catch-all field.
> - **Depth:** [[22 - Elasticsearch#Index, Mapping, and Shards]]

### Mapping, analyzer or shard count must change

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** create a new index, `_reindex` or backfill, catch up via CDC replay, then **swap the alias atomically** (rollback = swap back). Plan primary shard counts for growth (roughly tens of GB per shard); oversharding costs per-shard overhead.
> - **Depth:** [[22 - Elasticsearch#Aliases and Zero-Downtime Reindexing]], [[09 - Storage Search and Geo#Write Routing and Fixed Primary Shards]]

### Deep pagination in Elasticsearch

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **`from` + `size`** | Cost grows per shard; capped at 10,000 | First few UI pages |
> | **`search_after` + point-in-time** | No random page jumps | Infinite scroll, deep pages |
> | **Product cap** ("top 1,000 results") | No deep pages | Most products |
> | **Scroll** | Legacy | Bulk export (PIT replaces it) |
>
> - **Depth:** [[22 - Elasticsearch#Pagination]]

### Indexing too slow, or fast-changing fields churn merges

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Problem | Fix |
> |---|---|
> | One request per document | `_bulk` API |
> | Big bulk load slowed by refreshes | Widen or disable `refresh_interval` during the load |
> | View counts / stock updated every second | Keep fast-changing values out of the search document, or batch the updates |
>
> - **Depth:** [[22 - Elasticsearch#Single document and `_bulk`]], [[22 - Elasticsearch#Refresh interval and near-real-time]], [[22 - Elasticsearch#Updates, Segments and Durability]]

### Every tenant's search hits every shard

- **Evidence:** judgement · no interview report found (multi-tenant tagging search is asked, but not this follow-up)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Custom routing by `tenant_id`** | A big tenant becomes a hot shard | Many small tenants |
> | **Own index for big tenants** | More indices | A few huge tenants |
>
> - **Depth:** [[22 - Elasticsearch#Routing]]

### Deleting old logs and events is expensive

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** time-based indices behind an alias or data stream, rolled over by age/size, with ILM (hot → warm → cold → delete) dropping whole indices instead of delete-by-query.
> - **Depth:** [[22 - Elasticsearch#Time-Based Indices for Logs and Events]]

### Cluster yellow or red; hot node; disk full

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Symptom | Meaning / fix |
> |---|---|
> | **Yellow** | A replica is unallocated; traffic works, one failure from data loss. Replace the node |
> | **Red** | A primary is unallocated; queries on it fail. Always run ≥ 1 replica |
> | **Hot node** | Uneven allocation; allocation awareness or manual rebalance |
> | **Disk watermark** | Writes blocked; alert early, add storage, drop old indices |
> | **Master unresponsive** | Dedicated master-eligible nodes (3) at production scale |
>
> - **Depth:** [[22 - Elasticsearch#Cluster Health and What Breaks]]

---

## Semantic Search

### Keyword search misses synonyms and paraphrases

- **Evidence:** medium · vector database guides (PracHub, Oct 2026; DesignGurus, May 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Exact kNN on embeddings** | `O(n·d)` per query | Up to tens of thousands of vectors, or offline |
> | **HNSW** (layered graph) | Memory-heavy | Default for online vector search |
> | **IVF** (cluster, scan nearest buckets) | Recall depends on tuning | Very large sets where memory is the limit |
>
> - **Depth:** [[09 - Storage Search and Geo#Exact vs approximate nearest neighbours]]

### Vector search misses relevant results (low recall)

- **Evidence:** medium · vector database guides (PracHub, Oct 2026; DesignGurus, May 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Raise `ef_search`** | Slower queries | Recall too low |
> | **Hybrid search**: BM25 + vector, merge, rerank the top N | Two retrievals | Exact terms (codes, names) and paraphrases both matter |
>
> - **Recall** = the share of the true nearest neighbours the approximate search actually returns.
> - **Depth:** [[09 - Storage Search and Geo#Exact vs approximate nearest neighbours]], [[09 - Storage Search and Geo#Hybrid search and reranking]]

---

## Geo

### Find nearby drivers or restaurants

- **Evidence:** strong · nearby places, ride matching and driver heatmap records (PracHub, Mar–Oct 2026); Uber ride matching question (Glassdoor, undated); Hello Interview, *Proximity Search* deep dive (Jun 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Geohash prefix on an index** | Cell-edge misses; fixed cell sizes | Interview default |
> | **Redis GEO** | In memory | Moving entities with high write rates (drivers pinging every few seconds) |
> | **PostGIS** (GiST / R-tree) | Struggles at huge write QPS | Stable places already in Postgres |
> | **Quadtree** | Lives in a service's memory | Very uneven density |
> | **S2** | Library complexity | Global coverage, polygons |
> | **H3** hexagons | Library | Delivery zones, surge pricing, heatmaps |
>
> - **Default:** moving things in Redis GEO, fixed places in PostGIS or an indexed geohash column. Either way, fetch candidates from the cells, then rank by exact distance.
> - **Depth:** [[09 - Storage Search and Geo#Geohash]], [[09 - Storage Search and Geo#Beyond geohash: quadtree, S2, H3]], [[09 - Storage Search and Geo#Hot path pattern]]

### Millions of moving entities update their location every few seconds

- **Evidence:** strong · ride matching and driver heatmap records (PracHub, Apr–Jun 2026); Uber ride matching question (Glassdoor, undated)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Write each ping to a database** | One row update per ping | 1M drivers every 4 s is 250k writes/s (MD-13's figure); the DB can't take it | Never at that scale |
> | **In-memory geo index** (Redis GEO, or H3/geohash cell → set) with a TTL | Keeps only the latest position; moves the entity between cell sets when its cell changes; the TTL drops entities that stop pinging | State is lost on restart and rebuilt from the next pings | Default |
> | **Kafka for history** | Every ping is appended to a log; consumers build trajectories and ETA data | Another pipeline | History, ETA training, analytics |
>
> - **Default:** an in-memory cell index sharded by city, updated per ping with the latest position only; the trajectory goes to a log store asynchronously.
> - **Depth:** [[MD-13 - Spatial Cell Indexing and Moving-Entity Trajectory Engine#Step 2 — In-memory index for moving entities|MD-13]], [[MD-13 - Spatial Cell Indexing and Moving-Entity Trajectory Engine#Location update|MD-13]]

### Nearby points across a cell edge are missed

- **Evidence:** medium · geo boundary-neighbour guide and records (PracHub, Mar–Oct 2026)

> [!example]- Answer
> - **Fix:** always query the cell **plus its neighbours**.
> - **Depth:** [[09 - Storage Search and Geo#Geohash]]

### A dense city cell overloads one shard

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** smaller cells in dense areas, or a density-adaptive index (quadtree).
> - **Depth:** [[09 - Storage Search and Geo#Beyond geohash: quadtree, S2, H3]], [[MD-13 - Spatial Cell Indexing and Moving-Entity Trajectory Engine#Step 4 — Hot cells|MD-13]]

---

## Analytics

### Row or columnar storage?

- **Evidence:** medium · guide material only; no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Row store** (Postgres, MySQL) | Serving the product: point reads, whole-row updates |
> | **Column store** | Scans of a few columns over many rows; dashboards, ad hoc analysis |
>
> - **Depth:** [[20 - Data Processing and Analytics#Row vs columnar storage]]

### High-volume telemetry / time series

- **Evidence:** medium · webhooks and vehicle metric aggregation record (PracHub, Mar 2026)

> [!example]- Answer
> - **Default:** metadata in Postgres; samples in a TSDB, Cassandra or ClickHouse; 1-minute rollups for charts; raw data dropped after 7–30 days.
> - **Depth:** [[16 - Estimation and Decision Cheat Sheet#Worked example — write-heavy telemetry]], [[09 - Storage Search and Geo#Time-Series / Metrics Store]]

### Analytics queries slow down the OLTP primary

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Read replica** | Still row-oriented; heavy queries lag it | Light reporting, first step |
> | **Columnar store fed by CDC** (ClickHouse, BigQuery, Redshift, Snowflake) | A pipeline | Default for analytics |
>
> - **Depth:** [[20 - Data Processing and Analytics#OLTP vs OLAP]]

### Warehouse, lake or lakehouse?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Warehouse** (schema-on-write) | Higher cost per TB | BI and SQL on modelled data |
> | **Lake** (Parquet/JSON in S3, schema-on-read) | No transactions; quality is the reader's problem | Raw archive, ML data |
> | **Lakehouse** (Parquet + Iceberg/Delta/Hudi) | Table-format tooling | Lake cost with atomic commits, schema evolution, time travel |
>
> - **Depth:** [[20 - Data Processing and Analytics#Warehouse vs Lake vs Lakehouse]]

### ETL or ELT?

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **ELT** (load raw, transform in-warehouse SQL) | Default; raw data kept for re-transforming |
> | **ETL** (transform before load) | Data must be cleaned or masked first (PII) |
>
> - **Depth:** [[20 - Data Processing and Analytics#ETL vs ELT]]

### Keeping a warehouse in sync with OLTP

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Full dump** | Hours of staleness, heavy load | Small tables, initial load |
> | **Incremental by `updated_at`** | Misses deletes and changes that don't touch `updated_at` | Reliable `updated_at`, no deletes |
> | **CDC** | Pipeline | Default for anything serious |
>
> - **Depth:** [[20 - Data Processing and Analytics#Batch dumps vs CDC]]

---

## Batch and Stream Processing

### Real-time aggregation over an unbounded stream

- **Evidence:** strong · Amazon SDE-2 (LeetCode, Feb 2026); Atlassian P40 popular-K feeds (LeetCode, Aug 2025); ad-click aggregation records (PracHub, Mar–Jun 2026)

> [!example]- Answer
> | Window | Pick when |
> |---|---|
> | **Tumbling** | Regular reports and counters |
> | **Sliding** | Moving averages, rolling alerts |
> | **Session** | User sessions, engagement |
>
> - **Rule:** group by **event time**, not processing time.
> - **Depth:** [[20 - Data Processing and Analytics#Windows]], [[20 - Data Processing and Analytics#Event time vs processing time]]

### Late events make window counts too low

- **Evidence:** strong · ad-click aggregation records (PracHub, Mar–Jun 2026)

> [!example]- Answer
> | Option | Pick when |
> |---|---|
> | **Watermarks + allowed lateness**, emitting updated results | Default; longer wait = more complete, higher latency |
> | **Side output / correction path** | The late tail is small or fixed later in batch |
>
> - **Depth:** [[20 - Data Processing and Analytics#Watermarks and late data]]

### Duplicate events inflate analytics counts

- **Evidence:** strong · ad-click aggregation records (PracHub, Mar–Jun 2026)

> [!example]- Answer
> - **Fix:** a stable event id at the source; dedupe in stream state over a window, or `MERGE`/upsert in the warehouse. Exactly-once in a pipeline = atomic state + offset checkpoints and transactional or idempotent sinks.
> - **Depth:** [[20 - Data Processing and Analytics#Data Quality and Correctness]], [[20 - Data Processing and Analytics#Exactly-once, at intuition level]]

### Stream job crashes and loses state

- **Evidence:** medium · ad-click aggregation records (PracHub, Mar–Jun 2026)

> [!example]- Answer
> - **Fix:** periodic checkpoints of state plus input offsets to durable storage, and input retained long enough to replay. Kafka Streams rebuilds local state from its changelog topic.
> - **Depth:** [[20 - Data Processing and Analytics#State and checkpoints]], [[06 - Ecosystem Resilience and Design Patterns#Kafka Streams]]

### Which stream engine?

- **Evidence:** medium · Amazon SDE-2 (LeetCode, Feb 2026)

> [!example]- Answer
> | Engine | Costs you | Pick when |
> |---|---|---|
> | **Flink** | A separate cluster | Low-latency, stateful, event-time-correct |
> | **Kafka Streams** | Kafka in and out only | No extra cluster |
> | **Spark Structured Streaming** | Seconds of latency (micro-batch) | Already on Spark |
>
> - **Depth:** [[20 - Data Processing and Analytics#Stream Processing]]

### Need both fresh and correct numbers

- **Evidence:** medium · ad-click aggregation records (PracHub, Mar–Jun 2026)

> [!example]- Answer
> | Option | Costs you | Pick when |
> |---|---|---|
> | **Lambda** (batch + speed layer) | Two code paths that must agree | Heavy historical recompute |
> | **Kappa** (one stream job; replay the log for a new version) | Long retention, fast replay | The stream can do the full logic |
> | **Hybrid**: stream for fresh numbers, nightly batch overwrites as truth | Two jobs | Common in practice |
>
> - **Depth:** [[20 - Data Processing and Analytics#Lambda vs Kappa]]

### Processing a large bounded dataset ("all of yesterday's events")

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Options:** Spark (DAG, in-memory, partitions; the shuffle is the expensive step), scheduled by Airflow with retries and re-runs for past dates. MapReduce is the underlying pattern.
> - **Depth:** [[20 - Data Processing and Analytics#Spark at concept level]], [[20 - Data Processing and Analytics#Scheduling]], [[20 - Data Processing and Analytics#The MapReduce idea]]

### A slow job with one straggler (skew, hot key in a shuffle)

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fixes:** shuffle less (filter early, pre-aggregate before joins, broadcast small tables); salt the hot key and aggregate in two stages; filter nulls before joining.
> - **Depth:** [[20 - Data Processing and Analytics#Spark at concept level]], [[20 - Data Processing and Analytics#Failure Modes]]

### Re-runs double-count output

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fix:** idempotent jobs: atomically overwrite the date partition, or `MERGE` by key.
> - **Depth:** [[20 - Data Processing and Analytics#Idempotent re-runs]]

### Pipeline silently produces wrong numbers

- **Evidence:** judgement · no interview report found

> [!example]- Answer
> - **Fixes:** explicit-schema formats (Avro, Protobuf, Parquet) with a registry and additive evolution; data contracts (schema, meaning, freshness, owner); automated quality checks (row counts, null keys, reconciled totals) that block downstream jobs.
> - **Depth:** [[20 - Data Processing and Analytics#Data Quality and Correctness]]

---

## Approximate Counting

### Top-K most popular items over a time window

- **Evidence:** strong · Atlassian P40 tagging and top-K tags (LeetCode, ~Jul 2025); Atlassian P40 popular-K feeds (LeetCode, Aug 2025); driver heatmap with top-K cells (PracHub, Apr 2026)

> [!example]- Answer
> | Option | How it works | Costs you | Pick when |
> |---|---|---|---|
> | **Redis sorted set per window** | `ZINCRBY` per event into a key per window; `ZREVRANGE` reads the top K | Memory grows with distinct items; one hot key at very high rates | Bounded item set (tags, products) |
> | **Stream windows + per-partition heap, merged** | Flink or Kafka Streams counts per key per tumbling or sliding window; each partition keeps its top K; a small second stage merges them | A stream job to run | Default at high event rates |
> | **Count-Min Sketch + heap** | Approximate per-key counts in fixed memory; a heap holds the current heavy hitters | Over-counts, never under | Huge cardinality (queries, URLs) |
> | **Batch recount** | Exact counts from the raw log | Hours stale | Final or billing-grade numbers |
>
> - **Default:** windowed counts per partition in Flink or Kafka Streams, merged into a global top-K, cached for the dashboard.
> - **Depth:** [[MD-14 - Streaming Window Watermark and Top-K Pipeline#Step 2 — Stream processing with windows|MD-14]], [[MD-14 - Streaming Window Watermark and Top-K Pipeline#Sketches|MD-14]], [[20 - Data Processing and Analytics#Windows]]

### Distinct counts, heavy hitters, membership at huge scale

- **Evidence:** medium · Atlassian P40 popular-K feeds (LeetCode, Aug 2025)

> [!example]- Answer
> | Need | Structure | Costs you |
> |---|---|---|
> | **Unique visitors** | HyperLogLog (Redis `PFADD`/`PFCOUNT`, mergeable) | Small known error |
> | **Top-K / heavy hitters** | Count-Min Sketch | Over-counts, never under |
> | **"Have we seen this?"** before an expensive lookup | Bloom filter | False positives (confirm with the real store); no deletes |
> | **Exploratory dashboards** | Sampling | Approximate |
>
> - **Rule:** never approximate money, billing, or anything a user reconciles.
> - **Depth:** [[10 - Distributed Building Blocks#Probabilistic Structures]], [[20 - Data Processing and Analytics#Approximate Analytics at Scale]]

## Sources

- LeetCode Discuss, *Goldman Sachs Associate interview* (~2026). https://leetcode.com/discuss/post/8479770/
- LeetCode Discuss, *LinkedIn IC2 systems infra interview* (~Dec 2025). https://leetcode.com/discuss/post/7418491/
- LeetCode Discuss, *Interview post 6641375: SQL LIKE vs Elasticsearch* (Apr 2025). https://leetcode.com/discuss/post/6641375/
- LeetCode Discuss, *Amazon SDE-2 selected* (Feb 2026). https://leetcode.com/discuss/post/7710904/
- LeetCode Discuss, *Atlassian P40 accepted: tagging system and top-K tags* (~Jul 2025). https://leetcode.com/discuss/post/6922713/
- LeetCode Discuss, *Atlassian P40 (hold): popular-K feeds* (Aug 2025). https://leetcode.com/discuss/post/7057047/
- PracHub, *Design search autocomplete* and related typeahead records (Mar–May 2026). https://prachub.com/interview-questions/design-search-autocomplete
- PracHub, *Design a ride-hailing matching system* and related geo records (Mar–Oct 2026). https://prachub.com/interview-questions/design-a-ride-hailing-matching-system
- PracHub, *Design an ad click aggregation service* and related ad-click records (Mar–Jun 2026). https://prachub.com/interview-questions/design-an-ad-click-aggregation-service
- PracHub, *Design webhooks and metric aggregation* (Mar 2026). https://prachub.com/interview-questions/design-webhooks-and-metric-aggregation
- PracHub, *Vector database interview questions: HNSW, IVF, filtering and recall vs latency* (Oct 2026), with DesignGurus vector DB concept (May 2026). https://prachub.com/resources/vector-database-interview-questions-hnsw-ivf-filtering-and-recall-vs-latency
- Hello Interview, *Change Data Capture* and *Proximity Search* deep dives (Jun–Nov 2026). Listed under one guide index URL in the evidence file: https://www.hellointerview.com/learn/system-design/patterns/large-blobs
- Glassdoor, *Uber: Design an online riding system with matching and surge* (undated). https://www.glassdoor.com/Interview/Design-a-online-riding-system-Include-the-system-and-online-matching-system-Take-into-consideration-of-surging-cases-ML-QTN_8901453.htm

## Related Notes

- [[25 - Problem to Solution Map]]
- [[09 - Storage Search and Geo]] · [[22 - Elasticsearch]] · [[20 - Data Processing and Analytics]]
