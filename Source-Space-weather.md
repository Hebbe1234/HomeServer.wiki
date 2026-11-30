# Space weather (NOAA Kp index)

> Source `space_weather` · always on

NOAA's planetary Kp index (geomagnetic activity, 0-9) with its 3-day forecast, one value per 3-hour slot.

## Where the data comes from
NOAA SWPC (`https://services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json`), no key. The parser accepts both layouts NOAA has used: a header row plus rows (list of lists) and a list of objects. An empty or malformed payload is a source error and the stored records stay as they were.

## Turning it on
Always on. Optional settings: `HOMESERVER_SPACE_WEATHER_INTERVAL_MINUTES` (default `180`) and `HOMESERVER_SPACE_WEATHER_MAX_AGE_MINUTES` (default `540`).

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 3 h, stale after 9 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `kp` | slot start time (UTC, ISO) | `kp` (0-9), `status` (`observed`, `estimated` or `predicted`), `noaa_scale` (`G1`-`G5` or null) |

`observed_at` is the slot start, so forecast slots lie in the future. A later fetch turns a predicted slot into an estimated or observed one.

## How to read it
- Source status: `GET /sources`, MCP `source_status`
- Grafana: panel "Space weather: Kp index" on the Hub data dashboard (set the time range to reach into the future to see the forecast)
- MCP tools: none yet

## Notes
- Kp 5 or more is a geomagnetic storm (NOAA scale G1).

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/space_weather/`_
