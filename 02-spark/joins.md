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

### The risk ❌
The **whole build-side partition** must fit in the executor's memory. If one partition of the build side is too big, the task fails with an **executor OOM**, where sort-merge would have spilled to disk.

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

(1) Prune the broadcast side to the needed columns and rows so it really is small; (2) raise driver memory; (3) remove the hint and let AQE decide, or fall back to sort-merge and accept the shuffle.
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

## Remember

- **Broadcast** = copy the small table everywhere; the big table **never moves**. It goes **through the driver**, and in-memory size ≫ on-disk size.
- **Sort-merge** = shuffle both → sort → two-pointer merge. Slowest, but **spills**, so it's the safe default.
- **Shuffle hash** = shuffle both → build a hash table from the **smaller** side → probe. No sort, but the build partition **must fit**.
- The difference between them: **how much of the smaller table must be in memory at once**. All of it, one partition of it, or almost none.
- Check with `explain()`, but trust the **Spark UI** when AQE is on.
