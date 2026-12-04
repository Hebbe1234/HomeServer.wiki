# Rut detector: how new was your month

A novelty index that says whether the last 30 days were new compared with the 90 before. It is a measure, not a suggestion engine: it decides whether to nag at all.

## What counts as new
Per domain, a key is "new" when its normalised form (case, accents and punctuation ignored, Danish letters kept) did not appear in the 90 days before the 30-day window. The index of a domain is new keys divided by distinct keys in the window (0 to 1).

| Domain | Source | Key |
|---|---|---|
| `calendar` | Google Calendar event history | event title |
| `films` | Letterboxd | title and year |
| `books` | StoryGraph | author |
| `activities` | Garmin | activity name |

A domain with nothing in the window, or no earlier history to compare with, is skipped.

## Where it is stored
Table `novelty_snapshot` (`week_start`, `domain`, `index`, `new`, `distinct`). The nightly `novelty` job upserts the current week's row for every scorable domain.

## How to read it
- `GET /novelty` and the MCP tool `get_novelty`: the latest index per domain, the stalest area and the low-novelty streak.
- One line in the weekly review.
- The Day screen shows a note only after 3 consecutive weeks with an overall index below 0.15.

## Hub data dashboard
Panel **Rut detector: novelty index per domain** plots the weekly index per domain, read from the view `grafana_novelty_snapshot` (week, domain, index, new and distinct counts, never the titles behind them).

See also [[Grafana and observability|Grafana-and-observability]].
