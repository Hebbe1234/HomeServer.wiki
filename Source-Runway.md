# Runway

How many days until something on the home server runs out or expires, most urgent first.

## Tracked items
| Item | Days left means |
|---|---|
| `certificate` | until the HTTPS certificate served by Caddy expires (TLS handshake) |
| `disk:<path>` | until the disk reaches 90 % full, from a linear fit over the last 30 days of host metrics |
| `backup` | until the newest backup is old enough to turn the server health verdict critical |
| `google` | Google OAuth refresh token (7 days from consent while the app is in Testing) |
| `garmin` | Garmin session file age against its configured lifetime |
| `storygraph` | StoryGraph cookie age against its configured lifetime |

Items the hub cannot tell have `days_left` null and a `reason`.

## Urgent
Under 14 days (disk 30, backup 1) an item is `urgent`. The Day screen banner shows the 3 most urgent items with a one line renew hint and is hidden when nothing is urgent.

## What is stored
An hourly snapshot (source `runway`, kind `days_left`): one record per item with known days left, payload `name` and `days_left`. It only exists to give Grafana history. Settings: `HOMESERVER_RUNWAY_INTERVAL_MINUTES` (60), `HOMESERVER_RUNWAY_MAX_AGE_MINUTES` (180).

## How to read it
- REST: `GET /runway`, also embedded as `runway` in `GET /server/health`
- MCP tool: `get_runway` (same items as REST)
- Grafana: panel "Runway (days left)" on the Hub data dashboard

## Related
[[Source-Server-health]] · [[Sources]] · [[Grafana-and-observability]]

_Code: `src/homeserver/runway.py`, `src/homeserver/sources/runway/`_
