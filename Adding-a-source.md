# Adding a source

A new source is not done until all of these are in place:

1. **Code**: a package in `src/homeserver/sources/<name>/` with a `source.py` implementing the `Source` protocol (`name`, `interval_minutes`, `max_age_minutes`, async `fetch()` returning `Record`s). Keep fetching in a `client.py` so tests can fake it.
2. **Config**: fields in `src/homeserver/core/config.py` (`HOMESERVER_` prefix): the secret or id that turns it on, `<name>_interval_minutes`, `<name>_max_age_minutes`. A source with a missing secret is simply not registered (see `main.py`).
3. **Wiring**: register it in `src/homeserver/main.py`.
4. **Tests first** (TDD), using respx for HTTP. Run only the checks the change can affect.
5. **Reading it**: a REST route in `src/homeserver/api/` and, where Claude should be able to ask, an MCP tool in `src/homeserver/mcp/server.py`.
6. **Grafana**: add the source to the view list in `deploy/grafana-view.sql` and add panels to the "Hub data" dashboard (`grafana/dashboards/hub-data.json`). See [[Grafana-and-observability]].
7. **This wiki**: add `Source-<Name>.md`, a row in [[Sources]] and an entry in `_Sidebar`.

## Rules for scraping
Prefer an official API, then open data, then iCal/RSS, then JSON the site's own page calls, and HTML last. Scrape unless the site's legal terms forbid it (robots.txt alone is not enough), at most once a day, with a polite User-Agent. Never work around bot protection. Record what was checked, and when, in a `docs/` spike note.

## Secrets
Tokens and passwords are `SecretStr` settings, are scrubbed from errors and logs, and are never stored in records.

## Keeping the wiki current
The wiki is a separate git repo (`HomeServer.wiki.git`). Update the matching page in the same piece of work that changes a source: new or removed environment variables, new record kinds, new endpoints or tools, changed intervals.
