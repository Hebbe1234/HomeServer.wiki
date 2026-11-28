# Weather

> Source `weather` · always on

Current weather at home.

## Where the data comes from
Open-Meteo forecast API (`https://api.open-meteo.com/v1/forecast`), no key.

## Turning it on
- `HOMESERVER_HOME_LAT`, `HOMESERVER_HOME_LON` (required, also used by other features)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 15 min, stale after 45 min (`HOMESERVER_WEATHER_INTERVAL_MINUTES`, `HOMESERVER_WEATHER_MAX_AGE_MINUTES`).

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `current` | observation time | `temperature_c`, `wind_kmh`, `weather_code` |

## How to read it
- REST: `GET /weather/current`
- MCP tools: `get_weather`

## Notes
- Feeds the Day screen and the daily brief.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/weather/`_
