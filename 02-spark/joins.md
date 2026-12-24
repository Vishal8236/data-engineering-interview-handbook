# Spark joins: broadcast, sort-merge, shuffle hash

> **In one line:** to join, Spark must get rows with the same key onto the same machine. **Broadcast** copies the small table everywhere; **sort-merge** and **shuffle hash** move *both* tables by key. They differ in how much of the smaller table must fit in memory.

## Why should I care?

Joins are where most slow or crashing Spark jobs come from. Interviewers love "a 2 TB table joined with a 5 MB table" and "my broadcast crashed the driver", because answering them shows you know **where data actually moves**.

## Words used on this page

| Word | Meaning |
|---|---|
| **Driver** | The "manager" process. It plans and schedules work, and normally doesn't touch data |
| **Executor** | A "worker" process that reads and processes data |
| **Partition** | One piece of a table. One task processes one partition |
| **Shuffle** | Moving rows between executors so that equal keys end up in the same partition |
| **Hash table** | An in-memory lookup: give it a key and it returns the matching rows in O(1) |
| **OOM** | Out of memory: the process crashes |

## The example used throughout

**orders** (the big table)
| order_id | cust_id | amount |
|---|---|---|
| o1 | 3 | 100 |
| o2 | 1 | 50 |
| o3 | 4 | 70 |
| o4 | 3 | 20 |
| o5 | 2 | 90 |
| o6 | 1 | 30 |

**customers** (the smaller table)
| cust_id | name |
|---|---|
| 1 | Asha |
| 2 | Ravi |
| 3 | Meena |
| 5 | Kiran |

```python
orders.join(customers, "cust_id")   # inner join
```

---

## 1. Broadcast hash join

### The idea
The small table is like a **phone book**. Instead of sending 2 TB of orders to wherever the phone book is, **give every worker their own copy of the phone book**. Each worker then looks up its own orders locally.

### Step by step
```
Step 1  Executors read customers (one task per file piece, each piece read ONCE)
                      │
                      ▼
Step 2  DRIVER collects all the customer rows
        and builds a hash table:  {1: Asha, 2: Ravi, 3: Meena, 5: Kiran}
                      │
                      ▼   sent out in chunks (executors also share chunks with each other)
Step 3  Every executor now holds a full copy of the hash table
                      │
Step 4  Each executor reads ITS OWN part of orders straight from storage
        and, for each order row, looks up cust_id in its local copy
          o1(3) → Meena    o2(1) → Asha    o3(4) → no match (dropped: inner join)
```

**The big table never moves.** No shuffle, and it never goes near the driver.

```mermaid
flowchart LR
    S[(customers<br/>small)] --> D[Driver<br/>collect + build hash table]
    D --> E1[Executor 1<br/>copy]
    D --> E2[Executor 2<br/>copy]
    D --> E3[Executor 3<br/>copy]
    B[(orders<br/>big)] -->|its own pieces| E1
    B -->|its own pieces| E2
    B -->|its own pieces| E3
```

### When Spark picks it
- Automatically, when Spark estimates one side is under `spark.sql.autoBroadcastJoinThreshold` (**10 MB** by default).
- When you force it: `orders.join(broadcast(customers), "cust_id")`. **The hint overrides the threshold.**

### When it goes wrong: the 150 MB broadcast ❌
Someone broadcasts a 150 MB (Parquet, on disk) table and the **driver** crashes with `OutOfMemoryError`. Why?

1. The **whole** table is collected **into the driver** (step 2 above).
2. 150 MB of **compressed, columnar** Parquet becomes Java objects plus a hash table in memory: often **5 to 10 times bigger**, so 1 GB or more.
3. The driver often has only 1 to 2 GB, and it's also running everything else.

**Fixes, best first:**
| Fix | Why |
|---|---|
| **Shrink the broadcast side first**: `select` only the join key and needed columns, `filter` the rows | Often turns 150 MB into 20 MB. Still a broadcast, still no shuffle |
| Give the driver more memory (`spark.driver.memory`, and `spark.driver.maxResultSize` if needed) | Quick, but it treats the symptom |
| Remove the hint and keep **AQE** on | AQE checks real sizes at runtime and broadcasts only if it really fits |
| Use sort-merge or shuffle hash instead | Safe, but now the big table is shuffled |

> **Remember:** a broadcast goes **through the driver**, and the size that matters is the size **in memory**, not on disk.

---

## 2. and 3. The shuffle joins: same first step

When neither table is small enough to broadcast, both tables are **shuffled by the join key**, so that every row with `cust_id = 3`, from both tables, lands in the **same partition**.

For simplicity: 2 shuffle partitions, and partition = `cust_id % 2` (real Spark uses a hash of the key).

**Map side (stage 1).** Each executor reads its part and writes shuffle files to its local disk, split by target partition:
```
orders     → P1 (odd ids):  o1(3), o2(1), o4(3), o6(1)     P0 (even ids): o3(4), o5(2)
customers  → P1 (odd ids):  1-Asha, 3-Meena, 5-Kiran        P0 (even ids): 2-Ravi
```

**Reduce side (stage 2).** The task for each partition **fetches** its pieces from every executor over the network:
```
Task P1 gets:  orders o1(3), o2(1), o4(3), o6(1)   +   customers 1-Asha, 3-Meena, 5-Kiran
Task P0 gets:  orders o3(4), o5(2)                 +   customers 2-Ravi
```

The shuffle data goes **executor to executor**. The driver never touches it.

From here the two strategies differ. We follow **P1**.

---

## 2. Sort-merge join (Spark's default for big × big)

### The idea
Two **sorted** attendance lists: walk down both with a finger on each, and match names as you go. Because both lists are sorted, your fingers only ever move **forward**.

### Step by step (partition P1)

**Sort** each side by the key:
```
orders:    [1:o2] [1:o6] [3:o1] [3:o4]
customers: [1:Asha] [3:Meena] [5:Kiran]
```

**Merge** with two pointers:
```
L=1(o2)  R=1(Asha)   equal → output (o2, Asha)
L=1(o6)  R=1(Asha)   equal → output (o6, Asha)
L=3(o1)  R=1(Asha)   L > R → move R forward
L=3(o1)  R=3(Meena)  equal → output (o1, Meena)
L=3(o4)  R=3(Meena)  equal → output (o4, Meena)
orders finished      → stop  (5-Kiran has no order: dropped in an inner join)
```

### Why it's the safe default
At any moment Spark only needs to hold the rows for the **current key** in memory. If the sort is too big for memory, it **spills to disk** and keeps going. Slower, but it rarely crashes.

### In the plan
```
SortMergeJoin [cust_id]
:- Sort [cust_id]
:  +- Exchange hashpartitioning(cust_id, 200)    ← orders shuffled
+- Sort [cust_id]
   +- Exchange hashpartitioning(cust_id, 200)    ← customers shuffled
```

---

## 3. Shuffle hash join

### The idea
Same shuffle, but **no sorting**. In each partition, put the smaller side into a **lookup table**, then run the bigger side's rows past it.

### Step by step (partition P1)

**Build** a hash table from the **smaller** side's partition:
```
{ 1 → Asha,  3 → Meena,  5 → Kiran }
```

**Probe**: stream the bigger side's rows and look each one up (O(1) each):
```
o1(3) → Meena    o2(1) → Asha    o4(3) → Meena    o6(1) → Asha
```

### Inside one task: what's in memory, and what's on disk

The step-by-step above looks simple. Here's what actually happens inside the task for P1, because interviewers often go one level deeper.

#### Both tables' rows for P1 are guaranteed to be in P1

Both tables were shuffled with **the same rule** (`hash(cust_id) % number_of_partitions`) and **the same number of partitions**. So the same key always gets the same partition number in both tables: every `cust_id = 3` row from orders **and** from customers is in P1. A key can never be split across partitions, which is why each task can join on its own without looking at any other partition.

#### The build side is loaded whole; the probe side is streamed from disk

After the shuffle, **both** sides of P1 sit in **shuffle files on the executors' local disks** (see "Map side" above). The task reads them in two different ways:

```
Task for P1 (one core)
  ① BUILD:  fetch customers' P1 blocks → load ALL of them → hash table IN MEMORY
            { 1 → Asha,  3 → Meena,  5 → Kiran }

  ② PROBE:  fetch orders' P1 blocks as a STREAM (local disk, or network from other executors)
            a small buffer at a time, one row at a time:
              o1(3) → look up 3 → output (o1, Meena) → row discarded
              o2(1) → look up 1 → output (o2, Asha)  → row discarded
              ...
            rows not yet read stay in the shuffle files until the stream reaches them
```

At any moment the task's memory holds:

| What | How much |
|---|---|
| The customers hash table for P1 | The **whole** partition, which is why it must fit |
| Orders rows being processed | A **small buffer** of fetched blocks (up to about 48 MB in flight by default, `spark.reducer.maxSizeInFlight`), read row by row |
| Output rows | Passed straight to the next step (write, aggregation...), not collected |

**Analogy:** a cashier checking receipts against a price list. The price list (build side) is small, so it's pinned to the wall for instant lookups. The receipts (probe side) arrive in a queue, one at a time. A longer queue takes more **time**, but needs no more **wall space**.

**Consequence:** the probe side can be **any size**. A 50 GB orders partition doesn't need 50 GB of memory; it just takes longer to read. **Only the build side has to fit.**

#### One hash table per task, not per executor

Each **task** builds its **own** hash table from its own partition. An executor with 4 cores runs 4 tasks at once, so it holds **4 hash tables at the same time**, in the same memory:

```
Executor (one JVM, 16 GB heap, 4 cores)
├── core 1 → task P7  → hash table for P7
├── core 2 → task P8  → hash table for P8
├── core 3 → task P9  → hash table for P9
└── core 4 → task P10 → hash table for P10
```

The tasks **share** the executor's memory for execution (joins, sorts, aggregations):

| Step | Example: 16 GB heap, 4 cores |
|---|---|
| Heap minus ~300 MB reserved, × `spark.memory.fraction` (0.6) | ≈ **9.4 GB** unified pool (execution + cache) |
| With N tasks running, each task gets at most **1/N** of execution memory (and at least about 1/(2N)) | ÷ 4 ≈ **2.3 GB max per task**, less if data is cached |

So "the build partition must fit" really means **it must fit in that task's share**, not in the whole executor. A 500 MB partition hash table is fine; a 4 GB one (from a skewed key, say) makes the task fail, even though the executor has 16 GB.

Compare broadcast: the broadcast table has **one copy per executor**, shared read-only by all its cores.

| | Broadcast hash join | Shuffle hash join |
|---|---|---|
| Hash table covers | The **whole** small table | **One partition** of the smaller side |
| Copies per executor | **One**, shared by all cores | **One per running task** |
| Built by | The **driver**, then shipped | **Each task**, after the shuffle |
| Fails as | Driver OOM, or no executor can hold the copy | **One task** OOMs on an oversized partition |

#### How Spark decides which side is "smaller"

By **estimated size in bytes**, not by row count, and for the **whole table**, not each partition.

| When | What Spark measures |
|---|---|
| Planning time | The plan's `sizeInBytes` estimate: mostly **file sizes**, adjusted for selected columns and filters. With `ANALYZE TABLE ... COMPUTE STATISTICS` and cost-based optimisation on, it uses **row count × average row size** |
| Runtime, with **AQE** | The **actual bytes** each side wrote to the shuffle: real measurements, not guesses |

Bytes, because **memory** is what runs out: 1 million narrow rows are tiny, and 1 million rows with 200 columns of text are huge. Planning-time estimates can be badly off (after heavy filters, or with no statistics), which is a big part of why AQE re-plans using the real shuffle sizes. The **join type** can also restrict the choice: in a left outer join, Spark usually builds from the right side, because every left row must be kept.

#### Worked check

In one task, the customers partition is **20 MB** and the orders partition is **50 GB**. The task has about 2 GB. Does it run out of memory?

**No.** The 20 MB build side fits easily, and the 50 GB is streamed chunk by chunk. **But** a 50 GB partition next to ~1 GB ones is **skew**: this task becomes the **straggler** that the whole stage waits for. The symptom changes from a crash to a slow job. The fix is the skew toolkit (below).

### The risk ❌
The **whole build-side partition** must fit in **that task's share** of the executor's memory (see above). If one partition of the build side is too big, the task fails with an **executor OOM**, where sort-merge would have spilled to disk.

**Fixes, cheapest first:** raise `spark.sql.shuffle.partitions` (more partitions → smaller hash tables per task); give executors more memory or fewer cores (a bigger share per task); fix skew on the key; or fall back to sort-merge.

That's also why Spark always builds from the **smaller** side. Building from a 2 TB table would mean 2 TB ÷ 200 partitions ≈ **10 GB of hash table per task**.

### When Spark picks it
It isn't the default (`spark.sql.join.preferSortMergeJoin = true`). You get it with a hint (`/*+ SHUFFLE_HASH(customers) */`), by setting that config to `false` (Spark then uses it when one side is clearly smaller), or when **AQE** decides at runtime that the partitions are small enough.

### In the plan
```
ShuffledHashJoin [cust_id], BuildRight         ← BuildRight = the right side (customers) is the hash table
:- Exchange hashpartitioning(cust_id, 200)
+- Exchange hashpartitioning(cust_id, 200)
```

---

## Compare all three

| | Broadcast hash | Shuffle hash | Sort-merge |
|---|---|---|---|
| Moves the big table? | **No** | Yes | Yes |
| Sorts? | No | No | **Yes** (O(n log n) per partition) |
| Must fit in memory | **Whole** small table (driver **and** each executor) | One **partition** of the smaller table | Almost nothing; **spills** |
| Typical failure | **Driver** OOM | **Executor** OOM | Slow, heavy spill |
| Speed | Fastest | Medium | Slowest |
| Safety | Riskiest | Medium | **Safest** |
| Default when | Small side < 10 MB | Never by default | Both sides big |

## Skew hurts both shuffle joins

If `cust_id = 3` had 300 million orders, they'd **all** go to one partition. One task then sorts (sort-merge) or probes (shuffle hash) 300 million rows while the others sit idle. Fixes: **AQE skew join** (`spark.sql.adaptive.skewJoin.enabled`, which splits the oversized partition), **salting** the hot key, or broadcasting the other side if it's small. See [skew](skew-incremental-running-balance.md).

## How to check which join Spark used

| Where | What to look for |
|---|---|
| `df.explain()` (before running) | `BroadcastHashJoin` + `BroadcastExchange`, or `SortMergeJoin` + `Sort` + `Exchange`, or `ShuffledHashJoin` |
| Spark UI → **SQL / DataFrame** tab (after running) | The plan that **actually ran**, with row counts and sizes per operator |

⚠️ With AQE on, `explain()` shows the **starting** plan (`AdaptiveSparkPlan isFinalPlan=false`). AQE can switch a sort-merge join to a broadcast at runtime, so the **Spark UI shows the truth** (`isFinalPlan=true`).

## Interview questions

**1. You join a 2 TB table with a 5 MB table, with no hints. Which join, and why is it fast?**
<details><summary>Answer</summary>

Broadcast hash join: 5 MB is under the 10 MB auto-broadcast threshold. It's fast because the 2 TB table never moves; only 5 MB is copied to each executor, and every task joins locally against an in-memory hash table.
</details>

**2. A `broadcast()` hint on a 150 MB table crashes the driver. Why the driver?**
<details><summary>Answer</summary>

The broadcast table is collected **into the driver**, which builds the hash table before sending it out. 150 MB of compressed Parquet can be 1 GB+ in memory, more than the driver has. The hint overrides the 10 MB threshold, so Spark doesn't protect you.
</details>

**3. Give three fixes for question 2, best first.**
<details><summary>Answer</summary>

(1) Prune the broadcast side to the needed columns **and rows**, so it really is small (free, and often enough). (2) Remove the hint and let **AQE** choose the join at runtime from real sizes. (3) Fall back to **sort-merge** and accept the shuffle of the big table; it spills, so it's safe. Raising driver memory also works, but call it a **workaround**: every executor still has to hold a full copy of the table.
</details>

**4. Why does Spark default to sort-merge rather than shuffle hash?**
<details><summary>Answer</summary>

Sort-merge only needs the current key's rows in memory and can spill to disk, so it works at any size. Shuffle hash is faster (no sort) but must hold a whole build-side partition in memory, and fails with an executor OOM if that partition is too big.
</details>

**5. In a shuffle hash join, what if Spark built the hash table from the 2 TB side?**
<details><summary>Answer</summary>

Each partition's hash table would be about 2 TB / 200 ≈ 10 GB, far more than an executor's memory, so the tasks fail with OOM. Spark always builds from the smaller side and streams the bigger one.
</details>

**6. Does every executor read the small table's file in a broadcast join?**
<details><summary>Answer</summary>

No. The file is read **once**, one task per file piece. The driver combines the pieces into a hash table, then **sends a copy** to every executor. Executors *receive* copies; they don't each read the file.
</details>

**7. In a shuffle hash join, is the hash table built once per executor or once per task?**
<details><summary>Answer</summary>

Once per **task**, from that task's partition of the smaller side. An executor with 4 cores runs 4 tasks at once, so it holds 4 hash tables, sharing its execution memory (each task gets at most about 1/4). A broadcast table is different: one copy per executor, shared by all its cores.
</details>

**8. Shuffle hash join: the build partition is 20 MB, the probe partition is 50 GB, and the task has 2 GB. Does it OOM?**
<details><summary>Answer</summary>

No. Only the build side is held in memory. The probe side is streamed from shuffle files on disk in small buffered chunks, so it can be any size. But a 50 GB partition means skew, so this task becomes a straggler: slow, not crashed.
</details>

**9. How does Spark decide which side of a join is smaller?**
<details><summary>Answer</summary>

By estimated **size in bytes**, not row count: from file sizes and the plan's estimates, or from table statistics if they've been computed. With AQE on, it uses the actual shuffle output sizes at runtime, which is more reliable. The join type can also limit which side may be the build side.
</details>

**10. A shuffle hash join task OOMs. Which config do you change first, and how?**
<details><summary>Answer</summary>

**Increase `spark.sql.shuffle.partitions`.** More partitions means fewer keys per partition, so each task's hash table is smaller. (It doesn't help if a single key is huge. That's skew, which needs AQE skew handling or salting, or switching to sort-merge.)
</details>

## Remember

- **Broadcast** = copy the small table everywhere; the big table **never moves**. It goes **through the driver**, and in-memory size ≫ on-disk size.
- **Sort-merge** = shuffle both → sort → two-pointer merge. Slowest, but **spills**, so it's the safe default.
- **Shuffle hash** = shuffle both → build a hash table from the **smaller** side → probe. No sort, but the build partition **must fit**.
- In a shuffle hash join, the hash table is **per task** (4 cores → 4 tables sharing memory); the probe side is **streamed** from shuffle files, so it can be any size. "Smaller" is judged by **bytes**, not rows.
- The difference between them: **how much of the smaller table must be in memory at once**. All of it, one partition of it, or almost none.
- Check with `explain()`, but trust the **Spark UI** when AQE is on.
