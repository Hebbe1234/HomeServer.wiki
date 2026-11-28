# Instapaper (reading list)

> Source `instapaper` · needs an access token

Saved articles: one `bookmark` record per bookmark.

## Where the data comes from
Instapaper API v2 (`https://www.instapaper.com/api/2/`).

## Turning it on
- `HOMESERVER_INSTAPAPER_ACCESS_TOKEN`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 2 h, stale after 12 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `bookmark` | Instapaper bookmark id | the bookmark fields (see `_payload` in `sources/instapaper/source.py`) plus `gone` |

## How to read it
- REST: `GET /reading-list`
- MCP tools: `get_reading_list`

## Notes
- Home, every folder and Archive are read in full each run; folders are discovered, so a new or renamed folder needs no code change.
- A failure in any folder fails the run. A bookmark missing from a complete read is re-emitted with `gone=true` instead of being deleted, so history stays; if it comes back it is emitted again with `gone=false`.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/instapaper/`_
