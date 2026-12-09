# Slow drive

> Derived from source `commute` (kind `slow_drive`) · no extra setup · needs What's on events and hourly weather for causes

Explains why a commute drive was slower than usual.

## What is a slow drive
A commute sample whose verdict is `slower` or `much_slower` against the median of the same direction, weekday and 30-minute slot (holiday samples excluded). `learning`, `normal` and `lighter` never count. Minutes lost = sample minus that median.

## Causes (first match wins)
1. **Event**: a What's on event at Gigantium, AKKC, Nordkraft or Skraaen starting 15 to 90 minutes after the sample, or ended up to 45 minutes before it (no end time: 2 h 30 min assumed).
2. **Weather**: snow, or 0 C or below with precipitation ("snow or ice"), or 1 mm/h or more of rain.
3. **Day kind**: holiday or bridge day.
4. **No known cause**: nothing matched; shown quietly and never guessed.

Missing weather or events only mean the cause falls back to the next rule.

## Schedule
A nightly job recomputes the last 30 days; re-runs overwrite rows (id = direction + sample time) and drop rows that are no longer slow.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `slow_drive` | direction + sample time | `direction`, `minutes_lost`, `cause_kind` (`event`, `weather`, `day_kind`, `none`), `cause_label`, `venue` |

## Grafana
Hub data panels "Slow drives: per week by cause kind" and "Slow drives: minutes lost by venue" read the view `grafana_slow_drive` (time, direction, minutes lost, cause kind, venue; no cause label).

## Related
[[Source-Commute]] · [[Sources]]

_Code: `src/homeserver/slow_drives.py`, `src/homeserver/slow_drives_job.py`; docs: `docs/slow-drive.md`_
