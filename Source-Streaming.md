# Streaming radar (TMDB watch providers)

> Source `streaming` · needs a TMDB API key and a list of your services; shows nothing without them

Tells you when a film on your Letterboxd watchlist lands on a Danish streaming service you already pay for.

## Where the data comes from
TMDB's `search/movie` and per-movie `watch/providers` endpoints (Danish flatrate providers; the provider data is supplied by JustWatch, which TMDB asks to be credited). Watchlist films come from the Letterboxd import. A film is matched by exact normalised title and year to one TMDB id; films with no year, no hit or several different ids are left unmatched and are never checked. See `docs/streaming-radar.md` for the TMDB terms check.

## Turning it on
- `HOMESERVER_TMDB_API_KEY` (free key from TMDB)
- `HOMESERVER_STREAMING_MY_SERVICES`: comma list of TMDB provider ids you pay for
- optional: `HOMESERVER_STREAMING_FREE_SERVICES=true` to also count DR TV, TV 2 Play and Filmstriben
- optional: `HOMESERVER_STREAMING_INTERVAL_MINUTES` (1440, never faster than once a day), `HOMESERVER_STREAMING_MAX_AGE_MINUTES` (2880)

## Schedule
Once a day, stale after 48 h. Requests are paced a few per second at most.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `film_streaming` | Letterboxd film URI | `title`, `year`, `tmdb_id` (null when unmatched), `providers` (id and name), `my_services` (names), `available_since` (the first day the film was on one of your services; cleared when it leaves) |

A TMDB blip keeps yesterday's state rather than clearing it.

## How to read it
- Readers (a "Now streaming" line on the Films screen and the Thursday film-night card) are still to come; the query `get_now_streaming` exists in the hub code.
- Grafana: Hub data dashboard, panels "Streaming radar: films newly available per week" (by the week a film first appeared on your services) and "Streaming radar: watchlist match and last run" (watchlist size, available now, unmatched, last success and error).
