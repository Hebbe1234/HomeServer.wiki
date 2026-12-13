# Contrarian pick (one film a month from what you never watch)

> Table `contrarian_pick` · needs `HOMESERVER_TMDB_API_KEY` · job runs daily at 07:20 local and acts once per month

Once a month the hub finds the decade, region or genre you have logged the fewest films in (from your Letterboxd diary), asks TMDB for well-rated short films there and recommends one you can start tonight: it must be in your Jellyfin library or on one of your streaming services.

## How it picks
- Cells (decades, regions, genres) with at most two logged films are tried rarest first, at most six per month.
- Floors: TMDB rating at least 7.2 with at least 500 votes, runtime at most 110 minutes. Films you have logged or have on the streaming watchlist are never picked.
- Availability: a title counts if its TMDB id is in the Jellyfin library, or TMDB lists a Danish flatrate provider that is one of `HOMESERVER_STREAMING_MY_SERVICES` (or a free service when `HOMESERVER_STREAMING_FREE_SERVICES` is on). If nothing passes, the month has no pick.
- Back-off: three `not_for_me` verdicts in a row skip the next month, then picking resumes.
- Idempotent: the first run of a month writes one row (also a "no pick" row), later runs do nothing.

## How to use it
- Web: Films page card with poster, reason, where it is available and three buttons (Loved it, Fine, Not for me); on Thursday to Saturday the Day screen's film night section adds a "Contrarian pick" line until you answer.
- REST: `GET /contrarian` (404 without a pick this month), `POST /contrarian/{id}/verdict` with `{"verdict": "loved" | "fine" | "not_for_me"}`.
- MCP: `get_contrarian_pick` (read).

## Grafana, Hub data dashboard
Panel "Contrarian: verdicts per month" on the view `grafana_contrarian_pick` (month, availability, skip reason, verdict and times; no title, TMDB id or reason).

## Related
[[Sources]] · [[Source-Streaming]] · [[Source-Jellyfin]] · [[Source-Letterboxd]] · [[Grafana-and-observability]]

_Code: `src/homeserver/contrarian.py`, `src/homeserver/contrarian_job.py`, `src/homeserver/api/contrarian.py`_
