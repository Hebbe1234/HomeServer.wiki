# Folketing watch (Danish Parliament bills)

> Source `folketing` · on by default

Bills in the Danish Parliament that touch the topics you own and pay for, from the Parliament's open data.

## Where the data comes from
Folketinget's open data API `https://oda.ft.dk/api/` (OData v3, no key): `Sag` (cases, only lovforslag), with the status text and the stages (`Sagstrin`) expanded. The next vote date is the earliest stage dated today or later whose title is a reading ("behandling").

## Terms outcome
Checked 2026-12-24 against "Conditions for use of the Danish Parliament's open data": allowed. The data may be copied, adapted, combined and used commercially and non-commercially, access is universal, the Parliament must be acknowledged as source, no endorsement may be suggested, and use must not burden the interface "in an inappropriate or disproportionate manner". The hub reads once a day, only records updated since the last run, 100 per page with 1 s between pages and a plain User-Agent. Details: `docs/folketing.md`.

## Turning it on
Settings (prefix `HOMESERVER_`): `FOLKETING_ENABLED` (default `true`, `false` turns it off), `FOLKETING_TOPICS` (comma separated, default `elafgift,energi,registreringsafgift,bil,bibliotek,Aalborg,husleje`), `FOLKETING_INTERVAL_MINUTES` (default `1440`, minimum 1440) and `FOLKETING_MAX_AGE_MINUTES` (default `2880`).

## How the topic list works
A bill matches when a topic is a case-insensitive substring of its title or summary. Budget category names from YNAB (four characters or more) are added automatically. To extend the list, add words to `FOLKETING_TOPICS` and redeploy; the next poll applies them to bills updated since the last run. Only bills whose stage or next vote date changed are stored again.

## Schedule
once a day, stale after 48 h.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `bill` | bill id | latest state: `id`, `number`, `title`, `status`, `status_id`, `next_vote`, `matched_topics`, `vote_conclusion`, `changed_at` |
| `stage_change` | bill id, stage, next vote and update time | the same payload, one record per stage or next-vote change (history) |
| `cursor` | `poll` | `since`, the local time the next poll reads from |

## How to read it
- `GET /folketing`, MCP `get_folketing`: watched bills, newest change first, with stage history
- Weekly review: one line "Folketinget: n sager rører dine emner, ..." for bills that changed in the week; absent when none
- Source status: `GET /sources`, MCP `source_status`
- Grafana: panels "Folketing: stage changes per week" and "Folketing: watched bills and last poll" on the Hub data dashboard
- Repo docs: `docs/folketing.md`

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/folketing/`_
