# Question bank

Scenario questions in the style asked in Data Engineer interviews, each with:

- **What the interviewer is testing**
- **Model answer**: what a strong 15–30 second spoken answer sounds like (hidden; click to reveal)
- **Detailed explanation**: the mechanism, a small worked example, code where useful (hidden)
- **Common mistakes** and **follow-ups**
- A link to the topic page that goes deeper

Use it for self-testing: read the question, answer **aloud**, then open the answer and compare.

| Page | Questions |
|---|---|
| [Spark questions](spark-questions.md) | S1 150 MB broadcast crashes the driver · S2 when 200 shuffle partitions is wrong · S3 one slow task: groupBy vs join skew · S4 what `df.cache()` stores · S5 lazy evaluation: no jobs in the UI · S6 counting jobs, stages, tasks (+ `coalesce(1)`) · S7 why a shuffle is expensive · S8 partial aggregation, and why skew barely hurts `sum` · S9 why windows can't pre-aggregate · S10 `collect_list` on a skewed key · S11 incremental running balance · S12 2 TB × 5 MB join and how to check it · S13 SHJ builds from the smaller side · S14 800 GB × 40 GB: SMJ vs SHJ and which OOMs · S15 Parquet vs gzip read tasks · S16 `cache()` before an action · S17 `repartition` vs `coalesce` for 10 files · S18 sessionizing a 200M-event bot · S19 20 min yesterday, 3 hours today · S20 same 10 GB as 50,000 small files · S21 spill: memory vs disk numbers and fixes |
| [SQL questions](sql-questions.md) | Q1 running total with tied dates (ROWS vs RANGE) · Q2 NOT IN with a NULL · Q3 latest row per customer with ties · Q4 top 3 distinct salaries (ROW_NUMBER vs RANK vs DENSE_RANK) · Q5 running balance per account (+ Spark skew) · Q6 week-over-week %: LAG, integer division, missing weeks · Q7 login streaks (gaps and islands) · Q8 sessionization with a 30-minute gap · Q9 D1 retention and the WHERE vs ON trap · Q10 second highest salary, NULL if none · Q11 cancellation rate excluding banned users (LC 262) · Q12 products bought together · Q13 purchase where spend first reaches 1,000 · Q14 MoM growth with a missing month · Q15 sales up 4 weeks in a row (LAG flag + running SUM; missing weeks) · Q16 driving minutes per day, trips crossing midnight (Uber; multi-day trips with a recursive CTE) |

New questions are added after each practice session.
