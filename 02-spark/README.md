# Spark

## Pages
| Page | One-line idea |
|---|---|
| [Joins: broadcast, sort-merge, shuffle hash](joins.md) | All three bring equal keys together; they differ in how much of the smaller table must sit in memory |
| [Indexes and joins: Postgres / MySQL vs Spark](../01-sql/indexes-and-joins-databases-vs-spark.md) (in SQL) | Why Spark has no indexes, what it uses instead (partition pruning, min/max skipping, Z-order, bucketing), and how its joins differ from a database's |
| [Skew and the incremental running balance](skew-incremental-running-balance.md) | One huge key means one huge task. Stop reprocessing history and the problem mostly goes away |
| [Partitions: read tasks, file formats and shuffle sizing](partitions-read-tasks-and-shuffle-sizing.md) | Read tasks ≈ size on disk ÷ 128 MB; one gzip file = one task; aim for ~128–200 MB per shuffle partition |
| [cache() vs persist()](cache-vs-persist.md) | Both keep a DataFrame for reuse; `cache()` uses the default (memory and disk), `persist()` lets you choose; nothing happens until an action |
| [repartition() vs coalesce()](repartition-vs-coalesce.md) | repartition shuffles to even partitions; coalesce merges without a shuffle but can shrink the whole stage before it |
| [Spill](spill.md) | A task's sort/aggregate memory fills, so it writes sorted runs to local disk and stream-merges them; memory per task ≈ pool / running tasks; slow, but things that can't spill crash |

## 5-minute cheat sheet

**Who does what**
| Part | Job | Touches the data? |
|---|---|---|
| **Driver** | Plans the work, splits it into tasks, schedules them | Normally **no**. Exceptions: `collect()`, `toPandas()`, and building a **broadcast** |
| **Executor** | Runs tasks; reads, processes and writes data | **Yes** |
| **Task** | One unit of work on one piece (partition) of data | Yes, one partition |

**Job → stage → task**
- An **action** (`count`, `write`, `collect`) starts a **job**. Transformations alone do nothing (**lazy evaluation**).
- Each **shuffle** splits a job into another **stage**.
- Each stage runs **one task per partition**.

**Shuffle = moving rows between executors so that equal keys end up together.** It's expensive: disk write, network, disk read, and serialisation, and the next stage waits for the slowest task.

| Narrow (no shuffle) | Wide (shuffle) |
|---|---|
| `filter`, `select`, `withColumn`, `union`, `coalesce` | `groupBy`, `join` (non-broadcast), `distinct`, `repartition`, window with `PARTITION BY` |

**Joins in one table**
| Strategy | Moves the big table? | Must fit in memory | Default? |
|---|---|---|---|
| Broadcast hash | No | The whole small table (driver + every executor) | Automatic if the small side is under 10 MB |
| Shuffle hash | Yes | One partition of the smaller table | No (hint or config) |
| Sort-merge | Yes | Almost nothing (it spills to disk) | **Yes**, for big × big |

**Useful configs**
| Config | Default | What it does |
|---|---|---|
| `spark.sql.shuffle.partitions` | 200 | Number of partitions after a shuffle |
| `spark.sql.autoBroadcastJoinThreshold` | 10 MB | Auto-broadcast tables smaller than this |
| `spark.sql.adaptive.enabled` (AQE) | true (Spark 3.2+) | Re-plans at runtime using real sizes: merges small partitions, switches joins, splits skewed partitions |
