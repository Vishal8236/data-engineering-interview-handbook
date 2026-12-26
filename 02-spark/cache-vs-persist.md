# cache() vs persist()

> **In one line:** both tell Spark "keep this DataFrame after you compute it, so you don't compute it again". `cache()` uses the default storage level (memory, spilling to disk); `persist()` lets you choose the level. Neither does anything until an **action** runs.

## Why should I care?

Caching is one of the first tuning tools people reach for, and one of the most misused. Interviewers check three things: that you know caching is **lazy**, what the **default** is, and **when not** to cache.

## Words used on this page

| Word | Meaning |
|---|---|
| **Action** | Something that produces a result: `count()`, `write`, `show()`, `collect()` |
| **Lazy** | Spark only records the steps; nothing runs until an action |
| **Lineage** | The recipe of steps Spark would re-run to rebuild a DataFrame |
| **Storage level** | Where cached data lives: memory, disk, or both |
| **Storage tab** | The Spark UI page that lists what is cached and how much |

## The idea (no jargon)

You ask the librarian to keep a copy of a book on your desk. Nothing arrives until you **actually ask to read it**. If you only read chapter 1, only chapter 1 lands on the desk.

- `cache()` is the **fixed menu**: the desk, with overflow onto the shelf behind you.
- `persist()` is **à la carte**: you choose the desk only, the shelf only, or both.

## Step by step

```python
df = spark.read.parquet("s3://bucket/sales/")
df.cache()
```

**Is anything cached now?** **No.** `cache()` only marks the DataFrame. The Storage tab is empty.

| Next line | What gets cached |
|---|---|
| `df.count()` | **Every** partition, because `count()` reads them all |
| `df.show()` or `df.take(1)` | Only the **one or few** partitions needed. The Storage tab shows something like "Fraction cached: 3%" |
| `df.filter(...).count()` | Every partition of `df` (the filter runs after the cached step) |

That's why people write `df.cache(); df.count()`: the `count()` fills the cache on purpose.

## Storage levels

| Level | Where it lives | Use when |
|---|---|---|
| `MEMORY_AND_DISK` | Memory first, the rest on local disk | **The DataFrame default** (`cache()`) |
| `MEMORY_ONLY` | Memory only. What doesn't fit is recomputed when needed | Data that fits easily and is cheap to rebuild. **The RDD default** for `rdd.cache()` |
| `DISK_ONLY` | Local disk only | Data much bigger than memory, when you don't want to push joins and sorts out of memory |
| `..._2` (e.g. `MEMORY_AND_DISK_2`) | Two copies on different executors | Rebuilding is very expensive and executors get lost |

In PySpark, the default may show as `MEMORY_AND_DISK_DESER`. It means the same thing for this purpose.

```python
from pyspark import StorageLevel

df.persist(StorageLevel.DISK_ONLY)
df.count()          # fills it
# ... reuse df several times ...
df.unpersist()      # free the space when done
```

### Worked example
The cluster has about 100 GB available for storage, and the DataFrame is 300 GB in memory.

| Choice | Result |
|---|---|
| `cache()` | ~100 GB in memory, ~200 GB spilled to local disk. It works, but it pushes other cached data out and leaves less room for joins |
| `persist(DISK_ONLY)` | All 300 GB on local disk; memory stays free for joins and sorts |

## When to cache, and when not

**Cache when** the same DataFrame is used by **two or more actions** and is expensive to rebuild:
- an expensive join, reused for several outputs
- iterative work (loops, machine learning) over the same data

**Don't cache when:**
- it's used **once**. Caching then costs extra time and memory for nothing
- it's a plain read of Parquet followed by a filter. Re-reading may be as fast as caching
- memory is already tight. The cache competes with the memory joins and sorts need

## When it goes wrong

| Symptom | Cause |
|---|---|
| Storage tab empty after `cache()` | No action has run yet |
| Only a small fraction cached | The action read only a few partitions (`show`, `take`) |
| Job got slower after adding `cache()` | Cached data used once, or the cache pushed joins into spilling |
| Executors running out of memory over a long job | Old caches never released. Call `unpersist()` |

## Compare with: `checkpoint()`

| | `cache()` / `persist()` | `checkpoint()` |
|---|---|---|
| Where | Executor memory / local disk | Reliable storage (HDFS, S3) |
| Lineage | Kept; lost data can be recomputed | **Cut**; Spark forgets the recipe |
| Survives executor loss | Lost blocks are recomputed from lineage | Yes, read back from storage |
| Use for | Reuse within a job | Very long lineages (iterative jobs) that make plans slow or fragile |

## Interview questions

<details><summary>You call df.cache() and open the Storage tab before any action. Is anything cached?</summary>

No. Caching is lazy: it fills on the first action. Even then, `show()` or `take()` caches only the partitions they read; `count()` caches everything.
</details>

<details><summary>What's the difference between cache() and persist()?</summary>

`cache()` is `persist()` with the default level, which for DataFrames is MEMORY_AND_DISK. `persist()` lets you choose, for example DISK_ONLY when the data is far bigger than executor memory, so caching doesn't take memory from joins and sorts. Both are lazy, and you call `unpersist()` when done.
</details>

<details><summary>When would caching make a job slower?</summary>

When the cached DataFrame is used only once: you pay to store it and never reuse it. Also when the cache fills memory that joins and sorts needed, so they spill to disk.
</details>

## Remember

- `cache()` = `persist()` with the default: **MEMORY_AND_DISK** for DataFrames (MEMORY_ONLY for RDDs).
- Both are **lazy**: nothing is stored until an action, and only the partitions that action touched.
- Cache only what **two or more actions** reuse.
- `unpersist()` when you're done.
