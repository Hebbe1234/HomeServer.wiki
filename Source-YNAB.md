# YNAB (budget)

> Source `ynab` · needs token + budget id

Budget aggregates only: no payees, memos or individual transactions.

## Where the data comes from
YNAB API v1 (`https://api.ynab.com/v1/`).

## Turning it on
- `HOMESERVER_YNAB_ACCESS_TOKEN`, `HOMESERVER_YNAB_BUDGET_ID` (both required)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 30 min, stale after 6 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `budget` | `settings` | `currency` |
| `category` | per category and month | budgeted, activity, balance, month |
| `daily_total` | local day | `day`, `left_to_spend` (overwritten through the day) |
| `account` | account | balance |
| `scheduled` | scheduled transaction | amount, category, next date only |

## How to read it
- REST: `GET /budget`
- MCP tools: `get_budget_summary`

## Notes
- The groups *Internal Master Category* and *Credit Card Payments* are ignored.
- Accounts and scheduled transactions sync as deltas; deleted rows stay as `deleted: true` records.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/ynab/`_
