---
tags: [hld/topics/databases, status/draft]
created: 2026-09-23
updated: 2026-12-26
---
# Storage Engine and Disk I/O

> [!abstract] What this is
> This is the bottom layer of a database: how a row **sits on disk**, how it gets into **RAM**, and how a crash doesn't lose a committed write. Disk is organised in **pages** (4–16 KB), so you never update "one byte of a row" on disk; you rewrite a page. The RAM cache of pages is the **buffer pool**, durability comes from the **WAL** rather than the data file, ARIES is how the engine comes back after a crash, and vacuum/purge is how old row versions get cleaned up. The ten-minute overview is [[05 - Databases]].

---

## Why It Exists

Every higher-level question ("what does commit mean?", "why is this table 3× bigger than its data?", "why is the replica behind?") is answered at this layer. You won't implement any of it on a whiteboard, but knowing that commit means "its COMMIT record is on disk in the WAL" and that updates leave dead versions behind lets you reason about durability, replication, and bloat instead of guessing.

---

## Page Layout (Slotted Pages)

Disk and the OS think in **blocks**. The engine thinks in **pages**, usually **8 KB** in Postgres or **16 KB** in InnoDB. Reading or writing a row always means "bring this page in, maybe dirty it, maybe flush it later." You do **not** `pwrite` three bytes in the middle of a 200-byte row.

Most engines lay a page out as a **slotted page**:

```
┌──────────────────────────────────────────┐
│ page header (LSN, free-space, flags)     │
├──────────────────────────────────────────┤
│ slot 0 → | slot 1 → | slot 2 → |  …      │  line pointer array, grows ↓
│                                          │
│              free space                  │
│                                          │
│         ← tuple / row data grows         │
└──────────────────────────────────────────┘
```

| Part                      | What it holds                                                                                                                     | Notes                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Header**                | Checksum, page LSN (the last WAL record that touched this page), lower/upper pointers into free space, page type (heap, btree, …) | The page LSN is what recovery compares against                                                |
| **Line pointers (slots)** | Fixed-size entries growing **down** from the header; each is offset + length (+ flags: dead, redirected)                          | The slot number **is** the last part of a physical RID: `(page_id, slot)`                     |
| **Tuples**                | Variable-length rows growing **up** from the bottom: header + null bitmap + columns                                               |                                                                                               |
| **Free space**            | The **gap in the middle**                                                                                                         | Deleting a row marks its slot dead, so the gap can be reused without rewriting the whole page |

> [!tip] Why slots, not "just append rows"
> A row can grow (an UPDATE makes it longer), and a row can move to another page, in which case its slot becomes a **redirect**. Indexes point at `(page, slot)`, not a raw byte offset that would break on every compaction.

Over time a page collects dead slots and tiny holes, so it looks "full" but is mostly garbage. This is fragmentation, and vacuum/purge (below) is what reclaims it.

---

## The Life of a Write

This section follows one write from the `UPDATE` to the disk, using Postgres. The rest of the note goes deeper into each part.

The main thing to know first: **being in the WAL doesn't mean committed.** The WAL (write-ahead log) records every change as it happens. A transaction counts as committed only when its own **COMMIT record** is in the log on disk.

```mermaid
flowchart TD
    U[UPDATE] --> P[Page changed in<br/>shared buffer · RAM]
    U --> L[Log record added to<br/>WAL buffer · RAM]
    L -->|"① copy"| LC[OS page cache · RAM]
    LC -->|"② fsync"| W[(WAL file · DISK)]
    W -->|"includes the COMMIT record"| C[Client is told: committed]
    P -->|"③ copy"| PC[OS page cache · RAM]
    PC -->|"④ fsync or kernel"| D[(Data file · DISK)]
```

The two sides move separately, but **one rule** ties them together: a page can't leave the shared buffer (③) until the log records for its changes are on disk (②).

### Step 1: the write happens in RAM

An `UPDATE` does two things, both only in RAM:

- It changes the page in the **shared buffer**, the engine's own cache of pages. The page is now **dirty**: newer than its copy on disk.
- It adds a **log record** to the WAL buffer, such as "T2: page 12, 10 → 9". The record's position in the log is its **LSN** (log sequence number), so a later change has a higher LSN. The page's header stores the LSN of its last change.

This happens at every `UPDATE`, **not at commit**. `COMMIT` only adds one more record at the end.

### Step 2: how the log reaches the disk (① and ②)

All transactions share one log, and it is always saved in order. So saving it up to one record also saves everything before it, **whoever wrote it**.

| What saves the log to disk | Can it save uncommitted changes? |
|---|---|
| **This transaction commits** | Yes, other transactions' earlier records go with it |
| **Another transaction commits** | Yes, this is how your uncommitted records can get there |
| **The WAL writer**, a background process that runs several times a second | Yes, it saves whatever is there |
| **A dirty page is about to be written out** | Yes, the rule above forces that page's log records out first |

If the WAL buffer fills up, some of it is copied to the OS page cache to make room (① only). That isn't on disk yet.

### Step 3: when the client is told "committed"

`COMMIT` adds the COMMIT record and `fsync`s the log up to it. When that `fsync` succeeds, the client gets its answer. **The changed pages may still be only in RAM**, and that's fine, because the log on disk is enough to rebuild them.

- **With `synchronous_commit = off`,** the client is told before the `fsync`. It's faster, but a crash can lose the last fraction of a second of "committed" transactions.
- **With synchronous replication,** the commit also waits for a replica: [[08 - Replication]].

### Step 4: how the page reaches the disk (③ and ④)

This usually happens later and has nothing to do with commit. None of these triggers checks whether the transaction has committed, so **uncommitted changes can reach the data file too**.

**③ Shared buffer → OS page cache.** Whichever comes first:

| Trigger | When |
|---|---|
| **Background writer** | Regularly, for pages likely to be evicted soon |
| **Eviction** | A query needs the frame and the page in it is dirty |
| **Checkpoint** | Writes every page that was dirty when it began. Starts every 5 minutes by default, or sooner if the WAL is about to pass `max_wal_size` (1 GB) |

The page is *copied*, so it also stays in the shared buffer, now clean, unless it was evicted.

**④ OS page cache → disk.** The OS page cache is still RAM, so the page isn't safe yet. Two things move it on:

| | Who triggers it | When | Can Postgres rely on it? |
|---|---|---|---|
| **Kernel writeback** | The OS, on its own | Usually within seconds to a minute, or sooner if RAM is short | No. Postgres isn't told when it happened |
| **`fsync`** | Postgres, at the end of a checkpoint | About every 5 minutes by default | Yes. It waits, then reports back: success or error |

The main difference is that **`fsync` waits and reports back**: Postgres asks, waits, and gets success only once the data is on disk. The kernel's own writeback puts the page on disk too, but never tells Postgres. The checkpoint's `fsync` covers every data file written since the last checkpoint, whoever wrote it. Once it succeeds, the changes made before that checkpoint began no longer need the WAL.

### The whole journey with two transactions

T1 changes a balance on page 8, and T2 changes stock on page 12.

| # | What happens | WAL on disk | Page 8 on disk | Page 12 on disk |
|---|---|---|---|---|
| 1 | T1 changes the balance 500 → 300 (LSN 110) | Nothing yet | 500 | 10 |
| 2 | T2 changes the stock 10 → 9 (LSN 120) | Nothing yet | 500 | 10 |
| 3 | T1 commits (LSN 130). The `fsync` saves the log up to 130, and T1's client is told "committed" | 110, **120**, 130 | 500 | 10 |
| 4 | Page 12 is evicted, and the kernel writes it to disk | Same | 500 | **9** |
| 5 | **The server crashes** | Same | 500 | 9 |

Two things are now wrong on disk. T1 **is** committed, but its change is missing from page 8. T2 is **not** committed, but its change is on page 12. [[#ARIES (Crash Recovery)|Crash recovery]] fixes both.

---

## Buffer Pool

The buffer pool is an in-memory cache of **pages**. It's the engine's answer to "don't hit the disk for every query." Its size is a knob, and the two big engines tune it differently.

| Engine | Setting | Guidance |
|---|---|---|
| Postgres | `shared_buffers` | Often 25% of RAM, **not** 90%. The OS page cache still does a lot of the work (same idea as Kafka) |
| InnoDB | `innodb_buffer_pool_size` | This **is** the cache; give it most of RAM |

### Hit, miss, and dirty pages

On a **hit** the page is already in the pool: pin it, read or write, unpin. On a **miss** the engine evicts a victim and reads the page from disk into that frame. A page with pin count > 0 **can't be evicted**, because someone is looking at it.

A **dirty page** is a page in RAM that is newer than its copy on disk. A dirty page has to be written out before its frame can be reused. How it gets from the shared buffer to the OS page cache and then to disk, and what triggers each move, is in [[#Step 4: how the page reaches the disk (③ and ④)|The Life of a Write, step 4]].

### Eviction

| Policy | How it works | Pick when / what you say |
|---|---|---|
| **LRU** | Evict the page unused for the longest | Simple, but not scan-resistant: a seq scan can evict the working set |
| **Clock sweep** | Approximate LRU with a reference bit; a "hand" sweeps and clears bits | What Postgres uses. Cheap, good enough |
| **Midpoint / 2Q** | New pages enter an "old" region and move to the "young" one only if reused | What InnoDB uses. Stops a one-pass scan from wiping out the cache |

**Clock sweep, step by step.** Exact LRU has to reorder a shared list on every page read, which is slow when many queries run at once. Clock sweep avoids the list. Picture the frames in a circle, each with a small counter, and a hand pointing at one of them. Using a page only raises its counter (Postgres stops at 5). When a frame is needed, the hand moves around the circle: it skips pinned pages, lowers any counter above 0 by one and moves on, and evicts the first unpinned page whose counter is already 0. Pages used often keep getting their counter raised, so they survive; pages nobody touches reach 0 and go.

> [!warning] Seq scan vs the pool
> A 100 GB table scan can evict **every** hot page if eviction is naive LRU. Grown-up engines use **ring buffers** so a scan can't take the whole pool. The interview point: "the buffer pool is why we care about the working set fitting in RAM."
>
> **Ring buffer:** a small set of frames (a few hundred KB in Postgres) that a big scan reuses in a loop. When it reaches the last one, it goes back to the first and overwrites its own old pages, so the hot pages in the rest of the pool stay put.

---

## Write-Ahead Logging (WAL)

The rule is **log first, data page later**. Before a dirty page may be written out, the log records for its changes must already be **on disk** (the log has been `fsync`'d). Changes are logged as they happen, and commit is a separate, later step: it adds the COMMIT record, `fsync`s the log up to it, and only then returns. The data page is written whenever convenient.

```mermaid
sequenceDiagram
    participant Txn
    participant Pool as Shared buffer
    participant WAL
    participant Disk as Data file

    Txn->>Pool: UPDATE changes the page (RAM)
    Txn->>WAL: add log record (RAM)
    Note over Txn,WAL: repeats for every UPDATE
    Txn->>WAL: COMMIT adds a COMMIT record
    WAL->>WAL: fsync the log up to it
    WAL-->>Txn: committed
    Pool->>Disk: page written later
```

This is faster than "`fsync` every page" because the WAL is **append-only and sequential**, while data pages are random. Say one transaction changes pages 8, 4001 and 12. Without a WAL, commit would have to write three full pages to three different places on disk and wait for all of them. With a WAL, the three changes are small records sitting next to each other at the end of the log, so **one `fsync` makes all of them durable** and commit returns. The pages themselves are written to the data files **later**.

### Force and steal

These are the textbook words for "when do data pages hit disk relative to commit."

| Policy | Meaning | What engines actually do |
|---|---|---|
| **Force** | On commit, flush **data pages** too | Slow. Almost nobody |
| **No-force** | On commit, only the **WAL** (up to the COMMIT record) is made durable | Default. Dirty pages flush later |
| **No-steal** | A dirty page of an **uncommitted** txn may not be written to the data file | Simpler undo, less RAM flexibility |
| **Steal** | The pool **may** evict (write) a dirty page of an uncommitted txn | Default. Undo must be able to roll that page back |

Postgres and InnoDB are **steal + no-force**. Each one creates a job for recovery: because of **no-force**, a committed change can be missing from the data file, so it must be **redone**. Because of **steal**, an uncommitted change can be in the data file, so it must be **undone**.

**Postgres skips undo**, because of **MVCC**: an `UPDATE` writes a new row version and leaves the old one in place, so several versions of a row can coexist, each valid for different transactions. If the writer never committed, its version is simply ignored, so recovery only has to **redo** from the WAL. InnoDB overwrites the row in place and keeps the old value in a separate undo log, so it does need the undo pass.

**How Postgres tells the versions apart.** A row on disk doesn't say "committed". It carries two transaction ids: `xmin` (who created this version) and `xmax` (who deleted or replaced it, empty if nobody). Whether those transactions committed is recorded separately, in the **commit log** (`pg_xact`). A reader combines the two:

| `xmin` | `xmax` | This version is |
|---|---|---|
| Aborted, or was running when the server crashed | Anything | Ignored: it never happened |
| Committed | Empty, or its transaction didn't commit | The **latest** version |
| Committed | Committed | An old version, already replaced or deleted |

Transactions still running, and snapshots older than the latest commit, add a few more rules: [[04 - Isolation and Anomalies]].

> [!tip] Interview line
> "Committed means the COMMIT record is on disk in the WAL, not that the data page is." Replicas, CDC, and point-in-time recovery all **tail this log**. Debezium is "someone else reading our WAL"; see [[06 - Ecosystem Resilience and Design Patterns]].

### Checkpoints

A checkpoint gives recovery a safe place to start, so it doesn't have to replay the log from the beginning of time. The engine writes out every page that was dirty when the checkpoint **began**, `fsync`s the data files, adds a **checkpoint record** to the WAL, and saves its location in a small file (`pg_control`). Everything logged before the checkpoint began is now surely in the data files. If the server crashes during a checkpoint, that one never finished, so recovery uses the previous one.

A checkpoint does **not** mean the data files match it exactly. Pages changed after it began can reach the disk early, through eviction, the background writer and the kernel. Recovery handles this by checking each page's LSN. Backups and PITR built on the same log are in [[12 - Schema Changes and Backups]].

---

## ARIES (Crash Recovery)

After a crash, everything in RAM is gone. What's left is the WAL on disk and data files where some pages are up to date and some aren't. **ARIES** is the standard way to turn that into a correct database: every committed change is there, and no uncommitted one counts.

### What can be on disk after a crash

Take one change to one page. These are all the cases:

| Case | In the WAL on disk | Page on disk | What's wrong | Fixed by | Final value |
|---|---|---|---|---|---|
| 1 | Nothing | Old | Nothing. The change was only in RAM and never committed | Nothing | Old |
| 2 | Change **and COMMIT** | Old | A **committed change is missing** | **Redo** | New |
| 3 | Change **and COMMIT** | New | Nothing | Nothing | New |
| 4 | Change, **no COMMIT** | New | An **uncommitted change is there** | **Undo** | Old |
| 5 | Change, **no COMMIT** | Old | Nothing, but redo applies it anyway (see below) | Redo, then undo | Old |

One case can't happen: a new page on disk with **no** log record. The log-first rule prevents it, so everything recovery has to fix is always in the log.

| | Redo | Undo |
|---|---|---|
| **Fixes** | Changes missing from the data files | Uncommitted changes in the data files |
| **Why they exist** | Commit doesn't wait for pages to be written (no-force) | Pages can be written before commit (steal) |
| **Touches** | **Every** logged change a page is missing, committed or not | Only transactions with no COMMIT record |
| **Direction** | Forward through the log | Backward |

### The three passes

```mermaid
flowchart LR
    A[Analysis] --> R[Redo]
    R --> U[Undo]
```

Continuing [[#The whole journey with two transactions|the example with T1 and T2]]: T1 committed, T2 didn't, and the last finished checkpoint began at LSN 100.

**1. Analysis: where to start, and who never committed.** It finds the last finished checkpoint and reads the log forward from LSN 100. It lists the transactions with no COMMIT record, called **losers**: here, T2. It also lists the pages that may be out of date (the dirty-page table), which tells redo where to start.

**2. Redo: put back what's missing.** It goes forward through the log and compares each record's LSN with the LSN stored on that page on disk. If the page's LSN is **lower**, the page missed the change, so apply it. If it's **equal or higher**, the page already has it, so skip it.

| Log record | Page's LSN on disk | Result |
|---|---|---|
| 110 · T1: page 8, 500 → 300 | 90 | Lower, so apply. Page 8 is now 300 |
| 120 · T2: page 12, 10 → 9 | 120 | Equal, so skip. Page 12 is already 9 |

The pages are now exactly as they were at the moment of the crash, including T2's uncommitted change. This is called "repeating history".

**3. Undo: remove what never committed.** It goes backward through the changes of the losers only and reverses each one. T2 has no COMMIT, so page 12 goes from 9 back to 10. Each reversal is logged too, as a **compensation log record** (CLR), so a crash *during* undo doesn't undo the same change twice.

**Result:** page 8 is 300 because T1 committed, and page 12 is 10 because T2 didn't.

> [!info] Why redo *everything*, including losers
> Some uncommitted changes are already on disk and some aren't. Redoing everything brings the database to one known state, and undo then cleanly reverses the losers. That's the ARIES trick compared with "only redo winners."

### What Postgres does differently

InnoDB works roughly as above. **Postgres stops after redo.** T2's change is a separate row version, so it can stay on the page: readers ignore it because T2 never committed, and vacuum removes it later. How they can tell is in [[#Force and steal]].

Also, the first time a page changes after a checkpoint, Postgres logs the **whole page** (`full_page_writes`). Recovery restores that copy without comparing LSNs, which also repairs a page that was only half written when the power went.

You won't implement ARIES on a whiteboard. You **will** say: WAL + steal/no-force + three passes. And if someone says "we lost committed data," the answer is that the WAL wasn't `fsync`'d, or the disk lied about it.

---

## MVCC Garbage: Vacuum, Purge, and Bloat

MVCC (explained in [[03 - Concurrency Control]]) never overwrites a row in place for readers' sake; it keeps old versions around so each transaction can see its snapshot. Those old versions become garbage once no transaction can see them any more, and something has to clean them up. Postgres and InnoDB put the garbage in different places, so they clean it differently.

### Postgres: dead tuples and vacuum

In Postgres an `UPDATE` inserts a new tuple and marks the old one with `xmax`; a `DELETE` just sets `xmax`. Once every transaction that could see the old version has finished, it becomes a **dead tuple**: it still takes up space in the heap page, and indexes still point at it. **VACUUM** scans for dead tuples, removes their index entries, and marks their slots reusable. **Autovacuum** is the background worker that runs this automatically when a table's dead-tuple count crosses a threshold.

Plain `VACUUM` makes space reusable inside the table but generally doesn't shrink the file. `VACUUM FULL` rewrites the table compactly but takes an exclusive lock for the whole rewrite, which is why tools like `pg_repack` exist. **HOT updates** (heap-only tuples) reduce the damage: if no indexed column changed and the page has room, the new version goes on the same page and no new index entry is written. A lower fill factor leaves that room.

Fill factor doesn't shrink the page; it's a ceiling for **inserts only**. With a table `fillfactor` of 70 (the heap default is 100), once a page is 70% full Postgres stops placing new rows there, but an `UPDATE` to a row already on that page can still use the remaining 30%. That reserved space is what lets the new version land on the same page, which is the precondition for a HOT update.

**Bloat** is what you get when dead tuples pile up faster than vacuum clears them: the table and its indexes grow far beyond the live data, scans read more pages, and the buffer pool holds more garbage.

"Live" data is only the current version of each row, the one queries actually see. Under MVCC every `UPDATE` or `DELETE` leaves the old version physically sitting on its 8 KB page, so a row updated 50 times exists as 51 versions in the file with just 1 of them live. When vacuum can't keep up, pages fill with these dead versions, and new writes force Postgres to allocate fresh pages and grow the file. A table can reach 100 GB on disk while its live rows, packed tightly, would fit in 10 GB; the other 90 GB of dead tuples and fragmented free space is the bloat. Indexes bloat the same way, because each non-HOT version of a row needs its own index entry pointing at it until vacuum removes the dead ones.

The cost shows up in scans. A sequential scan (a `SUM` across the table, or a filter on an unindexed column) can't skip dead regions on disk; it has to read every page into shared buffer, check the XIDs on each tuple, discard the dead ones, and move on. So reading 10 GB of useful rows means doing 100 GB of disk I/O, and every one of those pulled-in pages competes for buffer space, evicting hot pages from the working set to make room for garbage that's about to be thrown away anyway.

```mermaid
flowchart LR
    U[UPDATE row] --> N[New tuple]
    U --> D[Old tuple gets xmax]
    D --> H{Any snapshot still needs it?}
    H -->|yes| W[Kept, still takes space]
    H -->|no| V[VACUUM marks slot reusable]
```

> [!warning] Long-running transactions block cleanup
> Vacuum can only remove a dead tuple if **no** open transaction's snapshot might still need it. One transaction left open for hours (an idle-in-transaction session, a long analytics query, a stale replication slot) holds back that horizon for the whole database, so dead tuples accumulate everywhere and bloat grows even though autovacuum is running.

### Transaction ID wraparound

Postgres transaction IDs (XIDs) are 32-bit, so they run out after about 4 billion and wrap around; visibility compares XIDs within a window of about 2 billion. To stay safe, vacuum **freezes** old tuples, marking them visible to everyone so their XID no longer matters. If freezing falls too far behind, Postgres warns and eventually refuses new writes until a vacuum finishes, to avoid old rows suddenly appearing to be "in the future." This is **transaction ID wraparound**, and it's the most serious reason never to disable autovacuum or leave transactions open forever.

A row being chronologically old is normal and harmless; it only becomes a wraparound risk if autovacuum hasn't gotten around to freezing it before its XID falls about 2 billion transactions behind. So a wraparound warning is always a symptom of freezing falling behind, never of old data existing. Three things commonly cause that lag. An **abandoned or long-running transaction** (an idle-in-transaction session, or an analytics query running for days) is the most common: vacuum can't freeze any row that an open snapshot might still need, so one stuck session blocks freezing database-wide. **Resource throttling** is the second: autovacuum runs deliberately slowly by default to avoid hurting live traffic, so at thousands of writes per second its default settings simply can't keep pace. **Exclusive locks** are the third: an `ALTER TABLE` or `VACUUM FULL` holding the table makes autovacuum skip it entirely until the lock is released.

### InnoDB: undo logs and purge

InnoDB updates the clustered row **in place** and writes the previous version into the **undo log**. A reader whose snapshot is older than the current row walks the undo chain to reconstruct its version. Once no active read view needs an old undo record, a background **purge** thread removes it and also cleans up delete-marked index entries.

The failure mode is the same shape as in Postgres: a long-running transaction keeps an old read view alive, purge can't advance, the **history list length** grows, undo space swells, and readers walk longer undo chains.

| Engine | Where old versions live | Cleaner | What blocks it | Symptom |
|---|---|---|---|---|
| Postgres | Dead tuples in the heap and index entries | VACUUM / autovacuum | Long-running or idle-in-transaction sessions, stale replication slots | Table and index bloat, wraparound warnings |
| InnoDB | Undo log records | Purge thread | Long-running transactions holding old read views | Growing history list length, big undo space, slower reads |

---

## Failure Modes

| Failure | What happens | Mitigation |
|---|---|---|
| **WAL not `fsync`'d** | "Committed" data disappears after a crash | Keep `fsync` on; use disks that honour flushes |
| **Seq scan floods the pool** | Hot pages evicted; every query goes to disk | Scan-resistant eviction (ring buffers, midpoint insertion); run big scans on a replica |
| **Working set bigger than RAM** | Constant misses, latency jumps | Size the buffer pool; shrink the working set with better indexes |
| **Table / index bloat** | Tables grow far beyond live data; scans slow down | Tune autovacuum, HOT updates via fill factor, `pg_repack` |
| **Long-running transaction** | Vacuum / purge can't clean anything newer than its snapshot | Statement and idle-in-transaction timeouts; move analytics to a replica |
| **XID wraparound** | Postgres refuses writes until an emergency vacuum finishes | Never disable autovacuum; monitor XID age |

---

## Interview Lines

> [!tip] Say it like this
> - "Committed means the COMMIT record is on disk in the WAL, not that the data page is."
> - "The WAL holds uncommitted changes too. Only the COMMIT record makes them count."
> - "WAL turns many random page writes into one sequential log `fsync`; the pages flush later."
> - "Postgres and InnoDB are steal + no-force, so recovery has to redo committed work and undo uncommitted work. That's ARIES."
> - "The buffer pool is why we care about the working set fitting in RAM."
> - "MVCC leaves old versions behind. Vacuum or purge cleans them, and a long-running transaction blocks that cleanup for everyone."

## Sources

- PostgreSQL 19 documentation, *WAL Configuration*. https://www.postgresql.org/docs/current/wal-configuration.html
- PostgreSQL 19 documentation, *Asynchronous Commit*. https://www.postgresql.org/docs/current/wal-async-commit.html

## Related Notes

- [[README]]
- [[02 - Indexing]]: those B+ pages live in the same pool
- [[03 - Concurrency Control]]: MVCC itself, which creates the versions vacuum cleans up
- [[08 - Replication]]: replicas apply WAL
- [[12 - Schema Changes and Backups]]: backups and PITR built on the WAL
- [[02 - Low-Level Storage and Performance IO]]: Kafka's page cache is the OS cousin of this pool
- [[06 - Ecosystem Resilience and Design Patterns]]
- [[11 - Interview Questions]]
