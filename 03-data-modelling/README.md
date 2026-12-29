# Data modelling

## Learning roadmap

Work through the topics in this order. Each one builds on the ones before it. Pages are added as each topic is covered.

| # | Topic | Example used | Page |
|---|---|---|---|
| 1 | Design in 4 steps: business process → grain → dimensions → facts | Any case question | Coming |
| 2 | Three kinds of fact table: transaction, periodic snapshot, accumulating snapshot | Orders / daily inventory / package journey | Coming (periodic snapshot is covered in the measures page) |
| 3 | Additive, semi-additive and non-additive measures (which numbers you can safely SUM) | Stock on hand, prices, percentages | ✅ [Measures](measures-additive-semi-non-additive.md) |
| 4 | Dimension tricks: surrogate keys, role-playing date, degenerate dimension, unknown member | order_date vs ship_date, order_id | Coming |
| 5 | SCD Type 1, 2 and 3, plus point-in-time joins | A seller changes category | Coming |
| 6 | Many-to-many: bridge tables and factless fact tables | One order with many promotions | Coming |
| 7 | Late-arriving facts and dimensions | A shipment event before its product exists | Coming |
| 8 | Star vs snowflake vs one big table on Redshift / Snowflake | Distribution and sort keys on the model | Coming |
| 9 | Full mock: build a model, then write SQL on your own model | Returns, video streaming, warehouse inventory | Coming |

## Pages
| Page | One-line idea |
|---|---|
| [Measures: additive, semi-additive and non-additive](measures-additive-semi-non-additive.md) | Before adding a number up, ask "is the total a real thing?"; balances can't be summed over time, and ratios should be stored as their parts |

## 5-minute cheat sheet

**Design any fact table in this order:** business process → **grain** ("one row per ___") → dimensions → measures.

| Measure type | Rule | Example |
|---|---|---|
| Additive | SUM across every dimension | units shipped, revenue, 0/1 flags |
| Semi-additive | SUM across warehouses / products, **not time**; over time use last value or AVG | units on hand, account balance |
| Non-additive | Never SUM, don't average; store numerator + denominator, divide at the end | on-time %, average order value, distinct counts |

**Traps interviewers check:**
- Grain lists only what makes a row unique (day + warehouse + product). The measure (units) is not part of the grain.
- A BI tool's default SUM on a balance over a month gives ~31× the real stock.
- Average of daily percentages ≠ the monthly percentage; the busy days must count more.
- A number at a higher grain (a product's return rate) copied onto every row turns SUMs into nonsense.
