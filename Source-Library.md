# Library (Aalborg Bibliotekerne)

> Source `library` · needs card + PIN

Current loans (with due dates and renewability) and reservations.

## Where the data comes from
Aalborg Bibliotekerne website (`https://www.aalborgbibliotekerne.dk`), the FBS open platform (`fbs-openplatform.dbc.dk`) and the FBI GraphQL API (`fbi-api.dbc.dk`).

## Turning it on
- `HOMESERVER_LIBRARY_CARD`, `HOMESERVER_LIBRARY_PIN`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 6 h, stale after 24 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `library_snapshot` | fetch time | `loans` (id, title, author, due, loan_date, renewable, renewal_reasons, loan_type) and `reservations` (id, title, state, pickup_by, number_in_queue, pickup_branch, reserved_on) |

## How to read it
- REST: `GET /library`
- MCP tools: none (use the REST endpoint)

## Notes
- Errors are re-raised with card number and PIN scrubbed, without the original traceback.
- After a rejected login the client is not called again until the hub restarts (repeated bad logins could lock the account).

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/library/`_
