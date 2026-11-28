# GitHub (dev activity)

> Source `github` · needs a token

Counts of issue/PR activity on the HomeServer repo, one record per run so counts build a history.

## Where the data comes from
GitHub search API (`https://api.github.com/search/issues`).

## Turning it on
- `HOMESERVER_GITHUB_TOKEN`
- `HOMESERVER_GITHUB_REPO` (default `Hebbe1234/HomeServer`)
- `HOMESERVER_GITHUB_ADMIN_TOKEN`, `HOMESERVER_ADMIN_TOKEN` (idea inbox admin actions, not this source)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 30 min, stale after 2 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `dev_activity` | run time | the counts |

## How to read it
- REST: `GET /dev-activity`
- MCP tools: `get_dev_activity(days)`

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/github/`_
