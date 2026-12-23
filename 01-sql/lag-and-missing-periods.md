# LAG and missing periods

> **In one line:** `LAG` returns the value from the **previous row**, not the previous week. If a week has no row, `LAG` silently skips it, so first create a row for every period.

## Why should I care?

"Week-over-week growth" is one of the most common interview questions, and one of the most common bugs in real reports. If a store sells nothing one week, there's usually **no row** for that week. The report then compares this week with the week **two** weeks ago and shows growth that never happened.

## Words used on this page

| Word | Meaning |
|---|---|
| `LAG(x)` | The value of `x` from the **previous row** in the window's order |
| **Calendar table** (date spine) | A table with **one row for every** day, week or month, whether or not anything happened |
| `COALESCE(a, 0)` | "Use `a`, but if it's NULL, use 0" |
| `NULLIF(a, 0)` | "Use `a`, but if it's 0, use NULL" (to avoid dividing by zero) |

## The idea (no jargon)

You're comparing each page of a diary with the page before it, but someone **tore out** a page. "The page before" is now two days back, and nothing tells you a page is missing. The fix: **put a blank page back** for every missing day, *then* compare.

## Step by step, with a tiny example

| week_start | sales |
|---|---|
| 2026-11-02 | 500 |
| 2026-11-09 | 600 |
| 2026-11-23 | 900 |

The week of **2026-11-16 is missing**: no sales, so no row.

### The naive query

```sql
SELECT week_start, sales,
       LAG(sales) OVER (ORDER BY week_start) AS prev_sales
FROM weekly_sales;
```

| week_start | sales | prev_sales |
|---|---|---|
| 11-02 | 500 | NULL |
| 11-09 | 600 | 500 |
| 11-23 | 900 | **600** ❌ |

For 11-23, `LAG` returns **600**, the 11-09 value. The report shows **+50% growth**, when the week before actually had **0** sales. The −100% drop on 11-16 never appears at all.

### Quick fix ⚠️ (right number, but still a missing row)

Check that the previous row really is the previous week:

```sql
CASE WHEN LAG(week_start) OVER (ORDER BY week_start) = week_start - INTERVAL '7 days'
     THEN LAG(sales) OVER (ORDER BY week_start)
     ELSE 0
END AS prev_sales
```

11-23 now gets `prev_sales = 0`. ✅ But there's still **no row** for 11-16, so the report can't show the −100% drop.

> **Key fact:** window functions only see rows that **exist**. They can't create a missing row.

### Proper fix ✅: calendar table + LEFT JOIN

```sql
WITH weeks AS (                 -- 1. one row for EVERY week
  SELECT generate_series(DATE '2026-11-02',
                         DATE '2026-11-23',
                         INTERVAL '7 days')::date AS week_start
),
filled AS (                     -- 2. attach sales; missing weeks become 0
  SELECT w.week_start,
         COALESCE(s.sales, 0) AS sales
  FROM weeks w                  -- calendar on the LEFT
  LEFT JOIN weekly_sales s
         ON s.week_start = w.week_start
)
SELECT week_start, sales,       -- 3. now plain LAG is correct
       LAG(sales) OVER (ORDER BY week_start) AS prev_sales,
       ROUND((sales - LAG(sales) OVER (ORDER BY week_start)) * 100.0
             / NULLIF(LAG(sales) OVER (ORDER BY week_start), 0), 1) AS wow_pct
FROM filled
ORDER BY week_start;
```

| week_start | sales | prev_sales | wow_pct |
|---|---|---|---|
| 11-02 | 500 | NULL | NULL |
| 11-09 | 600 | 500 | 20.0 |
| **11-16** | **0** | 600 | **−100.0** |
| 11-23 | 900 | 0 | NULL |

Trace why each piece matters:
- **The calendar goes on the LEFT** of the join. Put it on the right and the missing week disappears again.
- **`COALESCE(s.sales, 0)`:** after a LEFT JOIN, the missing week has `sales = NULL`. Without COALESCE, every growth calculation that touches it is NULL.
- **`* 100.0`:** forces decimal maths. In PostgreSQL and SQL Server, `int / int` drops the decimals.
- **`NULLIF(..., 0)`:** growth from 0 is undefined, so we return NULL instead of crashing on divide-by-zero. In an interview, say what the business wants shown there ("new", "n/a").

### Building the calendar in other engines

| Engine | How |
|---|---|
| PostgreSQL | `generate_series(start, end, interval)` |
| Spark SQL | `explode(sequence(DATE '2026-11-02', DATE '2026-11-23', INTERVAL 7 DAYS))` |
| Any warehouse | A permanent `dim_date` table (the usual choice in a data warehouse) |

**Many stores?** Build the spine as **every store × every week** (a `CROSS JOIN` of stores and weeks), then LEFT JOIN the sales and use `PARTITION BY store_id` in the LAG.

## Compare

| Approach | Right number for 11-23? | Shows the 11-16 row? | Cost |
|---|---|---|---|
| Plain `LAG` | ❌ | ❌ | Cheapest |
| `LAG` + date check | ✅ | ❌ | Cheap |
| Calendar + LEFT JOIN + COALESCE | ✅ | ✅ | One extra join |

## Interview questions

**1. Weekly sales has no row for a week with zero sales. What does `LAG(sales)` return for the following week?**
<details><summary>Answer</summary>

The sales from **two** weeks earlier, because `LAG` takes the previous *row*, not the previous calendar week. Growth is then compared against the wrong week.
</details>

**2. How do you make the missing week appear in the output?**
<details><summary>Answer</summary>

Generate a calendar (date spine) with every week, `LEFT JOIN` the sales onto it (calendar on the left), `COALESCE(sales, 0)`, and only then apply `LAG`. Window functions can't create rows, so the rows must exist first.
</details>

**3. After the LEFT JOIN, why isn't `sales` 0 for the missing week?**
<details><summary>Answer</summary>

A LEFT JOIN fills non-matching columns with **NULL**, not 0. Use `COALESCE(s.sales, 0)`.
</details>

## Remember

- `LAG` = previous **row**, not previous period.
- Window functions only see rows that **exist**.
- Fix: **calendar on the LEFT → LEFT JOIN → COALESCE → then LAG**.
- Guard percentages: `* 100.0` (decimal maths) and `NULLIF(denominator, 0)`.
