# SQL

## Pages
| Page | One-line idea |
|---|---|
| [Window frames: ROWS vs RANGE](window-frames-rows-vs-range.md) | `ROWS` adds up rows one at a time; `RANGE` adds every tied row in one go |
| [LAG and missing periods](lag-and-missing-periods.md) | `LAG` looks at the previous *row*. To compare with the previous *week*, make sure every week has a row |
| [Indexes and joins: Postgres / MySQL vs Spark](indexes-and-joins-databases-vs-spark.md) | Databases jump to rows with B-tree indexes and never shuffle; Spark has no indexes, so it skips, scans in parallel and shuffles |
| [IN, EXISTS, NOT IN, NOT EXISTS (and the NULL trap)](in-exists-not-in-null-trap.md) | All four filter on "has / has no match"; one NULL in a `NOT IN` list returns zero rows, so default to `NOT EXISTS` |
| [Latest row per key (deduplication)](latest-row-per-key.md) | `ROW_NUMBER()` newest first with a tie-breaker, keep `rn = 1`; order by event time, not arrival order |

## 5-minute cheat sheet

**Window function = a calculation across related rows that keeps every row.** (`GROUP BY` squashes rows into one; a window function doesn't.)

```sql
function(...) OVER (
    PARTITION BY ...   -- which rows belong together (like a group)
    ORDER BY ...       -- the order inside each group
    ROWS | RANGE ...   -- the frame: which rows count for this row
)
```

| Need | Use |
|---|---|
| Exactly one row per group (dedupe, latest record) | `ROW_NUMBER()` |
| Top N **including ties**, with gaps (1, 1, 3) | `RANK()` |
| Top N **distinct values**, no gaps (1, 1, 2) | `DENSE_RANK()` |
| Running total | `SUM(x) OVER (PARTITION BY ... ORDER BY ... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` |
| Previous or next row's value | `LAG(x)` / `LEAD(x)` |
| Compare with the previous **period** when periods can be missing | Calendar table + `LEFT JOIN` + `COALESCE`, *then* `LAG` |

**Traps interviewers check:**
- With `ORDER BY` and no frame, the default frame is **RANGE**, so tied rows get the **same** running total.
- If the `ORDER BY` isn't unique, the order of tied rows is **not guaranteed**. Add a tie-breaker column (e.g. an ID).
- In PostgreSQL and SQL Server, `int / int` is **integer division**: `5 / 2 = 2`. Multiply by `100.0` first.
- Dividing by a value that can be 0? Wrap it: `NULLIF(x, 0)`.
- `NOT IN (subquery)` returns **zero rows** if the subquery contains a NULL. Use `NOT EXISTS`.
- To filter on "has a match", use `EXISTS`/`IN`, not a JOIN (a JOIN duplicates rows, one per match).
