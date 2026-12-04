# Exposure ledger

The hub keeps a ledger of what it hands out over MCP: who asked, which tool, how sensitive the data was and how much came back. It never keeps arguments or results.

## What is stored

- **Raw rows** (`mcp_call`): one per tool call with time, token name, tool, sensitivity level, row and byte counts, duration, ok flag and a hash of the arguments. Kept 180 days, then purged.
- **Daily rollup** (`mcp_call_daily`): calls, errors, rows and bytes per day, token, tool and sensitivity. Built nightly and kept after the raw rows are gone.
- **First seen pairs** (`mcp_pair_first_seen`): when a token first used a tool.

## Where to see it

- **Access page** (`#/access`, signed in with Google): the "Exposure" section lists each token with its reads per sensitivity over the last 7 days. A level is flagged "jump" when this week is more than 5 times that token's own weekly average over the four weeks before. A token with no history on a level is never flagged. Backed by `GET /auth/exposure` (browser session only).
- **Admin API**: `GET /admin/exposure?days=30` (admin scope) returns the rollup per day, token, tool and sensitivity.
- **Grafana**: the "Exposure: reads per sensitivity per day" panel on the Hub data dashboard reads the `grafana_mcp_exposure` view.

## Grafana view

`grafana_mcp_exposure` has `day`, `token_name`, `sensitivity`, `calls` and `errors`, summed from the daily rollup. It exposes no argument hashes (the raw table is not readable by Grafana) and no tool names. See [[Grafana and observability|Grafana-and-observability]].
