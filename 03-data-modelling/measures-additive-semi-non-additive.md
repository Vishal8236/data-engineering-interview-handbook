# Measures: additive, semi-additive and non-additive

> **In one line:** before you add up a number, ask **"if I add up the rows, is the total a real thing in the world?"**. If it always is, the number is **additive**. If it is for some groupings but not across time, it's **semi-additive**. If it never is, it's **non-additive**.

## Why should I care?

Dashboards add numbers up all the time, often without asking you. Drag "Month" onto a chart in Power BI or QuickSight and the tool **sums** the numeric column by default.

That's fine for "units shipped". For "units in stock" it shows December's inventory about **31 times too high**, because it added up 31 daily balances. For "on-time %" it can report a rate that no single package ever had.

These bugs give no error. The query runs, the chart looks normal, and the number is wrong. In a data-modelling interview, knowing which numbers can be added, and designing tables so the safe way is the easy way, is what separates a table designer from a table filler.

## Words used on this page

| Word | Meaning |
|---|---|
| **Fact table** | A table of numbers about things that happened or states that were measured: orders, shipments, daily stock |
| **Dimension** | A table that describes the *who, what, where, when*: customer, product, warehouse, date. You **filter and group by** these |
| **Grain** | What one row of the fact table means, said as "one row per ___". Example: "one row per day per warehouse per product" |
| **Measure** | A number column in a fact table that you calculate with (total, average). Example: `units_shipped` |
| **Label** (attribute, key) | A column that describes or identifies, such as `customer_id` or `product_name`. Not a measure: adding customer IDs means nothing |
| **Transaction fact** | One row per event that **happened**: a shipment, a refund |
| **Periodic snapshot** | One row per thing per **regular time point**, whether or not anything happened. Example: stock at the end of every day |
| **Warehouse / FC** | A building that stores products. E-commerce companies often call it a *fulfilment centre (FC)* |

## The idea (no jargon)

Picture your phone's health app, which records three things every day:

| day | steps_walked | body_weight_kg | battery_pct_at_night |
|---|---|---|---|
| Mon | 8,000 | 70 | 40% |
| Tue | 6,000 | 70 | 60% |

- **Steps walked → additive.** Mon + Tue = 14,000 steps. ✅ You really walked 14,000 steps. Each row is something that **happened**, so adding rows is always fine.
- **Body weight → semi-additive.** Mon + Tue = 140 kg. ❌ You don't weigh 140 kg; it's the same body weighed twice. But **you + your brother on Monday** = 70 + 75 = 145 kg. ✅ That's real: the load on a lift with both of you in it. Each row is a **level at a moment**. You can add *different things at the same moment*, but not *the same thing across moments*.
- **Battery % → non-additive.** 40% + 60% = 100%. ❌ Nonsense. It's already a **ratio**, so adding (or even averaging) it doesn't give a real thing.

The three boxes on a real e-commerce warehouse:

| Life example | Warehouse example | Box |
|---|---|---|
| Steps walked (something happened) | units shipped, refund paid, order amount | **Additive** |
| Body weight (a level at a moment) | units in stock today, account balance | **Semi-additive** |
| Battery % (a ratio) | on-time delivery %, return rate %, average order value | **Non-additive** |

### How to decide, in 3 questions

1. Is it a label (ID, name, date)? → **not a measure**
2. Is it already a %, ratio or average? → **non-additive**
3. Is it a **level / balance** at a point in time? → **semi-additive**.
   Is it an amount that **happened** in an event? → **additive**

---

## Step by step

### 1. Additive: SUM across everything

`fact_shipment_line`: a transaction fact. Grain: one row per product per shipment.

| ship_date | warehouse | product | units_shipped | shipping_cost_inr |
|---|---|---|---|---|
| Dec 1 | PNQ1 | Phone case | 30 | 600 |
| Dec 1 | BLR4 | Phone case | 20 | 400 |
| Dec 2 | PNQ1 | Phone case | 25 | 500 |
| Dec 2 | PNQ1 | Charger | 10 | 300 |

Every way of adding gives a real number:

- PNQ1, all days: 30 + 25 + 10 = **65 units** ✅
- Dec 1, all warehouses: 30 + 20 = **50 units** ✅
- Everything: **85 units, ₹1,800** ✅

```sql
SELECT warehouse,
       DATE_TRUNC('month', ship_date) AS month,
       SUM(units_shipped)     AS units,
       SUM(shipping_cost_inr) AS cost
FROM fact_shipment_line
GROUP BY 1, 2;
```

Additive measures are the most useful kind, because a dashboard can roll them up any way a user likes. Good designs turn other measures into additive ones where they can (section 3).

### 2. Semi-additive: SUM across some dimensions, never across time

`fact_inventory_daily`: a periodic snapshot. Grain: **one row per day per warehouse per product**. The measure is `units_on_hand`.

| snapshot_date | warehouse | product | units_on_hand |
|---|---|---|---|
| Dec 30 | PNQ1 | Phone case | 100 |
| Dec 30 | BLR4 | Phone case | 50 |
| Dec 31 | PNQ1 | Phone case | 80 |
| Dec 31 | BLR4 | Phone case | 60 |

- Across warehouses on one day: Dec 31 = 80 + 60 = **140** ✅ (140 cases really exist on Dec 31)
- Across days: 100 + 50 + 80 + 60 = **290** ❌ (only about 140 cases exist; each one was counted on both days)

Use the right calculation for the question being asked:

| Business question | Correct calculation |
|---|---|
| How much stock did we have at month end? | Take the **last day's** rows only, then SUM across warehouses / products |
| How much stock did we hold on average in the month? (used for inventory turnover) | First **SUM across warehouses per day**, then **AVG across the days** |

```sql
-- Stock at month end, all warehouses
SELECT SUM(units_on_hand)
FROM fact_inventory_daily
WHERE snapshot_date = '2026-12-31';

-- Average daily stock in December, all warehouses
SELECT AVG(daily_total)
FROM (
    SELECT snapshot_date, SUM(units_on_hand) AS daily_total  -- step 1: across warehouses (OK)
    FROM fact_inventory_daily
    WHERE snapshot_date BETWEEN '2026-12-01' AND '2026-12-31'
    GROUP BY snapshot_date
) t;                                                          -- step 2: across time (AVG)
```

**Order matters.** Sum across the non-time dimensions first, then average across time. If you `AVG(units_on_hand)` over all raw rows at once, you get the average **per warehouse-product**, which is a different number.

Worked check with the four rows above: daily totals are 150 (Dec 30) and 140 (Dec 31), so the average stock is (150 + 140) / 2 = **145**. A plain `AVG(units_on_hand)` over the four rows gives 290 / 4 = **72.5**, the average for one warehouse-product, not for the company.

Other semi-additive examples: bank or account balances, units of a fund held by an investor, open support tickets, headcount, a queue's length.

### 3. Non-additive: never SUM, and don't average it either

**Average order value (AOV)** per day:

| day | orders | revenue_inr | daily AOV |
|---|---|---|---|
| Dec 1 | 1 | 10,000 | 10,000 |
| Dec 2 | 99 | 9,900 | 100 |

- SUM of AOV = 10,100 ❌ meaningless
- AVG of daily AOV = (10,000 + 100) / 2 = **5,050** ❌
- True AOV = total revenue / total orders = 19,900 / 100 = **199** ✅

The wrong answer is about **25 times too high**, because one big order got the same weight as 99 small ones.

The same trap with **on-time delivery %**:

| day | packages | on time | daily on-time % |
|---|---|---|---|
| Day 1 | 10 | 5 | 50% |
| Day 2 | 20 | 5 | 25% |

- Average of daily % = (50 + 25) / 2 = **37.5%** ❌
- True rate = 10 on time / 30 packages = **33.3%** ✅ (the busier day should count more)

**The fix: store the parts, not the ratio.**

| ❌ Don't store | ✅ Store instead (both additive) | Compute at the end |
|---|---|---|
| `aov` | `revenue_inr`, `order_count` | `SUM(revenue_inr) / SUM(order_count)` |
| `on_time_pct` | `on_time_flag` (1/0) per package | `100.0 * SUM(on_time_flag) / COUNT(*)` |
| `unit_price` summed | `quantity`, `line_amount = quantity × price` | `SUM(line_amount) / SUM(quantity)` |

```sql
SELECT warehouse,
       100.0 * SUM(on_time_flag) / COUNT(*) AS on_time_pct   -- 100.0 forces decimal division
FROM fact_shipment
WHERE delivery_date BETWEEN '2026-12-01' AND '2026-12-31'
GROUP BY warehouse;
```

A 0/1 **flag** is a great fact column: `SUM(flag)` is a count, and dividing by `COUNT(*)` gives the correct rate at any level (day, warehouse, month).

**Distinct counts are non-additive too.** 1,000 distinct customers on Monday and 1,000 on Tuesday does **not** mean 2,000 for the two days: many people bought on both days. Compute `COUNT(DISTINCT customer_id)` again over the whole period from the detail rows. Never add up daily distinct counts.

### 4. A subtle one: durations

A returns fact has `days_since_delivery`: customer A returned after **3** days, customer B after **10**.

- 3 + 10 = 13 days. On its own, the SUM means nothing to the business.
- What the business wants is the **average days to return**: `SUM(days_since_delivery) / COUNT(*)` = 13 / 2 = 6.5.
- Because SUM ÷ COUNT gives the right average at **any** level (per day, per product, per month), modellers still treat it as **additive**: a safe building block. You never need to average averages.

Compare with a stored `return_rate_pct`: there the ratio is already baked in, so even summing first can't rescue it.

---

## When it goes wrong

| Trap | What you see | Fix |
|---|---|---|
| BI tool sums a balance over a month | December stock 31× too high | In the model, mark the measure "last value" or "average over time" (e.g. DAX `LASTNONBLANK` / `CLOSINGBALANCEMONTH` in Power BI), or publish a month-end view |
| Average of daily percentages | Monthly rate differs from the true rate, sometimes a lot | Store numerator + denominator (or a 0/1 flag); divide once at the end |
| Adding daily distinct counts | Weekly "unique customers" far too high | `COUNT(DISTINCT ...)` over the whole period, or a sketch such as HyperLogLog for approximate counts |
| Snapshot skips zero-stock rows | Average stock too high (the zero days aren't in the AVG) | A periodic snapshot should write a row every period, even when the value is 0, or the AVG must divide by the number of days in the period |
| Higher-grain number copied onto every row | A product's `return_rate_pct` on 200 returned-item rows; `SUM` shows 1,000% | Keep the table at one grain. Compute the ratio from facts, or store it in a separate product-month summary table |
| Ratio stored in a dimension | A product's "return rate" in `dim_product` goes stale or needs constant updates | Dimensions hold stable descriptions (name, brand, category); changing metrics belong in facts or summaries |
| Integer division | `5 / 30 = 0` | Multiply by `100.0` (or `1.0`) first |

## Compare with

| Type | Can you SUM it? | Across time use | Examples | Typical fact table |
|---|---|---|---|---|
| **Additive** | Across every dimension | SUM | units shipped, revenue, refund amount, cost, 0/1 flags, durations (as SUM ÷ COUNT) | Transaction fact |
| **Semi-additive** | Across some dimensions (warehouse, product), **not time** | Last value, AVG, MIN or MAX | units on hand, account balance, units held, headcount | Periodic snapshot |
| **Non-additive** | Never | Recompute from parts | %, ratios, AOV, unit price, distinct counts | Should not be stored; compute it |

## Interview questions

**1. A daily inventory table: someone sums `units_on_hand` for one product in one warehouse over Dec 1–3 and gets 280 (100 + 100 + 80). Is 280 meaningful? What should they calculate?**
<details><summary>Answer</summary>

No. Stock on hand is a balance, so summing over days counts the same physical units once per day. For a point in time, read that day's row (Dec 3 = 80). For a period, use the closing value (80) or the average (280 / 3 ≈ 93). It's a semi-additive measure: summing across warehouses on one day is fine, summing across days is not.
</details>

**2. On-time % was computed per day per warehouse, and the monthly number is the average of the 31 daily percentages. Why can that be wrong, and what's correct?**
<details><summary>Answer</summary>

Averaging percentages gives every day equal weight whatever its volume. Day 1: 10 packages, 50% on time. Day 2: 20 packages, 25%. The average of the percentages is 37.5%, but the truth is 10 on time out of 30 = 33.3%. Correct: `100.0 * SUM(on_time_flag) / COUNT(*)` over the whole month. Store the flag (or numerator and denominator), never the ratio.
</details>

**3. A returns fact (one row per returned item) has `refund_amount_inr`, `days_since_delivery`, `return_rate_pct` and `customer_id`. Classify each column.**
<details><summary>Answer</summary>

| Column | Box | Why |
|---|---|---|
| `customer_id` | Not a measure | A label: you group or count it, never add it |
| `refund_amount_inr` | Additive | Each row is real money paid; any total is real money |
| `days_since_delivery` | Additive (building block) | SUM is meaningless alone, but SUM ÷ COUNT = the correct average at any level |
| `return_rate_pct` | Non-additive | Already a ratio; it can't be added or averaged correctly |

A common mistake is calling the refund amount semi-additive. It isn't a balance: each refund is a separate event, so adding refunds across days is real money paid out.
</details>

**4. Should `return_rate_pct` (the % of a product's orders that were returned) live in a table whose grain is one row per returned item?**
<details><summary>Answer</summary>

No. Its grain is product, not returned item. Repeating "5%" on all 200 returned-item rows makes `SUM` show 1,000% (mixed-grain trap). It doesn't belong in `dim_product` either: it changes every month, so it would go stale or force constant updates. Compute it from facts (returned units ÷ ordered units for the period), or keep a product-month summary table if it's needed often.
</details>

**5. 1,000 distinct customers bought on Monday and 1,000 on Tuesday. How many distinct customers bought over the two days?**
<details><summary>Answer</summary>

Somewhere between 1,000 and 2,000; you can't tell from these numbers. Distinct counts are non-additive because the same person may buy on both days. Run `COUNT(DISTINCT customer_id)` over the two days from the detail rows.
</details>

**6. Why is a 0/1 `on_time_flag` column better than an `on_time_pct` column in a shipment fact?**
<details><summary>Answer</summary>

The flag is additive: `SUM(on_time_flag)` is the on-time count, `COUNT(*)` is the total, and their ratio is correct at any level: day, warehouse, region, month. A stored percentage is fixed at one level and gives wrong answers when rolled up.
</details>

## Remember

- Test every measure: **"if I add up the rows, is the total a real thing?"**
- **Additive** = something that happened (units shipped, money). SUM it any way.
- **Semi-additive** = a level at a moment (stock, balance). SUM across warehouses or products, **never across time**. Over time use the last value or AVG, and sum across the other dimensions **before** averaging.
- **Non-additive** = ratios, percentages, averages, distinct counts. **Store the parts (numerator, denominator, 0/1 flag), compute the ratio at the end.**
- Interview line: *"I check additivity before choosing measures. I keep facts additive, storing numerators and denominators rather than ratios, and for snapshot balances I make sure reports use the period-end value or the average across time, never a sum."*
