# Data modelling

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
