# Fjord pulse (DMI tide gauges)

> Source `fjord` · no key or registration needed · on by default

Water level and water temperature from DMI's open oceanographic observation API (tide gauges around the Limfjord and Aalborg).

## Where the data comes from
`GET https://opendataapi.dmi.dk/v2/oceanObs/collections/observation/items` with `stationId`, a `datetime` filter and `limit=200`. One request per station per poll. Each GeoJSON feature carries `stationId`, `parameterId`, `value` and `observed`.

## Terms (re-read 2026-12-04)
- Licence: Creative Commons CC BY 4.0 (https://www.dmi.dk/friedata/dokumentation/terms-of-use). Credit DMI, link the licence, say if changed, never imply DMI endorses the hub.
- No API key, no numeric rate limit, but DMI asks for filters and no needless polling. Observations arrive every 10 minutes, so we poll every 10 minutes.
- Data is raw and not quality assured; availability is not guaranteed.
- Honest `User-Agent`: `HomeServer-personal-hub (single household, 10-minute poll)`.

## Stations
| Station | Id | Parameters kept | Note |
|---|---|---|---|
| Alborg Ost I | 20302 | `sea_reg` (water level, cm) | main gauge, drives the storm-surge rule |
| Logstor Havn | 20423 | `sea_reg`, `tw` (water temperature, deg C) | `tw` has been stale since 2013, so it is skipped |

Other gauges with `tw`: Hobro Havn I/II (20566, 20567), Ronbjerg Huse Havn (20412), Udbyhoj Havn II (22009).

## Settings
- `FJORD_STATIONS` (`20302:sea_reg,20423:sea_reg+tw`): stations and the parameters to keep, `id:param+param,...`
- `FJORD_INTERVAL_MINUTES` (10), `FJORD_MAX_AGE_MINUTES` (30, staleness of the source), `FJORD_VALUE_MAX_AGE_MINUTES` (120, how old a value may be and still be stored)
- `FJORD_SURGE_LIMIT_CM` (100, the fixed storm-surge limit used until 30 days of history exist)

## What is stored
Kind `observation`, external id `station:parameter:time`, payload `{station, parameter, value}`. A poll stores every value of the last two hours, so a missed run is made up and repeats are idempotent. A failed request or malformed payload raises and stores nothing from that poll.

## Threshold rule (storm surge)
The level of Alborg Ost is "unusual" when the latest value is at or above the 98th percentile of its own history (once at least 30 days exist, looking back up to a year), otherwise at or above `FJORD_SURGE_LIMIT_CM`. To change it: set `FJORD_SURGE_LIMIT_CM` for the early fixed limit; the percentile (98) and the 30-day minimum are constants in `src/homeserver/fjord.py`. A latest value older than `FJORD_VALUE_MAX_AGE_MINUTES` is stale and gives no status and no line.

## How to read it
- REST / MCP: `GET /fjord` and `get_fjord` (level, `unusual`, `basis`, `threshold_cm`, water temperature, this month's high, low and mean temperature, `line`).
- Web app: a Day-screen line, shown only when the level is unusual and fresh.
- Weekly review: `fjord_line` (last month's highest and lowest level and water temperature) in the first review of a month.
- Grafana: Hub data dashboard, panels "Fjord: water level (cm)" and "Fjord: water temperature (C)", one line per station.
