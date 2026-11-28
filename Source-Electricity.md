# Electricity prices

> Source `electricity` · always on

Hourly spot prices for the Danish price area, today and tomorrow.

## Where the data comes from
Energi Data Service, dataset `DayAheadPrices` (`https://api.energidataservice.dk/dataset/DayAheadPrices`), no key.

## Turning it on
- `HOMESERVER_ELECTRICITY_AREA` (default `DK1`)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 60 min, stale after 180 min (`HOMESERVER_ELECTRICITY_INTERVAL_MINUTES`, `..._MAX_AGE_MINUTES`).

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `spot_price` | hour start (ISO) | `area`, `dkk_per_kwh` |

## How to read it
- REST: `GET /prices`
- MCP tools: `get_electricity_prices(date, window)`

## Notes
- Tomorrow's prices are published around 13:00 CET, so before that tomorrow is empty.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/electricity/`_
