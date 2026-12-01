# Data completeness

How the hub tells whether each source actually collected its data, day by day, and heals what it can.

## Where to see it
- Web app: Admin page, link "Data completeness" (`#/s/gaps`). A grid with one row per scheduled source and one cell per local day for the last 90 days, oldest on the left. Tap a day for details; for sources polled every 15 minutes or more often it also shows the 24 hours of that day.
- REST: `GET /sources/gaps?days=90` (1 to 400 days). MCP tool: `get_data_gaps`.
- Grafana: Hub data dashboard, panels "Completeness: successful runs per source per day (%)" and "Completeness: days healed by backfill", read from the view `grafana_source_run`.

## The five states
Every cell has a colour and a symbol, so the grid works without telling colours apart.

| State | Symbol | Meaning |
|---|---|---|
| complete | ✓ | At least 80 % of the expected runs succeeded. |
| partial | ◐ | Some runs succeeded, fewer than 80 %. The day can still be healed. |
| missing | ✕ | No run succeeded. The day can still be healed. |
| permanent | ■ | A partial or missing day for a source whose past cannot be fetched again. The gap is final. |
| unknown | ? | Before the first logged run, so there is no way to tell. |

## Cadence rules
- Expected runs per day come from the source's interval (`24 h / interval`). A day with daylight saving has 23 or 25 hours and the expectation scales with it.
- On the first logged day and on today only the part of the day that could already have run counts.
- Sources fed by hand (such as the check-in) are left out of the grid, because there are no runs to expect.
- Every run is stored in the run log (`source_run`: source, start, ok, record count, backfill flag, error text). The run log is kept for 400 days, which is the longest window the grid can show.

## Permanent gaps
Some sources only observe the present, so a missed run cannot be made up later: weather, fuel, network, server, commute, space weather, Todoist (a live snapshot) and the check-in (answers given at the time). A partial or missing day for these is shown as permanent. A source can declare itself replayable or not.

## Backfill window
A nightly gap healer looks at the days with no data (state `missing`) in the last `HOMESERVER_GAP_BACKFILL_DAYS` days (default 7, 0 turns it off, at most 60), today excluded. For each replayable source that can serve its history again it fetches the window those days span, stores the records in one transaction and logs one run per healed day flagged as backfill, which turns the day complete. A failed attempt is logged as a backfill run too and is not retried until the next night. Sources without a way to fetch history are never healed.

## Grafana privacy
The view `grafana_source_run` has source, start time, ok flag, record count and backfill flag only. The error text is not exposed, because it can quote responses or file paths.
