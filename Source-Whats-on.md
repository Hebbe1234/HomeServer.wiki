# What's on in Aalborg

> Source `whats_on` · on by default

Events around Aalborg from many venues, merged and de-duplicated into one list.

## Where the data comes from
One adapter per venue (see the table below). The research behind each choice is in `docs/whats-on-sources.md` in the repo.

## Turning it on
- `HOMESERVER_WHATS_ON_ENABLED` (default true)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
source runs every 6 h; each scraper adapter runs at most once a day, and a failing adapter is retried at most hourly. Stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `event` | dedupe key (hash of title, venue and start minute) | title, venue, start, end, url, price (lowest ticket, DKK), language, `three_d`, provider and a kind of `film`, `theatre`, `concert`, `exhibition`, `festival`, `market`, `sport` or `other` |

## How to read it
- REST: `GET /whats-on`
- MCP tools: `get_whats_on`

## Notes
- Scraping policy: scrape unless the legal terms forbid it (robots.txt alone is not enough), at most once a day, with a polite User-Agent (`HomeServer-personal-hub`).
- A run fails only when every adapter fails; one broken venue never blanks the others.

**Adapters**: Skraaen (concerts, venue's own JSON feed), Nordisk Film (Kennedy and City Syd cinemas, HTML), Biffen (HTML), Aalborg Teater (one event per production run, no per-show times), Musikkens Hus (HTML), Jyske Opera (public JSON), Kunsten (calendar and exhibitions), Nordkraft (HTML calendar), Vendelbohus, Opdag Danmark, AKKC (public JSON), Gigantium (The Events Calendar REST feed, hall events only), Visit Aalborg (HTML cards only, never `/api/*`).

- Not used: KultuNaut (its terms forbid scraping; a data agreement would need the owner to ask).

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/whats_on/`_
