# IN, EXISTS, NOT IN, NOT EXISTS (and the NULL trap)

> **In one line:** `IN` and `EXISTS` keep rows that **have** a match; `NOT IN` and `NOT EXISTS` keep rows that **don't**. They give the same answer until a **NULL** appears, and then `NOT IN` can silently return **nothing at all**.

## Why should I care?

"Find customers who never ordered", "find users not in the banned list", "find records missing from the target table": data engineers write this kind of query every week, often in reconciliation and data-quality checks.

The usual first attempt is `WHERE id NOT IN (SELECT id FROM other_table)`. It works in testing. Then one day the other table gets a single blank (NULL) id, perhaps from a guest checkout, a bad CSV line or a failed lookup, and the query returns **zero rows with no error**. Your report says "no missing records" when there are thousands.

Interviewers love this trap because it separates people who've only written SQL from people who've debugged it in production.

## Words used on this page

| Word | Meaning |
|---|---|
| **Subquery** | A `SELECT` inside another query, in brackets |
| **Correlated subquery** | A subquery that refers to the outer row (`WHERE o.customer_id = c.customer_id`), so it's checked once per outer row |
| **NULL** | "Value unknown". Not zero, not empty text |
| **UNKNOWN** | The third answer a SQL comparison can give, besides TRUE and FALSE. Any comparison with NULL gives UNKNOWN |
| **Semi-join** | "Keep rows of A that have **at least one** match in B". What `IN` and `EXISTS` do |
| **Anti-join** | "Keep rows of A that have **no** match in B". What `NOT IN` and `NOT EXISTS` do |

## The idea (no jargon)

You're a guard at a party with a printed **"not allowed in" list**: Ravi, and one line where the name is **smudged and unreadable**.

- **NOT IN guard:** for each guest, asks "are you different from **every** name on the list?" Asha arrives. She's not Ravi, but is she the smudged name? The guard **can't be sure**, so to be safe he turns her away. He does the same to everyone. **Nobody gets in.**
- **NOT EXISTS guard:** for each guest, asks "can I **find** your name on the list?" Asha: no clear match, so she's in. Ravi: clear match, so he's out. The smudged line never matches anyone, so it's simply ignored.

That's the whole trap. The rest of this page shows it in SQL, step by step.

---

## Step by step, with a tiny example

Two tables. Order 104 is a **guest checkout**, so it has no customer (NULL):

`customers`
| customer_id | name |
|---|---|
| 1 | Asha |
| 2 | Ravi |
| 3 | Meena |
| 4 | John |

`orders`
| order_id | customer_id |
|---|---|
| 101 | 1 |
| 102 | 1 |
| 103 | 3 |
| 104 | **NULL** |

Every result on this page was produced by running the query in SQLite. PostgreSQL, SQL Server, MySQL, Snowflake and Spark SQL follow the same SQL-standard rules for NULL.

### Part 1: the positive questions (IN and EXISTS)

**Question:** which customers placed at least one order? Expected answer: **Asha, Meena.**

#### IN

```sql
SELECT *
FROM customers
WHERE customer_id IN (SELECT customer_id FROM orders);
```

| customer_id | name |
|---|---|
| 1 | Asha |
| 3 | Meena |

How to read it: build the list `(1, 1, 3, NULL)`, then keep each customer whose id is in that list.

#### EXISTS

```sql
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1                              -- what you select doesn't matter
    FROM orders o
    WHERE o.customer_id = c.customer_id   -- linked to the outer row
);
```

| customer_id | name |
|---|---|
| 1 | Asha |
| 3 | Meena |

How to read it: for each customer, ask "**is there at least one** order row with my id?" Yes → keep. `SELECT 1` is a convention: EXISTS only checks whether a row exists, never its values.

#### ⚠️ Why not just JOIN?

```sql
SELECT c.*
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id;
```

| customer_id | name |
|---|---|
| 1 | Asha |
| 1 | Asha |
| 3 | Meena |

❌ **Asha appears twice**, because she has two orders. A JOIN returns one row **per match**. `IN` and `EXISTS` return each customer **once**, however many matches there are. If you "fix" the JOIN with `DISTINCT`, you're doing extra work to undo the duplicates you just created.

> **Rule:** use a JOIN when you need columns **from** the other table. To filter on "has a match", use `IN` or `EXISTS`.

---

### Part 2: the negative questions (NOT IN and NOT EXISTS)

**Question:** which customers **never** placed an order? Expected answer: **Ravi, John.**

#### ❌ NOT IN

```sql
SELECT *
FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders);
```

Result:

| customer_id | name |
|---|---|
| *(no rows)* | |

**Zero rows.** Ravi and John never ordered, yet the query found nobody. There's no error and no warning. To see why, we need three small rules.

---

## Why NOT IN breaks: three rules

### Rule 1: any comparison with NULL gives UNKNOWN

NULL means "unknown value". Is 1 equal to an unknown number? You can't say yes or no, so SQL answers **UNKNOWN**.

| Expression | Result |
|---|---|
| `1 = NULL` | UNKNOWN |
| `1 <> NULL` | UNKNOWN |
| `NULL = NULL` | UNKNOWN (two unknowns aren't known to be equal) |
| `NULL IS NULL` | TRUE ✅ (this is how you test for NULL) |

### Rule 2: WHERE keeps a row only if the condition is TRUE

| Condition result | Row kept? |
|---|---|
| TRUE | ✅ Yes |
| FALSE | ❌ No |
| **UNKNOWN** | ❌ **No** |

### Rule 3: how AND and OR treat UNKNOWN

Think of UNKNOWN as "maybe":

| Expression | Result | Plain English |
|---|---|---|
| TRUE **OR** UNKNOWN | **TRUE** | One side is definitely true, so the OR is true |
| FALSE **OR** UNKNOWN | UNKNOWN | It depends on the maybe |
| TRUE **AND** UNKNOWN | **UNKNOWN** | Both must be true, and one is only a maybe |
| FALSE **AND** UNKNOWN | FALSE | One side is definitely false, so the AND is false |

### Putting it together

`IN` is shorthand for **OR** checks, and `NOT IN` is shorthand for **AND** checks:

```
customer_id IN     (1, 1, 3, NULL)   means   id = 1  OR  id = 1  OR  id = 3  OR  id = NULL
customer_id NOT IN (1, 1, 3, NULL)   means   id <> 1 AND id <> 1 AND id <> 3 AND id <> NULL
```

Trace **NOT IN** for every customer:

| Customer | `<> 1` | `<> 3` | `<> NULL` | All ANDed | Kept? |
|---|---|---|---|---|---|
| 1 Asha | FALSE | TRUE | UNKNOWN | FALSE | ❌ (correct) |
| 2 Ravi | TRUE | TRUE | UNKNOWN | **UNKNOWN** | ❌ **wrong!** |
| 3 Meena | TRUE | FALSE | UNKNOWN | FALSE | ❌ (correct) |
| 4 John | TRUE | TRUE | UNKNOWN | **UNKNOWN** | ❌ **wrong!** |

Ravi passes every real check, but `Ravi <> NULL` is UNKNOWN, so the whole AND chain becomes UNKNOWN, and `WHERE` drops him. **One NULL in the list makes every "not in" row UNKNOWN.**

Note where the NULL is: it's in the **list** (the subquery), not in the customers table. The list is checked against **every** customer, so the NULL poisons **every** row, not just one.

Compare **IN** (Part 1), which wasn't affected:

| Customer | `= 1` | `= 3` | `= NULL` | All ORed | Kept? |
|---|---|---|---|---|---|
| 1 Asha | **TRUE** | FALSE | UNKNOWN | **TRUE** | ✅ |
| 2 Ravi | FALSE | FALSE | UNKNOWN | UNKNOWN | ❌ (correct anyway) |

With OR, one TRUE is enough, so the UNKNOWN doesn't matter. **The trap only bites `NOT IN`.**

---

## The fixes

### ✅ Fix 1: NOT EXISTS (the default choice)

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
);
```

| customer_id | name |
|---|---|
| 2 | Ravi |
| 4 | John |

**Why it's safe:** for each customer, EXISTS asks *"did **any** order row match TRUE?"* The answer is always yes or no, never "maybe".

| Customer | Check each order row: `o.customer_id = c.customer_id` | Any TRUE? | NOT EXISTS | Kept? |
|---|---|---|---|---|
| 1 Asha | 1=1 **TRUE**, 1=1 TRUE, 3=1 FALSE, NULL=1 UNKNOWN | Yes | FALSE | ❌ |
| 2 Ravi | 1=2 FALSE, 1=2 FALSE, 3=2 FALSE, NULL=2 UNKNOWN | **No** | TRUE | ✅ |
| 3 Meena | 3=3 **TRUE** … | Yes | FALSE | ❌ |
| 4 John | all FALSE or UNKNOWN | **No** | TRUE | ✅ |

The NULL order row gives UNKNOWN, which simply counts as "not a match". It's ignored instead of poisoning the result.

### ✅ Fix 2: LEFT JOIN ... IS NULL (the "anti-join" pattern)

```sql
SELECT c.*
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.order_id IS NULL;     -- no order matched this customer
```

| customer_id | name |
|---|---|
| 2 | Ravi |
| 4 | John |

How to read it: the LEFT JOIN keeps every customer, and customers with no matching order get NULLs in the order columns. Then keep only those.

⚠️ Test a column that **can't be NULL in a real match**, such as the primary key `o.order_id`. If you test a nullable column, real matches can slip through.

### ⚠️ Fix 3: keep NOT IN, but filter out NULLs

```sql
SELECT *
FROM customers
WHERE customer_id NOT IN (
    SELECT customer_id FROM orders
    WHERE customer_id IS NOT NULL      -- remove the poison
);
```

| customer_id | name |
|---|---|
| 2 | Ravi |
| 4 | John |

It works, but it relies on **every** future developer remembering that line. It's fragile, so prefer NOT EXISTS.

---

## Two edge cases that surprise people

### Edge case 1: a NULL on the outer side

Add a customer with no id: `(NULL, 'Ghost')`. Now compare Fix 3 and Fix 1:

| Method | Rows returned |
|---|---|
| NOT IN (subquery filtered for NULLs) | Ravi, John |
| NOT EXISTS | Ravi, John, **Ghost** |

- **NOT IN:** `NULL NOT IN (1, 3)` → `NULL <> 1 AND NULL <> 3` → UNKNOWN → Ghost dropped.
- **NOT EXISTS:** "is there any order where `customer_id = NULL`?" No match can ever be TRUE, so Ghost is kept.

Which one is right depends on the business question. Usually a row with no key is a **data-quality problem**, and the best answer is to report it separately, not silently include or exclude it. Mention this in an interview.

### Edge case 2: an empty list

If the subquery returns **no rows at all**, then `x NOT IN (empty list)` is **TRUE** for every row, even when `x` is NULL. There's nothing to compare against, so there's nothing to fail. (Verified: `NULL NOT IN (empty)` → TRUE, `5 NOT IN (empty)` → TRUE.)

---

## In Spark

The same rules apply in Spark SQL. In the DataFrame API, semi- and anti-joins are join types:

```python
# customers who have at least one order (like EXISTS)
customers.join(orders, on="customer_id", how="left_semi")

# customers who have no order (like NOT EXISTS)
customers.join(orders, on="customer_id", how="left_anti")
```

- `left_semi` / `left_anti` return **only the left table's columns**, and each left row **at most once**, so there are no JOIN duplicates.
- `left_anti` with an equality condition behaves like **NOT EXISTS**: a NULL key on either side simply doesn't match.
- A SQL `NOT IN (subquery)` must follow the strict NULL rules above, so Spark plans a special **null-aware anti-join**. Depending on the Spark version and the number of columns compared, this can fall back to a **BroadcastNestedLoopJoin**, which compares every row with every row and can be very slow on large tables. That's one more reason to write `NOT EXISTS` / `left_anti`. Check with `explain()`.

---

## When it goes wrong

| Trap | What happens | Fix |
|---|---|---|
| `NOT IN (subquery)` where the subquery can return NULL | Returns **zero rows**, silently | `NOT EXISTS` |
| JOIN used to filter "has a match" | Duplicate rows (one per match) | `EXISTS` / `IN` / `left_semi` |
| LEFT JOIN anti-join testing a nullable column | Real matches look like non-matches | Test the right table's primary key |
| `= NULL` instead of `IS NULL` | Never TRUE, so the filter matches nothing | `IS NULL` / `IS NOT NULL` |
| NULL keys on the outer table | NOT IN drops them; NOT EXISTS keeps them | Decide explicitly, and report bad keys separately |
| Huge literal list `IN (1, 2, ..., 50000)` | Slow parsing and planning | Load the list into a table and join or use EXISTS |

## Compare

| | `IN` | `EXISTS` | `NOT IN` | `NOT EXISTS` | `LEFT JOIN ... IS NULL` |
|---|---|---|---|---|---|
| Question | Has a match | Has a match | Has no match | Has no match | Has no match |
| Join type | Semi | Semi | Anti (null-aware) | Anti | Anti |
| Duplicates in output? | No | No | No | No | No (if the test column is a key) |
| Safe when the subquery has NULLs? | ✅ | ✅ | ❌ **returns nothing** | ✅ | ✅ |
| Can compare several columns? | Some engines (`(a, b) IN (...)`) | ✅ any condition | Some engines | ✅ any condition | ✅ |
| Recommended | ✅ for short lists or non-null keys | ✅ | ⚠️ only with `IS NOT NULL` | ✅ **default** | ✅ |

**Performance:** modern optimizers (PostgreSQL, SQL Server, Snowflake, Spark) usually turn `IN`/`EXISTS` into the same semi-join and `NOT EXISTS`/`LEFT JOIN IS NULL` into the same anti-join, so pick the one that's **correct and clear**. The exception is `NOT IN`: its NULL rules can force a slower plan.

---

## Interview questions

**1. Find customers who never placed an order. Which way do you write it, and why?**
<details><summary>Answer</summary>

```sql
SELECT * FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```
NOT EXISTS is NULL-safe. NOT IN would return no rows at all if any `orders.customer_id` is NULL, for example a guest checkout.
</details>

**2. `WHERE id NOT IN (SELECT id FROM blocked)` suddenly returns zero rows. Nothing else changed. What happened?**
<details><summary>Answer</summary>

A NULL got into `blocked.id`. `NOT IN` expands to `id <> a AND id <> b AND id <> NULL`. `id <> NULL` is UNKNOWN, so every row's condition is UNKNOWN or FALSE, never TRUE, and WHERE drops them all. Fix: `NOT EXISTS`, or add `WHERE id IS NOT NULL` inside the subquery. Then find out how the NULL got in, because that's a data-quality issue too.
</details>

**3. Does a NULL in the list break `IN` (without NOT)?**
<details><summary>Answer</summary>

No. `IN` expands to OR checks. A matching row gets TRUE OR UNKNOWN = TRUE and is kept. A non-matching row gets UNKNOWN and is dropped, which is correct anyway.
</details>

**4. The list is `(5, NULL)`. Is the row with id 5 kept by `WHERE id NOT IN (5, NULL)`?**
<details><summary>Answer</summary>

Dropped. `5 <> 5` is FALSE, and FALSE AND anything is FALSE. That's correct here, since 5 is in the list. The surprising case is a row like id 7: `7 <> 5` is TRUE, `7 <> NULL` is UNKNOWN, so TRUE AND UNKNOWN = UNKNOWN, and 7 is wrongly dropped too.
</details>

**5. Why use EXISTS instead of a JOIN to find customers who ordered?**
<details><summary>Answer</summary>

A JOIN returns one row per matching order, so a customer with 5 orders appears 5 times. EXISTS (a semi-join) returns each customer once and can stop at the first match. Use a JOIN only when you need columns from the orders table.
</details>

**6. How do you write "customers with no orders" in the Spark DataFrame API?**
<details><summary>Answer</summary>

`customers.join(orders, on="customer_id", how="left_anti")`. It returns only customer columns, each customer at most once, and NULL keys simply don't match, so it behaves like NOT EXISTS.
</details>

**7. What does `SELECT 1` mean inside EXISTS? Would `SELECT *` be slower?**
<details><summary>Answer</summary>

EXISTS only checks whether any row comes back; the selected values are never read. `SELECT 1` is a convention that makes this obvious. Databases ignore the select list inside EXISTS, so `SELECT *` isn't slower in practice.
</details>

## Remember

- **IN / EXISTS** mean "has a match"; **NOT IN / NOT EXISTS** mean "has no match". All of them return each outer row **at most once**, unlike a JOIN.
- **NULL = unknown.** Any comparison with NULL is **UNKNOWN**, and `WHERE` drops UNKNOWN rows.
- `NOT IN` = a chain of `<>` joined by **AND**. **One NULL in the list makes every row UNKNOWN, so you get zero rows**, silently.
- **Default to `NOT EXISTS`** (or `LEFT JOIN ... IS NULL`, or `left_anti` in Spark). They're NULL-safe and usually just as fast.
- Interview line: *"I'd use NOT EXISTS. If the subquery ever returns a NULL, NOT IN filters out everything."*
