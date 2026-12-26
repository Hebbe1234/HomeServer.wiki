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
- Web: the Books page (`#/s/storygraph`, a "Books" badge on the Day screen): currently reading and the last 365 days of finished books, with the average rating.
- REST: `GET /books`
- MCP tools: none (use the REST endpoint)

## Notes
- The cookie is scrubbed from errors and logs.
- A book listed under several edition ids is stored once (title + authors + list), since #1685.
- Fetches your own pages once per interval; see the scraping policy in [[Adding-a-source]].

## Library shelf nudge
The hub never writes to StoryGraph. A library loan borrowed in the last 14 days that matches no book on any of your StoryGraph shelves gets a "Not on StoryGraph yet" tag on the Library page, and one line on the first page ("2 borrowed books aren't on StoryGraph yet: ..."; private, hidden in guest mode). Titles match ignoring case and punctuation, and a ":" subtitle; "Dune" does not match "Dune Messiah". It clears itself after the next sync (every 6 hours) once you add the book in the app. With no StoryGraph data nothing is flagged.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/storygraph/`_
