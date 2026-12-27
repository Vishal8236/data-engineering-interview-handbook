# SQL interview questions (scenario bank)

Real-style questions, each with a model answer and a full explanation. Predict the output **before** opening the answer: these questions are about exact results, and "roughly right" loses points.

How to answer any SQL question: **restate the requirement → hand-compute one small case → write the query → check ties, NULLs and edge cases → state the cost.**

---

## Q1. Running total with tied dates: ROWS vs RANGE

**Question:** `sales(day, amount)` has rows `(2026-12-01, 100)`, `(2026-12-01, 50)`, `(2026-12-02, 30)`. What does `SUM(amount) OVER (ORDER BY day)` return for each row, and why? What changes with `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`?

**What the interviewer is testing:** do you know the **default window frame**, what "peers" are, and that tie order is not fixed?

<details><summary>Model answer (20 seconds)</summary>

"With only ORDER BY, the default frame is RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, and RANGE includes all rows with the same ORDER BY value. So both Dec-01 rows get 150 and Dec-02 gets 180. With ROWS it goes row by row: 100, 150, 180, or 50, 150, 180, because the order of tied rows isn't fixed. To make it deterministic, add a tiebreaker such as ORDER BY day, id."
</details>

<details><summary>Detailed explanation</summary>

**1. The default frame**

If a window has `ORDER BY` and no frame clause, SQL uses:
```sql
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```
`RANGE` works on **values**: "current row" means *every row whose `day` equals the current row's `day`*. Those rows are called **peers**.

**2. Trace with RANGE (default)**

| day | amount | Frame (rows included) | Result |
|---|---|---|---|
| 12-01 | 100 | both 12-01 rows (peers) | 100 + 50 = **150** |
| 12-01 | 50 | both 12-01 rows (peers) | **150** |
| 12-02 | 30 | all three rows | **180** |

**3. Trace with ROWS**

`ROWS` works on **physical positions**: "current row" is exactly this row.

| Position | Possible order A | Possible order B |
|---|---|---|
| 1 | 100 → **100** | 50 → **50** |
| 2 | 50 → **150** | 100 → **150** |
| 3 | 30 → **180** | 30 → **180** |

The two 12-01 rows tie on `ORDER BY day`, so the database may return them in either order, and the result can change between runs.

**4. The fix**

```sql
SUM(amount) OVER (ORDER BY day, id
                  ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```
A unique tiebreaker plus `ROWS` gives one deterministic running total.

**5. Which one do you want?**
- "Total up to and including this **day**" → RANGE (or aggregate per day first).
- "Running balance after each **transaction**" → ROWS with a tiebreaker.
</details>

**Common mistakes:** thinking ties give random sums under RANGE (they give the *same* sum); forgetting that ROWS needs a tiebreaker.

**Deeper:** [Window frames: ROWS vs RANGE](../01-sql/window-frames-rows-vs-range.md)

---

## Q2. NOT IN with a NULL in the subquery

**Question:** `orders.customer_id` contains `(5, NULL)`. Customer 7 exists in `customers` and has no orders. What does this return for customer 7, and why? How would you rewrite it?

```sql
SELECT customer_id FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);
```

**What the interviewer is testing:** three-valued logic (TRUE / FALSE / UNKNOWN) and the safe rewrite.

<details><summary>Model answer (20 seconds)</summary>

"Customer 7 is not returned; in fact no customer is. NOT IN (5, NULL) expands to 7 <> 5 AND 7 <> NULL, which is TRUE AND UNKNOWN = UNKNOWN, and WHERE keeps only TRUE rows. One NULL in the subquery makes the whole query return nothing. I'd rewrite it with NOT EXISTS, which only asks whether a matching row exists, so NULLs can't break it."
</details>

<details><summary>Detailed explanation</summary>

**1. What NOT IN expands to**

```sql
7 NOT IN (5, NULL)
= 7 <> 5  AND  7 <> NULL
= TRUE    AND  UNKNOWN
= UNKNOWN
```

Any comparison with NULL is **UNKNOWN**, not FALSE. `WHERE` keeps a row only if the condition is **TRUE**, so UNKNOWN drops it.

**2. Why every customer disappears**

For any customer X: `X <> NULL` is UNKNOWN, so `X NOT IN (..., NULL)` can never be TRUE. Customers with orders are FALSE anyway; customers without orders are UNKNOWN. Result: **zero rows**.

AND truth table:

| AND | TRUE | UNKNOWN | FALSE |
|---|---|---|---|
| **TRUE** | TRUE | UNKNOWN | FALSE |
| **UNKNOWN** | UNKNOWN | UNKNOWN | FALSE |

**3. The safe rewrite: NOT EXISTS**

```sql
SELECT c.customer_id
FROM customers c
WHERE NOT EXISTS (
  SELECT 1 FROM orders o
  WHERE o.customer_id = c.customer_id
);
```
For customer 7, the subquery looks for a row with `o.customer_id = 7`. `NULL = 7` is UNKNOWN, which doesn't count as a match, so no row is found and NOT EXISTS is TRUE. Customer 7 is returned.

**4. Other correct rewrites**

```sql
-- Exclude NULLs inside the subquery
WHERE customer_id NOT IN (SELECT customer_id FROM orders
                          WHERE customer_id IS NOT NULL)

-- Anti-join
SELECT c.customer_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.customer_id IS NULL;
```
NOT EXISTS is the safest default: it works even when someone later makes the column nullable. Most engines plan it as an efficient anti-join.

**5. Why IN (not NOT IN) is fine**

`7 IN (7, NULL)` = `7 = 7 OR 7 = NULL` = `TRUE OR UNKNOWN` = **TRUE**. OR needs only one TRUE, so NULLs only bite with NOT IN.
</details>

**Common mistakes:** "only the NULL row is excluded"; answering "nothing returned" without showing why; not writing the rewrite.

**Deeper:** [IN, EXISTS, NOT IN, NOT EXISTS (and the NULL trap)](../01-sql/in-exists-not-in-null-trap.md)
