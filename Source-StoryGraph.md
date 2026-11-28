# The StoryGraph (books)

> Source `storygraph` · needs session cookie

Your book lists: one record per listed book with status and rating. A CSV import produces the same record shape.

## Where the data comes from
`https://app.thestorygraph.com` (your own lists, via your logged-in session cookie).

## Turning it on
- `HOMESERVER_STORYGRAPH_COOKIE`, `HOMESERVER_STORYGRAPH_USERNAME`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 6 h (never above 12 h), stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `book` | book | `title`, `authors`, `read_status`, `rating`, `last_date_read` |

## How to read it
- REST: `GET /books`
- MCP tools: none (use the REST endpoint)

## Notes
- The cookie is scrubbed from errors and logs.
- Fetches your own pages once per interval; see the scraping policy in [[Adding-a-source]].

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/storygraph/`_
