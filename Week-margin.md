# Week margin

> Derived feature (no source of its own) · reads Google Calendar, Todoist, commute windows, the Task graveyard and recurring-event data

How much free waking time the coming week leaves, compared with a normal week of your own.

## What it measures
- Waking time is 08:00-22:00 every day (14 h).
- Timed calendar events block it. All-day events do not. A timed event without a usable end counts as 60 minutes. Overlaps are merged.
- Commute windows (`COMMUTE_WINDOWS`) block it on weekdays.
- Todoist tasks block it when they have a time (default 30 minutes) or a date plus a duration.
- Free time per day for the next 7 days, summed to a week total.

## Baseline and squeeze rule
- Baseline: the median free time of the trailing 8 weeks of stored calendar history (`gcal` kind `event_history`). Only weeks with at least one stored event count; with fewer than 4 such weeks there is no baseline and no verdict.
- The week is squeezed when the total is below 75% of the baseline. The constants (`SQUEEZE_RATIO`, `BASELINE_WEEKS`, `MIN_HISTORY_WEEKS`, the 08:00-22:00 window) live in `src/homeserver/week_margin.py`.
- When squeezed, the answer names up to 3 blockers (the biggest events and tasks), the most overloaded day, and up to 3 candidates that are cheapest to drop or move: graveyard tasks and recurring events you tend to skip.

## How to read it
- REST / MCP: `GET /week-margin` and `get_week_margin` (`days`, `total_minutes`, `baseline_minutes`, `squeezed`, `overloaded_day`, `blockers`, `candidates`).
- Web app, Day screen: a "Week ahead" card, shown only on Thursday and on Sunday from 18:00 (browser local time), and only when there is a verdict. One number per day, the week total against a normal week and, when squeezed, "Eating it" and "Could drop or move".
- Weekly review: `margin_line`, e.g. "Last week had 81 free hours (a normal week has 84)". It is computed from the stored calendar history of the finished week (past tasks are not stored, so only events and commute count); it is null when that week has no stored events, and the comparison is left out without enough earlier weeks.

## Notes
- No new data is stored and there is no Grafana panel; it is computed on request from existing data.
- Missing calendar, task, graveyard or rhythm data gives empty lists, never an error.
