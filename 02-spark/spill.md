# Spill: what happens when a task runs out of memory

> **In one line:** spill is Spark's safety valve. When a task's working memory fills up in the middle of a sort or aggregation, Spark writes what it has so far to **local disk**, keeps going, and **merges** the pieces at the end. The job survives, but it gets slower.

## Why should I care?

"The Spark UI shows Spill (Memory) 40 GB and Spill (Disk) 8 GB. What does it mean, and how do you fix it?" is a standard performance-debugging question. Most candidates say "memory was full, so it wrote to disk" and stop. A strong answer explains **whose** memory filled up (one task's, not the executor's), **how** the spill and merge work, **why** the two numbers differ, and **which fix** fits the pattern in the UI.

## Words used on this page

| Word | Meaning |
|---|---|
| **Task** | One unit of work on one partition. An executor with 4 cores runs 4 tasks at the same time |
| **Execution memory** | Memory for work in progress: sort buffers, aggregation hash maps, join buffers |
| **Storage memory** | Memory for cached data (`cache()` / `persist()`) and broadcast copies |
| **Spill** | Writing part of a task's in-progress data to the executor's local disk because execution memory ran out |
| **Run (sorted run)** | One sorted chunk written to disk during a spill |
| **Merge** | Reading all sorted runs back together to produce one sorted stream |
| **`UnsafeRow`** | Spark SQL's compact binary row format in memory: uncompressed, every field padded to an 8-byte slot, plus a null bitmap |

## The idea (no jargon)

You're sorting 10,000 exam papers by roll number, but your desk only holds 2,000.

1. Fill the desk with 2,000 papers.
2. Sort them, tie the pile with a rubber band and put it **on the floor** (that's a spill).
3. Clear the desk, take the next 2,000, sort them, put that pile on the floor too.
4. When all the papers have been through, there are 5 sorted piles on the floor. **Merge** them: look only at the **top paper of each pile**, take the smallest roll number, repeat.

The desk is the task's memory. The floor is local disk. The rubber band is compression: a pile on the floor takes less space than it did on the desk.

## Step by step

### 1. How much memory does one task get?

An executor with **16 GB heap** and **4 cores** (4 tasks at a time):

| Step | Calculation | Result |
|---|---|---|
| Reserved by Spark | fixed 300 MB | 15.7 GB left |
| **Unified memory** (`spark.memory.fraction` = 0.6) | 15.7 × 0.6 | **≈ 9.4 GB**, shared by execution and storage |
| User memory (the rest) | 15.7 × 0.4 | ≈ 6.3 GB for your own objects and Spark internals |

How the 9.4 GB is shared:

- **Execution and storage borrow from each other.** If nothing is cached, execution can use almost all 9.4 GB, and it can evict cached blocks to make room (down to the protected storage share, `spark.memory.storageFraction` = 0.5).
- **Execution memory is split between the tasks running right now.** With N running tasks, each task can take **at most 1/N**, and is guaranteed **at least 1/(2N)** before it is forced to spill.
- With 4 tasks: at most 9.4 / 4 ≈ **2.35 GB per task**, at least ≈ 1.18 GB.

✅ So a task does **not** get the executor's 16 GB. It gets about **2.35 GB at best**. That's why tasks can spill while the executor looks like it has plenty of memory.

### 2. Worked example: one task in a sort-merge join

A stage has **200 tasks** and a total **shuffle read of 400 GB**.

- Each task reads 400 / 200 = **2 GB of shuffle data**. That's **compressed** on disk.
- To sort it for the join, the task decompresses it into `UnsafeRow` format. Assume about **5× growth** (the ratio depends on the data; here it matches the UI's 40 GB / 8 GB), so the task holds **2 GB × 5 ≈ 10 GB of rows**.
- The task's memory limit is **2.35 GB**.

Inside that one task:

| Step | What the task does | Memory used | On local disk |
|---|---|---|---|
| 1 | Reads rows into its sort buffer | fills to 2.35 GB | – |
| 2 | Buffer full: **sorts it**, compresses it, writes **spill file 1** | freed to 0 | file 1 ≈ 0.47 GB |
| 3 | Reads the next rows, fills to 2.35 GB, writes **spill file 2** | 0 | 2 files |
| 4 | Same again: **spill files 3 and 4** | 0 | 4 files ≈ 1.9 GB |
| 5 | The last ~0.6 GB of rows fit, so they stay in memory and are sorted there | 0.6 GB | 4 files |
| 6 | **Merge** the 4 files and the in-memory piece into one sorted stream for the join (see section 3) | small read buffers | files deleted afterwards |

What the Spark UI shows **for this task**:

- **Spill (Memory) ≈ 4 × 2.35 = 9.4 GB**: the size of the spilled data **while it was in memory**.
- **Spill (Disk) ≈ 9.4 / 5 ≈ 1.9 GB**: the **same data**, compressed, as written to disk.

⚠️ The two numbers describe **the same data measured in two places**, not two different spills. The gap is **uncompressed and padded in memory** vs **compressed on disk** (LZ4 by default).

### 3. The merge: does all the data come back into memory?

**No.** The merge **streams**. It keeps only a small window of each file in memory.

What's in memory during the merge (same example):

| Item | Size |
|---|---|
| A small read buffer per spill file, refilled as it's used up | about 1 MB each, ≈ 4 MB |
| The piece that never spilled | 0.6 GB (already in memory) |
| A **priority queue** (a structure that always hands back the smallest item) holding the **current front row** of each of the 5 sorted streams | 5 rows |

So the merge needs **≈ 0.6 GB**, not 10 GB.

Trace with three of the streams:

```
file 1:    3, 8, 15 ...
file 2:    1, 9, 12 ...
in-memory: 5, 6, 20 ...
```

1. The queue holds the front of each stream: {3, 1, 5}.
2. Take the smallest, **1** (file 2), send it on. File 2's next row (9) joins the queue: {3, 9, 5}.
3. Take **3** (file 1), send it on. File 1's next row (8) joins: {8, 9, 5}.
4. Take **5**, then **6**, then **8**, then **9**, and so on.
5. When a file's buffer is used up, the next chunk is read from disk.

The output is one fully sorted stream, 1, 3, 5, 6, 8, 9, …, produced **one row at a time**.

The sort-merge join consumes that stream **as it comes out**: it walks both sorted sides together, like two fingers moving down two sorted lists. The one thing it holds is, for the current key, the **matching rows from one side**. If one key has millions of matches (skew), that buffer can also spill.

✅ This is why spill works at all: **sorting** needs everything at once, so it spills; **merging** only needs the front of each sorted piece, so it fits in very little memory.

### 4. Why spill is slow

For every spilled row the task does extra work:

1. **Compress** it (CPU)
2. **Write** it to local disk
3. Later **read** it back
4. **Decompress** it (CPU)
5. **Merge** it with the other pieces (key comparisons across all streams)

In the example: about 1.9 GB written and read back **per task**, × 200 tasks ≈ **380 GB of extra disk traffic**, competing with the shuffle files on the same local disks.

## Which operations can spill?

| Operation | Spills? | When memory runs out |
|---|---|---|
| Sort (`ORDER BY`, the sort before a sort-merge join, window functions) | ✅ Yes | Sorted runs to disk, merged later |
| Hash aggregation (`groupBy().sum()`) | ✅ Yes | Stops growing its hash map, switches to sort-based aggregation and spills sorted runs |
| Shuffle write (rows sorted by target partition) | ✅ Yes | Spills runs, merges them into one shuffle file per task |
| Sort-merge join, rows buffered for one key | ✅ Yes | The buffer for a heavy key spills |
| **Broadcast hash join** build | ❌ No | **Out-of-memory error** on the driver or executors (see [Joins](joins.md)) |
| **Shuffle hash join** build | ❌ No | Executor OOM if one partition's hash table is too big |
| **One huge value** (e.g. `collect_list` on a skewed key builds one giant array) | ❌ No | The single value must fit in memory: OOM |
| **Python UDF** memory (separate Python process, outside Spark's memory manager) | ❌ No | The Python worker or container is killed for using too much memory |

**Rule of thumb:** spill makes a job **slow**, and anything that can't spill makes it **crash**. Spill is the better of the two outcomes.

## Reading spill in the Spark UI

Open the slow **stage** → **Summary Metrics** → the **Spill (Memory)** and **Spill (Disk)** rows. Compare the **median** with the **max**:

| What you see | Meaning | Fix |
|---|---|---|
| Median and max both large (every task spills about the same) | Partitions are **too big** for the memory per task | More shuffle partitions, or more memory per task |
| Median ≈ 0, max huge (a few tasks spill) | **Skew**: a hot key landed in a few tasks | Handle the hot key (filter NULLs, salting, AQE skew join). ❌ More partitions won't help (see [Skew](skew-incremental-running-balance.md)) |
| No spill, but high **GC time** | Memory pressure without spilling, often user code, UDFs or caching | Look at caching, UDFs, very wide rows |

## Fixes, with the example's numbers

| Fix | Change | Result for one task | Trade-off |
|---|---|---|---|
| **Move less data** | Select only needed columns, filter before the shuffle | Smaller rows, fewer bytes per task | None: do this first |
| **More shuffle partitions** | 200 → 3,200 (400 × 1024 / 128) | 128 MB compressed ≈ 640 MB in memory, fits in 2.35 GB: **no spill** | More tasks and small shuffle blocks; with AQE, start high and let it coalesce |
| **More memory per task: fewer cores** | 4 → 2 cores per executor | 9.4 / 2 ≈ 4.7 GB per task; 10 GB / 4.7 ≈ 2 spill files instead of 4 | Fewer tasks in parallel |
| **More memory per task: bigger executor** | 16 GB → 32 GB, still 4 cores | ≈ 4.7 GB per task | Costs more |
| **Fix skew** | Only when a few tasks spill | Hot key spread out or handled separately | Extra logic |

Usual order: **reduce the data → size the partitions → add memory**. Adding memory alone is the expensive fix.

## When it goes wrong

| Confusion | The truth |
|---|---|
| "Spill means the executor's memory is full" | ❌ It's one **task's** share of execution memory (at most 1/N of the pool) |
| "The leftover input waits on disk to be read later" | ❌ Spark sorts each full buffer and writes it as a sorted run, then keeps reading input; the runs are merged at the end |
| "The merge loads everything back into memory" | ❌ It streams: one small buffer per file and the front row of each run |
| "Spill (Memory) and Spill (Disk) are two different spills" | ❌ Same data, measured uncompressed in memory and compressed on disk |
| "Spill and shuffle write are the same" | ❌ Shuffle write **always** goes to disk by design. Spill is **extra** disk work because memory ran out |
| "Cache going to disk is spill" | ❌ `persist(MEMORY_AND_DISK)` putting blocks on disk is storage memory doing its job; it isn't counted as spill |
| "More partitions always fixes spill" | ❌ Not when the spill comes from skew: the hot key still lands in one task |

## Interview questions

<details><summary>The UI shows Spill (Memory) 40 GB and Spill (Disk) 8 GB. Why are they different?</summary>

They measure the same spilled data in two places. In memory, Spark SQL holds rows uncompressed in its binary row format, with every field padded to 8 bytes. On disk the rows are serialized and compressed (LZ4 by default). So 40 GB in memory is 8 GB on disk; the ratio depends on the data.
</details>

<details><summary>Explain exactly what a task does when it spills during a sort.</summary>

It fills its sort buffer up to its memory share, sorts that chunk, compresses it and writes it to local disk as a sorted run, frees the buffer, and keeps reading input. At the end it merges all the runs plus the last in-memory piece. The merge streams: it keeps one small read buffer per file and a priority queue of the front row of each run, so it needs very little memory.
</details>

<details><summary>Executor memory is 16 GB and it has 4 cores. How much can one task use before it spills?</summary>

(16 GB − 300 MB) × 0.6 ≈ 9.4 GB of unified memory, shared by execution and storage. With 4 running tasks, each can take at most 1/4 of the execution pool, about 2.35 GB if nothing is cached, and is guaranteed at least 1/8, about 1.18 GB.
</details>

<details><summary>200 tasks, 400 GB shuffle read, every task spills. Give two fixes with numbers.</summary>

Each task reads 2 GB compressed, roughly 10 GB in memory at 5×, against about 2.35 GB per task. Fix 1: raise shuffle partitions to about 3,200, so each task gets about 128 MB compressed, about 640 MB in memory, which fits. Fix 2: more memory per task: 2 cores per executor instead of 4 gives about 4.7 GB per task. First, prune columns and filter before the shuffle.
</details>

<details><summary>Only 3 of 200 tasks spill. Will more shuffle partitions help?</summary>

No. That pattern (median spill ≈ 0, max huge) is skew. The hot key hashes to one partition however many partitions there are. Check the key first (often NULL or a default like -1), then filter it, salt it, or let AQE split the skewed join partition.
</details>

<details><summary>Why does a sort-merge join survive data that doesn't fit in memory, but a broadcast join crashes?</summary>

Sorting can spill: write sorted runs to disk and merge them by streaming. A broadcast hash join has to build the whole small table as a hash table in memory, and that build can't spill, so if it doesn't fit you get an out-of-memory error.
</details>

## Remember

- Spill = a task's **execution memory** fills during sort, aggregate or join work, so it writes **sorted runs** to local disk and **merges** them later.
- Memory per task ≈ (heap − 300 MB) × 0.6 / running tasks: **at most 1/N, at least 1/(2N)**.
- **Spill (Memory)** = uncompressed size in memory, **Spill (Disk)** = the same data compressed. Same data, two measurements.
- The **merge streams**: one small buffer per file plus the front row of each run. It does **not** reload everything.
- Spill makes jobs **slow**. Things that **can't** spill (broadcast build, shuffle hash build, one huge value, Python UDF memory) make them **crash**.
- In the UI, compare **median vs max** spill: all tasks spill = partitions too big; a few tasks spill = skew.
- Fix order: **less data → right partition size (~128 MB) → more memory per task**.
