# YNAB (budget)

> Source `ynab` · needs token + budget id

Budget aggregates plus transaction rows reduced to date, amount and category: never payee, memo or account.

## Where the data comes from
YNAB API v1 (`https://api.ynab.com/v1/`).

## Turning it on
- `HOMESERVER_YNAB_ACCESS_TOKEN`, `HOMESERVER_YNAB_BUDGET_ID` (both required)
- `HOMESERVER_YNAB_DISCRETIONARY_CATEGORIES` (optional): comma list of category names, case-insensitive, that count as discretionary spending for the event price tags; default `Eating out,Fun,Entertainment,Restaurants,Hobbies`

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
| `transaction` | transaction | `id`, `date`, `amount`, `category_id`, `category_name`, `deleted`, `splits` (amount and category of split parts). Never payee, memo or account. First run back-fills two years |

## How to read it
- REST: `GET /budget`
- MCP tools: `get_budget_summary`

## Notes
- The groups *Internal Master Category* and *Credit Card Payments* are ignored.
- Accounts, scheduled transactions and transactions sync as deltas (server knowledge); deleted rows stay as `deleted: true` records.

- Event price tags: for an event whose title matches earlier events (3 or more with discretionary spend on the event day or the day after) the hub shows "Usually ~340 kr (3 earlier, 210-480)" in the event details and the event dossier (REST `GET /events/{id}/dossier`, MCP `get_event_dossier`), and a "Plans ~1 100 kr, Eating out has 600 left" line (`plans_line`) in the weekly review and `GET /week-margin`.
- Lumpy months: a six-month look-ahead of big yearly expenses on `GET /budget/lumps`, the weekly review (`lumps_line`) and the web Budget page; see [[Lumpy months|Lumpy-months]].
- Grafana: the Hub data panels "YNAB: transactions per day" and "YNAB: transactions last sync" read `grafana_records`, where `transaction` rows keep only id, date and deleted flag (no amount or category).

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/ynab/`_
