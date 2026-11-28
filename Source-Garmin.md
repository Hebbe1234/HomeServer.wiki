# Garmin (activities and sleep)

> Source `garmin` · needs login + token file

Activities and daily summaries (including sleep), backfilled gradually, then incremental.

## Where the data comes from
Garmin Connect, through the login helper (`sources/garmin/login.py`) and a stored token file.

## Turning it on
- `HOMESERVER_GARMIN_EMAIL`, `HOMESERVER_GARMIN_PASSWORD`
- `HOMESERVER_GARMIN_TOKEN_FILE` (default `/garmin/token`)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 2 h, stale after 12 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `activity` | Garmin activity id | one row per activity |
| `daily_summary` | local day | one row per day |

## How to read it
- REST: `GET /activities`, `GET /garmin/sleep`
- MCP tools: `get_sleep(days)`

## Notes
- First run fetches the last 365 days of activities in one call; daily summaries cost two Garmin calls each, so at most 20 are fetched per run (today, yesterday, then the newest missing days) and the year fills in over a few runs.
- A 429 after some progress keeps what was fetched; with no progress (and for auth errors) the run fails so the breakage shows as stale data.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/garmin/`_
