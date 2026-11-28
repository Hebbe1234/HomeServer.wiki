# Commute (TomTom traffic)

> Source `commute` · needs key + addresses

Drive time between home and work, with the delay compared to no traffic.

## Where the data comes from
TomTom Routing API (`https://api.tomtom.com/routing/1/calculateRoute/...`).

## Turning it on
- `HOMESERVER_TOMTOM_API_KEY`, `HOMESERVER_COMMUTE_HOME`, `HOMESERVER_COMMUTE_WORK` (each as `lat,lon`)
- `HOMESERVER_COMMUTE_WINDOWS`: rush-hour windows

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
inside the rush windows (defaults 06:30-08:30 home to work, 15:00-17:30 work to home, local time) every 5 min; at other times every 10 min with the direction chosen by time of day. Stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `drive_time` | fetch time | `direction`, `travel_seconds`, `no_traffic_seconds`, `delay_seconds`, `in_window` |

## How to read it
- REST: `GET /commute`
- MCP tools: `get_commute(days)`

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/commute/`_
