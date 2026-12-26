# repartition() vs coalesce()

> **In one line:** both change the number of partitions. `repartition(n)` **shuffles** all rows to make `n` even partitions; `coalesce(n)` **glues neighbouring partitions together** without a shuffle. coalesce looks cheaper, but it can quietly make the whole stage before it run on only `n` cores.

## Why should I care?

"You have 200 partitions and want 10 output files. Which do you use?" is a very common question. "coalesce, because it avoids a shuffle" is the answer most candidates give, and it's only half right. The full answer shows that you understand **stages**.

## Words used on this page

| Word | Meaning |
|---|---|
| **Partition** | One piece of the data; one task per partition |
| **Shuffle** | Moving rows across the network so data is redistributed |
| **Stage** | A group of steps Spark runs without a shuffle in between. Each stage runs one task per partition |
| **Narrow transformation** | Each output partition comes from a few input partitions, with no shuffle (`filter`, `coalesce`) |
| **Wide transformation** | Needs a shuffle (`groupBy`, `repartition`) |

## The idea (no jargon)

You have 200 small boxes and want 10 big ones.

- **coalesce:** put about 20 neighbouring small boxes into each big box, as they are. It's quick, but some big boxes end up much heavier than others.
- **repartition:** tip everything onto the floor, mix it, and refill 10 boxes of equal weight. It's more work, but even.

## Step by step

### Basic difference

| | `repartition(n)` | `coalesce(n)` |
|---|---|---|
| Shuffle? | **Yes**: full shuffle | **No**: merges neighbouring partitions |
| Can increase partitions? | Yes | **No** (asking for more does nothing) |
| Partition sizes | Even | Can be **uneven** |
| By column? | `repartition(n, "col")` puts equal keys together | No |

### The hidden trap: coalesce shrinks the stage before it

Because `coalesce` adds **no shuffle**, it adds **no stage boundary**. Spark runs everything since the last shuffle **in the same stage**, and that stage now has only `n` tasks.

```python
df = spark.read.parquet(...)          # 200 partitions
out = (df.filter(...)
         .withColumn(...)             # heavy work
         .coalesce(10))
out.write.parquet(...)
```

| Version | Read + heavy work | Write |
|---|---|---|
| `coalesce(10)` | **10 tasks** (the whole stage is cut to 10) | 10 tasks |
| `repartition(10)` | **200 tasks** | shuffle, then 10 tasks |

### Worked example
40 cores, 20 GB of data after the transformations.

| | What happens |
|---|---|
| `coalesce(10)` | Only **10 cores** do the heavy work; **30 sit idle**. Output files may be uneven (one 4 GB, one 500 MB) |
| `repartition(10)` | All **40 cores** do the heavy work in 200 tasks, then one shuffle, then 10 even files of ~2 GB |

So repartition pays for a shuffle but can **finish sooner**, because the expensive part stays parallel.

## Which one to use

| Situation | Use |
|---|---|
| Small result after a big filter; little work before the write | `coalesce(n)`: cheap, and the lost parallelism doesn't matter |
| Heavy work in the same stage, or you need even file sizes | `repartition(n)` |
| Need more partitions (e.g. after reading one big gzip file) | `repartition(n)`; coalesce can't increase |
| Want each file to hold one key (e.g. one date) | `repartition("date")`, or `partitionBy("date")` on write |
| Spark 3 with AQE, after a shuffle | Often neither: AQE already merges small shuffle partitions |

## When it goes wrong

| Symptom | Cause |
|---|---|
| Job got slower after adding `coalesce(1)` | The whole last stage now runs as **one task** on one core |
| A few output files are huge and the rest are small | `coalesce` merged uneven neighbours |
| `coalesce(500)` on 200 partitions still gives 200 | coalesce can't increase the count |
| Output files still tiny after `repartition` | `n` too high for the data size. Aim for ~128 MB–1 GB per file |

## Interview questions

<details><summary>200 partitions, you want 10 files. repartition or coalesce?</summary>

It depends on what runs before. coalesce avoids a shuffle, but it adds no stage boundary, so the work before it also runs on only 10 tasks and the other cores sit idle; it can also give uneven files. repartition costs one shuffle but keeps the earlier work at 200 tasks and gives even files. Small data and light work: coalesce. Heavy work or even files needed: repartition.
</details>

<details><summary>Why is coalesce(1) dangerous?</summary>

It makes the whole final stage a single task: one core reads, transforms and writes everything. That's slow, and that one task can run out of memory or spill. If you truly need one file, `repartition(1)` at least keeps the earlier work parallel.
</details>

<details><summary>Can coalesce increase the number of partitions?</summary>

No. On a DataFrame, asking for more partitions than you have does nothing. Use `repartition`.
</details>

## Remember

- `repartition` = shuffle, even sizes, can go up or down.
- `coalesce` = no shuffle, merges neighbours, can only go **down**, sizes can be uneven.
- coalesce adds **no stage boundary**, so the work before it also runs on only `n` tasks.
- Small data and light work → coalesce. Heavy work or even files → repartition.
