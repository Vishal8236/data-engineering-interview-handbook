# Window frames: ROWS vs RANGE

> **In one line:** `ROWS` counts **physical rows**, one at a time. `RANGE` counts **values**, so every row with the same `ORDER BY` value is added in together.

## Why should I care?

You write a running total (for example, a bank balance) and two transactions happen at **the same second**. Depending on the frame, those two rows either show different balances or **the same** balance. The second one is almost never what the business wants, and it's the default.

## Words used on this page

| Word | Meaning |
|---|---|
| **Window function** | A calculation across related rows (`SUM`, `ROW_NUMBER`, `LAG`...) that keeps every row in the output |
| **Frame** | For the current row: *which* rows count. "From the first row up to me" is the usual one for running totals |
| **Peers** | Rows with **exactly the same** `ORDER BY` value (a tie) |

## The idea (no jargon)

Picture a queue at a shop. People who arrive **at the same minute** stand side by side.

- **ROWS:** the cashier serves people **one by one**, even the ones who arrived together. Each person sees the till total *after their own* payment.
- **RANGE:** the cashier serves **everyone who arrived in the same minute together**. Everyone in that group sees the same total, the one *after the whole group* has paid.

## Step by step, with a tiny example

| txn_id | txn_ts | amount |
|---|---|---|
| 101 | 10:00 | 100 |
| 102 | 10:00 | 200 |
| 103 | 11:00 | 50 |

Rows 101 and 102 are **peers**: they share `txn_ts = 10:00`.

### The query most people write

```sql
SELECT txn_id,
       SUM(amount) OVER (ORDER BY txn_ts) AS running_total
FROM txns;
```

There's no frame clause, so the engine uses the **SQL-standard default** for a window with `ORDER BY`:

```sql
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

(PostgreSQL, SQL Server, MySQL 8 and Spark SQL all follow this default. Check your engine's documentation if you use another one.)

### Trace it with RANGE (the default)

The question for each row is: *"what's the sum of every row whose `txn_ts` is ≤ mine?"*

| Row | Rows with txn_ts ≤ mine | Running total |
|---|---|---|
| 101 (10:00) | 101, 102 (**both** at 10:00) | 100 + 200 = **300** |
| 102 (10:00) | 101, 102 | **300** |
| 103 (11:00) | 101, 102, 103 | **350** |

❌ Both 10:00 rows show **300**. Neither row ever shows "100", the balance after the first transaction.

### Trace it with ROWS

```sql
SUM(amount) OVER (ORDER BY txn_ts
                  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

The question is now: *"what's the sum of every row **physically before me**, plus me?"*

| Row | Running total |
|---|---|
| first 10:00 row | 100 *or* 200 |
| second 10:00 row | 300 |
| 103 | 350 |

⚠️ It goes row by row now, but **which** 10:00 row comes first is **not defined**. `ORDER BY txn_ts` doesn't say how to break the tie, so the result can change between runs.

### The correct version ✅

Add a **tie-breaker** so the order is unique, **and** write the frame out explicitly:

```sql
SUM(amount) OVER (
    PARTITION BY account_id
    ORDER BY txn_ts, txn_id
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
) AS running_balance
```

| txn_id | running_balance |
|---|---|
| 101 | 100 |
| 102 | 300 |
| 103 | 350 |

Same result on every run.

> **Neat detail:** once `ORDER BY txn_ts, txn_id` is unique, there are **no peers**, so even `RANGE` gives 100, 300, 350. Still write `ROWS`: it states your intent, and it protects you if someone later removes `txn_id` from the `ORDER BY`.

## When it goes wrong

| Trap | What happens |
|---|---|
| No frame + ties in `ORDER BY` | Tied rows share one total (the RANGE default) |
| `ROWS` + ties, with no tie-breaker | Results can change between runs |
| `RANGE` on a large table in SQL Server | Slower: RANGE uses an on-disk worktable, while ROWS can run in memory |

## Compare

| | ROWS | RANGE |
|---|---|---|
| Counts | Physical rows | Values (all peers together) |
| Tied rows get | Different totals (order undefined without a tie-breaker) | The **same** total |
| Default when you write `ORDER BY`? | No | **Yes** |
| Typical use | Running balances, "last 7 rows" | "Everything up to this timestamp", value-based windows like "last 7 days" (where supported) |

## Interview questions

**1. `SUM(amount) OVER (ORDER BY txn_ts)`: two rows share the same `txn_ts`. What do they show?**
<details><summary>Answer</summary>

The same value: the total including **both** rows. The default frame is RANGE, which treats tied rows (peers) as one group. The result is deterministic, but it's usually not what a running balance needs.
</details>

**2. Write the `OVER` clause for a running balance that's always the same on every run.**
<details><summary>Answer</summary>

```sql
OVER (PARTITION BY account_id
      ORDER BY txn_ts, txn_id
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```
The unique tie-breaker (`txn_id`) fixes the order, and `ROWS` adds one row at a time.
</details>

**3. If the `ORDER BY` is already unique, do ROWS and RANGE give different results?**
<details><summary>Answer</summary>

No. With unique ordering there are no peers, so both give the same numbers. You still write `ROWS`, because it states your intent, protects you if the ordering changes later, and is cheaper in some engines.
</details>

## Remember

- `ORDER BY` with no frame means **RANGE**: tied rows share one total.
- `ROWS` goes **row by row**, but the order of tied rows is **random** without a tie-breaker.
- For a running balance, use a **unique `ORDER BY`** + **`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**.
- Say the default out loud in interviews. It shows you know what the engine does when you *don't* specify a frame.
