# Ship clock (when everything approved will be built)

> Table `ship_sample` (not the `records` table) · on when `HOMESERVER_GITHUB_TOKEN` is set

A forecast of when everything the owner has approved will actually be built, from the agents' own recent throughput. Part of idea #1051.

## Where the data comes from
The GitHub API for the repo in `HOMESERVER_GITHUB_REPO` (closed issues, merged pull requests, open issues, `auto-breakdown` ideas with their child lists). Only counts and timestamps are kept: no issue titles, bodies or numbers.

## Turning it on
Needs `HOMESERVER_GITHUB_TOKEN`. The collector runs once a day at 04:00 local time; running it again the same day overwrites that day's row. A failed run is logged in `ship_run` and the old samples stay.

## What is stored
One row per UTC day in `ship_sample`: `closed_agent` and `closed_human` (issues closed that day, split by the `needs-human` label), `median_merge_hours` (issue created to PR merged) and `median_start_hours` (issue created to PR opened) over the trailing 30 days, `queue_length` (open agent-workable issues), `stalled_human` (open `needs-human` issues), `avg_children` (average children per approved idea) and `sampled_at`. Ideas, epics and issues closed as not planned are left out.

## The projection
Little's law: waiting time is queue length divided by throughput.
- Throughput is the average `closed_agent` per day over the trailing 14 days of samples.
- Queue is the latest `queue_length`, plus approved ideas without children yet at `avg_children` each (not wired up yet: the stored sample does not count them, so that part is zero for now).
- The answer is a band, not one date: from 0.8 times to 1.0 times the projected days, shown as weekdays ("Fri to Sun"), or "today" when under a day.
- Amber when the projected finish is more than 7 days away.
- Fewer than 7 days of samples: `not_enough_data` ("Not enough data").
- Empty queue: a hint to approve an idea. Queue with no throughput: `no_throughput`.
- `needs-human` issues are counted separately and mentioned as "waiting on you".

## Where to read it
- `GET /ship-clock` and MCP `get_ship_clock`: `status` (`ok`, `not_enough_data`, `empty`, `no_throughput`), `message`, `hint`, `throughput_per_day`, `queue`, `stalled_human`, `days_low`, `days_high`, `finish_from`, `finish_to`, `amber`.
- Admin page: a "Ship clock" section, hidden until there is enough data, amber when over a week out.
- Weekly review: `ship_line` (the same message), null until there is enough data.
- Hub data dashboard: "Ship clock: closed per day and queue length" and "Ship clock: hours from issue to merge", read through the `grafana_ship_sample` view (counts only).
