# GitLab (2017): production data deleted by mistake, and five backups that didn't work

> **In one line:** under heavy load, GitLab's Postgres **replica broke** because the WAL it needed had already been deleted. While rebuilding it late at night, an engineer **deleted the data directory on the primary instead of the replica** (~300 GB). **None of the backup methods had been working**, so they restored a snapshot from **6 hours earlier**, which took about **18 hours to copy back**.

**Source:** [Postmortem of database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/), GitLab blog, 2017. Facts below are from the body of that postmortem.

## Why should I care?

- It's the classic answer to *"tell me about a famous data loss incident and what it teaches"*.
- It covers **replication**, **backups**, **restore testing**, **RPO/RTO** and **human error**, all topics in data engineering and platform interviews.
- It's the **opposite failure to the [Hex outage](hex-2022-cdc-wal-filled-disk.md)**: here Postgres deleted WAL **too early**; at Hex it kept WAL **forever**.

## Words used on this page

| Word | Meaning |
|---|---|
| **Primary / hot standby** | The main database, and a replica kept in sync for failover |
| **WAL archiving** | Copying every WAL file to separate storage (such as S3) so it's never lost. Enables point-in-time recovery |
| **`pg_dump`** | Postgres's logical backup tool: writes the database out as SQL/data. Must be a version compatible with the server |
| **`pg_basebackup`** | Copies a running primary's files, used to build a new replica |
| **LVM / disk snapshot** | A point-in-time copy of a whole disk |
| **RPO** (Recovery Point Objective) | How much data you can afford to lose, measured in time |
| **RTO** (Recovery Time Objective) | How long recovery is allowed to take |

## The setup

- `db1.cluster.gitlab.com` = **primary**; `db2.cluster.gitlab.com` = **hot standby**, used only for failover. The postmortem itself calls this a single point of failure.
- Backups on paper: daily `pg_dump` to S3, Azure disk snapshots, and daily LVM snapshots (used to refresh staging).

## Timeline (UTC, January 31, 2017)

| Time | Event |
|---|---|
| **~17:20** | An engineer takes a **manual LVM snapshot** of production to load into staging, for load testing, because the nightly 01:00 copy was too old. This later saves the company |
| **~19:00** | Database load spikes, likely from **spam**, plus a background job **removing a GitLab employee's data** after their account was flagged for abuse by mistake and scheduled for removal. Many users can't post comments |
| **~23:00** | The load makes the **replica lag**. The **WAL segments it needs have already been removed from the primary**, and there's **no WAL archiving**, so the replica can't catch up and must be **rebuilt by hand** |
| Next ~30 min | `pg_basebackup` **hangs silently** (the docs didn't make clear it waits silently for the primary). They raise `max_wal_senders` from 3 to 32; Postgres refuses to restart; they lower `max_connections` from 8,000 to 2,000. Late at night, under pressure |
| **~23:30** | To clear the replica's data directory, the engineer runs the delete **on the primary**. About **300 GB of production data is deleted** before it's stopped |
| Then | The team looks for backups and finds the backup process had failed |

## Every backup method, and why it failed

| Backup | What happened |
|---|---|
| **Daily `pg_dump` to S3** | The **S3 bucket was empty**. The job ran **`pg_dump` 9.2 against PostgreSQL 9.6**: the tooling chose the version from a data directory, and the job ran on an application server that had none, so it defaulted to 9.2. It **failed every day**. Failure emails were **rejected** because DMARC wasn't enabled for the cron emails, so **nobody knew** |
| **Azure disk snapshots** | Enabled for the NFS file servers, **not for the database servers**. Restores could take "hours if not days" |
| **LVM snapshots** | Daily, meant for **staging**, not disaster recovery. Two existed: ~24 hours old, and the **manual one from 17:20 (~6 hours old)** ✅ |
| **WAL archiving / PITR** (e.g. WAL-E) | **Not set up** |
| **Restore testing** | **Nobody owned it**, so nobody knew the backups didn't work |

## Recovery

- Restored from the **~6-hour-old LVM snapshot** (the alternative meant losing ~24 hours).
- Copied the staging database back to production. Staging ran on **slow, throttled Azure disks**, so the copy took about **18 hours**. The disks were the bottleneck, not the network or CPU.
- GitLab.com came back at about **17:00 UTC on February 1** (without webhooks; those were restored from a separate copy, with final checks done around 18:00 UTC).
- **ID sequences were bumped by 100,000**, so new rows couldn't reuse the IDs of rows that had been lost.

## What was lost

Database records created between **17:20 and 23:30 UTC on Jan 31**: at least **5,000 projects, 5,000 comments, and about 700 user accounts**. **Git repositories and wikis were not affected** (stored outside the database), nor were self-managed customers. Projects restored from Git data lacked their issues and merge requests.

## Root causes (their "5 whys", condensed)

1. **The wrong directory was deleted**, because the replica rebuild was **manual and undocumented**.
2. **Replication broke**, because of a load spike, and **WAL segments were removed before the replica received them**.
3. **Backups failed silently**: a version mismatch, hidden by rejected alert emails.
4. **Nobody noticed**, because **nobody owned backup testing**.

## What they changed

- **Hourly** LVM snapshots of production databases (was daily); investigate **point-in-time recovery** with continuous archiving (WAL-E, pgbarman).
- **Automated testing of backup restores**; Prometheus monitoring for backups and a public backup dashboard.
- **An owner for data durability.**
- Sensible `max_connections`; better replication runbooks; **clear host identification in shell prompts**.
- Multiple secondaries with load balancing (pgpool-II).
- Better abuse handling so accounts aren't hard-deleted by mistake.

---

## The WAL connection: GitLab vs Hex

| | GitLab (2017) | Hex (2022) |
|---|---|---|
| Consumer | Streaming **replica**, **no replication slot** | **Fivetran**, through a **replication slot** |
| What Postgres did with the WAL | **Deleted it on schedule**, though the replica still needed it | **Kept it forever**, because the slot still needed it |
| What broke | The **replica**: manual rebuild, then the wrong delete | **Production's disk** filled |
| Missing piece | **WAL archiving** (or a slot) | A **cap** on the slot (`max_slot_wal_keep_size`) |

**The robust setup combines both lessons:** a **replication slot** (WAL isn't deleted before the replica gets it) + **`max_slot_wal_keep_size`** (a stuck consumer can't fill the disk) + **WAL archiving to S3** (a replica that falls past the cap can still catch up from the archive, and you get point-in-time recovery).

## Lessons

| Lesson | In practice |
|---|---|
| **A backup you've never restored isn't a backup** | Automated, scheduled restore tests; measure how long a real restore takes |
| **Silent failure is the worst failure** | Alert when a job **didn't succeed** (a missing success signal), not only on loud errors. GitLab's alerts existed but the emails never arrived |
| **Design for RPO and RTO** | GitLab's effective RPO was 6 hours (only by luck) and RTO ~18 hours (set by disk speed). Choose targets, then pick backups that meet them: hourly snapshots and WAL archiving shrink RPO; fast restore storage shrinks RTO |
| **Independent, verified copies** | 3-2-1: three copies, two kinds of storage, one off-site. Five methods on paper meant nothing because none was verified |
| **Protect humans under pressure** | Clearly labelled prompts per host, scripted runbooks instead of hand-typed destructive commands, a second person for destructive steps, and breaks during long incidents |
| **Version compatibility** | Backup tools must match or exceed the server version; check it in the backup job itself |

**Link to everyday data engineering:** daily source-to-target **reconciliation** (counts, sums) is the same *verify, don't assume* habit that GitLab's backups lacked.

## Interview questions

**1. What went wrong with GitLab's backups in 2017?**
<details><summary>Answer</summary>

The daily pg_dump had been failing silently: it used pg_dump 9.2 against Postgres 9.6, and failure emails were rejected (DMARC not set up), so the S3 bucket was empty. Disk snapshots weren't enabled for the database servers, there was no WAL archiving, and nobody owned restore testing. They were saved by a manual 6-hour-old staging snapshot.
</details>

**2. Why did the replica break in the first place?**
<details><summary>Answer</summary>

Under heavy load the replica fell behind, and the primary had already deleted the WAL segments the replica needed. With no WAL archive and no replication slot holding the WAL, the replica couldn't catch up and had to be rebuilt from scratch.
</details>

**3. How would you prevent both GitLab's and Hex's WAL problems?**
<details><summary>Answer</summary>

Use a replication slot so WAL isn't deleted before the replica gets it; set `max_slot_wal_keep_size` so a stuck consumer can't fill the disk; and archive WAL to object storage so a replica that falls past the cap can still catch up, which also enables point-in-time recovery. Alert on slot lag and free disk.
</details>

**4. Explain RPO and RTO using GitLab's outage.**
<details><summary>Answer</summary>

RPO is how much data you can lose: GitLab lost about 6 hours of database changes. RTO is how long recovery takes: about 18 hours, mostly copying from slow disks. Better backups (hourly snapshots, WAL archiving) reduce RPO; faster restore paths and tested runbooks reduce RTO.
</details>

**5. How do you make sure a backup job hasn't been failing silently?**
<details><summary>Answer</summary>

Monitor for success, not just failure: alert if no successful backup has been recorded in the expected window, check the backup's size and age, and regularly restore it automatically into a test environment and run sanity queries on it. Make sure alerts go through a channel that's itself monitored.
</details>

## Remember

- Replica lagged → **WAL already deleted** (no slot, no archive) → manual rebuild → **delete ran on the primary** → 300 GB gone.
- **Five backup methods, none verified**: pg_dump version mismatch + rejected alert emails; snapshots not enabled for databases; no WAL archiving; no restore tests.
- Saved by luck: a **6-hour-old** manual snapshot, restored in **~18 hours** (slow disks).
- **Restore-test backups automatically**, alert on **missing success**, and design for **RPO and RTO**.
- **Slot + cap + WAL archive** covers both GitLab's and Hex's failure modes.
