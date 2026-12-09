# Data diet (table sizes and backup size)

> Source `data_diet` · always on

A weekly measurement of what the database weighs, plus the size and duration of every nightly dump. Measure only: nothing is deleted or rolled up.

## Where the data comes from
Postgres itself (`pg_total_relation_size`, `pg_stat_user_tables`, and `pg_column_size` over the shared `records` table), and the log `backup-sizes.log` that `deploy/backup.sh` appends to next to the dumps (the app reads it through the read-only `/backups` mount). A missing log (dev host, before the first backup) is not an error.

## Turning it on
Always on. Optional settings: `HOMESERVER_DATA_DIET_INTERVAL_MINUTES` (default `10080`) and `HOMESERVER_DATA_DIET_MAX_AGE_MINUTES` (default `20160`). `deploy/backup.sh` takes `SIZE_LOG` (default `$BACKUP_DIR/backup-sizes.log`) and `SIZE_LOG_KEEP` (default `400` lines).

## Schedule
weekly (and once after every restart), stale after 14 days. At most one row per table and day: a second run the same day replaces the first.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`. Counts and bytes only.

| Kind | External id | Payload |
|---|---|---|
| `db_size_sample` | table name and day, joined by a bar | `table`, `source` (the feature the table belongs to, or null for shared tables), `total_bytes`, `table_bytes`, `index_bytes`, `live_rows`, `dead_rows`, `day` |
| `records_source_sample` | source name and day, joined by a bar | `source`, `rows`, `payload_bytes`, `day` |
| `backup_size_sample` | dump time (UTC, ISO) | `dump_bytes`, `seconds`, `archive_bytes` (null when no archive) |

The backup log has one line per backup: `2026-12-09T03:30:05Z dump_bytes=1234 seconds=17 archive_bytes=99`.

## How to read it
- Source status: `GET /sources`, MCP `source_status`
- Grafana: panels "Data diet: heaviest tables (bytes)", "Data diet: records payload bytes per source" and "Data diet: nightly dump size and duration" on the Hub data dashboard
- MCP tools: none yet (forecast, Runway row and endpoint follow in the data-diet epic, #1050)

## Related
[[Sources]] · [[Adding-a-source]] · [[Source-Runway]]

_Code: `src/homeserver/sources/data_diet/`, `deploy/backup.sh`_
