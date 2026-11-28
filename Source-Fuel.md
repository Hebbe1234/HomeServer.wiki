# Fuel (OK petrol price)

> Source `fuel` · always on

The petrol price at one OK station.

## Where the data comes from
OK mobility prices API (`https://mobility-prices.ok.dk/api/v1/fuel-prices`), no key.

## Turning it on
- `HOMESERVER_FUEL_STATION_ID` (default `394`)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 6 h, stale after 24 h (`HOMESERVER_FUEL_INTERVAL_MINUTES`, `..._MAX_AGE_MINUTES`).

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `petrol_price` | `<station id>-<local date>` | `station_id`, `label`, `dkk_per_liter` |

## How to read it
- REST: `GET /fuel`
- MCP tools: none (use the REST endpoint)

## Notes
- One record per local day: later fetches the same day overwrite it, so history is each day's last price.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/fuel/`_
