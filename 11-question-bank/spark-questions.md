# Spark interview questions (scenario bank)

Real-style scenario questions, each with a model answer and a full explanation. Try to answer aloud **before** opening the answer. Topic pages go deeper; each question links to its page.

How to answer any Spark scenario: **what is happening → why (the mechanism) → what you'd check first → fixes in order → trade-off.**

---

## S1. A 150 MB broadcast crashes the driver

**Question:** A teammate adds a `broadcast()` hint on a 150 MB Parquet table in a join, and the job fails with a driver `OutOfMemoryError`. Why did it fail, and what would you do about it, in order?

**What the interviewer is testing:** do you know the broadcast data path goes **through the driver**, that on-disk size is not in-memory size, and can you order fixes from cheapest to most expensive?

<details><summary>Model answer (30 seconds)</summary>

"Broadcast collects the small table to the driver, builds a hash table, serializes it and ships a copy to every executor. 150 MB of compressed Parquet can be 1 GB+ in memory, and at peak the driver holds the rows, the hash table and the serialized copy together, so it runs out of memory. The default auto-broadcast threshold is 10 MB for that reason, and a hint overrides it. I'd confirm it in the plan, then prune columns and filter rows on the small side; if it's still big, remove the hint and let AQE or a sort-merge join handle it. Raising driver memory is the last resort because it breaks again when the table grows."
</details>

<details><summary>Detailed explanation</summary>

**1. The data path of a broadcast join**

1. Executors read the small table and send its rows **to the driver** (like a `collect()`).
2. The driver builds an in-memory **hash table** (key → rows).
3. The driver **serializes** it and splits it into chunks.
4. Executors fetch the chunks (peer to peer) so every executor has a full copy.
5. Each task joins its piece of the big table against the local hash table. The big table never moves.

At the peak of steps 1–3 the driver holds **three things at once**: the collected rows, the hash table, and the serialized copy.

**2. Why 150 MB is much more than 150 MB**

Parquet on disk is **columnar, encoded and compressed** (dictionary encoding, run-length encoding, Snappy). In memory, Spark holds decoded rows plus object and hash-table overhead. A 5–10× expansion is common:

| Stage | Rough size |
|---|---|
| Parquet on disk | 150 MB |
| Decoded rows in memory | ~750 MB – 1.5 GB |
| + hash table + serialized copy on the driver | 2–3 GB+ at peak |

A driver with 2–4 GB of heap fails.

**3. Why the 10 MB default exists**

`spark.sql.autoBroadcastJoinThreshold` defaults to **10 MB** (estimated size). Spark only auto-broadcasts tables it believes are tiny. A `broadcast()` hint **bypasses** that safety check.

**4. What to check first**

Run `df.explain()` or open the Spark UI **SQL tab**: look for `BroadcastExchange` / `BroadcastHashJoin` on the 150 MB side and check the driver logs for the OOM. Confirm the cause before changing anything.

**5. Fixes, cheapest first**

| Order | Fix | Why it helps |
|---|---|---|
| 1 | **Select only needed columns** on the small side | Fewer columns → much smaller rows |
| 2 | **Filter rows** before the join (push down `WHERE`) | Fewer rows to collect |
| 3 | **Remove the hint**; let Spark / AQE choose (sort-merge join) | No driver collection at all; scales with data |
| 4 | Raise `spark.driver.memory` / `spark.driver.maxResultSize` | Works today, breaks when the table grows: last resort |
</details>

**Common mistakes:** saying "the executors run out of memory" (it's the driver); quoting the threshold as 20–30 MB (it's 10 MB); jumping straight to "increase driver memory".

**Follow-ups:** *When is broadcasting a 150 MB table fine?* (Big driver and executors, the table shrinks after pruning, and you've measured it.) *How does Spark estimate size?* (From file sizes and statistics; it can be wrong, which is why AQE re-plans at runtime using actual shuffle sizes.)

**Deeper:** [Joins: broadcast, sort-merge, shuffle hash](../02-spark/joins.md)

---

## S2. When are 200 shuffle partitions wrong?

**Question:** A job does a `groupBy` with the default 200 shuffle partitions. When is 200 the wrong number? Give one too-many case and one too-few case, with numbers, and say how you'd pick the right count.

**What the interviewer is testing:** can you reason with numbers, do you know what each failure looks like, and do you know what AQE does and doesn't fix?

<details><summary>Model answer (30 seconds)</summary>

"200 is only right by accident. Too many: a 500 MB shuffle over 200 partitions gives 2.5 MB tasks, so scheduling overhead dominates and a write produces 200 small files; AQE coalescing usually fixes that. Too few: a 2 TB shuffle over 200 is 10 GB per task, so you get spill to disk, GC pauses, possible OOM and stragglers, and AQE won't split those for a groupBy. I size it from the shuffle write bytes in the Spark UI divided by about 128–200 MB, rounded up to a multiple of total cores."
</details>

<details><summary>Detailed explanation</summary>

**1. What `spark.sql.shuffle.partitions` controls**

After a shuffle (`groupBy`, `join`, `distinct`, window), the next stage has this many partitions, so this many tasks. The default is **200**, whatever the data size.

**2. Too many: small shuffle**

Shuffle write = 500 MB → 500 / 200 = **2.5 MB per task**.

- Each task has a fixed cost (scheduling, launching, reading many tiny shuffle blocks). With 2.5 MB of work, that cost is most of the runtime.
- Every map task writes a block for every reducer: 100 map tasks × 200 reducers = 20,000 tiny blocks.
- If the stage writes output: **200 small files**, which slows every future reader.
- **AQE helps here:** with `spark.sql.adaptive.coalescePartitions.enabled` (on by default since Spark 3.2), Spark merges small shuffle partitions at runtime toward a target size.

**3. Too few: big shuffle**

Shuffle write = 2 TB → 2,000,000 MB / 200 = **10 GB per task**.

- Task memory is a slice of executor memory (often a few GB), so the task **spills** to disk: sort and aggregate in chunks, write, read back, merge.
- Large objects bring long **GC pauses**; worst case **executor OOM** and task retries.
- A few slow tasks hold up the stage (**stragglers**).
- **AQE doesn't fix this:** it can merge small partitions but does not split big ones (skew splitting only applies to joins). Raise the number yourself.

**4. How to pick the number**

Use the **shuffle write size** (Spark UI → Stages → Shuffle Write), not the input size: filters, column pruning and partial aggregation can make the shuffle much smaller than the input.

```
total_cores = executors × cores_per_executor
raw         = shuffle_bytes / target_size        (target ≈ 128–200 MB)
partitions  = ceil(raw / total_cores) × total_cores
```

Example: 40 cores, 52 GB shuffle → 53,248 / 128 = 416 → ceil(416 / 40) = 11 waves → **440**.

Why round to a multiple of cores: 416 tasks on 40 cores = 10 full waves + a last wave of 16 tasks with 24 cores idle. 440 tasks = 11 full waves of slightly smaller (~121 MB) tasks. Same number of waves, no near-empty wave.

Analogy: a 40-seat bus carrying 416 people makes 10 full trips plus one trip with 16 people; better to make 11 full trips with lighter bags.
</details>

**Common mistakes:** sizing from input size; changing the setting in the "too few" example instead of growing the data; forgetting small output files; claiming AQE fixes both directions.

**Follow-ups:** *Where do you see shuffle size?* (Stage page: Shuffle Write / Shuffle Read, plus Spill (memory) and Spill (disk) columns.) *What does spill look like in the UI?* (Non-zero "Spill (disk)" on tasks, long task times.)

**Deeper:** [Partitions: read tasks, file formats and shuffle sizing](../02-spark/partitions-read-tasks-and-shuffle-sizing.md)

---

## S3. One task out of 200 runs for 40 minutes (skew in groupBy vs join)

**Question:** A `groupBy("customer_id").agg(...)` stage has 199 tasks finishing in 1 minute and one running for 40 minutes. What do you check first? How does fixing skew in a **groupBy** differ from fixing it in a **join**, and does AQE help in each?

**What the interviewer is testing:** a diagnosis-first habit, knowing that AQE skew handling is for joins only, and knowing how salting works differently for aggregations and joins.

<details><summary>Model answer (30 seconds)</summary>

"First I confirm skew in the Spark UI (max vs median task duration and shuffle read), then count rows by key to find the hot key; often it's NULL or a default value. For a groupBy, AQE doesn't split skew, so I salt: aggregate by key plus salt, then aggregate again by key, which works for combinable aggregations like sum and count. For a join, AQE skew join splits the skewed partition automatically; if that's not enough, I salt the big side and explode the small side across all salt values, or broadcast the small side if it fits."
</details>

<details><summary>Detailed explanation</summary>

**1. Why one task is slow**

A shuffle sends every row with the same key to the **same partition**. If one `customer_id` has 50 million rows and the others have thousands, one task gets 50 million rows. The stage can't finish until that task does.

**2. Check first**

1. Spark UI → stage → **Summary Metrics**: compare Max vs Median for Duration and Shuffle Read Size. Max ≫ median = skew. (If all tasks are slow, it's not skew.)
2. Find the hot key:
   ```python
   df.groupBy("customer_id").count().orderBy(F.desc("count")).show(10)
   ```
3. Common culprits: `NULL`, `-1`, `"UNKNOWN"`, a test account, one huge merchant.

**3. A sharper clue: map-side combine**

`sum`, `count`, `min` and `max` do **partial aggregation before the shuffle**: each map task sends one partial row per key, not millions. So with `sum` the hot task usually isn't that slow. A 40-minute task points at an aggregation that **can't be combined early**: `collect_list`, `collect_set`, a UDF aggregation, or exact `countDistinct`.

**4. Fixing skew in a groupBy: two-stage salted aggregation**

AQE does **not** split skewed partitions for aggregations.

```python
from pyspark.sql import functions as F
N = 10
salted = df.withColumn("salt", (F.rand() * N).cast("int"))

partial = (salted.groupBy("customer_id", "salt")
                 .agg(F.sum("amount").alias("part_sum")))    # step 1: hot key spread over N tasks

result  = (partial.groupBy("customer_id")
                  .agg(F.sum("part_sum").alias("total")))     # step 2: combine N partials per key
```

- Works for **combinable** aggregations: sum, count, min, max. For average, carry sum and count, then divide at the end.
- Exact distinct counts need care (dedupe on key + value first).
- **NULL key:** filter it out only if the business allows; otherwise aggregate the NULL rows separately and `union` them back.

**5. Fixing skew in a join**

| Fix | How it works |
|---|---|
| **AQE skew join** (`spark.sql.adaptive.skewJoin.enabled`, on by default) | At runtime Spark spots a partition much bigger than the median, **splits** it into pieces and **replicates** the matching partition of the other side to each piece. Automatic for sort-merge joins |
| **Salt the join** | Big side: add a random salt 0..N-1. Small side: **explode** each row into N copies, one per salt. Join on (key, salt) |
| **Broadcast** the small side | No shuffle, so no skewed partition |
| **Isolate the hot key** | Join the hot key separately (often with broadcast), the rest normally, then `union` |

Salting a join in code:
```python
big   = big.withColumn("salt", (F.rand() * N).cast("int"))
small = small.withColumn("salt", F.explode(F.array([F.lit(i) for i in range(N)])))
joined = big.join(small, ["customer_id", "salt"])
```

**6. Summary**

| | groupBy skew | join skew |
|---|---|---|
| AQE helps? | **No** | **Yes** (skew join) |
| Salting | Two-stage aggregation | Salt big side + explode small side |
| Other options | Filter / separate NULLs | Broadcast, isolate hot key |
</details>

**Common mistakes:** saying "AQE fixes skew" without saying joins only; salting a groupBy with only one aggregation step (gives N rows per key); forgetting to explode the other side in a salted join (rows lose their matches).

**Follow-ups:** *What is a good N?* (Enough to bring the hot key near the median partition size; 10–100 typically; bigger N means more rows on the exploded side.) *How do you fix skew in a window function?* (No AQE help; reduce data first, or split the hot key, or process incrementally.)

**Deeper:** [Skew and the incremental running balance](../02-spark/skew-incremental-running-balance.md)

---

## S4. What does `df.cache()` actually store?

**Question:** What storage level does `df.cache()` use for a DataFrame, and how is that different from `rdd.cache()`?

**What the interviewer is testing:** precise knowledge of defaults and the reason behind them.

<details><summary>Model answer (15 seconds)</summary>

"DataFrame `cache()` uses MEMORY_AND_DISK: partitions that don't fit in memory spill to disk. RDD `cache()` uses MEMORY_ONLY: partitions that don't fit are dropped and recomputed. DataFrames default to disk because recomputing means re-running the whole query plan. In PySpark 3.x it shows as MEMORY_AND_DISK_DESER."
</details>

<details><summary>Detailed explanation</summary>

| Call | Default level | If memory is full |
|---|---|---|
| `rdd.cache()` | `MEMORY_ONLY` | Partition not stored; **recomputed** from lineage when needed |
| `df.cache()` | `MEMORY_AND_DISK` (PySpark 3.x displays `MEMORY_AND_DISK_DESER`) | Partition **written to local disk**, read back later |
| `df.persist(level)` | Whatever you choose | Depends on the level |

- `cache()` is just `persist()` with the default level.
- **Lazy:** nothing is stored until an action runs. `count()` fills every partition; `show()` or `take(1)` only cache the partitions they read.
- Check the **Storage** tab in the Spark UI to see the fraction cached and its size.
- Call `unpersist()` when done, or the cache holds executor memory that later stages could use.
- `DESER` = kept as deserialized objects (fast to use, bigger); `_SER` levels store bytes (smaller, CPU to decode).
</details>

**Common mistakes:** "cache is memory only" (true for RDDs, not DataFrames); expecting `cache()` to run immediately.

**Deeper:** [cache() vs persist()](../02-spark/cache-vs-persist.md)
