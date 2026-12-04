# Errata: the hub grades its own claims

Notes the hub makes that can be checked later are logged as claims and graded the next day against what happened. The result is a hit rate per kind of claim, a weekly "claims wrong this week" line, and a weak weight in the note ranking (a note that is often wrong gets quieter).

## What is graded
| Kind | The claim | Counts as a hit when |
|---|---|---|
| `commute_verdict` | typical drive time in minutes | actual is within 5 minutes or 20 % of the claim, whichever is larger |
| `sky_tonight` | cloud cover for tonight | actual is within 25 percentage points |
| `cheapest_hours` | the cheapest electricity window of the day | the window's realised average price is at most the day's average |

A claim whose observation is missing or too thin is left ungradable and never counts as a hit or a miss.

## Where it is stored
Table `claim` (kind, made_at, subject_date, value, grader_key, graded_at, outcome, detail). There is one claim per kind, subject date and grader. The nightly `errata_grading` job grades claims whose day has passed.

## How to read it
- `GET /errata`: hit rate per kind over 28 days (`enough_data` once at least 10 claims are graded), the wrong claims of the last 7 days and the weekly review line.
- MCP tool `get_errata`.
- The weekly review shows one line such as "3 claims wrong this week".

## Hub data dashboard
Two panels read the Postgres view `grafana_claim`, which exposes only kind, subject date, made and graded times, outcome and detail (never the claim value or grader key):
- **Errata: hit rate per claim kind per week**: share of graded claims that came true, one line per kind.
- **Errata: latest misses**: the 20 most recent wrong claims with what was claimed versus what happened.

See also [[Grafana and observability|Grafana-and-observability]].
