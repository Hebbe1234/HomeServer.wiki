# What's on in Aalborg

> Source `whats_on` · on by default

Events around Aalborg from many venues, merged and de-duplicated into one list.

## Where the data comes from
One adapter per venue (see the table below). The research behind each choice is in `docs/whats-on-sources.md` in the repo.

## Turning it on
- `HOMESERVER_WHATS_ON_ENABLED` (default true)
- `HOMESERVER_LIBRARY_EXCLUDE_CHILDREN` (default true): drop the library's children's events
- `HOMESERVER_LIBRARY_BRANCHES` (default empty = all): comma list of branch names (case-insensitive part of the name), e.g. `Hovedbiblioteket,Hasseris`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
source runs every 6 h; each scraper adapter runs at most once a day, and a failing adapter is retried at most hourly. Stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `event` | dedupe key (hash of title, venue and start minute) | title, venue, start, end, url, price (lowest ticket, DKK), language, `three_d`, provider and a kind of `film`, `theatre`, `concert`, `exhibition`, `festival`, `market`, `sport` or `other` |

### Drift sentinel
Every adapter run also stores a stats row in `whats_on_run_stat` (event count, share of events with title, link and date, median days ahead; the latest 30 runs per adapter are kept). The count is compared with the adapter's median of its last 14 runs. After 5 runs of history, a count of 0 or below half the usual (for adapters that usually have at least 4 events), or under 80% valid events, adds text such as `Nordkraft: 0 events (usually 12)` to the source's partial error. It shows in source status and the Hub banner, and affected events stay in the list. It makes no extra requests.

In Grafana (Hub data dashboard) the view `grafana_whats_on_run_stat` feeds the panels "What's on events per adapter per day" and "What's on: drift status" (latest run against the usual count per adapter, plus the current error text).

## How to read it
- REST: `GET /whats-on`
- MCP tools: `get_whats_on`

## Notes
- Scraping policy: scrape unless the legal terms forbid it (robots.txt alone is not enough), at most once a day, with a polite User-Agent (`HomeServer-personal-hub`).
- A run fails only when every adapter fails; one broken venue never blanks the others.

**Adapters**: Skraaen (concerts, venue's own JSON feed), Nordisk Film (Kennedy and City Syd cinemas, HTML), Biffen (HTML), Aalborg Teater (one event per production run, no per-show times), Musikkens Hus (HTML), Jyske Opera (public JSON), Kunsten (calendar and exhibitions), Nordkraft (HTML calendar), Vendelbohus, Opdag Danmark, AKKC (public JSON), Gigantium (The Events Calendar REST feed, hall events only), Visit Aalborg (HTML cards only, never `/api/*`), Aalborg Bibliotekerne (library programme from `/arrangementer`, HTML; branch, audience and free flag are stored in the event extras).

- Aalborg Bibliotekerne terms check (2026-12-09): the site publishes only a privacy policy and a cookie page, nothing that forbids automated access; robots.txt does not disallow `/arrangementer` and asks for a 10 s crawl delay. The adapter makes two requests a day (listing and its `?page=1` continuation), 10 s apart. `?page=1` repeats page 0 and adds the rest, so events are deduplicated.
- Not used: KultuNaut (its terms forbid scraping; a data agreement would need the owner to ask).

## Side quests (built on this source)
Every Sunday and Thursday period the hub proposes one event from this list that fits a free evening (18-22) or weekend afternoon (12-18) over the next 7 days, plus one alternative (`GET /quest`, MCP `get_quest`). Accept, swap (once per period) or mark it went; an accepted quest is stamped when a calendar event with the same title has started. No environment settings: period days and indoor kinds (film, exhibition, concert, theatre) are constants in `quest.py`.
- Daily brief: `Side quest: Wed 19:30 Kunsten late opening` appears on a Sunday or Thursday while a proposal is open (never creates one).
- Weekly review: `quest_line`, e.g. `Quests done this month: 3 (last stamp: Dune, 19 Nov)`; omitted when no quest was done or proposed that month.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/whats_on/`_
