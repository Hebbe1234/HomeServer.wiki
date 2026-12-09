# Normals

The hub knows what is normal for the time of year at home, so a day is called out only when it is genuinely unusual. It stores the daily mean temperature and precipitation of a fixed base period (default 1991-2020) from the free Open-Meteo archive API (no key) and compares the forecast and observed days with it.

## Settings

- `HOMESERVER_CLIMATE_BASE_YEARS` (default `1991-2020`): the base years, as `YYYY-YYYY`.
- `HOMESERVER_CLIMATE_INTERVAL_MINUTES` (default 1440): how often the source runs. Most runs do nothing; the archive is fetched once and refreshed after a year.
- `HOMESERVER_CLIMATE_MAX_AGE_MINUTES` (default 576000, 400 days): when the source status turns stale.
- The location is the home coordinates and timezone already used for the weather source.

## Tables

- `climate_daily` (migration 0035): `day`, `temp_mean`, `precip_sum` for every day of the base years.
- `records`: one `climate` / `archive` record per fetch (base years and number of days).

## Rule

A forecast day is unusual when its mean temperature is below the 3rd or above the 97th percentile of the same calendar day plus or minus 7 days over all base years, and at least 2 degrees from the window median. Fewer than 100 window values gives no verdict. Ordinary days stay silent.

## Where it shows

- REST: `GET /weather/unusual?days=3`; empty list on ordinary days.
- MCP tool: `get_weather_unusual`.
- The Day screen note, the daily brief clause and the weekly review row "Most unusual day".
- Grafana, Hub data dashboard: "Normals: temperature against the p10-p90 band" (observed daily mean against the 10th and 90th percentile of the base years, set the range to the last 60 days) and "Normals: last fetch". The band comes from the view `grafana_climate_normal` (month_day, p10, p50, p90); the single days in `climate_daily` are not readable by `grafana_ro`. The `climate` source is in the `grafana_records` whitelist. See [[Grafana and observability|Grafana-and-observability]].
