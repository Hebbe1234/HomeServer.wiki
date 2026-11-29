# Server health

> Source `server` · always on

Host metrics: disk, memory, load, database size and age of the newest backup.

## Where the data comes from
The host itself (`/proc`, disk usage, the database, the backup directory). No network calls.

## Turning it on
- `HOMESERVER_SERVER_HEALTH_DISK_PATHS` (default `/,/data`)
- `HOMESERVER_BACKUP_DIR` (default `/backups`)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 5 min, stale after 15 min.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `metrics` | run time | disk per path, memory, load, database size, newest backup age; anything unavailable is null |

## How to read it
- REST: `GET /server/health`
- MCP tools: `get_server_health_status`
- Runway (days until things expire) is embedded as `runway`: see [[Source-Runway]]

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/server/`_
