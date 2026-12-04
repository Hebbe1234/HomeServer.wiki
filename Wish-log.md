# Wish log

The hub notes every MCP tool call and search and how it went, so "what did I ask for that the hub could not give" has an answer. It never keeps arguments or results.

## Privacy note

- **Stored** (table `wish_event`): time, kind (`tool` or `search`), tool or search name, outcome (`ok`, `empty`, `error`, `stale`) and duration in milliseconds.
- **Search term**: only a search stores its words, lower-cased, whitespace-collapsed and cut to 80 characters. Tool calls store no term.
- **No raw arguments**: tool arguments and results are never written.
- **Retention**: 90 days (`wish_log_retention_days`, default 90); older rows are pruned.
- **Recording** never fails a call and never makes it wait for the database.

## How to read it

- REST / MCP: `GET /wish-log` and `get_wish_log` (weekly aggregation, last 7 days grouped by kind and name).
- Grafana: Hub data dashboard, panel "Wish log: events per outcome per day". It reads the view `grafana_wish_event`, which has `ts`, `kind`, `name`, `outcome` and `duration_ms`. The search term is not in the view and the table `wish_event` is not readable by the `grafana_ro` role. See [[Grafana and observability|Grafana-and-observability]].
