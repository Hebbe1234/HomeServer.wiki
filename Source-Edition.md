# The Edition (morning headlines)

> Source `edition` · no key needed · **off by default** (`HOMESERVER_EDITION_ENABLED=false`)

A finite morning paper: a few stories picked once at 06:30 from the headlines of DR and Nordjyske, frozen for the day, ending with "That is the paper. You are done until tomorrow." On Saturdays it is the Slow Saturday edition.

## Where the data comes from
One request per feed per day (RSS from DR and Nordjyske). Only the public headline, link, outlet and time are stored; article pages are never fetched and nothing behind a paywall is touched. Terms were re-read on 2026-12-04, see `docs/news-sources.md` in the repo.

## Settings
- `HOMESERVER_EDITION_ENABLED` (false): turns on the fetch, the 06:30 build and the endpoint
- `edition_dr_url`, `edition_nordjyske_url`, `edition_interval_minutes` (at least 1440)

## What is stored
- Records of kind `headline`: payload `{outlet, title, link, published}`.
- Table `edition_snapshot`: one row per local date with the built edition. The first snapshot of a day wins, so re-runs and later reads return the same edition.

## How to read it
- Web app: a small card on the Day screen (only when today's edition exists) linking to `#/edition`. The page lists the stories, has a "Save to read later" link per item (Instapaper's add page) and ends with the closing line. It is fetched once and never refreshes during the day. When the edition is disabled or not built yet there is no card, and the page says so.
- REST / MCP: `GET /edition` (404 when disabled; `available: false` before it is built) and `get_edition`.
- Grafana: Hub data dashboard, panels "Edition: headlines per day" (per outlet, titles are not exposed) and "Edition: last fetch". The `edition` source is in the `grafana_records` view whitelist.
