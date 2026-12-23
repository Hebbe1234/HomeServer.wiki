# Agent traffic light

Before each tick the cron agents (autopilot, breakdown, ideas, janitor, merger) ask `deploy/agent-gate.sh <agent>` whether the box can take a run. It prints one line, `green|amber|red <reason>`, and exits 0 when the agent may run and 1 when it must skip.

## Levels

| Level | Triggers (defaults) | Effect |
|---|---|---|
| red | memory pressure (PSI some avg60) above 25 percent; swap above 90 percent with under 300 MB available; a deploy holding the deploy lock; token budget at 100 percent of a limit | every agent skips |
| amber | memory pressure above 10 percent; swap above 70 percent; 2 or more `claude` processes running; token budget at 80 percent of a limit | heavy agents skip, light agents (janitor, merger) still run |
| green | none of the above | runs |

If the PSI file is missing the gate falls back to meminfo only.

## How to override

All through environment variables of the cron wrapper; nothing in the hub needs a restart.

- Thresholds: `GATE_PSI_RED`, `GATE_PSI_AMBER`, `GATE_SWAP_RED`, `GATE_SWAP_AMBER`, `GATE_AVAIL_RED_MB`, `GATE_CLAUDE_AMBER`.
- `AGENT_GATE_LIGHT` (default `janitor merger`): agents that still run on amber.
- `AGENT_GATE_ALWAYS`: agents that treat red as green. That is a run, not a skip, so nothing is logged.
- Optional token budget: set `AGENT_GATE_5H_TOKENS` and/or `AGENT_GATE_7D_TOKENS` on the hub (input + output + cache-write tokens from the stored hourly Claude usage; both unset by default, then the check is off and always green). The gate asks `GET /agent-gate/budget` (numbers and a reason only) with `curl --max-time 2` when `AGENT_GATE_BUDGET_URL` is set for the wrapper. The worse of the two lights wins; an unreachable hub or unreadable answer counts as green, so the gate never blocks because the hub is down.

## The skip log

Every red or amber skip appends one line to `gate-skips.log` in the agent log directory:

    2026-12-09T10:00:02Z skip autopilot red swap 95% with 210 MB available

The `agent_runs` source reads that file in the same poll as the run logs and stores one `agent_skip` record per line (agent, time, level and a reason class), keyed by agent and time so a re-poll adds nothing. The reason text is reduced to one class: `memory`, `swap`, `deploy`, `running` or `budget`, with no numbers. A missing file is not an error and malformed lines are ignored.

## Where it shows

- Agent yield (`GET /agents/yield`, MCP `get_agent_yield`): `skipped_ticks` per agent for the window, see [Agent yield](Agent-yield).
- Night shift: one line per agent, for example "autopilot skipped 3 ticks: swap, memory", only when there were skips since you last looked.
- Grafana, dashboard Hub data: "Agent skips: per day by agent" and "Agent skips: per day by reason class", read through the view `grafana_agent_skip` (time, agent, level, reason class; no reason text). After a deploy re-run `deploy/grafana-db-reader.sh` so the view exists.
