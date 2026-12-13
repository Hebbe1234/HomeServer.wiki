# Hub-made Todoist tasks

The hub files a Todoist task (label `hub`, description line `hub-key: <key>`) for a library loan due, a reservation ready, a source failing 24 h, or an old backup, and closes it when the condition clears. Everything is off by default; dry run first. See `docs/hub-tasks.md` in the repo for the settings.

- Day screen: a small gear marks tasks the hub made (`hub` flag on `/today` items).
- Grafana, Hub data: "Hub tasks: created, closed and snoozed per rule" (view `grafana_hub_task`: rule, state, times; never the key or Todoist id).
- A task you delete or complete by hand is snoozed and never re-created.
