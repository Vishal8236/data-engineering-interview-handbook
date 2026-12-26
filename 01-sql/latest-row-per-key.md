# Latest row per key (deduplication)

> **In one line:** to keep one current row per customer, number each customer's rows with `ROW_NUMBER()` ordered **newest first, with a tie-breaker**, then keep row number 1. Order by the **event time**, not by the order rows arrived in.

## Why should I care?

Every data engineer dedupes. Change feeds (CDC), event logs and daily snapshots all hold many versions of the same thing, and reports want the **latest**. It's also one of the most common SQL screening questions, and it has three classic traps: ties, late-arriving rows, and `MAX()` on several columns.

## Words used on this page

| Word | Meaning |
|---|---|
| `ROW_NUMBER()` | Numbers rows 1, 2, 3… inside each group, with **no ties** |
| `PARTITION BY` | Which rows form a group (here: one customer) |
| **Tie-breaker** | An extra `ORDER BY` column that makes the order unique |
| **Late-arriving row** | A row loaded after newer ones, even though its event happened earlier |
| **CTE** | `WITH name AS (...)`: a named sub-query |

## The idea (no jargon)

You keep every letter a friend has sent you about their address. To know where they live **now**, you sort their letters by the **date written on the letter**, not by the day the post arrived, and read the top one. If two letters have the same date, you need a rule to pick one, such as the higher reference number.

## Step by step, with a tiny example

**Table: `customer_updates`**

| ingest_id | customer_id | email | city | updated_at |
|---|---|---|---|---|
| 1 | 101 | a@x.com | Pune | 2026-12-01 09:00 |
| 2 | 102 | b@x.com | Delhi | 2026-12-01 10:00 |
| 3 | 101 | a2@x.com | Mumbai | 2026-12-03 08:00 |
| 4 | 103 | c@x.com | Indore | 2026-12-02 11:00 |
| 5 | 102 | b2@x.com | Noida | 2026-12-04 12:00 |
| 6 | 102 | b3@x.com | Gurgaon | 2026-12-04 12:00 |
| 7 | 104 | d@x.com | NULL | 2026-12-05 07:00 |
| 8 | 101 | a3@x.com | Pune | 2026-12-02 15:00 |

Two traps are hidden here:
- **Customer 101:** row 8 arrived **last** but describes an **older** change (12-02). The current row is ingest 3 (Mumbai, 12-03).
- **Customer 102:** rows 5 and 6 have the **same** `updated_at`. The rule "higher `ingest_id` wins" picks ingest 6 (Gurgaon).

**Work out the answer by hand first:**

| customer_id | email | city | updated_at |
|---|---|---|---|
| 101 | a2@x.com | Mumbai | 2026-12-03 08:00 |
| 102 | b3@x.com | Gurgaon | 2026-12-04 12:00 |
| 103 | c@x.com | Indore | 2026-12-02 11:00 |
| 104 | d@x.com | NULL | 2026-12-05 07:00 |

## The query

```sql
WITH ranked AS (
    SELECT customer_id, email, city, updated_at,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY updated_at DESC, ingest_id DESC   -- DESC on BOTH columns
           ) AS rn
    FROM customer_updates
)
SELECT customer_id, email, city, updated_at
FROM ranked
WHERE rn = 1
ORDER BY customer_id;
```

Trace for customer 102:

| ingest_id | updated_at | rn |
|---|---|---|
| 6 | 12-04 12:00 | **1** ✅ |
| 5 | 12-04 12:00 | 2 |
| 2 | 12-01 10:00 | 3 |

## When it goes wrong

| Mistake | What happens |
|---|---|
| `ORDER BY updated_at, ingest_id DESC` | `DESC` applies to **one column only**: `updated_at` sorts oldest first, so you keep the **oldest** row |
| No tie-breaker | For 102, Spark or the database may return Noida on one run and Gurgaon on the next |
| Ordering by `ingest_id` only | Customer 101 gets the late row 8 (Pune, 12-02), which is wrong |
| `RANK()` instead of `ROW_NUMBER()` | Ties both get rank 1, so you keep **two** rows for 102 |
| `MAX(email), MAX(city), MAX(updated_at) ... GROUP BY customer_id` | Each `MAX` picks from a **different** row, stitching together a row that never existed |
| Forgetting the final `ORDER BY` | Output order isn't guaranteed, even if it looks sorted today |

### The MAX() stitching trap

```sql
SELECT customer_id, MAX(email), MAX(updated_at)
FROM customer_updates GROUP BY customer_id;
```

For 101 this returns `a@x.com` with `2026-12-03 08:00`. The email is the oldest one, from row 1: as text, `@` sorts after the digits, so `a@x.com` is the "largest". The timestamp comes from row 3. That combination never existed. **Use `ROW_NUMBER()` to pick a whole row.**

## Compare with

| Approach | One row per key? | Handles ties? | Notes |
|---|---|---|---|
| `ROW_NUMBER()` + `rn = 1` | Yes | Yes, with a tie-breaker | The default answer |
| `RANK()` / `DENSE_RANK()` | **No**: ties give several rows | No | Use for "top N including ties" |
| `QUALIFY ROW_NUMBER() ... = 1` | Yes | Yes | Shorter, in Snowflake, Databricks, BigQuery and DuckDB |
| `JOIN` to `MAX(updated_at)` per key | **No** if there are ties | No | Older style; returns duplicates on ties |
| PySpark `dropDuplicates(["customer_id"])` | Yes | **No control** over which row survives | Never for "latest" |

In PySpark:

```python
from pyspark.sql import Window, functions as F

w = Window.partitionBy("customer_id").orderBy(F.col("updated_at").desc(), F.col("ingest_id").desc())
latest = df.withColumn("rn", F.row_number().over(w)).filter("rn = 1").drop("rn")
```

## Interview questions

<details><summary>Why ROW_NUMBER and not RANK?</summary>

ROW_NUMBER never gives ties, so you get exactly one row per key. RANK gives tied rows the same number, so `rank = 1` can return two rows.
</details>

<details><summary>Rows can arrive late. What do you order by?</summary>

The time the change happened (`updated_at`), not the load order (`ingest_id`). Use the load order only as a tie-breaker.
</details>

<details><summary>Why not GROUP BY with MAX on each column?</summary>

Each MAX is computed separately, so the values can come from different rows and form a row that never existed.
</details>

## Remember

- `ROW_NUMBER()` **newest first**, keep `rn = 1`.
- Write `DESC` on **every** column that needs it.
- Always add a **tie-breaker** column.
- Order by **event time**, not arrival order.
- Never stitch a "latest row" together with several `MAX()`s.
