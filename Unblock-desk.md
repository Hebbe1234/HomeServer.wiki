# Unblock desk

> Derived from GitHub issues labelled `needs-human` (read token already in use) and the calendar snapshot · record `unblock/weekly` · Sunday job at 08:10 local · `GET /unblock`, MCP `get_unblock`

The short list of things only the owner can do, ranked by what finishing each one switches on.

## Ranking rule
- Minutes: 5 per checklist or numbered step in the issue body, clamped to 5-60.
- Kind: `decision` for titles starting "Human: decide", else `task`.
- Unlocks: open issues that say `Depends on #n`, plus siblings under the same `Part of #parent` that are not `needs-human`.
- Order: unlocked issues per minute; ties go to decisions, then the older issue. An item that unlocks nothing ranks last.
- The top 3 are shown (`UNBLOCK_LIMIT`, 1-20).

## The `parked` label
An issue carrying `parked` is left out of the desk for good.

## Tinker hour (read-only suggestion)
The best free 20-30 minute slot in the next 7 days: earliest free evening slot between 19:00 and 21:00, else weekday working hours. Never starts or ends inside quiet hours (`UNBLOCK_QUIET_FROM_HOUR` 22, `UNBLOCK_QUIET_UNTIL_HOUR` 7). Nothing is ever written to the calendar or Todoist.

## Where it shows
- Admin card "Unblock desk" (hidden when empty) with a Done button per item (`POST /unblock/{number}/done`, admin token): closes only an open `needs-human` issue as completed, sets the board item Done and writes an `unblock-done` audit row.
- A "Waiting on you" line in the Sunday brief when the list is not empty.

## Hub data panel
"Unblock desk: open owner items per week": `count`, `minutes`, `oldest_days` and `closed` (closed via the desk in the past 7 days), one record per ISO week. No issue titles or numbers are stored. Source `unblock` is whitelisted in the `grafana_records` view.

Repo doc: `docs/unblock.md`.
