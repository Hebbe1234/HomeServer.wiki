# Third-time stop

When a task has been postponed three times (the same threshold as the task graveyard, `GRAVEYARD_THRESHOLD = 3` in `queries.py`), the evening triage and the Day-screen move flow show a stop card instead of quietly moving it a fourth time. Recurring tasks never get the card: they repeat anyway.

## The four actions

The card posts to `POST /tasks/{id}/stop`:

| Action | What happens in Todoist | Logged as |
|---|---|---|
| Make it smaller (`shrink`) | A 10 minute task "Første skridt: ..." with the label `lille-skridt` is made for today in the same project | `shrink` |
| Drop it (`drop`) | The task gets the hidden label (`gemt`), like burying it | `drop` |
| Wait (`wait`) | The task gets the label `venter` and the hidden label `gemt` | `wait` |
| Move anyway (`anyway`) | Nothing changes | `move_anyway` |

Every answer is one `triage_action` record (source `todoist`), so it also counts in the weekly review's ordinary triage line.

## Labels

- `lille-skridt`: on the small first-step tasks the `shrink` action creates.
- `venter`: the waiting label (`HOMESERVER_TODOIST_WAITING_LABEL`, default `venter`); a task with it is hidden from the hub like `gemt` until you take the label off.

## Weekly review

One line next to the graveyard, from the last seven days of answers, omitted when there were none:

`Tredje gang: 5 kort, 2 gjort mindre, 1 sluppet, 1 flyttet alligevel`

The first number is all cards answered (so it includes `wait`, which has no count of its own). Field `third_time_line` in `GET /weekly-review`.

## Grafana

View `grafana_triage_stop` (only the action and the time, never the task id) feeds the panel "Third-time stop: answers per week" on the Hub data dashboard. See [[Grafana and observability|Grafana-and-observability]] and the task graveyard section of [[Source-Todoist|Source-Todoist]].
