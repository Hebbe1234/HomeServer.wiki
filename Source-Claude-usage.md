# Claude Code usage

> Source `claude_usage` · needs a transcript directory

Hourly token usage per model and project, read from Claude Code session transcripts.

## Where the data comes from
Local transcript files (`HOMESERVER_CLAUDE_USAGE_DIR`), refreshed by the `deploy/claude-usage-sync.sh` cron copy.

## Turning it on
- `HOMESERVER_CLAUDE_USAGE_DIR`
- `HOMESERVER_CLAUDE_USAGE_PRICES` (per-model price table for cost estimates)

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 10 min, stale after 2 h.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `usage_hour` | hour, model, project | input, output, cache read and cache write tokens |
| `usage_offset` | transcript file | `offset`: how far the file has been read |

## How to read it
- REST: `GET /claude-usage`
- MCP tools: `get_claude_usage`

## Notes
- Privacy: only counts, model, project, session id and timestamps are kept. Prompt and response text is never retained.
- Each run reads only lines added since the stored offsets; totals and offsets are saved in one transaction so a failed run never double counts.
- The Grafana view of this data is described in [[Grafana-and-observability]].

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/claude_usage/`_
