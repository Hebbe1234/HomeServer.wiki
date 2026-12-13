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

## Loan forecast
Each loan in `GET /library` carries a `loan_forecast` (verdict `on_pace`, `behind` or `unknown`, forecast finish date, slack days, `renew_by`) built from your reading pace in StoryGraph. The Library page shows it as a chip on each loan, plus "Renew by <weekday>" when behind. The daily brief gets one line per loan that is behind and renewable with no known reservation; `unknown` and `on_pace` never produce a line. The Hub data dashboard has a "Library: loan forecast verdicts" table (counts per verdict, ignoring reading progress).

## Notes
- Errors are re-raised with card number and PIN scrubbed, without the original traceback.
- After a rejected login the client is not called again until the hub restarts (repeated bad logins could lock the account).

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/library/`_
