# Jellyfin (film shelf)

> Source `jellyfin` · needs a server URL and an API key

The movies on your own Jellyfin server and whether they have been played.

## Where the data comes from
Your Jellyfin server's API: `/Users`, then `/Items?IncludeItemTypes=Movie` per user, with the API key in the `X-Emby-Token` header. Play state is merged over all users (played if anyone played, latest play date).

## Turning it on
- `HOMESERVER_JELLYFIN_URL` (for example `http://jellyfin:8096`)
- `HOMESERVER_JELLYFIN_API_KEY` (Jellyfin Dashboard > API Keys)
- optional: `HOMESERVER_JELLYFIN_INTERVAL_MINUTES` (360), `HOMESERVER_JELLYFIN_MAX_AGE_MINUTES` (1440)

Blank URL or key means the source is off.

## Schedule
every 6 h, stale after 24 h.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `film` | `jellyfin:<item id>` | `title`, `year`, `tmdb_id`, `imdb_id`, `played`, `last_played` |

The record time is the date the film was added to the server.

## How to read it
- REST / MCP: used by `GET /film-night` and `get_film_night` (see [[Source-Letterboxd]] for the watchlist side).
- Web app: the "Film night" card on the Day screen and What's on page, Thursday to Saturday.
- Grafana: Hub data dashboard, panels "Jellyfin: films on the shelf", "source health" and "recently played", plus "Media: titles by kind and last fetch" (counts of the `media` records, never titles).
- Media page: `#/media` shows the stored movies and series like a streaming site (hero, "Recently added", genre rows) from `GET /media` (shelves plus a flat `items` list) and `GET /media/{id}/poster`. Search by title, type filter (All / Movies / Series) and genre chips combine client-side; tapping a poster opens a detail sheet (plot, runtime, rating, genres; Escape, Close or a tap outside closes it). Read-only, not a player.

## Related
[[Sources]] · [[Source-Letterboxd]] · [[Source-Whats-on]]

_Code: `src/homeserver/sources/jellyfin/`_
