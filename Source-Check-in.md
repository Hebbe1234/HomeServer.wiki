# Daily check-in

> Source `checkin` · always on (manual input)

Your own daily answers. The hub never fetches this; it is on the source list so check-ins show in source status, where it is never stale.

## Where the data comes from
You, through the web app.

## Turning it on
- Nothing to configure.

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
not fetched (manual); counts as fresh for 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `(check-in answers)` | day | the answers you gave |

## How to read it
- REST: `POST /checkin`, `GET /checkins`
- MCP tools: `get_checkins(days)`

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/checkin/`_
