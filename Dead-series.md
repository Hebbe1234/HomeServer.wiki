# Dead series

> Computed, not a source · weekly job · reads the `series_instance` records of the [[Google Calendar|Source-Google-Calendar]]

Recurring calendar series that are dying quietly: most of the last few occurrences were cancelled and the last one that was held is weeks ago. At most two candidates are shown at a time, with an evidence line such as "Thursday Gym: 3 of the last 5 cancelled, last held 3 weeks ago".

## Where it shows
- Weekly review: the `dead_series` field (MCP tool `get_weekly_review`), written as the section "Series going quiet".
- Web Admin page: the section *Series going quiet* with the buttons Keep, Fortnightly and End. The section is hidden when there is no candidate. After an answer the card disappears.
- `GET /dead-series` and `POST /dead-series/{id}/answer`.

## Answers
- **Keep:** the series is left alone and not suggested again for a quarter.
- **Fortnightly** and **End:** a Todoist task is filed ("Make series fortnightly: ..." or "End series: ..."). The calendar itself is never written.
- Answering the same way twice does nothing the second time.

## Grafana
"Hub data" panel *Dead series: answers* (how many series were kept, made fortnightly or ended, and when last), reading the view `grafana_series_answer`. The read-only role sees only the answer and when it was given, never the series id or title.

## Turning it off
No setting; without calendar series records there are no candidates. To erase the answers, delete the rows of the table `series_answer`.
