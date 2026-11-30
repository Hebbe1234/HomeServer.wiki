# Letterboxd (films)

> Source `letterboxd` · needs a username

Films you have logged and rated.

## Where the data comes from
Your public Letterboxd RSS feed (`https://letterboxd.com/{username}/rss/`).

## Turning it on
- `HOMESERVER_LETTERBOXD_USER`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 6 h, stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `film_watch` | diary entry | `title`, `year`, `rating`, `rewatch`, `tmdb_id`, `link`, `review_text` |

## How to read it
- Web app: the Films screen (badge "Films" on the Day screen, `#/s/letterboxd`): recent diary entries with stars, rewatch marker and Letterboxd link, films per month for the year, average rating, stale banner.
- REST: `GET /films`
- MCP tools: `list_films(days)`
- Film night: `GET /film-night` / `get_film_night` match the watchlist against cinema screenings and the Jellyfin shelf ([[Source-Jellyfin]])
- Grafana: Hub data dashboard, panels "Letterboxd: films watched per month", "recent films", "average rating" and "source health" (review text is not exposed to Grafana).

## Notes
- A CSV importer (`import_csv.py`) can backfill older history beyond what the RSS feed shows.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/letterboxd/`_
