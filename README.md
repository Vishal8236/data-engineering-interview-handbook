# Data Engineering Interview Handbook

Plain-English notes for Data Engineer interviews: SQL, Spark, data modelling, streaming, lakehouse, system design, DSA and behavioral rounds.

Every page is written so that **someone seeing the topic for the first time** can follow it. Each one starts with a one-line idea, works through a tiny example you can trace by hand, and ends with interview questions and a short "Remember" list for quick revision.

> New here? Read [How to use this handbook](00-how-to-use.md) first.

---

## Topics

### 1. SQL ([folder](01-sql/README.md))
| Page | What you'll learn |
|---|---|
| [Window frames: ROWS vs RANGE](01-sql/window-frames-rows-vs-range.md) | Why a running total can give the same value to two rows, and how to make it go row by row |
| [LAG and missing periods](01-sql/lag-and-missing-periods.md) | Why `LAG` compares with the previous *row* rather than the previous *week*, and how a calendar table fixes it |
| [Indexes and joins: Postgres / MySQL vs Spark](01-sql/indexes-and-joins-databases-vs-spark.md) | How a B-tree index finds rows in a few page reads, why Spark has no indexes (and what it uses instead), and how database joins differ from Spark joins, with real Postgres plans |
| [IN, EXISTS, NOT IN, NOT EXISTS (and the NULL trap)](01-sql/in-exists-not-in-null-trap.md) | How the four "match / no match" filters work, why one NULL makes `NOT IN` return nothing, and why `NOT EXISTS` is the safe default |
| [Latest row per key (deduplication)](01-sql/latest-row-per-key.md) | How to keep one current row per customer with `ROW_NUMBER()`, and the traps: ties, late-arriving rows, `DESC` on one column only, and stitching rows with `MAX()` |

### 2. Spark ([folder](02-spark/README.md))
| Page | What you'll learn |
|---|---|
| [Joins: broadcast, sort-merge, shuffle hash](02-spark/joins.md) | How Spark brings matching rows together, and what has to fit in memory for each strategy |
| [Skew and the incremental running balance](02-spark/skew-incremental-running-balance.md) | Why one huge key makes one task run for hours, which fix works for groupBy, joins and windows, and how processing only new data removes the problem |
| [Partitions: read tasks, file formats and shuffle sizing](02-spark/partitions-read-tasks-and-shuffle-sizing.md) | How many tasks Spark uses to read a file (the 128 MB rule), why one gzip file means one core, on-disk vs in-memory size, and how to size shuffle partitions |
| [cache() vs persist()](02-spark/cache-vs-persist.md) | Why caching is lazy, what the default storage level is, which level to pick, and when caching makes a job slower |
| [repartition() vs coalesce()](02-spark/repartition-vs-coalesce.md) | Shuffle vs no shuffle, and the hidden trap: coalesce can make the whole stage before it run on only a few cores |
| [Spill](02-spark/spill.md) | What a task does when its memory fills (sorted runs + streaming merge), memory per task, why Spill (Memory) ≠ Spill (Disk), what can't spill, reading spill in the UI, and fixes with numbers |

### 3. Data modelling ([folder](03-data-modelling/README.md))
| Page | What you'll learn |
|---|---|
| [Measures: additive, semi-additive and non-additive](03-data-modelling/measures-additive-semi-non-additive.md) | Which numbers you can safely add up, why stock can't be summed over days, why averaging daily percentages gives the wrong monthly rate, and how to design facts so the safe way is the easy way |

### 7. DSA in Python ([folder](07-dsa-python/README.md))
| Page | What you'll learn |
|---|---|
| [Time complexity and Big-O](07-dsa-python/time-complexity-big-o.md) | How to work out and explain the time and space cost of any code, from O(1) to O(2ⁿ), including why a nested loop isn't always n² |
| [Solved problems](07-dsa-python/problems/README.md) | One page per LeetCode problem, worked the interview way: constraints, brute force, key insight, proof, trace, code, complexity, bugs, follow-ups. So far: LC 1, 11, 15, 49, 88, 128, 238, 347 (plus Move Zeroes) |
| [Reading constraints: from n to the right complexity](07-dsa-python/constraints-to-complexity.md) | How to turn `n <= 10^5` into a target complexity before solving: the step budget, counting log n and n log n, and the n → complexity cheat sheet |
| [Move Zeroes and the write-pointer pattern](07-dsa-python/move-zeroes-write-pointer.md) | How one pointer for reading and one for writing solves in-place list problems in O(n) time and O(1) space, with the common index bugs |

### 10. Production incidents ([folder](10-production-incidents/README.md))
| Page | What you'll learn |
|---|---|
| [Hex (2022): a broken CDC connector filled the production disk](10-production-incidents/hex-2022-cdc-wal-filled-disk.md) | How the Postgres WAL works, why a stuck replication slot can take down the source database, and how `max_slot_wal_keep_size` caps it (with measured demos) |
| [Cloudflare (2024): a blank config lost 55% of customer logs](10-production-incidents/cloudflare-2024-lost-logs.md) | Fail-open vs fail-closed, why buffers need limits, config validation, and why data was lost rather than delayed |
| [GitLab (2017): production data deleted, five backups that didn't work](10-production-incidents/gitlab-2017-database-deleted-backups-failed.md) | Why the replica broke, why every backup failed silently, RPO vs RTO, and how to make backups trustworthy |

### 11. Question bank ([folder](11-question-bank/README.md))
Scenario questions with a model spoken answer, a detailed explanation, common mistakes and follow-ups. Answer aloud first, then reveal.
| Page | What you'll practise |
|---|---|
| [Spark questions](11-question-bank/spark-questions.md) | Broadcast driver OOM, sizing shuffle partitions, skew in groupBy vs join, cache defaults |
| [SQL questions](11-question-bank/sql-questions.md) | ROWS vs RANGE with ties, NOT IN with NULL |

### Coming next
| Folder | Topics |
|---|---|
| `03-data-modelling/` (more pages) | Fact table types, role-playing and degenerate dimensions, SCD Type 1 and 2, bridge tables, star vs snowflake |
| `04-streaming/` | Kafka basics, event time vs processing time, watermarks, exactly-once, CDC |
| `05-lakehouse/` | Delta Lake and Iceberg: MERGE, time travel, compaction, VACUUM |
| `06-system-design/` | A repeatable framework, plus worked designs |
| `08-cloud/` | AWS, Azure and Snowflake essentials for data engineers |
| `09-behavioral/` | How STAR answers work, with templates |

---

## How every page is laid out

1. **In one line:** the whole idea in one sentence
2. **Why should I care?** The problem it solves
3. **The idea:** an everyday analogy, before any jargon
4. **Step by step:** a tiny example traced line by line
5. **In code or in the plan:** what it looks like in practice
6. **When it goes wrong:** failure modes and traps
7. **Compare with:** a table against the alternatives
8. **Interview questions:** answers hidden; click to reveal
9. **Remember:** 3 to 5 bullets for a two-minute revision

## Contributing

Spotted a mistake or something unclear? Open an issue or a pull request. If a beginner can't follow a page, that page needs fixing.
