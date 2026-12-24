# Indexes and joins: Postgres / MySQL vs Spark

> **In one line:** a database like Postgres uses **indexes** to jump straight to the rows it needs, and joins data that's already on one machine. Spark has **no indexes** and its data is spread across many machines, so it **skips** what it can, **reads** the rest, and **shuffles** to bring join keys together.

## Why should I care?

- Interviewers ask *"how is a join in Spark different from a join in Postgres?"* and *"why doesn't Spark have indexes?"* to check that you understand **why** Spark is built the way it is, not just its API.
- Data engineers work on both sides: pipelines that read from **OLTP databases** (Postgres, MySQL, SQL Server) and write to **analytics engines** (Spark, Snowflake, Redshift). Knowing what each one is good at explains most design decisions.
- "Why is my query slow?" has opposite answers in the two worlds. In MySQL it's usually **a missing index**. In Spark it's usually **too much data read or shuffled**.

## Words used on this page

| Word | Meaning |
|---|---|
| **Index** | A separate, sorted lookup structure that maps a column's values to where the rows are stored. Like the index at the back of a book |
| **B-tree** | The most common index type: a short, wide, always-balanced tree of sorted keys |
| **Page** | The unit a database reads from disk. 8 KB in Postgres, 16 KB in MySQL InnoDB |
| **Seq scan / full scan** | Reading every page of a table, start to end |
| **OLTP** | Online Transaction Processing: many small reads and writes ("get order 123", "insert this payment"). Postgres, MySQL |
| **OLAP** | Online Analytical Processing: few huge reads ("total sales by city for 3 years"). Spark, Snowflake, BigQuery |
| **Data skipping** | Not reading files or chunks that can't contain matching rows, decided from metadata such as min/max values |
| **Shuffle** | Moving rows between machines so that equal keys end up together (see [Spark joins](../02-spark/joins.md)) |

## The idea (no jargon)

You need every page in a 1,000-page book that mentions **"Pune"**.

- **With the index at the back** (Postgres with an index): look up "Pune", read "pages 42, 317, 805", and turn straight to those 3 pages.
- **No index, but chapter titles** (Spark with data skipping): the chapter titles tell you which chapters can't mention Pune, so you skip them. You still read every page of the chapters that *might*.
- **No index, no titles** (a plain full scan): read all 1,000 pages.

Now change the question to *"count every word in the book"*. The index is useless: you have to read every page anyway, and the fastest way is **straight through, front to back**. Better still, split the book among 100 friends who each read 10 pages at the same time. **That's Spark.**

> Indexes win when you need **a few rows**. Reading everything in parallel wins when you need **most rows**.

---

## Part 1: how a B-tree index works

### What it looks like

Take `CREATE INDEX orders_cust_idx ON orders(cust_id)` on 2 million orders. The index is a separate structure, kept **sorted by cust_id**:

```
                         ┌───────────────────────────┐
  Level 1 (root)         │   3000  |  6000  |  9000  │      1 page
                         └──┬────────┬────────┬───────┘
              ┌─────────────┘        │        └──────────────┐
              ▼                      ▼                       ▼
  Level 2  ┌─────────────────┐ ┌─────────────────┐    ┌─────────────────┐
  (inner)  │ 10 | 20 | ... 2990│ │3010 | ... 5990  │ ...│9010 | ... 9990  │   a few pages
           └──┬──────────────┘ └─────────────────┘    └─────────────────┘
              ▼
  Level 3  ┌──────────────────────────────────────────────────────┐
  (leaves) │ 41→(p17,3) 42→(p88,1) 42→(p91,7) 42→(p104,2) 43→...  │   thousands of pages
           └──────────────────────────────────────────────────────┘
                     each entry: key → where the row lives (page, slot)
```

- **Leaves** hold every key **in sorted order**, each with a pointer to the row's location in the table (in Postgres: page number and slot).
- **Inner pages** hold "signposts": the dividing keys that say which child to go down to.
- Every page holds **hundreds of keys**, so the tree is **very wide and very short**.

### A lookup, step by step: `WHERE cust_id = 42`

```
1. Root:   42 < 3000            → go to the 1st child          (1 page read)
2. Inner:  42 is between 40–50  → go to that leaf              (1 page read)
3. Leaf:   find the entries for 42 → 200 row locations         (1 page read)
4. Table:  fetch those rows from their pages                   (~200 page reads)
```

**3 page reads to find any customer among 2 million rows.** This is O(log n) from the [Big-O page](../07-dsa-python/time-complexity-big-o.md). Because each page holds hundreds of keys, the base of the log is in the hundreds, not 2:

| Rows in the table | B-tree levels (about) |
|---|---|
| 2 million (our demo, measured) | **3** |
| 100 million | 3–4 |
| 10 billion | 4–5 |

Going from 2 million rows to 10 billion adds only one or two page reads per lookup.

### Measured in Postgres: one customer, with and without the index

The demo table has 2,000,000 orders (96 MB), plus an 18 MB index on `cust_id`.

| | With the index | Without the index (full scan) |
|---|---|---|
| Plan | `Bitmap Index Scan` → `Bitmap Heap Scan` | `Seq Scan` + `Filter` |
| Index pages read | **3** (the 3 levels) | 0 |
| Table pages read | **~201** (only pages holding customer 42's rows) | **12,277** (the whole table) |
| Rows read and thrown away | 0 | **1,999,800** |
| Time (cold cache) | **5 ms** | **80 ms** |

With a join added (`customers JOIN orders WHERE c.cust_id = 42`), the warm query ran in **0.5 ms**, using an index on both tables.

### Index sorted order is also free sorting

Leaves are **already sorted**, so reading an index from left to right returns rows **in key order with no sorting**. That's why the Postgres **merge join** in the demo below has **no `Sort` step**. A Spark sort-merge join must sort both sides after the shuffle.

### Indexes aren't free

| Cost | Why |
|---|---|
| **Slower writes** | Every `INSERT`, `UPDATE` (of an indexed column) and `DELETE` must update **every** index on the table as well. 10 indexes means 11 structures updated per insert |
| **Storage** | The demo index is 18 MB for a 96 MB table. That's almost 20% extra for one index |
| **Random reads** | Each row fetched through an index can land on a different page. Fine for 200 rows; terrible for 2 million |

### When the database ignores the index

The same query, `SELECT sum(amount) FROM orders WHERE cust_id <= N`, as N grows (measured):

| Share of rows matching | Postgres chose |
|---|---|
| 0.05% | Index (bitmap scan) |
| 5% | Index (bitmap scan) |
| 30% | Index (bitmap scan) |
| **60%** | **Seq Scan**: the index **exists**, but Postgres doesn't use it |
| 90% | Seq Scan |

When you need a large share of the table, reading it **straight through** (sequential reads, no back-and-forth through the tree) is cheaper than jumping around for each row. The full join in Part 3 uses **Seq Scan** on both tables for the same reason: it needs every row.

> **Indexes are for finding a few rows.** Once a query needs most of the table, the database reads it all, and that's exactly the job Spark is built for.

### Postgres vs MySQL: where the rows live

| | PostgreSQL | MySQL (InnoDB) |
|---|---|---|
| Table storage | A **heap**: rows in no particular order. Every index is separate and points to (page, slot) | A **clustered index**: the table *is* a B-tree on the **primary key**, and rows live in its leaves, sorted by PK |
| Secondary index leaf stores | Row location (page, slot) | The row's **primary key**, then a second lookup in the clustered index |
| Consequence | Looking up by any index costs index + heap fetch | Lookup **by PK** is one tree walk; a secondary index costs two tree walks |

---

## Part 2: why Spark has no indexes

### The reasons

| Reason | Explanation |
|---|---|
| **The workload is "read most of it"** | Spark jobs scan, aggregate and join large fractions of huge tables. As the table above shows, at that point even Postgres ignores its indexes |
| **Data lives in files, not in a database** | Spark reads Parquet/ORC/Delta files on S3, ADLS or HDFS. Files are **immutable** and written by many tools (Spark, Flink, Glue, dbt...). There's no single engine that could keep an index up to date on every write |
| **Indexes slow writes** | A pipeline writing billions of rows a day would pay to update the index on every write, to speed up lookups it rarely does |
| **Random reads are expensive on object storage** | Each request to S3 has a latency of milliseconds. Following an index means many small random reads; Spark prefers a few big sequential reads, in parallel |
| **Parallelism replaces lookups** | Instead of reading less, Spark reads **in parallel**: 1,000 cores each scanning their own files at the same time |

### What Spark uses instead: data skipping

Spark can't jump to rows, but it can avoid reading data that **can't match**. These are its "index-like" tools, from coarse to fine:

| Technique | What it skips | How |
|---|---|---|
| **Partition pruning** | Whole **folders** | Data written as `orders/order_date=2026-12-25/...`. `WHERE order_date = '2026-12-25'` reads one folder and never lists the rest. Spark 3 also has *dynamic* partition pruning, where the filter comes from the other side of a join |
| **Column pruning** | Whole **columns** | Parquet is columnar: `SELECT cust_id, amount` reads only those 2 columns from disk, not all 40 |
| **Predicate pushdown + min/max statistics** | **Row groups** inside Parquet files | Each Parquet row group stores min/max for each column. `WHERE cust_id = 42` skips any row group whose range doesn't include 42 |
| **File-level statistics** (Delta Lake, Iceberg) | Whole **files** | The table's metadata (Delta transaction log, Iceberg manifests) stores min/max per file, so Spark skips files without even opening them. Delta collects these for the first 32 columns by default |
| **Clustering: Z-ORDER, liquid clustering, sorting** | Makes the min/max skipping **actually work** | See the example below |
| **Bucketing** | The **shuffle** in a join | `bucketBy(64, "cust_id")` pre-hashes data into 64 buckets at write time. Two tables bucketed the same way on the join key can be joined **without shuffling either side** |
| **Bloom filters** (some formats and platforms) | Files that **definitely don't** contain a value | A compact "maybe here / definitely not here" structure per file. Useful for high-cardinality lookups such as an ID |

### Example: why min/max skipping needs clustered data

Find customer 42 in a table stored as 4 files.

**Data in arrival order (not clustered).** Every file has customers from all over the range:

| File | min cust_id | max cust_id | Can it contain 42? |
|---|---|---|---|
| f1 | 1 | 9,998 | Yes, so read it |
| f2 | 3 | 10,000 | Yes, so read it |
| f3 | 2 | 9,999 | Yes, so read it |
| f4 | 1 | 9,997 | Yes, so read it |

**Nothing is skipped.** The statistics exist but are useless.

**After `OPTIMIZE ... ZORDER BY (cust_id)`, or sorting by cust_id when writing:**

| File | min cust_id | max cust_id | Can it contain 42? |
|---|---|---|---|
| f1 | 1 | 2,500 | **Yes, so read it** |
| f2 | 2,501 | 5,000 | No, skip |
| f3 | 5,001 | 7,500 | No, skip |
| f4 | 7,501 | 10,000 | No, skip |

**75% skipped.** This is the same reason a B-tree works: **sorted data makes "where is 42?" answerable without reading everything.** A database keeps a separate sorted structure (the index). A lakehouse sorts **the data files themselves**.

### Putting it together: one lookup in each world

*"Customer 42's orders from the last 7 days"* in a 2 TB orders table:

| Step | Postgres (with an index on cust_id, order_date) | Spark on Delta (partitioned by order_date, Z-ordered by cust_id) |
|---|---|---|
| 1 | Walk the B-tree: ~4 page reads | **Partition pruning:** 7 of 365 date folders, ~40 GB |
| 2 | Fetch the matching rows: a few hundred page reads | **File skipping** with Z-order statistics: maybe 1–2 files per day |
| 3 | Done in milliseconds | **Column pruning:** read only the needed columns of those files |
| Result | **Milliseconds** | **Seconds**: very good for Spark, but never index-fast |

And for *"total revenue per city over 3 years"*, Postgres has to read nearly the whole table on one machine, while Spark reads it on hundreds of cores at once. **Spark wins by a wide margin.**

---

## Part 3: joins, the same algorithms with and without a shuffle

### The same three algorithms everywhere

| Algorithm | Spark name | Postgres plan node | MySQL |
|---|---|---|---|
| Build a hash table from the smaller side, stream the other side | Shuffle hash / broadcast hash join | `Hash Join` | Hash join (8.0.18+) |
| Sort both sides, merge with two pointers | Sort-merge join | `Merge Join` | ❌ none |
| For each row, look up matches on the other side | Broadcast nested loop join | `Nested Loop` | Nested loop (the classic workhorse, usually through an index) |

**What Spark adds is a step before the join:** getting equal keys onto the same machine with a **shuffle** or a **broadcast**. A single-machine database has all its data local, so it **never shuffles**. The shuffle isn't part of joining; it's the cost of data being spread across machines.

### Measured in Postgres: 2,000,000 orders × 10,000 customers

Query: `SELECT c.city, sum(o.amount) FROM orders o JOIN customers c ON o.cust_id = c.cust_id GROUP BY c.city`

**A) The planner's choice: Hash Join, 411 ms**
```
Hash Join  (o.cust_id = c.cust_id)
  -> Seq Scan on orders            (2,000,000 rows)    ← streamed: the probe side
  -> Hash  (Memory Usage: 558kB)
       -> Seq Scan on customers    (10,000 rows)       ← built into a hash table
```
This is the shuffle hash join idea without the shuffle: build from the smaller side, stream the bigger side. Both tables use **Seq Scan**, because every row is needed, so the indexes are ignored.

**B) Forced Merge Join: 938 ms, with no Sort step**
```
Merge Join  (o.cust_id = c.cust_id)
  -> Index Scan using orders_cust_idx on orders       ← already sorted by cust_id
  -> Index Scan using customers_pkey on customers     ← already sorted by cust_id
```
The indexes give sorted order for free. Spark's sort-merge join has to `Sort` both sides after the shuffle.

**C) Hash Join with memory limited to 64 KB: 1,043 ms**
```
Hash  Buckets: 2048  Batches: 16  Memory Usage: 41kB
```
The hash table didn't fit, so Postgres split **both** tables into **16 batches** by `hash(cust_id)`, wrote them to temp files on local disk, and joined batch 1 with batch 1, batch 2 with batch 2, and so on. **That's a shuffle on one machine:** the same "hash both sides so each piece fits" idea as Spark's shuffle partitions. It's 2.5× slower for the same reason a shuffle is expensive: extra disk writes and reads.

**D) Parallel query (2 workers): 151 ms**
```
Gather Merge  (Workers Launched: 2)
  -> Partial HashAggregate  (loops=3)
     -> Hash Join  (loops=3)
        -> Parallel Seq Scan on orders   (666,667 rows each)
        -> Hash  (loops=3)
           -> Seq Scan on customers      ← every worker builds its own copy
```

| Postgres | Spark equivalent |
|---|---|
| Leader + 2 worker processes | Tasks on cores |
| `Parallel Seq Scan`: orders split 3 ways | Partitions of the big table |
| Each worker builds the **whole** customers hash (`loops=3`) | Like a **broadcast**: every task has the full small table |
| `Partial HashAggregate` → `Finalize GroupAggregate` | Partial aggregation, then final aggregation |

### How each engine chooses

| | Postgres / MySQL | Spark |
|---|---|---|
| Method | **Cost-based**: estimate the cost of every plan from table statistics and pick the cheapest | Mostly **rules + size thresholds** (hint → broadcast under 10 MB → `preferSortMergeJoin` → sort-merge), corrected at runtime by AQE. See [how Spark chooses the join](../02-spark/joins.md#how-spark-chooses-the-join) |
| Postgres's estimates for query A | Hash 37,818 · Nested Loop 85,306 · Merge 113,757 → picked Hash ✅ | |
| If statistics are stale | Bad plans until you run `ANALYZE` | AQE corrects the plan after measuring real shuffle sizes |

### Distributed SQL engines behave like Spark

Snowflake, Redshift, BigQuery and Trino run on **many machines**, so they face the same problem and use the same answers:
- **Broadcast** the small table, or **redistribute** (shuffle) both tables by the join key.
- **Redshift:** `EXPLAIN` shows `DS_BCAST_INNER` (broadcast) or `DS_DIST_BOTH` (shuffle both). Using the same **DISTKEY** on both tables puts matching keys on the same node in advance, so there's no redistribution (`DS_DIST_NONE`). That's the same idea as Spark bucketing.
- **Snowflake:** no user-defined indexes. It skips data using **micro-partition pruning** (min/max metadata per micro-partition), and **clustering keys** improve that skipping, just like Z-ordering in Delta.

---

## OLTP vs OLAP: the summary

| | OLTP (Postgres, MySQL) | OLAP (Spark, Snowflake, BigQuery) |
|---|---|---|
| Typical query | "Get order 123", "update this balance" | "Revenue by city for 3 years" |
| Rows touched per query | A few | Millions to billions |
| Storage layout | **Row-based**: a whole row stored together | **Columnar**: each column stored together, compressed |
| Finding rows | **Indexes** (B-tree, O(log n)) | **Skipping** (partitions, min/max stats, clustering) + parallel scans |
| Joins | Local; hash / merge / index nested loop | **Shuffle or broadcast** first, then hash / sort-merge |
| Scales by | A bigger machine (plus read replicas) | **More machines** |
| Writes | Many small transactions, fast | Big batch or micro-batch appends |

---

## When it goes wrong

| Trap | What happens | Fix |
|---|---|---|
| MySQL/Postgres join column with no index | Every lookup is a full scan; joins crawl | Index the foreign-key / join columns |
| Too many indexes on a write-heavy table | Inserts and updates slow down | Keep only indexes that real queries use |
| Expecting an index to speed up "read 60% of the table" | The planner ignores it (correctly) | That's an analytics query: aggregate it elsewhere, or pre-aggregate |
| Spark table not partitioned on the common filter | Every query scans all the data | Partition by the column most queries filter on, usually a date (but not a high-cardinality column, or you get millions of tiny folders) |
| Delta/Iceberg table never clustered | min/max statistics skip nothing | `OPTIMIZE ... ZORDER BY`, liquid clustering, or sort on write by the lookup column |
| Using Spark for many single-row lookups | Seconds per lookup instead of milliseconds | Serve lookups from a database or key-value store; use Spark to build it |

## Compare

| | Postgres / MySQL | Spark |
|---|---|---|
| Find 200 rows out of 2 million | **~0.5–5 ms** (index) | Seconds (scan, minus whatever it can skip) |
| Read and aggregate all 2 billion rows | One machine, slow | **Hundreds of cores in parallel** |
| Indexes | ✅ B-tree, hash, GIN, BRIN... | ❌ No; skipping, clustering, bucketing instead |
| Shuffle before a join | Never (data is local) | Yes, unless broadcast or bucketed |
| Join selection | Cost-based, from statistics | Rules + thresholds, then AQE |
| Running out of memory in a hash join | Splits into batches on local disk | Task OOM (shuffle hash) or spills (sort-merge) |

## Interview questions

**1. Why doesn't Spark have indexes like Postgres?**
<details><summary>Answer</summary>

Spark is built for queries that read large parts of huge datasets, where even a database would ignore its index and scan. Its data lives in immutable files on object storage, written by many tools, so there's no single engine to maintain an index on every write, and index maintenance would slow big batch writes. Random reads are expensive on object storage. Spark instead skips data (partition pruning, column pruning, Parquet and Delta/Iceberg min/max statistics, clustering) and reads the rest in parallel across many cores.
</details>

**2. How does a B-tree find one row among 10 billion so quickly?**
<details><summary>Answer</summary>

The keys are kept sorted in a short, wide tree. Each page holds hundreds of keys, so the tree is only about 4–5 levels deep. A lookup reads one page per level, following the signposts down to the leaf that holds the key and the row's location. That's O(log n), with a base in the hundreds.
</details>

**3. There's an index on `cust_id`, but Postgres does a Seq Scan for `WHERE cust_id <= 9000`. Is the planner broken?**
<details><summary>Answer</summary>

No. That filter matches about 90% of the rows. Fetching that many rows through the index means jumping between pages for each one, while reading the table straight through is sequential and cheaper. Indexes help when a query needs a small fraction of the rows. In the demo, Postgres switched from the index to a Seq Scan somewhere between 30% and 60%.
</details>

**4. How do you make a point lookup faster on a Delta Lake table in Spark?**
<details><summary>Answer</summary>

Partition by the common coarse filter (usually a date) for partition pruning. Then cluster by the lookup column (Z-ORDER, liquid clustering, or sort on write), so each file covers a narrow range and the per-file min/max statistics can skip most files. Select only the needed columns. For very high-cardinality IDs, consider bloom filters if the platform supports them. If you need millisecond lookups, serve them from a database built by Spark.
</details>

**5. Postgres's merge join had no Sort step, but Spark's sort-merge join always sorts. Why?**
<details><summary>Answer</summary>

Postgres read both tables through B-tree indexes, which store keys in sorted order, so the rows arrived already sorted. Spark has no indexes, and after a shuffle each partition's rows arrive in no particular order, so it must sort both sides before merging. (Bucketed and sorted tables are an exception, where Spark can avoid it.)
</details>

**6. Does Postgres ever do anything like a shuffle?**
<details><summary>Answer</summary>

Yes, on one machine. When a hash join's table doesn't fit in `work_mem`, Postgres splits both inputs into batches by hashing the join key, writes them to temp files, and joins matching batches one at a time. It's the same "partition both sides by key so each piece fits" idea as a Spark shuffle, without the network.
</details>

**7. In MySQL InnoDB, why can a lookup by primary key be faster than by a secondary index?**
<details><summary>Answer</summary>

InnoDB stores the table itself as a B-tree on the primary key (a clustered index), so a PK lookup walks one tree and finds the full row in the leaf. A secondary index leaf stores the row's primary key, so it walks the secondary tree, then the clustered tree: two lookups.
</details>

## Remember

- **Indexes = a separate sorted structure** (B-tree) → find a few rows in **O(log n)**, a handful of page reads even for billions of rows. They cost slower writes and extra storage.
- Once a query needs **a large share of the table, databases ignore the index** and scan. That's Spark's home ground.
- **Spark has no indexes.** It **skips** (partitions, columns, min/max statistics), **clusters** the files so the skipping works, and **reads the rest in parallel**.
- **Same join algorithms everywhere** (hash, merge, nested loop). Spark adds a **shuffle or broadcast first**, because its data is on many machines. Postgres never shuffles, though its hash join "batches" are a one-machine shuffle.
- **OLTP** (Postgres/MySQL) = few rows, row storage, indexes. **OLAP** (Spark/Snowflake) = many rows, columnar storage, skipping + parallelism.
