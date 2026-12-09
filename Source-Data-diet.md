# Data diet (table sizes and backup size)

> Source `data_diet` · always on

A weekly measurement of what the database weighs, plus the size and duration of every nightly dump. Measure only: nothing is deleted or rolled up (the policy and its dry-run exist, see below).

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

## Growth forecast and Runway row
`GET /data-diet` (and MCP `get_data_diet`) fit a straight line (least squares) through the daily total of all `db_size_sample` rows and project it 90 days ahead, for example "backup grows to 3.2 GB by March 2027, restore takes about 8 minutes". The result carries the projected size with a band of two residual standard deviations (`band_low`, `band_high`), the nightly dump size at the horizon, the restore estimate now and at the horizon, and the three heaviest high-frequency tables or sources (rows growing by more than one a day, ranked by bytes per day; `records` itself is broken down per source, shrinking tables are ignored). Fewer than three sample days answers `not enough data`.

Restore time is the last dump's duration times 2 (a restore replays the dump and rebuilds the indexes), scaled by the projected dump growth. The Runway board has a `restore` row: days until the estimate passes 10 minutes, amber once it already is over. The row stays unknown until three samples and one logged dump exist. Hub data panel: "Data diet: total database size (bytes)" shows the line being fitted.

## Downsampling policy and owner approval
Table `downsample_policy` holds one row per target (`records:<source>`): `keep_days`, `rollup` (`keep_forever` or `daily`), `approved` and `approved_at`. Defaults from migration 0039:
- `records:checkin`, `records:garmin`, `records:gcal`: `keep_forever` (history is the point; never downsampled).
- `records:network`, `records:server`, `records:weather`, `records:electricity`, `records:fuel`, `records:commute`: 90 days at full resolution, older rows to daily rows, **not approved**.

`homeserver data-diet dry-run` (for example `docker compose exec app homeserver data-diet dry-run`) prints, per target, total rows, rows older than the keep window, how many daily rows they would collapse into, the estimated bytes saved, and `needs approval` for unapproved targets. It never writes or deletes.

Approval step: the owner reads the dry-run, then sets `approved = true` (and `approved_at`) on the targets they accept. No rollup is built yet; when it is, it will only touch approved targets and the dry-run will stay the preview.

## How to read it
- Source status: `GET /sources`, MCP `source_status`
- Grafana: panels "Data diet: heaviest tables (bytes)", "Data diet: records payload bytes per source" and "Data diet: nightly dump size and duration" on the Hub data dashboard
- CLI: `homeserver data-diet dry-run` (see above)
- Forecast: `GET /data-diet`, MCP `get_data_diet`; Runway row `restore`

## Related
[[Sources]] · [[Adding-a-source]] · [[Source-Runway]]

_Code: `src/homeserver/sources/data_diet/`, `deploy/backup.sh`_
