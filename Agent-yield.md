# Agent yield

> Sources `agent_runs` (run logs) and `claude_usage` · table `agent_ship_event` (GitHub events)

What each scheduled agent (autopilot, merger, janitor, breakdown, ideas) cost in Claude tokens and what it shipped: merged PRs, closed issues, created issues.

## Where the data comes from
- `agent_runs` source: one record per run, read from the agent log directory. Stores `agent`, `start`, `end` and `exit_code` only, never log text. A run still going has no `end` until a later poll.
- `claude_usage`: hourly token buckets.
- `agent_ship_event` table: merged PRs, closed and created issues with their time and a needs-human flag. Numbers only, no titles or text.

## How to read it
- REST: `GET /agents/yield?days=28` (runs, per-agent totals and weekly rows). MCP tool `get_agent_yield`.
- Grafana: Hub data dashboard, panels "Agent yield: runs per agent" (runs per day by agent, from `grafana_records` source `agent_runs`) and "Agent yield: tokens per shipped item" (weekly tokens divided by shipped events, from `claude_usage` and the view `grafana_agent_ship_event`). The view holds only kind, time and the needs-human flag: no issue or PR numbers, no titles, no log text.

## Approximation caveats
Everything here is an estimate and says so (`approximate: true`, plus a `note`).
- Tokens are apportioned from hourly usage buckets by how much of the hour a run covered.
- Interactive Claude sessions that overlapped a run are inside those buckets and cannot be told apart, so a run may look more expensive than it was. The Grafana tokens-per-shipped-item panel is coarser still: it divides all Claude tokens of the week, interactive included, by all shipped events of that week.
- Shipped counts are GitHub events whose time falls inside the run window plus 10 minutes, to cover the janitor and merger lag. Overlapping runs can both claim an event.
- Each agent is judged on its own outcome: autopilot and merger on merged PRs, janitor on closed issues, breakdown and ideas on created issues.

## Related
[[Sources]] · [[Grafana-and-observability]]

_Code: `src/homeserver/agent_yield.py`, `src/homeserver/sources/agent_runs/`, `src/homeserver/agent_ship_event_job.py`_
