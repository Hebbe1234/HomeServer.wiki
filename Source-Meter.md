# Meter (smart-meter electricity)

> Source `meter` · off until the Eloverblik token and metering point are set

Daily electricity use from the home's smart meter via Eloverblik (Energinet's customer API), and a bill forecast for the current month built from it.

## Where the data comes from
Eloverblik customer API, `https://api.eloverblik.dk/CustomerApi`. You log in to eloverblik.dk with MitID, so no password is stored here.

## Turning it on
1. On eloverblik.dk, create a data access token (the "refresh token") for the metering point. It is valid for one year.
2. Set the environment variables:
   - `HOMESERVER_ELOVERBLIK_REFRESH_TOKEN` (secret)
   - `HOMESERVER_ELOVERBLIK_METERING_POINT` (the metering point id)
   - `HOMESERVER_ELOVERBLIK_TOKEN_EXPIRES` (`YYYY-MM-DD`, optional: lets the [[Source-Runway]] panel count down to the expiry)
   - `HOMESERVER_METER_EXTRA_DKK_PER_KWH` (default `0`: added per kWh when the tariffs are not known)
3. Leave either of the first two blank and the source idles and reports `unconfigured`.

Token expiry: after a year Eloverblik rejects the refresh token, the run fails with an auth error and the source goes stale. Make a new token on eloverblik.dk, replace the secret and the expiry date, and redeploy. The runway card warns before it happens when the expiry date is set.

## Schedule
Once a day (`HOMESERVER_METER_INTERVAL_MINUTES`, minimum and default 1440), stale after 2880 min (`HOMESERVER_METER_MAX_AGE_MINUTES`).

Data delay: Eloverblik delivers a day late and may revise recent days (estimated readings replaced by measured ones). Each poll therefore asks for the last 10 days again; records are keyed by day so the overlap updates and never duplicates. Today is never available, the newest day is yesterday. Backfill reaches at most two years back, in 180-day chunks.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `meter_day` | local day (ISO) | `day`, `kwh` (24 hourly values, 23 or 25 on DST days), `quality`, `total_kwh` |
| `meter_charges` | `current` | `tariffs` (name and hourly rates), `subscriptions` and `fees` (name and DKK) |

## How the forecast works and its limits
Computed on request, not stored. Model: daily kWh = base + slope x heating degrees, where heating degrees = max(0, 17 C minus the day's mean temperature), fitted by least squares on the stored history against observed temperature (needs at least 30 days with both). The rest of the month is priced with forecast temperatures, then climate normals beyond the forecast horizon, times the spot price (stored, else the mean of the 14 latest) plus tariffs and fees. The range is an 80 % band from the fit residuals.

Limits:
- It is an estimate, not the invoice: prices are daily means and the fit is simple.
- `weak_fit` is set when R squared is under 0.3 (for example when heating is not the main driver); the Day-screen line stays hidden then.
- Fewer than 30 days of history gives `insufficient_data`.
- The Day-screen line only shows when the forecast differs by 10 % or more from the baseline month.
- If the tariffs are unknown the extra DKK per kWh setting stands in (`tariff_included` is false).

## How to read it
- REST: `GET /meter`
- MCP tool: `get_meter`
- Day screen: a single line when the forecast is notable.
- Grafana, Hub data dashboard: "Meter: kWh per day against mean temperature" and "Meter: latest charges snapshot". The view `grafana_records` whitelists `meter`; the forecast itself is not stored so it has no panel.

## Related
[[Sources]] · [[Source-Electricity]] · [[Source-Weather]] · [[Source-Runway]] · [[Grafana-and-observability]]

_Code: `src/homeserver/sources/meter/`, `src/homeserver/meter.py`_
