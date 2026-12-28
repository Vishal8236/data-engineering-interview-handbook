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

---

## S5. "I ran five transformations and the Spark UI shows no jobs." Why?

**Question:** A teammate runs `spark.read.parquet(...)`, then `filter`, `withColumn`, `select` and `groupBy().agg()`. The Spark UI's Jobs tab is empty. Is Spark broken?

**What the interviewer is testing:** **lazy evaluation**: transformations vs actions.

<details><summary>Model answer (15 seconds)</summary>

"No. Transformations are lazy: Spark only records them in a logical plan. Nothing runs until an action like count, show, collect or write asks for a result. Then the optimizer plans the whole chain at once, which is what lets it push filters down and prune columns."
</details>

<details><summary>Detailed explanation</summary>

| Transformations (lazy, return a DataFrame) | Actions (run a job, return a result) |
|---|---|
| `filter`, `select`, `withColumn`, `join`, `groupBy().agg()`, `orderBy`, `repartition` | `count()`, `show()`, `collect()`, `take()`, `write...`, `foreach()` |

**Why lazy is good:** seeing the whole chain lets Catalyst optimise it: push `filter` into the Parquet scan (predicate pushdown), read only the columns used (column pruning), merge projections, choose join types.

**Analogy:** writing a shopping list (transformations) vs actually going to the shop (action). The list can be reorganised by aisle before you go.

**Small exceptions:** reading can start a tiny job on its own: `inferSchema=true` on CSV scans the data, and listing a very large number of files can run a parallel listing job.
</details>

**Common mistakes:** thinking `cache()` is an action (it's lazy too: see S16); calling `count()` "just to check", which runs the whole pipeline.

---

## S6. How many jobs, stages and tasks?

**Question:** `spark.read.parquet("10 GB").filter(...).groupBy("country").agg(sum("amount")).write.parquet(...)` with default settings. How many jobs, stages and tasks? Then: what changes if you add `coalesce(1)` before the `groupBy`?

**What the interviewer is testing:** jobs come from actions, stages are cut at shuffles, tasks equal partitions.

<details><summary>Model answer (30 seconds)</summary>

"One action, the write, so one job. groupBy needs a shuffle, which cuts it into two stages: read plus filter plus partial aggregation, then final aggregation plus write. Stage 1 has about 80 tasks, 10 GB divided by 128 MB splits; stage 2 has spark.sql.shuffle.partitions, 200, unless AQE merges them into fewer. The filter is narrow, so it adds no stage. With coalesce(1) before the groupBy, the first stage runs as a single task, because coalesce doesn't shuffle and gets merged into that stage; stage 2 is still 200 or what AQE leaves."
</details>

<details><summary>Detailed explanation</summary>

**The three rules**

| Unit | Created by | Here |
|---|---|---|
| **Job** | Each action | `write` → **1** |
| **Stage** | A new one at every **shuffle** (wide transformation) | `groupBy` → **2** |
| **Task** | One per partition in the stage | Stage 1: **~80**; stage 2: **200** (or fewer with AQE) |

**Stage 1:** scan → filter → partial `sum` per country → write shuffle files. 10,240 MB ÷ 128 MB (`spark.sql.files.maxPartitionBytes`) = 80 read tasks (on a large cluster the split can be smaller so every core gets work).
**Stage 2:** fetch shuffle blocks → final `sum` → write output. `spark.sql.shuffle.partitions` = 200; AQE (on by default since 3.2) merges small partitions, so with only ~200 countries you might see a handful of tasks.

**UI note:** with AQE, each shuffle stage is submitted separately, so one query can show **more than one job id** in the Jobs tab. Count stages in the **SQL tab** plan to be sure.

**coalesce(1) before groupBy:** `coalesce` reduces partitions **without** a shuffle, so it's executed **inside** the preceding stage: the whole 10 GB read now runs as **1 task**. That's why `coalesce(1)` is dangerous anywhere except right before a tiny final write.
</details>

**Common mistakes:** counting `filter` as a stage; saying "one task per file"; forgetting AQE changes the task count.

**Deeper:** [Partitions, read tasks and shuffle sizing](../02-spark/partitions-read-tasks-and-shuffle-sizing.md), [repartition vs coalesce](../02-spark/repartition-vs-coalesce.md)

---

## S7. Why is a shuffle expensive?

**Question:** Everyone says "avoid shuffles". What actually happens during a shuffle that makes it slow?

**What the interviewer is testing:** that you know the shuffle's **mechanics**: disk, network, serialization, and the stage barrier.

<details><summary>Model answer (20 seconds)</summary>

"In a shuffle, every map task serializes its rows, splits them by target partition, and writes shuffle files to local disk. Then every reduce task fetches its piece from every map task over the network and deserializes it. So you pay serialization, disk writes and reads, network transfer and often sorting and spill, and the next stage can't start until all map tasks finish. One skewed partition then holds up the whole stage."
</details>

<details><summary>Detailed explanation</summary>

**The two sides**

1. **Map side (end of stage 1):** each task computes the target partition for every row (`hash(key) % 200`), serializes the rows, sorts them by partition id (spilling to disk if needed), and writes **one shuffle file + index** to local disk.
2. **Reduce side (start of stage 2):** each of the 200 tasks fetches its block from **every** map task: 80 map tasks × 200 reducers = 16,000 small network fetches. Then it deserializes and processes.

**Where the cost comes from**

| Cost | Why |
|---|---|
| Serialization / deserialization | Rows become bytes and back (CPU) |
| Disk | Shuffle files are written and read, plus spill |
| Network | Data crosses machines |
| Many small fetches | M × R blocks |
| **Barrier** | Stage 2 waits for the **slowest** map task |
| Skew | One reduce partition can get most of the data |

**How to shuffle less:** filter and select columns **before** wide operations; let partial aggregation shrink data (S8); broadcast small join sides (S12); reuse an existing partitioning (bucketing, or a join after a groupBy on the same key).
</details>

**Common mistakes:** "it's just network" (disk and CPU are big too); not mentioning the stage barrier.

---

## S8. What does Spark do before the shuffle in a `groupBy().sum()`? And does skew hurt it?

**Question:** `df.groupBy("country").agg(sum("amount"))` on 1 billion rows, where one country has 60% of the rows. What happens before the shuffle, and does the hot country cause a slow task?

**What the interviewer is testing:** **partial (map-side) aggregation**, and why it protects sum/count from skew.

<details><summary>Model answer (30 seconds)</summary>

"Spark does a partial aggregation in each map task first: HashAggregate with partial_sum, so each task sends at most one row per country to the shuffle, then a final aggregate adds the partial sums. That's why skew barely hurts a sum: the hot country produces one partial row per map task, maybe a few hundred rows in total reaching the final task, not 600 million. It's different for aggregates that can't shrink, like collect_list, or for windows and joins."
</details>

<details><summary>Detailed explanation</summary>

**The physical plan** (abbreviated `df.explain()`):

```
HashAggregate(keys=[country], functions=[sum(amount)])              <- final
+- Exchange hashpartitioning(country, 200)                          <- shuffle
   +- HashAggregate(keys=[country], functions=[partial_sum(amount)]) <- partial, before shuffle
      +- FileScan parquet [country, amount]
```

**Tiny example:** 2 map tasks, rows for IN and US.

| Map task | Rows it read | Sends to shuffle |
|---|---|---|
| 1 | IN 10, IN 20, US 5 | (IN, 30), (US, 5) |
| 2 | IN 40, US 1, US 2 | (IN, 40), (US, 3) |

Final: IN = 30 + 40 = 70, US = 8. The shuffle carried **4 rows**, not 6. At scale: 80 map tasks × ~200 countries = at most 16,000 rows shuffled instead of 1 billion.

**Why skew doesn't hurt much here:** the hot country sends **one** partial row per map task. The final task for it adds up ~80 numbers.

**When partial aggregation doesn't help:** `collect_list`/`collect_set` (the data doesn't shrink: S10), exact `countDistinct` on a high-cardinality column, **window functions** (S9), and **joins** (S3).
</details>

**Common mistakes:** "the hot key goes to one task, so it's slow" (true for joins and windows, mostly not for sum); not knowing the word "partial aggregation" / "map-side combine".

**Deeper:** [Skew: groupBy vs join](spark-questions.md#s3-one-task-out-of-200-runs-for-40-minutes-skew-in-groupby-vs-join)

---

## S9. Why can't a window function pre-aggregate like `groupBy` does?

**Question:** `SUM(amount) OVER (PARTITION BY account ORDER BY ts)` shuffles far more data than `groupBy(account).sum(amount)`. Why?

**What the interviewer is testing:** the difference between "one row per group" and "one row per input row".

<details><summary>Model answer (20 seconds)</summary>

"A groupBy returns one row per key, so each map task can collapse its rows into a partial result before the shuffle. A window returns one row per input row, and each row's value depends on all earlier rows in order, so nothing can be collapsed early. Spark has to shuffle every row to its account's partition, sort, then compute: Exchange, Sort, Window in the plan."
</details>

<details><summary>Detailed explanation</summary>

| | `groupBy(account).sum` | `SUM() OVER (PARTITION BY account ORDER BY ts)` |
|---|---|---|
| Output rows | One per account | **One per input row** |
| Can combine before shuffle? | Yes: partial sums | **No**: each row needs its own running value |
| Rows shuffled | ~ map tasks × keys | **All rows** |
| Sort needed? | No (hash aggregate) | **Yes**, within each partition |
| Plan | HashAggregate → Exchange → HashAggregate | Exchange → **Sort** → **Window** |

**Example:** account A's rows are split across two map tasks: (ts1, 100) in task 1 and (ts2, 50) in task 2. The running total at ts2 is 150, but task 2 doesn't know about the 100 in task 1. Only after the shuffle brings both rows together, in order, can Spark compute it.

**Consequence:** a window on a skewed key sends **all** the hot key's rows to one task (see Q5 in the SQL bank, and S18).
</details>

**Common mistakes:** assuming windows get partial aggregation; forgetting the sort.

---

## S10. `collect_list` on a skewed key fails with an executor OOM. Why, and what do you do?

**Question:** `groupBy("user_id").agg(collect_list("event"))`. One user has 50 million events and the job dies with an executor OutOfMemoryError. A `count` on the same grouping works fine. Why the difference?

**What the interviewer is testing:** that partial aggregation shrinks **sum/count** but not **lists**, and that a huge array must fit in memory.

<details><summary>Model answer (30 seconds)</summary>

"Count shrinks to one number per key before the shuffle. collect_list can partially aggregate too, but each partial result is still a list of all the values, so nothing shrinks: all 50 million events end up in one task, and the final result is a single array that has to sit in memory; it can't spill like a sort. Fixes: don't build the list if you only need counts or a sample; cap it with a limit or slice; handle the hot user separately; or keep the data as rows and write it partitioned instead of as one array."
</details>

<details><summary>Detailed explanation</summary>

| Aggregate | Partial result per map task | Size reaching the final task for the hot key |
|---|---|---|
| `count` | one number | ~number of map tasks |
| `sum` | one number | ~number of map tasks |
| `collect_list` | a list of **all** values seen | **all 50M values** |

The final aggregation builds **one array** for the key. Arrays are held in memory as one object, so a 50M-element array (plus the partial lists being merged) blows the task's memory.

**Fixes, cheapest first**
1. **Ask what the list is for.** Often it's counted, deduplicated or sampled later: compute that directly (`count`, `approx_count_distinct`, `max`).
2. **Cap it:** `slice(collect_list(...), 1, 1000)` still collects everything first; better, rank rows with a window/`row_number` and filter `<= 1000` before collecting.
3. **Split the hot keys out:** process users above a threshold separately (and check whether they're bots).
4. **Keep rows, not arrays:** write `(user_id, event)` partitioned by user if a downstream system needs all events.
</details>

**Common mistakes:** "add more executors" (the problem is one task); "salt it" (salting splits the list, but you still need to merge one giant list at the end).

---

## S11. A running balance job got slower every month. What's the design fix?

**Question:** A daily job recomputes every account's running balance over **all history** with a window function. It took 20 minutes a year ago; now one task runs for hours on the biggest account. What would you change?

**What the interviewer is testing:** recognising that some skew is a **design** problem: process incrementally instead of tuning configs.

<details><summary>Model answer (30 seconds)</summary>

"Recomputing all history means the work grows every day, and the biggest account's rows all land in one task. Salting doesn't work for an ordered running sum. The fix is incremental: keep a table of each account's closing balance as of yesterday, and each day process only today's transactions, starting the running sum from that balance. Today's data is small and evenly spread, so the job stops growing, and the hot account is no longer a giant sort."
</details>

<details><summary>Detailed explanation</summary>

**Before:** every day, window over 3 years of rows → shuffle and sort **all** rows; the biggest account (say 300M rows) is one task.

**After:**

```sql
-- balances_eod(account_id, as_of_date, closing_balance): one row per account per day
WITH today AS (
  SELECT t.*,
         SUM(amount) OVER (PARTITION BY account_id ORDER BY txn_ts, txn_id
                           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_today
  FROM txns t
  WHERE txn_date = :run_date
)
SELECT t.*,
       COALESCE(b.closing_balance, 0) + t.running_today AS balance
FROM today t
LEFT JOIN balances_eod b
       ON b.account_id = t.account_id AND b.as_of_date = :run_date - 1;
```

Then append today's closing balance per account to `balances_eod`.

**Trade-offs:** you must handle **late or corrected transactions** (re-run from the affected date forward), and the job must be **idempotent** (overwrite the run date's partition, don't append twice).
</details>

**Deeper:** [Skew and the incremental running balance](../02-spark/skew-incremental-running-balance.md)

---

## S12. Joining 2 TB with 5 MB: which join does Spark pick, and how do you check?

**Question:** `orders` (2 TB) joined with `country_codes` (5 MB) on `country_code`. Default settings. Which join strategy, why, and how do you confirm it?

**What the interviewer is testing:** broadcast hash join, the 10 MB threshold, and reading the plan.

<details><summary>Model answer (20 seconds)</summary>

"Broadcast hash join: the 5 MB side is under the 10 MB autoBroadcastJoinThreshold, so Spark sends a copy of it to every executor and joins each orders partition locally. The 2 TB side is never shuffled. I'd confirm with df.explain() or the SQL tab: BroadcastExchange on the small side and BroadcastHashJoin."
</details>

<details><summary>Detailed explanation</summary>

**Why it's the best choice:** a sort-merge join would shuffle **2 TB** across the network and sort it. A broadcast moves **5 MB × number of executors** and the big table stays where it is.

**How to check** (abbreviated `explain()`):

```
BroadcastHashJoin [country_code], [country_code], Inner, BuildRight
:- FileScan parquet orders [...]
+- BroadcastExchange HashedRelationBroadcastMode(...)
   +- FileScan parquet country_codes [...]
```
In the Spark UI's **SQL tab**, the query graph shows the same nodes, with the broadcast's data size.

**Things that stop the broadcast:** Spark's size **estimate** is wrong (no statistics, or a complex subquery); the small side is the **preserved** side of an outer join (for a LEFT JOIN, Spark can only broadcast the right side); the threshold was lowered or set to −1. Fixes: `broadcast(df)` hint, or let AQE switch to a broadcast at runtime when it sees the real size.
</details>

**Common mistakes:** "sort-merge join, because the table is big" (the small side decides); thinking the hint is always safe (see S1).

**Deeper:** [Joins: broadcast, sort-merge, shuffle hash](../02-spark/joins.md)

---

## S13. In a shuffle hash join, why is the hash table built from the smaller side?

**Question:** In a shuffle hash join, Spark builds a hash table from one side of each partition and streams the other. Why the smaller side?

**What the interviewer is testing:** that the **build side must fit in memory** and the probe side doesn't.

<details><summary>Model answer (15 seconds)</summary>

"The build side is loaded whole into a hash table in the task's memory; the other side is streamed through it row by row. Memory needed depends only on the build side, so you build from the smaller one. The probe side can be any size; it just takes longer."
</details>

<details><summary>Detailed explanation</summary>

Within one partition after the shuffle:
1. **Build:** read all rows of the smaller side's partition into a hash map: `key → rows`.
2. **Probe:** stream the bigger side's rows one at a time; for each row, look up its key (O(1)) and emit matches.

| Side | Held in memory? | Effect of being big |
|---|---|---|
| Build | **Yes, whole partition** | OOM if it doesn't fit |
| Probe | No, streamed | Only slower |

**Analogy:** a cashier checking receipts against a price list pinned to the wall. The list (build) must fit on the wall; the queue of receipts (probe) can be as long as it likes.
</details>

**Deeper:** [Joins: inside a shuffle hash join task](../02-spark/joins.md)

---

## S14. 800 GB × 40 GB: sort-merge or shuffle hash? Which one can OOM?

**Question:** Two large tables, 800 GB and 40 GB, default settings. Which join does Spark use? When would you prefer a shuffle hash join, what can go wrong with it, and what's the first config you change when it fails? Also: a shuffle hash join has a 20 MB build partition and a 50 GB probe partition. Does it OOM?

**What the interviewer is testing:** the default join choice, SHJ vs SMJ trade-offs, and which side causes OOM.

<details><summary>Model answer (30 seconds)</summary>

"With defaults it's sort-merge: 40 GB is far above the broadcast threshold and preferSortMergeJoin is true. Sort-merge sorts both sides and can spill, so it rarely crashes. Shuffle hash skips the sort, so it can be faster when one side is much smaller per partition, but each build partition must fit in a task's memory; if it doesn't, the task OOMs. First fix: more shuffle partitions so each build partition is smaller, or go back to sort-merge. The 20 MB build with a 50 GB probe doesn't OOM, because the probe is streamed; it's just a skewed straggler."
</details>

<details><summary>Detailed explanation</summary>

**Default choice for 800 GB × 40 GB**
1. Broadcast? 40 GB > 10 MB threshold → no.
2. `spark.sql.join.preferSortMergeJoin = true` → **sort-merge join**.

**SMJ vs SHJ after the shuffle**

| | Sort-merge (SMJ) | Shuffle hash (SHJ) |
|---|---|---|
| Work per partition | Sort both sides, then merge | Build a hash table from one side, stream the other |
| Memory | Small: the sort **spills** to disk | **Whole build partition** in memory |
| Typical failure | Slow, heavy spill | **Executor OOM** on a big build partition |
| Faster when | Data is already sorted, or both sides are big | One side clearly smaller per partition; sorting is the main cost |

**Getting SHJ:** a `SHUFFLE_HASH` hint, or `preferSortMergeJoin=false` (then Spark uses it only if the build side is small per partition and at least 3× smaller than the other).

**SHJ OOM, first fix:** raise `spark.sql.shuffle.partitions`. 40 GB ÷ 200 = 200 MB per build partition; ÷ 1,000 = 40 MB. Smaller pieces fit. If one **key** is huge, more partitions won't help (all its rows hash to one partition): that's skew, so salt or isolate the key, or use SMJ.

**20 MB build, 50 GB probe:** no OOM: only the build has to fit; the 50 GB is streamed. But that partition is ~250× bigger than average, so the stage waits on it: the symptom is time, not a crash.
</details>

**Deeper:** [Joins: how Spark chooses the join](../02-spark/joins.md)

---

## S15. 10 GB as Parquet vs 10 GB as one gzip CSV: how many read tasks?

**Question:** Default settings, 40 cores. How many read tasks for 10 GB of Parquet? For a single 10 GB `.csv.gz` file? What's the problem with the second, and how do you fix it?

**What the interviewer is testing:** split size, splittable vs non-splittable compression.

<details><summary>Model answer (30 seconds)</summary>

"Parquet is splittable, so about 10 GB divided by 128 MB, around 80 tasks, and all 40 cores are busy. A gzip file can't be split, because gzip must be decompressed from the start, so the whole 10 GB is one task on one core while 39 sit idle. Repartitioning after the read helps the later stages, but the read itself stays single-threaded. The real fix is at the source: many smaller gzip files, or a splittable format like Parquet; convert once and read Parquet afterwards."
</details>

<details><summary>Detailed explanation</summary>

| Input | Read tasks | Cores busy (of 40) |
|---|---|---|
| 10 GB Parquet | 10,240 ÷ 128 = **80** | 40 |
| 10 GB, one `.csv.gz` | **1** | **1** |
| 10 GB as 100 × 100 MB `.csv.gz` | 100 | 40 |

**Why gzip blocks splitting:** a gzip stream has no points where you can start decompressing in the middle. Spark would have to read from byte 0 to get to byte 5 GB. (Snappy **inside Parquet** is fine: Parquet compresses each block separately.)

**Fixes**

| Fix | Speeds up the read? |
|---|---|
| `.repartition(80)` after reading | **No**: the read is still one task; only later stages get parallel |
| Producer sends many smaller files | **Yes** |
| Convert once to Parquet, read that afterwards | Yes, for every later job |
| bzip2 | Splittable, but slow to decompress |
</details>

**Deeper:** [Partitions, read tasks and shuffle sizing](../02-spark/partitions-read-tasks-and-shuffle-sizing.md)

---

## S16. You call `df.cache()` and open the Storage tab. Is anything cached?

**Question:** `df.cache()` then, before any action, the Storage tab in the Spark UI. What do you see? And what's the difference between `cache()` and `persist()`?

**What the interviewer is testing:** caching is lazy; `cache()` is `persist()` with the default level.

<details><summary>Model answer (20 seconds)</summary>

"Nothing yet: cache is lazy, it only marks the DataFrame. The data is stored the first time an action computes it, and only the partitions that action touched; a show() might cache just a few percent. cache() is persist() with the default level, MEMORY_AND_DISK for DataFrames; persist() lets you pick another level, like DISK_ONLY or a serialized one."
</details>

<details><summary>Detailed explanation</summary>

| Step | Storage tab |
|---|---|
| `df.cache()` | Empty |
| `df.show()` | Partial, e.g. "Fraction cached: 3%" (only the partitions needed for 20 rows) |
| `df.count()` | 100% (every partition computed) |

**Levels** (`persist(StorageLevel.X)`): `MEMORY_AND_DISK` (the DataFrame default; spills what doesn't fit), `MEMORY_ONLY` (the RDD default; recomputes what doesn't fit), `DISK_ONLY`, and serialized / replicated variants.

**When to cache:** the same expensive DataFrame feeds **two or more actions**. **When not to:** used once; or the source is cheap to re-read. Call `unpersist()` when done.
</details>

**Deeper:** [cache vs persist](../02-spark/cache-vs-persist.md), and S4 above for what the cache stores.

---

## S17. You need 10 output files instead of 200: `repartition(10)` or `coalesce(10)`?

**Question:** A job ends with a shuffle (200 partitions) and writes 200 small files. You want 10. `repartition(10)` or `coalesce(10)`? Does the answer change if there's heavy work right before the write?

**What the interviewer is testing:** shuffle vs no shuffle, and that `coalesce` moves into the previous stage.

<details><summary>Model answer (20 seconds)</summary>

"If the stage before the write is light, coalesce(10): it merges partitions without a shuffle. But coalesce has no stage boundary, so if heavy work happens in the same stage, that work now runs on only 10 tasks. Then repartition(10) is better: one extra shuffle, but the heavy work keeps its 200 tasks and the 10 output files come out evenly sized."
</details>

<details><summary>Detailed explanation</summary>

| | `coalesce(10)` | `repartition(10)` |
|---|---|---|
| Shuffle | No | Yes (full) |
| New stage | No: it joins the current stage | Yes |
| Upstream parallelism | **Drops to 10** for the whole current stage | Unchanged |
| Output file sizes | Can be uneven (merges neighbours) | Even |
| Can increase partitions | No | Yes |

**Example:** `big.join(other).withColumn(expensive_udf).coalesce(10).write` → the join's reduce side and the UDF run on **10** tasks. `...repartition(10).write` keeps them on 200 and adds one cheap shuffle of the result.

**Alternative for the write:** AQE's partition coalescing, or `spark.sql.files.maxRecordsPerFile`, or writing with a `partitionBy` that matches the data.
</details>

**Deeper:** [repartition vs coalesce](../02-spark/repartition-vs-coalesce.md)

---

## S18. Sessionizing clickstream at scale: one "user" has 200 million events

**Question:** You sessionize 5 billion events with `LAG` and a running `SUM` per `user_id` (see SQL Q8). One `user_id` has 200 million events (a bot). What happens in Spark, and what do you do?

**What the interviewer is testing:** window skew, and choosing a fix that fits the business meaning.

<details><summary>Model answer (30 seconds)</summary>

"The window shuffles by user_id and sorts each partition, so all 200 million events go to one task, which sorts and scans them while the other tasks finish; the stage waits on it, with heavy spill. Salting doesn't work because sessions need the full ordered history. First I'd question the data: 200 million events is a bot, not a human session, so detect such ids by event rate and filter or route them to a separate, simpler job. If heavy users are legitimate, sessionize per day and stitch sessions that cross midnight in a second, small step."
</details>

<details><summary>Detailed explanation</summary>

**Why it's slow:** plan = Exchange `hashpartitioning(user_id)` → Sort → Window. Hash partitioning sends every event of the bot to **one** partition: one task with 200M rows next to ~25M-row averages.

**Fix options**

| Fix | Works? | Notes |
|---|---|---|
| More shuffle partitions | No | One key still lands in one partition |
| Salting | No | Session boundaries need the full ordered sequence |
| **Detect and separate bots** (events/minute threshold, known bot lists) | **Yes** | Usually the right business answer too: bot traffic pollutes session metrics |
| Partition by `user_id` + `day`, then stitch cross-midnight sessions | Yes | Bounds each task to one day; the stitch step only looks at each user's first and last session of each day |
| Process heavy users in a separate job with more memory | Yes | Keeps the main job fast |

**Before choosing:** check the Spark UI stage page: task duration max vs median, and shuffle read size per task. That confirms it's this one key.
</details>

**Common mistakes:** "salt it"; "add executors" (one task can't use them); not questioning whether a 200M-event user is real.

## S19. "The job took 20 minutes yesterday and 3 hours today. Nobody changed the code."

**Question:** what do you check first, and in what order?

**What the interviewer is testing:** a calm, ordered diagnosis that starts from evidence (what changed, which stage got slow), not a jump to a favourite fix.

<details><summary>Model answer (30 seconds)</summary>

"First I'd confirm what changed in the **input**: size, row count and **number of files** vs yesterday. Then in the Spark UI I'd **compare today's run with yesterday's stage by stage**, find the stage that got slow, and read its task metrics. Max task time far above the median means **skew**, so I'd find the hot key (often NULL). **Spill** or high **GC time** means partitions are too big for memory. I'd check the SQL tab for a **plan change**, like a broadcast join that became sort-merge because a table grew. Last, the **cluster**: executor count, node type, autoscaling, other jobs sharing it."
</details>

<details><summary>Detailed explanation</summary>

"No code change" does not mean "nothing changed". The usual suspects, each with where to look:

| Suspect | Where to look | What you'd see |
|---|---|---|
| More data | source table / input size in the stage | 10 GB yesterday, 100 GB today |
| Many small files | file count in the input path, stage input | same 10 GB, 80 files -> 50,000 files (see S20) |
| Skew | stage page: task duration and shuffle read, max vs median | 199 tasks done in 1 min, 1 task 2 hours |
| Spill / GC | task metrics: Spill (Memory/Disk), GC time | spill in every task -> partitions too big (see S21) |
| Plan change | SQL tab: join operators today vs yesterday | `BroadcastHashJoin` yesterday, `SortMergeJoin` today |
| Cluster | Executors tab, cluster events | 10 executors yesterday, 4 today; spot nodes lost |

**Find the slow stage before fixing anything.** Example: the stage-by-stage comparison shows stage 7 went from 2 minutes to 2.5 hours, and everything else is the same. Now you only investigate stage 7.

**Confirm the skewed key before salting:** if the hot key is NULL or `-1`, filter it or handle it separately; salting a NULL key is wasted work.
</details>

**Common mistakes:** jumping to "add executors" or "salt it" before finding the slow stage; forgetting file count, plan changes and cluster changes.

## S20. Same 10 GB, but 50,000 small files instead of 80. Why is it slower?

**Question:** yesterday 80 Parquet files of ~128 MB; today 50,000 files of ~200 KB, same total size. Why is the job much slower, and how do you fix it?

**What the interviewer is testing:** that you know the cost is **per file**, and how Spark packs small files into read tasks.

<details><summary>Model answer (15 seconds)</summary>

"The cost is per file, not per byte. The driver lists 50,000 objects, and every file needs its own request and a Parquet footer read, which takes far longer than reading 200 KB. Spark packs about 30 small files per task (128 MB max, 4 MB open cost per file), so it's about 1,700 slow tasks instead of 80. Fix it at the source: compact to about 128 MB–1 GB files, or make the writer produce fewer files."
</details>

<details><summary>Detailed explanation</summary>

**Analogy:** moving 10 kg of rice as one bag (one trip) vs 50,000 tiny packets (all the time goes on picking up and opening packets).

1. **Listing (driver):** before any task runs, the driver lists every file and its size. On S3/ADLS that's network API calls: trivial for 80, slow for 50,000. The file metadata also sits in driver memory.
2. **Opening (executors):** each file is a separate request plus a read of the Parquet footer (the metadata block at the end of the file) before any data. Each request costs tens of milliseconds; reading 200 KB is almost free.
3. **Packing math (Spark does not make 50,000 tasks):** files are packed into read tasks of up to `spark.sql.files.maxPartitionBytes` (128 MB), and each file is counted as at least `spark.sql.files.openCostInBytes` (4 MB) extra:
   - each file "costs" 0.2 + 4 = 4.2 MB
   - 128 / 4.2 ≈ 30 files per task
   - 50,000 / 30 ≈ **1,700 tasks** vs 80 yesterday
4. **Worse skipping:** tiny files have tiny row groups and statistics, so less data can be skipped and there is more metadata to read.

**Fixes, in order:**
1. Fix the producer (often a streaming job or a writer with too many output partitions).
2. Compact: Delta `OPTIMIZE`, Iceberg `rewrite_data_files`, or read and rewrite with fewer partitions. Target ~128 MB–1 GB files.
3. Stopgap: after reading, `coalesce` so the rest of the job doesn't carry ~1,700 small partitions (it does not remove the open cost).
</details>

**Common mistakes:** "one task per file" (Spark packs them); blaming data size; only fixing the reader when the writer creates the problem.

## S21. Spill (Memory) 40 GB, Spill (Disk) 8 GB. What is spill, and how do you fix it?

**Question:** what is spill, why are the two numbers different, and (200 tasks, 400 GB shuffle read) give two fixes with the numbers.

**What the interviewer is testing:** the mechanism (sorted runs, then a merge), deserialized vs serialized size, and memory **per task**, not per executor.

<details><summary>Model answer (30 seconds)</summary>

"Spill is when a task's execution memory for sort, aggregation or join buffers fills up, so it writes sorted chunks to local disk and merges them at the end. Memory spill is the deserialized object size, disk spill is the serialized, compressed size, so 40 GB becomes 8 GB. With 400 GB over 200 tasks each task reads 2 GB of compressed shuffle data, roughly 10 GB as objects, so it spills. Fix 1: about 3,200 shuffle partitions so each task gets ~128 MB. Fix 2: more memory per task: bigger executors or fewer cores per executor. If only a few tasks spill, it's skew, and more partitions won't help."
</details>

<details><summary>Detailed explanation</summary>

**How spill works (one task):**
1. Fill the in-memory buffer with rows.
2. Buffer full: sort that chunk, write it to local disk as one sorted file (a "run").
3. Empty the buffer, keep reading input.
4. At the end, merge-read all the runs.

**Analogy:** sorting exam papers on a small desk: when the desk is full, sort that pile and put it on the floor; start a new pile; at the end merge all the floor piles.

It's per task, not "the executor is full": a task can spill while the executor still has free memory.

**Why 40 GB vs 8 GB:** in memory, Spark SQL keeps rows **uncompressed** in its binary row format (`UnsafeRow`: every field padded to an 8-byte slot, plus a null bitmap and a pointer array used for sorting). On disk the same rows are compressed (LZ4 by default). The ratio depends on the data (wide strings and repeated values compress well); here the UI shows 5×.

**Fix 1: more shuffle partitions**
- now: 400 GB / 200 = **2 GB per task** (compressed) ≈ 10 GB in memory
- target: 400 × 1024 / 128 ≈ **3,200 partitions** -> 128 MB per task ≈ 640 MB in memory
- with AQE: set a high starting number and let AQE coalesce small partitions

**Fix 2: more memory per task**
- per task ≈ (executor memory − 300 MB) × 0.6 (`spark.memory.fraction`, shared by execution and storage) / cores per executor
- 16 GB, 4 cores: (16 − 0.3) × 0.6 / 4 ≈ **2.4 GB per task**
- 16 GB, 2 cores: ≈ **4.7 GB per task** (trade-off: fewer tasks in parallel)

**Also:** spill in only a few tasks = **skew** (see S3); select only needed columns and filter before the shuffle so less data moves.
</details>

**Deeper:** [Spill](../02-spark/spill.md)

**Common mistakes:** "executor memory is full"; thinking the leftover input waits on disk; answering only the first part; "add memory" without memory-per-task math; missing skew.
