# Reliability: the quiet failure sentinel

Some failures do not show up as a failed run. An unofficial API renames a field, the run still succeeds, and the daily brief and weekly review quietly compute from nothing. The quiet failure sentinel watches how often selected fields actually have a value and warns when one goes silent. (The run log and the completeness grid cover "did it run", see [[Data completeness|Data-completeness]].)

## How it works
1. Each night the `field_fill` job counts, for every watched field, how many of yesterday's records had it filled (a value that is present and not null, empty text or an empty list; zero is a real value). One row per source, field and day goes into the table `field_fill` (`filled`, `total`).
2. A field is `degraded` when its fill rate has been below half its own baseline (the mean of the 28 days before the bad run, needing at least 14 days of history) for 3 days in a row, or 2 days for money data (YNAB). Fields that are naturally rarely filled (baseline under 10 %) never alert.
3. Degraded fields show up as lines such as "garmin: avg_hr empty for 3 days, was 97% filled" on the sources status surface, the MCP tools, the Night shift report and the Admin page (at most 20 lines).

## Watched fields
Garmin `avg_hr`, library loan author and due date, YNAB category balance and left to spend, electricity `dkk_per_kwh` and fuel `dkk_per_liter`. The list lives in `src/homeserver/field_extractors.py`; adding a field takes a few lines.

## Hub data dashboard
The panel **Reliability: fill rate per source field** shows the fill rate (0 to 1) per `source.field` and day over the last 30 days, read from the view `grafana_field_fill` (source, field, day, filled, total; counts only, never record content). A line that falls away while the source keeps running is the silent failure the sentinel warns about.

See also [[Grafana and observability|Grafana-and-observability]].
