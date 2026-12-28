# Partitions: read tasks, file formats and shuffle sizing

> **In one line:** when Spark reads files, it cuts them into pieces of about **128 MB on disk**, and each piece becomes one task. After a shuffle, the number of pieces is `spark.sql.shuffle.partitions` (200 by default). Too few pieces and each task is huge; too many and each task is tiny.

## Why should I care?

"How many tasks will Spark run to read this 10 GB file?" and "Why is my job using only one core?" are classic interview openers. Your answers show whether you understand where parallelism comes from. Almost every Spark performance question comes back to **how big each partition is**.

## Words used on this page

| Word | Meaning |
|---|---|
| **Partition** | One piece of the data. One task processes one partition |
| **Task** | One unit of work, run on one core |
| **Split** | A piece of an input file that one read task handles |
| **Splittable** | A file Spark can cut into pieces and read in parallel |
| **Row group** | A block inside a Parquet file (often 128 MB). Spark can't cut inside one |
| **Shuffle** | Moving rows between executors so equal keys end up together (`groupBy`, `join`) |
| **AQE** | Adaptive Query Execution: Spark re-plans at runtime using real data sizes |

## The idea (no jargon)

You have a 10 kg bag of rice and 40 friends to help clean it. You split it into 1 kg bowls, one bowl per friend at a time: that's 10 bowls, so 10 friends work.

- If the rice is in **one sealed sack you can't open halfway** (gzip), only **one** friend can work on it.
- If you split it into **10,000 tiny spoons**, everyone spends more time fetching spoons than cleaning.

## Part 1: how many tasks to read a file?

### Splittable files (Parquet, ORC, plain CSV)

The rule: **number of read tasks ≈ total size on disk ÷ 128 MB**.

The 128 MB comes from `spark.sql.files.maxPartitionBytes`.

| Input | Calculation | Read tasks |
|---|---|---|
| 10 GB Parquet | 10,240 MB ÷ 128 MB | **80** |
| 1 GB Parquet | 1,024 ÷ 128 | **8** |
| 50 MB Parquet | smaller than one split | **1** |

**Two details interviewers like:**
1. **Parquet row groups.** Spark gives each task a byte range, but a task only reads the row groups whose middle falls inside its range. If row groups are 512 MB, four 128 MB tasks share one row group: **one** does the work and three finish empty.
2. **Big clusters use smaller splits.** Spark also divides the total size by the number of cores. If that gives less than 128 MB, it uses the smaller number, so every core gets work. Example: 10 GB on 200 cores is about 51 MB per split, so you get about 200 tasks, not 80.

### Non-splittable files (gzip)

A **gzip** file must be decompressed from the start, so Spark **can't** cut it. **One gzip file = one read task**, whatever its size.

| Input | Read tasks | Cores busy (out of 40) |
|---|---|---|
| 10 GB Parquet | 80 | 40 |
| 10 GB **single gzip CSV** | **1** | **1** |
| 10 GB as **100 gzip files** of ~100 MB | 100 | 40 |

**Snappy inside Parquet is fine.** Parquet compresses each block on its own, so the file stays splittable. The problem is a whole text file compressed as one stream (`.csv.gz`, `.json.gz`). `bzip2` is splittable but slow.

### Fixing a single huge gzip file

| Fix | Does it help the read? |
|---|---|
| `df.repartition(40)` after reading | **No.** The read is still 1 task. Only the stages *after* it get 40 tasks |
| **Convert it once** to Parquet (or many ~128 MB files) and read that from then on | **Yes.** Fix it at the source |
| Ask the producer to send many smaller files or a splittable format | **Yes**, the best long-term fix |

A single 10 GB task is also risky: it can spill to disk or run out of memory.

## Part 2: 128 MB on disk is not 128 MB in memory

The 128 MB is measured **on disk**, compressed. In memory, the rows are decompressed and stored row by row in Spark's binary row format (`UnsafeRow`, every field padded to 8 bytes), so they are often **3 to 10 times bigger**.

Does a 128 MB split need 1 GB of memory? **Usually no.** For reading, filtering and writing, Spark **streams** the rows in small batches, so it never holds the whole partition at once.

The expansion hurts when Spark must **hold** the data:

| Operation | Why the full size matters |
|---|---|
| Sort | Needs the rows in memory to sort them (or spills to disk) |
| Hash join / hash aggregation | Builds a hash table in memory |
| `cache()` | Stores the decompressed rows |
| `collect()`, broadcast | Pulls everything to the driver |

This is why a 150 MB Parquet table can crash the driver when broadcast. See [Joins](joins.md).

## Part 3: shuffle partitions (the 200)

After a shuffle, Spark uses `spark.sql.shuffle.partitions` partitions, **200 by default**, whatever the data size.

### When 200 is wrong

| Shuffle data | ÷ 200 | Per task | What goes wrong |
|---|---|---|---|
| 500 MB | 200 | **2.5 MB** | Too many: starting each task costs more than the work, and writing produces 200 tiny files |
| 2 TB | 200 | **10 GB** | Too few: each task spills to disk, slows down from memory pressure (GC), or runs out of memory |

### Choosing the number

**Target about 128–200 MB of shuffle data per partition:**

```
partitions ≈ shuffle data size ÷ 128 MB
2 TB ÷ 128 MB ≈ 16,000
```

Rounding to a multiple of the core count helps tasks finish in even waves.

**With AQE on (the default since Spark 3.2):** set a generous number, and AQE **merges** small partitions at runtime, so 500 MB doesn't become 200 tiny tasks. AQE merges; it doesn't split a normal partition that is too big, so for 2 TB you still need to raise the number.

```python
spark.conf.set("spark.sql.shuffle.partitions", 16000)
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.coalescePartitions.enabled", "true")
```

## Putting it together: one job traced

```python
df = spark.read.parquet("s3://bucket/orders/")      # 10 GB on disk
result = (df.filter(df.status == "completed")
            .groupBy("customer_id")
            .agg(F.sum("amount").alias("total")))
result.write.parquet("s3://bucket/out/")             # the action
```

| | Stage 1 | Stage 2 |
|---|---|---|
| What it does | Read, filter, **partial sum per customer** in each task, write shuffle files | Read shuffle files, final sum, write output |
| Tasks | ~80 (10 GB ÷ 128 MB) | 200, or fewer if AQE merges them |
| Boundary | The `groupBy` shuffle | |

- **1 job**, because there is one action (`write`).
- **2 stages**, because there is one shuffle.
- Stage 1 already adds up amounts per customer inside each task (**partial aggregation**), so it shuffles far fewer rows than it read.

## When it goes wrong

| Symptom | Likely cause |
|---|---|
| One task in the read stage, 39 cores idle | A single gzip (or other non-splittable) file |
| Read stage has many tasks that finish instantly | Large Parquet row groups: most tasks get no row group |
| Thousands of tiny output files | Too many shuffle partitions without AQE, or writing straight after a big shuffle |
| Tasks spilling GBs to disk after a `groupBy` | Too few shuffle partitions for the data size |

## Interview questions

<details><summary>10 GB of Parquet, default settings: how many read tasks?</summary>

About 80 (10 GB ÷ 128 MB, from `spark.sql.files.maxPartitionBytes`). Parquet row groups can make some tasks empty, and on a very large cluster Spark may use smaller splits so every core gets work.
</details>

<details><summary>The same 10 GB as one gzip CSV?</summary>

One task, because gzip can't be split. One core does all the work and the rest sit idle. Repartitioning after the read doesn't speed up the read. Convert the file once to Parquet, or get the producer to send many smaller files.
</details>

<details><summary>Does a 128 MB split need 128 MB of memory?</summary>

The 128 MB is compressed, on disk; in memory it can be several times bigger. But scanning, filtering and writing stream rows in batches, so it's rarely a problem. It matters for sorts, hash tables, cache, collect and broadcast.
</details>

<details><summary>When is 200 shuffle partitions wrong, and how do you pick a number?</summary>

Too many for small data (500 MB ÷ 200 = 2.5 MB tasks: overhead and tiny files). Too few for big data (2 TB ÷ 200 = 10 GB tasks: spill, GC pressure, OOM). Aim for about 128–200 MB per partition, so 2 TB needs about 16,000. With AQE on, set it high and let AQE merge small partitions.
</details>

## Remember

- Read tasks ≈ size on disk ÷ **128 MB**. One gzip file = **one** task.
- Fix non-splittable input **at the source**. `repartition` after the read doesn't speed up the read.
- 128 MB on disk can be 3–10× bigger in memory. It matters when Spark must **hold** data (sort, hash, cache, broadcast).
- Shuffle partitions: aim for **~128–200 MB each**, and state the maths with numbers.
- AQE **merges** small partitions; it doesn't fix too-few partitions for you.
