# Cloudflare (2024): a blank config and a fail-open safety rule lost 55% of customer logs

> **In one line:** a bug produced a **blank configuration** for under 5 minutes. A safety rule reacted by forwarding **every customer's logs**, which flooded the buffering service with about **40× its normal number of buffers**. It locked up, and about **55% of the logs customers should have received over about 3.5 hours were lost.**

**Source:** [Cloudflare incident on November 14, 2024, resulting in lost logs](https://blog.cloudflare.com/cloudflare-incident-on-november-14-2024-resulting-in-lost-logs/), Cloudflare blog. Facts below are from that post.

## Why should I care?

- Every streaming pipeline has **buffers**: Kafka consumers, Spark Structured Streaming micro-batches, Flink operators, in-memory queues. This incident shows what happens when a buffer has **no limit** and the input suddenly explodes.
- It also teaches **fail-open vs fail-closed**, a design choice interviewers like to probe: "what should your pipeline do when its config is missing?"

## Words used on this page

| Word | Meaning |
|---|---|
| **Logpush** | Cloudflare's product that delivers a customer's request logs to the customer's own storage (S3, R2...) |
| **Fail open** | When unsure, **let everything through** (avoid losing data, risk a flood) |
| **Fail closed** | When unsure, **stop or let nothing through** (stay safe, risk losing or delaying data) |
| **Buffer** | Temporary holding space between two stages of a pipeline |
| **Backpressure** | A slow downstream stage telling the upstream one to slow down, instead of being overwhelmed |
| **Load shedding** | Deliberately dropping some work in a controlled way so the system stays alive |

## The pipeline (simplified)

```
 Cloudflare servers (tens of thousands, 330+ cities)
        │  event logs: 50+ trillion/day; ~4.5 trillion are delivered to customers
        ▼
 ① Logfwdr      decides WHICH customers' logs to forward, and where
        │        (uses a config that's regenerated every few minutes)
        ▼
 ② Logreceiver  splits batches into one batch per customer (~45 PB/day uncompressed)
        ▼
 ③ Buftee       ONE BUFFER PER CUSTOMER JOB, so one customer's broken
        │        destination can't block anyone else (normally 1M+ buffers)
        ▼
 ④ Logpush      pushes files to each customer's storage (600M+ batches/day)
```

## What happened

| # | Event |
|---|---|
| 1 | A change to support an additional Logpush dataset needed a **new config for Logfwdr** |
| 2 | **A bug in config generation produced a blank config** |
| 3 | Logfwdr read it as "**no customer has a Logpush job**" |
| 4 | Engineers noticed and **reverted within 5 minutes** |
| 5 | **But** the blank config also triggered an old **fail-open** safety rule in Logfwdr: *if the config can't be obtained, forward logs for **all** customers*. It was meant to prevent log loss during brief network errors, and was written when the customer base was much smaller |
| 6 | For under 5 minutes, logs for **every customer**, including millions with no Logpush job, flowed into the pipeline |
| 7 | Buftee created a buffer for each customer that appeared: about **40× its normal buffer count**, each needing memory and bookkeeping |
| 8 | **Buftee had built-in limits for exactly this, but they weren't configured.** Cloudflare compared it to a seatbelt that's there but not fastened |
| 9 | Buftee became **unresponsive**; the team couldn't operate it normally. It took a **full reset and restart**. Impact lasted about **3.5 hours** |

## "Sent to all customers" doesn't mean misdelivered

A common misreading: if logs were forwarded "for all customers", did customers receive each other's logs? **No.** Each log stayed tagged with its own customer. The filter at the entrance ("only customers with a Logpush job") was simply **switched off**, so the pipeline was flooded with logs that normally never enter it. Customers without a job had no destination anyway. The damage was **volume, not misdelivery**.

### So how were logs lost?

Follow one log from a customer who *does* use Logpush:

1. It arrives normally.
2. It must pass through Buftee, which is drowning in about 40× the usual buffers.
3. Buftee is **unresponsive**, so it can't accept or hand on **anyone's** logs, including this customer's.
4. Logs keep arriving (trillions a day), and the pipeline has limited room to hold them. Once that room is gone, new logs **have nowhere to go**.
5. A **full reset** was needed; buffering services usually hold data in memory, and a reset generally loses what's still there.

The post doesn't break down exactly where each log was dropped; it reports the result: **about 55% of logs not delivered.**

### Analogy: the post office

A sorting office normally receives letters only for **subscribers**. One morning the subscriber list arrives **blank**, and a rule says *"if the list is missing, accept letters for the whole city, so nobody misses one"*. Every letter in the city pours in, a tray is opened for every household (40× normal), and the floor fills up. Staff can't move, so **subscribers' letters aren't sorted either**. New letters have nowhere to go and are thrown away, and when the office is finally cleared, what was sitting there is gone. Nobody got someone else's mail; subscribers just didn't get about half of their own.

## Why "lost" and not just "late"

| Design | When a downstream stage stalls | Result |
|---|---|---|
| Buffers with limited room (memory, or bounded) | Once full, new data has nowhere to go | **Lost** |
| A **durable log with retention** (Kafka, Kinesis, files on object storage) | Data waits on disk until the consumer recovers | **Late, but complete** |

Why not always use a durable log? **Cost at scale.** At ~45 PB/day uncompressed, keeping hours of buffer durably is very expensive. For high-volume, lower-value data, a company may accept some loss risk. But then the buffers **must** have limits that shed load in a controlled way, which is what Buftee had built in but hadn't switched on.

## Root causes

1. **Bad input:** a blank config was produced **and accepted**. An empty "who wants logs" list, where there are normally a million entries, is almost certainly a bug.
2. **A safety net sized for the past:** the fail-open rule was written for a much smaller customer base, and **nobody regularly tested** whether the rest of the system could survive it firing.
3. **Protection not switched on:** Buftee's limits on buffer growth weren't configured. Cloudflare called this the bigger failure.

## What they changed

- Alerts so this kind of misconfiguration is hard to miss.
- Fixed the config bug and added tests for it.
- **Regular overload tests** that simulate cascading floods, alongside existing tests that cut off whole data centres, to verify the system **degrades gracefully**. Their point: mistakes are inevitable, so systems must respond to them predictably.

## Lessons for data pipelines

| Lesson | In practice |
|---|---|
| **Validate config before applying it** | Reject a config that's empty, or that changed by more than X% from the last good one; keep using the last good config instead. This single check would have stopped the chain at step 3 |
| **Fail-open vs fail-closed is a deliberate choice** | Fail-open avoids data loss but risks a flood; fail-closed is safe but risks loss or delay. Pick per pipeline, and **test what happens when it fires** |
| **Every buffer needs a limit** | Bound queues and memory; when full, apply **backpressure** (slow the producer) or **shed load** deliberately, never grow until the process dies. In Spark Structured Streaming, `maxOffsetsPerTrigger` limits how much a micro-batch takes from Kafka |
| **Isolation needs a total cap too** | One buffer per customer is good isolation, but without a cap on the total, the isolation units themselves become the flood |
| **Durable log where loss is unacceptable** | Put Kafka/Kinesis with retention in front of the stage that can stall: a stall makes data late, not lost |
| **Test the failure path** | A safety feature that never runs is untested code. Chaos and overload tests |

## Interview questions

**1. Your streaming job reads a config of which tenants to process. The config arrives empty. What should the job do?**
<details><summary>Answer</summary>

Treat it as suspicious, not as truth: an empty list when there are normally thousands of entries is almost certainly a bug. Keep using the last known good config, alert, and refuse to apply configs that are empty or changed by more than a threshold. Whether the fallback is fail-open or fail-closed should be a deliberate choice, tested to make sure the rest of the system survives it.
</details>

**2. Give one advantage and one risk of a fail-open design in a log pipeline.**
<details><summary>Answer</summary>

Advantage: during a brief config or network problem, no logs are dropped; everything keeps flowing. Risk: if the "open" path forwards far more than normal (Cloudflare: every customer's logs), downstream stages can be overwhelmed, causing a much bigger outage and more loss than failing closed would have.
</details>

**3. Why did Cloudflare lose logs rather than just deliver them late?**
<details><summary>Answer</summary>

The overloaded stage (Buftee) had limited room to hold data and became unresponsive. Logs kept arriving with nowhere to go, and recovery needed a full reset, which generally loses data still held in memory. With a durable log with retention in front of it, the logs would have waited on disk and been delivered late instead.
</details>

**4. How do you stop a sudden input spike from killing a streaming job?**
<details><summary>Answer</summary>

Bound everything: limit how much each micro-batch reads (e.g. `maxOffsetsPerTrigger` for Kafka in Spark), cap queues and memory, apply backpressure to producers, and shed load deliberately when limits are hit. Keep a durable log upstream so excess data waits instead of being lost, and alert on consumer lag.
</details>

## Remember

- A **blank config** + a **fail-open** rule = every customer's logs forwarded = buffers at **40×** = the buffering service locks up = **~55% of logs lost** over ~3.5 hours.
- "All customers" meant **volume**, not misdelivery.
- **Validate configs** (reject empty or wildly changed ones), and choose fail-open vs fail-closed **deliberately**, then **test it**.
- **Every buffer needs a limit**; protection that isn't switched on doesn't exist.
- A **durable log** turns "lost" into "late", at a storage cost.
