# Arr calendar (Sonarr and Radarr)

> Source `arr` · needs a URL and API key per service; shows `unconfigured` without them

What the Sonarr and Radarr stack on the box says is arriving, downloading, or unhealthy.

## Where the data comes from
Sonarr and Radarr v3 APIs (header `X-Api-Key`): `/api/v3/calendar?start&end` (7 days back to 14 ahead), `/api/v3/queue`, `/api/v3/health`. See `docs/arr-stack.md` for the compose overlay.

## Turning it on
- `HOMESERVER_SONARR_URL` and `HOMESERVER_SONARR_API_KEY`
- `HOMESERVER_RADARR_URL` and `HOMESERVER_RADARR_API_KEY`
- optional: `HOMESERVER_ARR_INTERVAL_MINUTES` (30), `HOMESERVER_ARR_MAX_AGE_MINUTES` (120)

A service needs both URL and key. With none configured the source status reads `unconfigured` (not a failure).

## Schedule
every 30 min, stale after 2 h.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `calendar` | `sonarr:<id>` / `radarr:<id>` | `service`, `title`, `subtitle`, `release`, `state` (`arrived` when `hasFile`, else `upcoming`) |
| `queue` | `sonarr` / `radarr` | `service`, `items` (title, status, progress, timeleft) |
| `health` | `sonarr` / `radarr` | `service`, `state` (`ok`, `notice`, `warning`, `error`, `unreachable`), `issues` |

An unreachable service never fails the run: it gets an `unreachable` health record and the error shows in the source status.

## How to read it
- REST / MCP: `GET /arr` and `get_arr_shelf` (arrived items, queue and service health); film night can prefer what is on the shelf.
- Web app: a "New on your shelf" line on the Day screen.
- Grafana: Hub data dashboard, panels "Arr calendar: arrived items per week" (calendar items with a file, per release week and service) and "Arr calendar: service health" (latest state and open issue count per service, plus last success and error of the source).

## Shelf trim (what to remove first)
- `GET /shelf-trim` and MCP `get_shelf_trim`: the titles with the lowest keep score (last play, Letterboxd rating, watchlist, age, size), skipping protected tags (`HOMESERVER_SHELF_TRIM_PROTECT_TAG_IDS`) and titles already decided.
- `POST /shelf-trim/{key}/decision` (`keep` hides for good, `remind` snoozes 30 days, `remove` deletes the title and its files through Radarr/Sonarr and only with `confirm=true`). A failed delete records nothing. Decisions live in the table `shelf_trim_decision`.
- Web app: the "Leaving soon" card on the Films page (Keep / Remove with confirmation / Remind) and a Day line "Disk 87 percent: 4 films could free 38 GB" that only shows while the disk guard warns.
- Grafana: view `grafana_shelf_trim_removal` (time and freed bytes only) and Hub data panel "Shelf trim: GB freed per week".
