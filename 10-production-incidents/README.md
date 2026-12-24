# Production incidents

Real outages from public postmortems, retold in plain English, with what each one teaches a data engineer. Each page links to the original postmortem.

## Pages
| Page | One-line idea |
|---|---|
| [Hex (2022): a broken CDC connector filled the production disk](hex-2022-cdc-wal-filled-disk.md) | A stuck Postgres replication slot kept every WAL file until production's disk was full. Includes how the WAL works and how `max_slot_wal_keep_size` caps it |
| [Cloudflare (2024): a blank config lost 55% of customer logs](cloudflare-2024-lost-logs.md) | A fail-open safety rule forwarded every customer's logs, and buffers with no limits switched on grew 40× and locked up |
| [GitLab (2017): production data deleted, five backups that didn't work](gitlab-2017-database-deleted-backups-failed.md) | A replica broke because WAL was deleted too early; a delete ran on the wrong host; no backup had been verified |

## 5-minute cheat sheet

**What the three have in common**

| | Hex | Cloudflare | GitLab |
|---|---|---|---|
| First thing that broke | ETL connector (side system) | Config generator | Replica, under load |
| What grew or vanished | WAL **grew** without limit | Buffers **grew** 40× | WAL **vanished** too early |
| Protection that existed but wasn't working | Disk alert turned off; no slot cap | Buffer limits not configured | Backups failing silently; no restore tests |
| Who paid | Production down ~2h40m | ~55% of customer logs lost over ~3.5h | 6 hours of data lost; ~18h recovery |

**Five lessons that come up in interviews**
1. **Bound everything that can grow:** WAL held by slots (`max_slot_wal_keep_size`), buffers, queues, retries. "Normally small" isn't a limit.
2. **Alert on silence, not just errors:** a connector that stopped, a backup that didn't succeed, a slot that went inactive. Never disable an alert because it's noisy; tune it.
3. **Validate inputs and configs:** reject empty or wildly changed configs and keep the last good one.
4. **Test the failure path:** restore backups for real, run fire drills and overload tests, fire the failsafe on purpose.
5. **"Prod is prod":** anything attached to production (ETL, CDC, backups) needs production-grade monitoring and an owner.

**Postgres WAL in three lines**
- No slot: WAL may be deleted **before** a replica gets it (GitLab).
- A slot with no cap: WAL kept **forever** if the consumer stops (Hex).
- Robust: **slot + `max_slot_wal_keep_size` + WAL archiving to object storage**, plus alerts on slot lag and free disk.

**Words to use:** RPO (data you can lose) · RTO (time to recover) · fail-open vs fail-closed · backpressure · load shedding · replication slot · WAL archiving · point-in-time recovery.
