# Skew and the incremental running balance

> **In one line:** when one key has far more rows than the others, the single task handling that key runs for hours. For running totals, the cleanest fix is to **stop reprocessing all of history**: carry forward yesterday's closing balance and only process today's rows.

## Why should I care?

"My job used to take 20 minutes and now one task takes 3 hours" is one of the most common Spark interview scenarios. The answer interviewers want shows that you can **spot** skew, **explain** why it happens, and **pick the right fix**. Sometimes that fix is a design change rather than a config.

## Words used on this page

| Word | Meaning |
|---|---|
| **Skew** | Data spread unevenly across keys: one key (a "hot key") has far more rows than the rest |
| **Straggler** | The one task still running long after all the others have finished |
| **Incremental processing** | Processing only **new** data each run, instead of everything from the beginning |
| **State table** | A small table that remembers results from the last run (here: each account's closing balance) |
| **Idempotent** | Running it twice gives the same result as running it once |

## The idea (no jargon)

Your bank doesn't re-add every transaction since you opened your account each time it prints a statement. It takes **last month's closing balance** and adds **this month's** transactions. That's the whole fix.

## The problem, step by step

```python
w = Window.partitionBy("account_id").orderBy("txn_ts", "txn_id") \
          .rowsBetween(Window.unboundedPreceding, Window.currentRow)
df.withColumn("running_balance", F.sum("amount").over(w))
```

- The table has **2 billion** rows of transaction history.
- Most accounts have a few thousand rows. **One account has 300 million.**
- The job runs **daily** and recomputes **every** account from the **first** transaction.

What Spark does (the plan is `Exchange → Sort → Window`):
1. **Shuffle** by `account_id`, so each account's rows end up in **one partition**.
2. **Sort** each partition by `txn_ts, txn_id`.
3. Walk through and keep a running sum.

```
Task 1:  account A (2,000 rows)        ▏ done in seconds
Task 2:  account B (5,000 rows)        ▏ done in seconds
...
Task 87: account X (300,000,000 rows)  ████████████████████████████  hours, may spill or OOM
```

**Why the usual skew tricks don't help here:**
- A running sum must see the rows **in order**, so you **can't** pre-aggregate parts of an account the way `groupBy().sum()` can (partial aggregation).
- **Salting** (splitting the hot key into random sub-keys) breaks the order, and the running total is wrong.

### How to spot it
Spark UI → the stage → **Summary Metrics**: compare **Max** with **Median** task duration and shuffle-read size. A max that's 100 times the median is skew.

## The fix ✅: incremental processing

Keep a small **state table** holding each account's latest closing balance:

| account_id | as_of_date | closing_balance |
|---|---|---|
| X | 2026-12-22 | 5,000 |

Each day:
1. Read **only today's** transactions.
2. Join each account's **one** state row (yesterday's closing balance).
3. Running balance = **previous closing balance + running sum over today's rows only**.
4. **MERGE** (upsert) the new closing balance into the state table.

### Trace it
Yesterday's closing balance for account X: **5,000**. Today's transactions:

| txn_id | amount | running sum of today | running_balance |
|---|---|---|---|
| t1 | +200 | 200 | 5,000 + 200 = **5,200** |
| t2 | +100 | 300 | 5,000 + 300 = **5,300** |

New state row: `(X, 2026-12-23, 5,300)`.

**Why skew mostly goes away:** account X no longer brings **300 million** rows; it brings **today's** rows plus **one** state row. Every task is small again.

```python
prev = spark.table("balance_state")                    # 1 row per account
today = spark.table("txns").where(F.col("txn_date") == run_date)

w = Window.partitionBy("account_id").orderBy("txn_ts", "txn_id") \
          .rowsBetween(Window.unboundedPreceding, Window.currentRow)

result = (today.join(prev, "account_id", "left")
               .withColumn("running_balance",
                           F.coalesce("closing_balance", F.lit(0)) + F.sum("amount").over(w)))
# then MERGE each account's last running_balance into balance_state for run_date
```

## Skew in other places: groupBy and joins

Running totals are the hardest case. For `groupBy` and joins, the usual toolkit works, but **which fix applies depends on the operation**.

**Step 1 is always the same: find the hot key.**

```python
df.groupBy("key").count().orderBy(F.desc("count")).show(10)
```

Very often the hot key is **NULL**, an empty string or a default like `-1`. Those rows usually don't belong in the join or aggregation at all, so **filter them out** (or handle them separately) and the skew disappears.

| Operation | Partial aggregation helps? | AQE skew handling? | Salting? |
|---|---|---|---|
| `groupBy().sum()` / `count()` | **Yes**: each task adds up its own rows before the shuffle, so a hot key sends one row per task, not millions | No (AQE splits skewed **joins** only) | Rarely needed |
| `groupBy().agg(collect_list(...))` | **No**: every row must travel | No | **Yes** |
| Shuffle join (sort-merge) | n/a | **Yes**: `spark.sql.adaptive.skewJoin.enabled` splits the oversized partition | Yes, if AQE isn't enough |
| Window (running total) | No | No | **No**: breaks the order |

**So if a `groupBy().sum()` shows one task reading 15 GB, be suspicious:** partial aggregation should have shrunk it. Check whether the aggregation can't be combined (like `collect_list`), or whether the skew is actually in a **join** in the same stage.

### Two-step salted aggregation

```python
salted = df.withColumn("salt", (F.rand() * 10).cast("int"))
step1 = salted.groupBy("key", "salt").agg(F.sum("amount").alias("part"))   # hot key spread over 10 tasks
result = step1.groupBy("key").agg(F.sum("part").alias("total"))            # combine the 10 parts
```

The hot key is split across 10 tasks in step 1. Step 2 is tiny: at most 10 rows per key.

## Follow-ups interviewers ask

| Question | Good answer |
|---|---|
| **A transaction dated 10 Dec arrives today. What now?** | Every balance after 10 Dec is wrong for **that account**. Recompute that account only, from the closing balance of 9 Dec. Keep state **per date** (`account_id, as_of_date`) so you can restart from any day |
| **What if the job runs twice today?** | It must not add today's transactions twice. Key the state by `(account_id, as_of_date)` and **overwrite** that date's row (MERGE), so the job is **idempotent** |
| **How do you make the state update safe?** | Use a table format with atomic MERGE (**Delta Lake** or **Iceberg**), so a failed run leaves no half-written state |
| **What if you *must* recompute all history once?** | Run it as a one-off backfill, with more memory for the hot account. Or split the hot account by month, compute each month's total, then add up the earlier months' totals |

## Compare

| Approach | Fixes the hot account? | Keeps the order correct? | Notes |
|---|---|---|---|
| More executors | ❌ | ✅ | The hot account is still **one** task |
| AQE skew handling | ❌ (for windows) | ✅ | AQE splits skewed **joins**, not window partitions |
| Salting | ❌ | ❌ | Breaks the running order |
| **Incremental (carry the balance forward)** | ✅ | ✅ | Needs state, and handling of late data |

## Interview questions

**1. A daily running-balance job over 2 billion rows has one task that runs for hours. What's going on?**
<details><summary>Answer</summary>

Data skew: one account has far more rows (e.g. 300 million) than the others. The window shuffles by `account_id`, so that account lands in a single task, which must sort and scan all its rows while the others sit idle. Confirm it in the Spark UI: max vs median task time and shuffle-read size.
</details>

**2. Why can't you salt the key here?**
<details><summary>Answer</summary>

A running total depends on order. Splitting an account across random sub-keys means each piece computes its own sum, so the running balance is wrong unless you stitch the pieces back together.
</details>

**3. What's the best fix, and what are its risks?**
<details><summary>Answer</summary>

Process incrementally: yesterday's closing balance + a running sum over today's rows, then MERGE the new closing balance into a state table. Risks: late or backdated transactions (recompute the affected account from that date) and reruns (key state by account and date, and overwrite rather than add, so it's idempotent).
</details>

## Remember

- Skew = **one hot key → one huge task** (a straggler). Spot it with **max vs median** in the Spark UI.
- Running totals **can't** be partially aggregated or salted; the order matters.
- Best fix: **carry forward yesterday's closing balance** and process only today.
- Always cover **late data** and **reruns** (state per date, MERGE, idempotent).
