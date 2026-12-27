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

---

> **Q3–Q14 note:** every query below was run on the small sample tables shown, and the outputs are the real results. Syntax is PostgreSQL; the Spark SQL / other engine differences are noted where they matter.

---

## Q3. Keep only the latest row per customer, with ties

**Question:** `customer_updates(customer_id, email, updated_at, load_id)` gets a new row every time a customer changes. Return one row per customer: the latest. Two rows for customer 2 have the **same** `updated_at`. What do you return?

**What the interviewer is testing:** `ROW_NUMBER` for dedupe, a **deterministic tie-break**, and knowing why `RANK` would return duplicates.

<details><summary>Model answer (20 seconds)</summary>

"I number the rows per customer, newest first, and keep row 1. Because updated_at can tie, I add a tiebreaker that's unique per row, like the load or ingestion id, so the result is the same on every run. ROW_NUMBER guarantees exactly one row per customer; RANK would give both tied rows rank 1."
</details>

<details><summary>Detailed explanation</summary>

**Data**

| customer_id | email | updated_at | load_id |
|---|---|---|---|
| 1 | a@old | 2026-01-01 10:00 | 1 |
| 1 | a@new | 2026-01-05 09:00 | 2 |
| 2 | b@x | 2026-01-03 08:00 | 1 |
| 2 | b@y | 2026-01-03 08:00 | 3 |
| 3 | c@only | 2026-01-02 12:00 | 1 |

**Query**

```sql
SELECT customer_id, email
FROM (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY customer_id
                            ORDER BY updated_at DESC, load_id DESC) AS rn
  FROM customer_updates
) t
WHERE rn = 1;
```

**Result:** `(1, a@new)`, `(2, b@y)`, `(3, c@only)`. Customer 2's tie on `updated_at` is broken by `load_id 3 > 1`.

**Why the tiebreaker matters:** without it, the two customer-2 rows are equal on the ORDER BY, and the engine may return either one. Spark in particular can pick a different one on each run, so a daily job silently flips values.

**Late-arriving rows:** if an older change can arrive *after* a newer one, order by the business time (`updated_at`), not by arrival; use the load id only to break ties.
</details>

**Common mistakes:** no tiebreaker; using `RANK()` (returns both tied rows); `GROUP BY customer_id` with `MAX(updated_at)` and then joining back (returns both tied rows too).

**Follow-ups:** *Cost at 2 billion rows in Spark?* A window shuffles **every row** by `customer_id` and sorts each partition. If you only need the latest row, an aggregate such as `groupBy(customer_id).agg(max(struct(updated_at, load_id, email)))` (or `max_by`) is usually cheaper: it can pre-aggregate on each executor **before** the shuffle, so far fewer rows cross the network, and there's no full sort.

**Deeper:** [Latest row per key](../01-sql/latest-row-per-key.md)

---

## Q4. Top 3 distinct salaries per department

**Question:** `emp(id, dept, salary)`. Return employees whose salary is in the **top 3 distinct salaries** of their department. eng has salaries 100, 100, 90, 80, 70. Who is returned? What if a department has fewer than 3 distinct salaries?

**What the interviewer is testing:** the difference between `ROW_NUMBER`, `RANK` and `DENSE_RANK` on ties.

<details><summary>Model answer (20 seconds)</summary>

"'Top 3 distinct salaries' means ties share a rank and don't use up places, so DENSE_RANK. In eng, 100 and 100 are rank 1, 90 is 2, 80 is 3: four employees, and 70 is excluded. A department with fewer than 3 distinct salaries just returns everyone; no special case needed."
</details>

<details><summary>Detailed explanation</summary>

**The three ranking functions on the same data** (ordered by salary DESC):

| id | salary | ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|---|---|
| 1 | 100 | 1 | 1 | 1 |
| 2 | 100 | 2 | 1 | 1 |
| 3 | 90 | 3 | **3** | **2** |
| 4 | 80 | 4 | 4 | 3 |
| 5 | 70 | 5 | 5 | 4 |

- `ROW_NUMBER`: always 1, 2, 3, … (ties broken arbitrarily).
- `RANK`: ties share a rank, then it **skips** (1, 1, 3).
- `DENSE_RANK`: ties share a rank, **no gaps** (1, 1, 2).

**Query**

```sql
SELECT dept, id, salary
FROM (
  SELECT *, DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC) AS dr
  FROM emp
) t
WHERE dr <= 3;
```

**Result** (eng: 100, 100, 90, 80; ops with only 60 and 50: both returned).

**Without window functions:** keep a row if fewer than 3 distinct salaries in its department are higher:

```sql
SELECT e.dept, e.id, e.salary
FROM emp e
WHERE (SELECT COUNT(DISTINCT e2.salary)
       FROM emp e2
       WHERE e2.dept = e.dept AND e2.salary > e.salary) < 3;
```
Same result. It's a correlated subquery: it re-scans the department for **each** row, roughly O(n²) per department, where the window version is a sort, O(n log n).
</details>

**Common mistakes:** `ROW_NUMBER` (drops the second 100 earner or cuts 80); `RANK` (gives 1, 1, 3, so 80 at rank 4 is lost); `LIMIT 3` (not per department).

**Follow-ups:** *Exactly the 3rd highest distinct salary?* `WHERE dr = 3`. *In Spark, which is cheaper?* The window: one shuffle by `dept` and a sort; the correlated version becomes a join plus aggregate that can blow up.

**Deeper:** [Window frames](../01-sql/window-frames-rows-vs-range.md)

---

## Q5. Running balance per account

**Question:** `txns(txn_id, account_id, txn_ts, amount)`. Return each transaction with the account's balance after it. Two transactions of account 10 share the same `txn_ts`. Then: how does Spark run this, and what happens if one account has 300 million rows?

**What the interviewer is testing:** `PARTITION BY` + a `ROWS` frame + tiebreaker, and the **cost and skew** of a window in Spark.

<details><summary>Model answer (30 seconds)</summary>

"SUM over a window partitioned by account, ordered by timestamp plus txn_id as a tiebreaker, with ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW, so each transaction gets its own balance even when timestamps tie. In Spark that means a shuffle so all rows of an account land in one partition, then a sort within it. A 300-million-row account all goes to one task, so that task runs far longer than the rest; the fix is to process incrementally, carrying yesterday's closing balance forward, instead of recomputing all of history."
</details>

<details><summary>Detailed explanation</summary>

**Data and result**

| txn_id | account | txn_ts | amount | balance |
|---|---|---|---|---|
| 1 | 10 | 01-01 09:00 | 100 | 100 |
| 2 | 10 | 01-01 09:00 | −30 | 70 |
| 3 | 10 | 01-02 10:00 | 50 | 120 |
| 4 | 20 | 01-01 11:00 | 200 | 200 |

```sql
SELECT txn_id, account_id, amount,
       SUM(amount) OVER (PARTITION BY account_id
                         ORDER BY txn_ts, txn_id
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS balance
FROM txns;
```

With the default frame (RANGE), txns 1 and 2 would both show 70, because tied timestamps are "peers" (see Q1).

**How Spark runs it**
1. **Shuffle** (Exchange `hashpartitioning(account_id)`): every row of an account goes to the same partition.
2. **Sort** within each partition by `account_id, txn_ts, txn_id`.
3. **Window** operator walks the sorted rows keeping a running sum.

A window **can't pre-aggregate** before the shuffle (it needs one output per row, in order), so **all rows** cross the network.

**The 300M-row account:** hash partitioning sends the whole account to one partition → one task sorts and scans 300M rows while 199 others finish quickly. Salting doesn't work because the running sum needs the order. Fix: **incremental processing**: keep a table of each account's closing balance, and each day compute only today's rows plus that starting balance.
</details>

**Common mistakes:** default RANGE frame on tied timestamps; no tiebreaker; "salt it" for an ordered running total.

**Deeper:** [Skew and the incremental running balance](../02-spark/skew-incremental-running-balance.md)

---

## Q6. Week-over-week % change: LAG, integer division, missing weeks

**Question:** `weekly(week_start, revenue)` has weeks 01-05, 01-12, 01-26, 02-02, 02-09 (**01-19 is missing**). Return each week's % change from the previous week. What should 01-26 show? What about a previous week with revenue 0?

**What the interviewer is testing:** `LAG`, the **integer division** trap, `NULLIF` for divide-by-zero, and noticing that "previous row" isn't always "previous week".

<details><summary>Model answer (30 seconds)</summary>

"LAG gives the previous row's revenue, and I compute 100.0 times the difference divided by it; the 100.0 forces decimal division, since 150/100 is 1 in Postgres. NULLIF on the denominator turns a zero previous week into NULL instead of an error. And the previous row isn't necessarily the previous week: I also LAG the week_start and only compute the change when it's exactly 7 days earlier, so 01-26 gets NULL because 01-19 is missing. Or LEFT JOIN a calendar table so the missing week appears with 0 or NULL."
</details>

<details><summary>Detailed explanation</summary>

```sql
SELECT week_start, revenue, prev_rev,
       CASE WHEN prev_week = week_start - 7
            THEN ROUND(100.0 * (revenue - prev_rev) / NULLIF(prev_rev, 0), 1)
       END AS pct_change
FROM (
  SELECT *,
         LAG(revenue)    OVER (ORDER BY week_start) AS prev_rev,
         LAG(week_start) OVER (ORDER BY week_start) AS prev_week
  FROM weekly
) t;
```

| week_start | revenue | prev_rev | pct_change | Why |
|---|---|---|---|---|
| 01-05 | 100 | NULL | NULL | No previous row |
| 01-12 | 150 | 100 | **50.0** | |
| 01-26 | 120 | 150 | **NULL** | Previous row is 01-12, not 01-19 |
| 02-02 | 0 | 120 | −100.0 | |
| 02-09 | 60 | 0 | **NULL** | `NULLIF(0, 0)` = NULL, no divide-by-zero error |

**Integer division:** in PostgreSQL and SQL Server, `150 / 100 = 1` and `(150 − 100) / 100 = 0`. `100.0 * (150 − 100) / 100 = 50.0`. Put `1.0 *` or `100.0 *` **before** the division. (Spark SQL and MySQL return decimals for `/`, but writing it explicitly is portable.)

**Calendar alternative:** generate every week (`generate_series` in Postgres, `sequence` + `explode` in Spark), LEFT JOIN the data, and treat missing weeks as 0. Then "previous row" really is the previous week, and the business decides whether a missing week means 0 or "no data".
</details>

**Common mistakes:** integer division; dividing by zero; trusting LAG across a gap.

**Deeper:** [LAG and missing periods](../01-sql/lag-and-missing-periods.md)

---

## Q7. Users with a login streak of 3+ consecutive days (gaps and islands)

**Question:** `logins(user_id, login_date)`, possibly several logins per day. Return each streak of 3 or more consecutive days per user. Then: return each user's **longest** streak, one row per user even when two streaks tie.

**What the interviewer is testing:** the **gaps-and-islands** trick (`date − ROW_NUMBER()`), removing duplicates first, and tie handling.

<details><summary>Model answer (30 seconds)</summary>

"First make one row per user per day with DISTINCT, otherwise a double login breaks the numbering. Then subtract ROW_NUMBER, ordered by date, from the date: consecutive days get the same result, so that's a group key for each streak. Group by user and that key, keep groups with count at least 3. For the longest streak, rank the streaks per user by length descending, with a tiebreaker like the latest start date, and keep row 1."
</details>

<details><summary>Detailed explanation</summary>

**Why `date − row_number` works** (user 1, after DISTINCT):

| login_date | row_number | date − row_number | |
|---|---|---|---|
| 01-01 | 1 | 12-31 | streak A |
| 01-02 | 2 | 12-31 | streak A |
| 01-03 | 3 | 12-31 | streak A |
| 01-05 | 4 | 01-01 | streak B |
| 01-06 | 5 | 01-01 | streak B |
| 01-07 | 6 | 01-01 | streak B |

Inside a streak, the date and the row number both go up by 1, so their difference stays constant. A gap in dates makes the difference jump.

```sql
WITH days AS (
  SELECT DISTINCT user_id, login_date FROM logins          -- one row per user per day
),
grouped AS (
  SELECT user_id, login_date,
         login_date - CAST(ROW_NUMBER() OVER (PARTITION BY user_id
                                              ORDER BY login_date) AS int) AS grp
  FROM days
)
SELECT user_id, MIN(login_date) AS start_date, MAX(login_date) AS end_date, COUNT(*) AS days
FROM grouped
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

**Result** on the sample: user 1 → 01-01..01-03 (3) and 01-05..01-07 (3); user 3 → 01-10..01-13 (4); user 2 (01-01, 01-03) → none. User 1 logged in **twice** on 01-02: without DISTINCT, the numbering goes 1, 2, 3, 4 over three dates, and the streak splits.

**Longest streak, one row per user:**

```sql
-- ... same days / grouped CTEs, then:
, streaks AS (
  SELECT user_id, MIN(login_date) AS start_date, COUNT(*) AS len
  FROM grouped GROUP BY user_id, grp
)
SELECT user_id, start_date, len
FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id
                                   ORDER BY len DESC, start_date DESC) AS rn
      FROM streaks) s
WHERE rn = 1;
```
User 1's two streaks tie at 3; the tiebreaker (`start_date DESC`) picks the latest, 01-05.

**Spark:** `date_sub(login_date, row_number)`; or `datediff(login_date, '1970-01-01') - row_number` for an integer key.
</details>

**Common mistakes:** forgetting DISTINCT; `RANK` with no tiebreaker for "longest" (returns two rows); using LAG for 3+ day streaks (works for 2, gets messy for N).

**Follow-ups:** *Streaks of weeks instead of days?* Same trick on `week_number`. *Sales up 4 weeks in a row?* Flag "up vs previous" with LAG, then gaps-and-islands on the flagged rows.

---

## Q8. Sessionization: split events into sessions with a 30-minute gap

**Question:** `events(user_id, ts)`. A new session starts when a user has been inactive for more than 30 minutes. Assign a session number to every event. Does a session end at midnight? Then: one bot user has 200 million events; what happens in Spark?

**What the interviewer is testing:** the **flag + running sum** pattern, asking a clarifying question, and window skew in Spark.

<details><summary>Model answer (30 seconds)</summary>

"First I'd ask whether sessions can cross midnight; usually yes, so I don't partition by date. Then two steps: flag an event as a new session if there's no previous event or the gap to LAG(ts) is over 30 minutes, then a running SUM of that flag per user, ordered by time, gives the session number. In Spark it's a shuffle by user and a sort, so a 200-million-event bot puts all its events in one task; I'd filter or separately handle bot traffic, since one user that busy isn't a human session anyway."
</details>

<details><summary>Detailed explanation</summary>

```sql
WITH flagged AS (
  SELECT user_id, ts,
         CASE WHEN LAG(ts) OVER (PARTITION BY user_id ORDER BY ts) IS NULL
                OR ts - LAG(ts) OVER (PARTITION BY user_id ORDER BY ts) > INTERVAL '30 minutes'
              THEN 1 ELSE 0 END AS new_session
  FROM events
)
SELECT user_id, ts, new_session,
       SUM(new_session) OVER (PARTITION BY user_id ORDER BY ts
                              ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS session_id
FROM flagged;
```

| user | ts | gap | new_session | session_id |
|---|---|---|---|---|
| 1 | 01-01 23:50 | – | 1 | 1 |
| 1 | 01-02 00:10 | 20 min | 0 | **1** (crosses midnight) |
| 1 | 01-02 01:00 | 50 min | 1 | 2 |
| 1 | 01-02 01:20 | 20 min | 0 | 2 |
| 2 | 01-01 10:00 | – | 1 | 1 |

**Why two steps:** you can't nest a window function inside another window function, so the flag is computed first (in a CTE), then summed.

**The 200M-event bot in Spark:** the window shuffles by `user_id`, so one task receives 200M rows to sort and scan: a straggler that the whole stage waits for, with heavy spill to disk. Options: detect bots (events per minute above a threshold) and route them to a separate path or drop them; or for very heavy users, sessionize per day and stitch sessions at day boundaries.
</details>

**Common mistakes:** partitioning by date (cuts sessions at midnight); `>=` vs `>` 30 minutes without asking; trying to nest windows.

**Follow-ups:** *Session duration and events per session?* Group by `user_id, session_id` with `MAX(ts) − MIN(ts)` and `COUNT(*)`. *Streaming?* Spark's `session_window` function, with a watermark.

---

## Q9. Day-1 retention, and the WHERE vs ON trap

**Question:** `users(user_id, signup_date)`, `activity(user_id, activity_date)`. Day-1 retention = the share of users, per signup date, who were active on the day after signing up. Users 1, 2, 3 signed up on 01-01; only user 1 was active on 01-02. What's the retention, and what happens if you move the date condition from `ON` to `WHERE`?

**What the interviewer is testing:** LEFT JOIN semantics, duplicates in activity, and the classic bug that turns a LEFT JOIN into an INNER JOIN.

<details><summary>Model answer (30 seconds)</summary>

"LEFT JOIN users to activity on the user and activity_date equal to signup_date plus 1, so every user stays in the denominator. Retention is count of distinct matched users over count of distinct users, as a decimal: 1 of 3, 0.33. If the date condition goes in WHERE instead, users with no matching activity get NULL there and are filtered out, so the denominator shrinks to just the retained users and retention shows 100%."
</details>

<details><summary>Detailed explanation</summary>

**Data traps to call out first:** activity has **duplicates** (user 1 twice on 01-02) → count DISTINCT users; activity on the **signup day itself** doesn't count as day 1; users with **no activity at all** must stay in the denominator; and agree on the **time zone** for "day".

```sql
SELECT u.signup_date,
       COUNT(DISTINCT u.user_id)                                  AS signups,
       COUNT(DISTINCT a.user_id)                                  AS retained_d1,
       ROUND(1.0 * COUNT(DISTINCT a.user_id) / COUNT(DISTINCT u.user_id), 2) AS d1_retention
FROM users u
LEFT JOIN activity a
       ON a.user_id = u.user_id
      AND a.activity_date = u.signup_date + 1        -- condition in ON
GROUP BY u.signup_date;
```

| signup_date | signups | retained_d1 | d1_retention |
|---|---|---|---|
| 01-01 | 3 | 1 | **0.33** |
| 01-02 | 1 | 1 | 1.00 |

**The trap:** with `LEFT JOIN activity a ON a.user_id = u.user_id WHERE a.activity_date = u.signup_date + 1`, users 2 and 3 either have no activity (NULL) or activity on another day; the WHERE removes those rows, so `signups` for 01-01 becomes **1** and retention **100%**.

**Rule:** conditions on the **right** table of a LEFT JOIN belong in `ON`. In `WHERE`, they filter out the unmatched rows the LEFT JOIN was meant to keep.
</details>

**Common mistakes:** date filter in WHERE; `COUNT(a.user_id)` without DISTINCT; integer division.

**Follow-ups:** *Day-7 retention?* `+ 7`, or "active any day in 1..7" with `BETWEEN`. *Cohort table for days 1–30?* Compute `activity_date − signup_date` as `day_n`, then pivot.

---

## Q10. Second highest salary (and return NULL if there isn't one)

**Question:** `emp(id, salary)` with salaries 100, 100, 90, 80. Return the second highest **distinct** salary as one row. What if every salary is 100?

**What the interviewer is testing:** distinct vs row position, and returning **one row with NULL** instead of **no rows**.

<details><summary>Model answer (20 seconds)</summary>

"Second highest distinct is 90, not the second 100. The cleanest version is MAX of salaries below the overall MAX: it returns 90 here, and NULL when everyone earns 100, because MAX over no rows is NULL. A LIMIT/OFFSET or DENSE_RANK version returns zero rows in that case, so I'd wrap it in a scalar subquery to still get one NULL row."
</details>

<details><summary>Detailed explanation</summary>

```sql
SELECT MAX(salary) AS second_highest
FROM emp
WHERE salary < (SELECT MAX(salary) FROM emp);
```
100, 100, 90, 80 → **90**. All 100 → **NULL** (one row).

**Other versions**

```sql
-- OFFSET: returns NO rows when there's no second salary...
SELECT DISTINCT salary FROM emp ORDER BY salary DESC LIMIT 1 OFFSET 1;

-- ...so wrap it as a scalar subquery to get one NULL row
SELECT (SELECT DISTINCT salary FROM emp ORDER BY salary DESC LIMIT 1 OFFSET 1) AS second_highest;

-- N-th highest in general
SELECT MAX(salary) FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS dr FROM emp
) t WHERE dr = 2;          -- MAX() again turns "no rows" into one NULL row
```

**Without ORDER BY or windows** (sometimes asked): the "count how many are higher" pattern from Q4: keep a salary that has exactly 1 distinct salary above it.
</details>

**Common mistakes:** `ORDER BY salary DESC LIMIT 1 OFFSET 1` without DISTINCT (returns the second 100); returning no rows when the question expects NULL.

---

## Q11. Cancellation rate per day, excluding banned users (LeetCode 262 style)

**Question:** `trips(id, client_id, driver_id, status, request_at)` and `users(users_id, banned, role)`. For each day from 2013-10-01 to 2013-10-03, return the cancellation rate (cancelled ÷ all trips, 2 decimals), counting only trips where **both** the client and the driver are not banned. Then: what breaks if you write the exclusion as `client_id NOT IN (SELECT users_id FROM users WHERE banned = 'Yes')`?

**What the interviewer is testing:** joining the same table twice with different roles, conditional counting, and the `NOT IN` + NULL trap.

<details><summary>Model answer (30 seconds)</summary>

"Join users twice, once as the client and once as the driver, each with banned = 'No', so a trip survives only if both are unbanned. Filter the date range, group by day, and compute SUM of a CASE for cancelled statuses times 1.0 over COUNT(*), rounded to 2. With NOT IN, if the banned list ever contains a NULL users_id, every comparison becomes UNKNOWN and the query returns no rows, so I'd use the joins or NOT EXISTS."
</details>

<details><summary>Detailed explanation</summary>

```sql
SELECT t.request_at AS day,
       ROUND(1.0 * SUM(CASE WHEN t.status LIKE 'cancelled%' THEN 1 ELSE 0 END)
                 / COUNT(*), 2) AS cancellation_rate
FROM trips t
JOIN users c ON c.users_id = t.client_id AND c.banned = 'No'
JOIN users d ON d.users_id = t.driver_id AND d.banned = 'No'
WHERE t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY t.request_at;
```

Sample (client 2 is banned, so their 3 trips are dropped):

| day | unbanned trips | cancelled | rate |
|---|---|---|---|
| 10-01 | 3 | 1 | **0.33** |
| 10-02 | 2 | 0 | 0.00 |
| 10-03 | 2 | 1 | 0.50 |

**The NOT IN trap, tested:** after adding a banned user row with `users_id = NULL`, `WHERE client_id NOT IN (SELECT users_id FROM users WHERE banned = 'Yes')` returned **0 trips**, while the `NOT EXISTS` version returned the correct **7**. `x NOT IN (2, NULL)` = `x <> 2 AND x <> NULL` = `TRUE AND UNKNOWN` = UNKNOWN, which is never TRUE.

```sql
WHERE NOT EXISTS (SELECT 1 FROM users b
                  WHERE b.banned = 'Yes' AND b.users_id = t.client_id)
```
</details>

**Common mistakes:** excluding only banned clients (forgetting drivers); integer division; `NOT IN` against a nullable column.

**Deeper:** [IN, EXISTS, NOT IN, NOT EXISTS (and the NULL trap)](../01-sql/in-exists-not-in-null-trap.md)

---

## Q12. Products frequently bought together

**Question:** `order_items(order_id, product)`. For every pair of products, count how many orders contain both, highest first. Order 3 contains butter **twice**. What's the count for bread + butter?

**What the interviewer is testing:** a **self-join** on the order, avoiding mirrored pairs, and removing duplicates **before** the join.

<details><summary>Model answer (20 seconds)</summary>

"Self-join order_items to itself on order_id with a.product < b.product: that gives each pair once, never (bread, bread) and never both (bread, butter) and (butter, bread). Count rows per pair. But first take DISTINCT order_id, product, because a product listed twice in one order would double-count that order. Here bread and butter are together in 4 orders; without DISTINCT you'd get 5."
</details>

<details><summary>Detailed explanation</summary>

```sql
WITH oi AS (
  SELECT DISTINCT order_id, product FROM order_items     -- one row per product per order
)
SELECT a.product AS product_1, b.product AS product_2, COUNT(*) AS orders_together
FROM oi a
JOIN oi b
  ON a.order_id = b.order_id
 AND a.product < b.product                                -- each pair once, no self-pairs
GROUP BY a.product, b.product
ORDER BY orders_together DESC;
```

**Why `<` and not `<>`:** `<>` returns both (bread, butter) and (butter, bread), doubling every count. `<` keeps only the alphabetical order.

**Tested:** bread + butter = **4** with DISTINCT, **5** without it (order 3's two butter rows each pair with bread).

**Cost:** an order with k products produces k(k−1)/2 pairs. Orders with hundreds of items explode the join; in Spark, filter very large orders or cap k.
</details>

**Common mistakes:** `<>` instead of `<`; no DISTINCT; counting rows of the original table instead of orders.

**Follow-ups:** *Support and confidence (market-basket analysis)?* Divide pair counts by total orders, or by the orders containing product_1.

---

## Q13. The purchase where a customer's total spend first reaches 1,000

**Question:** `purchases(customer_id, purchase_id, ts, amount)`. For each customer, return the purchase at which their cumulative spend first reaches 1,000 or more. Customer 1 spends 400, 500, 200, 900. Which purchase? What about customers who never reach 1,000?

**What the interviewer is testing:** a running total with a deterministic order, then "first row that meets a condition".

<details><summary>Model answer (20 seconds)</summary>

"Running SUM per customer ordered by time with purchase_id as tiebreaker, ROWS frame. Then among rows where the running total is at least 1,000, take the first per customer with ROW_NUMBER. Customer 1 goes 400, 900, 1,100, so it's the third purchase. Customers who never reach 1,000 have no qualifying rows, so they're simply absent, unless the question wants them with NULL, then I'd LEFT JOIN from customers."
</details>

<details><summary>Detailed explanation</summary>

```sql
WITH running AS (
  SELECT *,
         SUM(amount) OVER (PARTITION BY customer_id
                           ORDER BY ts, purchase_id
                           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS total_so_far
  FROM purchases
),
hits AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY ts, purchase_id) AS rn
  FROM running
  WHERE total_so_far >= 1000
)
SELECT customer_id, purchase_id, ts, total_so_far
FROM hits
WHERE rn = 1;
```

| customer | purchases (running total) | Result |
|---|---|---|
| 1 | 400 (400), 500 (900), **200 (1,100)**, 900 (2,000) | purchase 3 |
| 2 | **1,200 (1,200)** | purchase 5 (first purchase alone crosses it) |
| 3 | 300 (300), 300 (600) | not returned |

**Why filter in a second step:** a window function can't appear in WHERE of the same query level (WHERE runs before windows are computed), so the running total is computed in a CTE first.
</details>

**Common mistakes:** filtering `total_so_far >= 1000` then taking `MAX` (gets the last, not the first); RANGE frame with tied timestamps; no tiebreaker.

---

## Q14. Month-over-month growth, NULL when the previous calendar month is missing

**Question:** `monthly(month, revenue)` with January, February, April, May (no March). Return the % change vs the **previous calendar month**. What should April show?

**What the interviewer is testing:** the same "previous row is not the previous period" trap as Q6, with month arithmetic.

<details><summary>Model answer (15 seconds)</summary>

"LAG both the month and the revenue, and only compute the change when the previous row's month is exactly one calendar month earlier; otherwise NULL. April's previous row is February, so April is NULL; May vs April is 10%."
</details>

<details><summary>Detailed explanation</summary>

```sql
SELECT month, revenue,
       CASE WHEN prev_month = month - INTERVAL '1 month'
            THEN ROUND(100.0 * (revenue - prev_rev) / NULLIF(prev_rev, 0), 1)
       END AS mom_pct
FROM (
  SELECT *,
         LAG(month)   OVER (ORDER BY month) AS prev_month,
         LAG(revenue) OVER (ORDER BY month) AS prev_rev
  FROM monthly
) t;
```

| month | revenue | mom_pct |
|---|---|---|
| Jan | 100 | NULL (no previous) |
| Feb | 120 | 20.0 |
| Apr | 90 | **NULL** (March missing) |
| May | 99 | 10.0 |

**Why `INTERVAL '1 month'` and not `− 30`:** months have 28–31 days. Store months as the first day of the month (`date_trunc('month', ts)`) so the comparison is exact. In Spark: `add_months(month, -1)`.
</details>

**Common mistakes:** trusting LAG across a gap; subtracting 30 days; integer division.

**Deeper:** [LAG and missing periods](../01-sql/lag-and-missing-periods.md)
