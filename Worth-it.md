# Worth it?

> Feature, no source of its own · reads the `ynab` transactions

Asks about one past purchase at a time ("was it worth it?") and keeps the answers yes, meh or no.

## What the hub does with the answers
- Day card and `GET /worth-it/next` / `POST /worth-it/{transaction_id}`, MCP tool `get_worth_it` (see the Day screen).
- **Monthly mirror** in the weekly review (`worth_it_lines`): one line per category, e.g. `Electronics: 1 of 4 worth it` (yes counts as worth it). It appears only in the first review of a month and only once at least 5 purchases have been answered. A split purchase counts under its biggest category.

## Grafana
Hub data panel "Worth it?: verdicts per category" reads the view `grafana_purchase_verdict` (verdict, when answered, budget category; never transaction id, amount, date or payee).
