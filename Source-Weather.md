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
- REST: `GET /weather/current`, `GET /weather/skill` (forecast report card)
- MCP tools: `get_weather`, `get_forecast_skill`
- Web: the Weather page (`#/s/weather`, badge on the Day screen) shows the forecast report card.
- Grafana: Hub data panel "Forecast report card: temperature error per model (C)" (daily mean absolute error of each model's first 24 forecast hours against ERA5 measurements; the `weather_forecast` source is on the `grafana_records` whitelist).
- Weekly review: a `forecast_line` such as "Forecast report card (25 verified days): rain: DMI best on 18 of 25 days; ...".

## Forecast report card
The `weather_forecast` source stores a daily snapshot per model (best match, DMI, ECMWF) and the measured hours (ERA5, a few days late). Each snapshot day is scored on its first 24 hours: mean absolute error for temperature and wind, and rain yes/no at 2 mm per day. Models are compared only on days all of them have a verdict. Nothing is shown (page, weekly review line) until 21 verified days exist. The Day screen weather source is not switched automatically.

## Light budget
The weather record also carries sunrise, sunset and daylight duration per day. `GET /light` (MCP `get_light`) names the best free daylight slot of a short winter day. The weekly review has a `light` section, `estimated_outdoor_daylight_minutes`: minutes the owner's phone was off the Wi-Fi (presence away blocks of 30 minutes up to 24 hours) between sunrise and sunset, against the week before. It is an estimate; time outside daylight never counts. A Monday job stores last week's figure as the record `light/weekly`, charted by the Hub data panel "Light budget: estimated outdoor daylight minutes per week" (`light` is on the `grafana_records` whitelist).

## Notes
- Feeds the Day screen and the daily brief.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/weather/`_
