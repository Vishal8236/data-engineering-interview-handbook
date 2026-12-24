# Hex (2022): a broken CDC connector filled the production database's disk

> **In one line:** a Fivetran connection broke silently. Its Postgres **replication slot** then made the database keep every **WAL** file, for days, until the **production disk was full** and the app went down for about 2 hours 40 minutes.

**Source:** [We took down production by misconfiguring our ETL](https://hex.tech/blog/we-took-down-production/), Hex engineering blog, November 17, 2022. Facts below are from that post; the WAL demos were run separately on PostgreSQL 14.

## Why should I care?

- **CDC (change data capture) from Postgres** is one of the most common ingestion patterns in data engineering: Fivetran, Debezium, AWS DMS and Airbyte all read Postgres's change log.
- This incident shows its most famous failure mode: **the pipeline breaks, and the source database pays.** Interviewers love it because it tests whether you understand what CDC does *to the source system*.

## Words used on this page

| Word | Meaning |
|---|---|
| **WAL (write-ahead log)** | Postgres's change log. Every change is written here *before* it reaches the table's data files |
| **Checkpoint** | The moment Postgres writes changed data into the data files. After it, older WAL isn't needed for crash recovery |
| **Logical replication / log-based CDC** | Reading changes (insert, update, delete) from the WAL and sending them somewhere else, such as Snowflake |
| **Replication slot** | A bookmark for one consumer. It tells Postgres: *"keep the WAL from here onward until this consumer confirms it has read it"* |
| **XMIN-based sync** | An alternative incremental method that finds changed rows using a hidden row-version column. It can't see deleted rows |
| **Read replica** | A copy of the database that follows the primary, usually a little behind |

---

## Part 1: how the WAL normally works

### Why Postgres writes a log first

The table lives in big data files. Updating them in place for every change is slow (random writes all over the disk). So Postgres:

1. **Writes the change to the WAL first.** The WAL is append-only (always written at the end), so it's fast. Once the WAL is safely on disk, `COMMIT` returns.
2. **Later, a checkpoint** (by default every 5 minutes, or sooner when WAL reaches `max_wal_size`) writes the changed data pages into the data files, in bulk.
3. **After the checkpoint**, the older WAL isn't needed for crash recovery any more.
4. **It's deleted or recycled**, *unless something else still needs it*.

### Analogy: a shopkeeper's notebook and ledger

- 📒 **Notebook** by the till (the WAL): every sale is written immediately, one line under the last. Quick.
- 📚 **Ledger** with a page per customer (the data files): updated once an hour for all sales together (the checkpoint). Slow.
- **Power cut at 10:30?** Sales since the last ledger update are in the notebook, so redo them from there. Nothing lost.
- **After the 11:00 ledger update**, notebook pages from before 11:00 can be torn out. The notebook stays small.
- **Unless** the accountant (a replication slot) hasn't copied those pages yet. Then they must be kept until the accountant does.

### Traced example

Account A has balance **100** in the data file.

| Time | Event | Data file | WAL |
|---|---|---|---|
| 10:01 | `UPDATE ... SET balance = 150`, `COMMIT` | **100** (not updated yet) | **"A = 150"**, safely on disk |
| Crash at 10:03 | Memory lost; on restart Postgres replays the WAL | 100 → **150** ✅ | used for recovery |
| No crash; checkpoint at 10:05 | Data file updated | **150** | "A = 150" no longer needed → can be deleted |

### Measured: WAL with and without a stuck slot

On PostgreSQL 14 with `max_wal_size = 64MB`, after writing and rewriting 1 million rows:

| Situation | WAL on disk (`pg_wal`) |
|---|---|
| No replication slot | **64 MB**: old WAL deleted at each checkpoint |
| A logical replication slot that **nobody reads** (like the broken Fivetran), after more updates | **1,136 MB** (`active = f`, holding back 1,124 MB), and growing with every write |
| Slot dropped, then `CHECKPOINT` | **64 MB** again, all freed at once |

> **The WAL isn't permanent.** It's kept only while someone needs it. A permanent copy exists only if you set up **WAL archiving** (copying each file to S3 or similar), which is what makes point-in-time recovery possible. AWS RDS does this for you as part of automated backups.

---

## Part 2: the incident

### The setup

- **Hex Cloud** ran on **AWS RDS Postgres** (version 12), with a **read replica** about a minute behind.
- **Fivetran** copied production data into **Snowflake** with incremental syncs. Hex chose **logical replication** over **XMIN** because XMIN **couldn't detect deleted rows** and was slower.
- Logical replication had to connect to the **primary**, not the replica.

### Timeline

| When | Event | What Postgres was doing |
|---|---|---|
| Normal | Fivetran reads the slot and confirms its position | WAL deleted at checkpoints; stays small |
| **Thursday, Nov 3** | The team deleted and recreated the database **tunnel** Fivetran used. Same credentials, but the new EC2 host had a **different fingerprint**, so Fivetran's connection **failed silently** | The slot goes inactive; its position **freezes**. From now on, **no WAL older than that position can be deleted** |
| The following days | The app keeps writing | Every insert and update adds WAL. Checkpoints run but can delete nothing behind the slot. `max_wal_size` doesn't help |
| Disk filling | RDS **auto-scaled storage** once. At **1.8 TB**, the post-resize optimization step takes **many hours**, and storage **can't be resized again** until it finishes | WAL shares the disk with the database |
| **~12 pm PT, outage day** (the post says "Monday, November 11th"; Nov 11, 2022 was actually a Friday) | **Disk completely full.** A full database can't process any requests; app.hex.tech goes down | Postgres can't write WAL, so it can't commit anything |
| Recovery | AWS Support **couldn't stop or speed up** the optimization: after 12 hours it was only 75% done. A backup restore would be slow and hours old. The replica had **never been backed up**, so its first backup was slow, and **a replica can't be promoted while a backup is running**. Once it finished, they **promoted the replica** and pointed the app (Kubernetes config) at it | Back within minutes of the promotion |

Total impact: **about 2 hours 40 minutes**, Hex's longest outage at the time.

### Why it got this bad

| Factor | Detail |
|---|---|
| **Silent failure** | The Fivetran failure alert didn't fire |
| **Disk alert switched off** | It had been disabled because auto-scaling made it noisy |
| **Auto-scaling hid the problem** | Without it, the outage would have come sooner but been much shorter. With it, the database grew to a size where the next resize was blocked for hours |
| **No limit on the slot** | Postgres 12 has **no way to cap** WAL held by a slot |
| **Untested fallback** | The replica had never been backed up or promoted in a drill |
| **Runbook pointed the wrong way** | Their corrupted-database runbook said restore from backup first, which was slow and stale |
| **Irreversible operations** | Nobody knew some AWS operations can't be cancelled or sped up |

### What they changed

- Turned the **disk alerts back on**, added **Fivetran failure alerts**, and audited monitoring across services.
- Planned an upgrade to **Postgres 13**, which can **cap WAL per slot**, accepting possible pipeline consistency issues to avoid production outages.
- Looked at moving the sync off the primary (Fivetran's Teleport sync against the replica).
- Wrote a runbook for promoting the read replica; kept quarterly fire drills.

Their lessons: **"prod is prod"** (anything connected to production needs production-grade monitoring); **pause before acting** (check whether a recovery step can be undone before you start it); and **redundancy** (the replica saved them).

---

## Part 3: the fix, `max_slot_wal_keep_size`

### Two limits, and only one applies to slots

| Setting | What it limits | Applies to WAL held by a slot? |
|---|---|---|
| `max_wal_size` (default 1 GB) | How much WAL builds up before a checkpoint is forced | ❌ No. A checkpoint can't delete WAL a slot still needs |
| **`max_slot_wal_keep_size`** (Postgres **13+**) | The most WAL any one slot may hold back | ✅ Yes. Past it, Postgres deletes the WAL anyway and marks the slot **lost** |

⚠️ Its default is **`-1` = unlimited**, even on 13+. **You must set it.**

### How "how far behind" is measured

```
WAL:   ───────────────────────────────────────────────────►
             ▲                                       ▲
       slot's position                         current position
   (last change the consumer                   (newest change written)
    confirmed it has read)
             |◄─────── WAL held by the slot ────────►|
```

The consumer reading moves the slot's position right. The app writing moves the current position right. A stopped consumer means the gap only grows.

### The four slot statuses (`pg_replication_slots.wal_status`)

| Status | Meaning |
|---|---|
| `reserved` | Gap within the normal WAL size. All fine |
| `extended` | Gap bigger than normal, but **under the cap**. WAL still kept |
| `unreserved` | Gap **past the cap**. The old WAL will be deleted at the next checkpoint. Last chance to catch up |
| `lost` | Needed WAL is gone. The slot is unusable, and the consumer must **re-sync from scratch** |

`safe_wal_size` counts down how many more bytes of WAL can be written before the slot is lost.

### Measured: the cap in action

PostgreSQL 14, `max_slot_wal_keep_size = 200MB`, one slot nobody reads:

| Step | WAL on disk | `wal_status` | `safe_wal_size` |
|---|---|---|---|
| A) some writes | 192 MB | `extended` | 34 MB |
| B) more writes, past 200 MB, then checkpoint | **64 MB** (freed) | **`lost`** | NULL |
| C) consumer reconnects | — | `lost` | `ERROR: can no longer get changes from replication slot "broken_fivetran"` |

### What the cap trades

| | No cap (Hex, Postgres 12) | With a cap (Postgres 13+) |
|---|---|---|
| What fills up | Production's disk | Nothing; WAL stops at the cap |
| What breaks | **Production goes down** for every user | **Only the pipeline**: its slot is lost |
| Recovery | Emergency failover | Planned **re-sync** of the connector (slow, costs compute, invisible to customers) |

Dropping the slot by hand has the same trade-off: it frees the WAL immediately, but the connector loses its place and must re-sync everything.

### Choosing the value: a worked example

- The database writes about **5 GB of WAL per hour** (measure: `pg_current_wal_lsn()` now and an hour later, subtracted with `pg_wal_lsn_diff`).
- You want the connector to survive a **6-hour** outage without a re-sync.
- The disk has **100 GB free**.

```
5 GB/hour × 6 hours = 30 GB   →   max_slot_wal_keep_size = 30GB   (well below 100 GB free ✅)
```

| If the connector is broken for... | Result |
|---|---|
| 2 hours | Slot holds ~10 GB (`extended`), then catches up. **No re-sync** |
| 2 days | Slot becomes `lost` after ~6 hours, the disk is fine, re-sync in the morning. **Production never notices** |

Rule of thumb: **big enough to survive a normal connector outage, well below your free disk.**

### Monitoring query

```sql
SELECT slot_name,
       active,                       -- false = no consumer connected
       wal_status,                   -- reserved / extended / unreserved / lost (13+)
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS wal_retained,
       pg_size_pretty(safe_wal_size) AS room_before_lost
FROM pg_replication_slots;
```

Alert on: `active = false` for more than a few minutes, `wal_status` moving to `extended` or worse, `wal_retained` above a threshold, and **free disk %**. With these, Hex would have been paged on Nov 3.

---

## When it goes wrong (CDC from Postgres)

| Trap | What happens | Fix |
|---|---|---|
| Connector breaks silently, slot has no cap | WAL fills the source disk; **source database goes down** | `max_slot_wal_keep_size`, slot and disk alerts |
| Cap set **larger than free disk** | The disk still fills before the cap triggers | Size the cap below free disk, with margin |
| Disk alert disabled because it's "noisy" | Nobody sees the slow climb | Tune the alert (rate of growth, % free), never remove it |
| Abandoned slot from an old pipeline | Silent WAL build-up | Inventory slots; drop ones with no owner |
| Timestamp / XMIN incremental sync | **Deletes are missed** | Log-based CDC (with the safeguards above), or soft deletes |
| CDC load on the primary | Extra load and risk on production | Postgres 16+ supports logical decoding on a standby; or sync from a replica |

## Interview questions

**1. You set up Debezium/Fivetran CDC from Postgres. What can it do to the source database if the connector breaks?**
<details><summary>Answer</summary>

The replication slot makes Postgres keep every WAL file from the connector's last confirmed position. If the connector stops, WAL grows without limit until the source database's disk fills, and the source database stops accepting writes. That's an outage of production, not just the pipeline. Mitigate with `max_slot_wal_keep_size` (Postgres 13+), alerts on slot activity, slot lag and free disk, and a re-sync runbook.
</details>

**2. Is the WAL permanent?**
<details><summary>Answer</summary>

No. WAL is needed for crash recovery only until the next checkpoint writes the changes into the data files; after that it's deleted or recycled. It's kept longer only if something needs it: a replication slot, `wal_keep_size` for standbys, or WAL archiving that hasn't copied the file yet. A long-term copy exists only if WAL archiving to external storage is configured.
</details>

**3. What does `max_slot_wal_keep_size` do, and what's the trade-off?**
<details><summary>Answer</summary>

It caps how much WAL a replication slot may hold back. Past the cap, Postgres deletes the old WAL and marks the slot `lost`, so the consumer must re-sync from scratch. The trade-off: you protect the production database's disk at the cost of an occasional full re-sync of the pipeline. The default is -1 (unlimited), so it must be set explicitly.
</details>

**4. Why choose log-based CDC over timestamp or XMIN incremental loads?**
<details><summary>Answer</summary>

Log-based CDC captures every insert, update **and delete**, in order, with low load on the source tables. Timestamp/XMIN approaches miss hard deletes and depend on a reliable updated column. The cost: log-based CDC makes the source keep WAL for the consumer, which needs the safeguards above.
</details>

**5. The cap is 30 GB and the database writes 5 GB of WAL per hour. The connector breaks at midnight. When does the slot become lost?**
<details><summary>Answer</summary>

About 06:00 (30 GB ÷ 5 GB/hour = 6 hours), plus up to one checkpoint interval, because the old WAL is actually removed at a checkpoint. Before that, the slot shows `extended`, then `unreserved`.
</details>

## Remember

- **WAL = Postgres's change log**, written before the data files. It's normally deleted after each checkpoint, so it's **not permanent**.
- **A replication slot keeps WAL until its consumer confirms reading it.** A broken consumer means the WAL grows forever, which means **production's disk fills**.
- `max_wal_size` **doesn't** limit slots. **`max_slot_wal_keep_size`** (13+, default unlimited) does: past it, the slot is **lost** and the pipeline re-syncs, but production survives.
- **Alert on slot activity, slot lag and free disk.** Hex's disk alert was turned off.
- **"Prod is prod":** anything attached to production needs production-grade monitoring.
