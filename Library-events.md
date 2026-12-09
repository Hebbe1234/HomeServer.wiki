# Library events

Free author talks and other programme from Aalborg Bibliotekerne, matched to your life: the branch of a ready reservation, a loan due within 7 days, authors and tags from your reading list, and a free evening. The single best match becomes a Horizon pick and one daily brief line; nothing matching means nothing shown.

## Settings

- `HOMESERVER_LIBRARY_BRANCHES`: comma list of branches to keep; blank shows all.
- `HOMESERVER_LIBRARY_EXCLUDE_CHILDREN` (default `true`): leave out children's events.
- The adapter runs once a day through the What's on schedule (two requests, 10 s apart); see [[What's on in Aalborg|Source-Whats-on]] for the terms check.

## Data

- Events are stored as What's on records (`whats_on` / `event`) with payload kind `library`; branch, audience and the free flag are in the payload extras. There is no separate table.
- `GET /whats-on` returns the `library` kind with the free flag; the What's on page has a Library chip.

## Where it shows

- Horizon pick and daily brief line (the best match).
- Grafana, Hub data dashboard: "Library events: events per week by branch" (count per start week and branch, no titles; the time range applies to the event start, so let it reach into the future). It reads `grafana_records` for the already whitelisted `whats_on` source. See [[Grafana and observability|Grafana-and-observability]].
