# Todoist

> Source `todoist` · needs a token

Active tasks. The latest snapshot is the current task list; older snapshots are history.

## Where the data comes from
Todoist API v1 (`https://api.todoist.com/api/v1/tasks`).

## Turning it on
- `HOMESERVER_TODOIST_TOKEN` (source is off without it)
- `HOMESERVER_TODOIST_HIDDEN_LABEL` (default `gemt`): tasks with this label are never shown

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 15 min, stale after 45 min.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `task_snapshot` | fetch time | `tasks`: the full list of active tasks |

## How to read it
- REST: `GET /tasks`, `GET /tasks/history`, `POST /tasks/{task_id}/complete` (writes back to Todoist)
- MCP tools: `list_tasks`, `get_task_history(days)`

## Notes
- A completed or deleted task is simply absent from the next snapshot.
- Feeds the Day timeline (tap to complete), the daily brief and `what_next`.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/todoist/`_
