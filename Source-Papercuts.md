# Papercuts (one-tap annoyances, clustered weekly)

> Tables `papercut` and `papercut_cluster` (not the `records` table) · clustering job on when `HOMESERVER_GITHUB_TOKEN` is set

The papercut button on every screen stores a one-line "this annoyed me" note with the screen, card, device kind, build and the last few UI events. A weekly job clusters them and files an issue when the same annoyance keeps coming back. Part of idea #1049.

## Clustering
- A cluster is keyed by `screen/card`; with only a screen, by the screen; with neither, by the first meaningful keyword of the note (`kw:clock`); otherwise `unknown`.
- Weeks are ISO weeks in `HOMESERVER_TIMEZONE`, so the year wraps correctly (week 53 into week 1).
- Only papercuts from the last 60 days count, so one-offs age out. Dismissing a papercut in Admin does not take it out of the count.

## The third-week rule
A cluster with papercuts in three distinct ISO weeks is filed as one GitHub issue with the label `papercut` (never `auto-breakdown`, so a human decides). The body lists the captured contexts: date, screen/card, device, build, note and the cards touched just before. The cluster key is stored in `papercut_cluster` right after the issue is created, so re-running never files it twice. Two weeks is not enough; many papercuts in one week count once.

## Turning it on
Needs `HOMESERVER_GITHUB_TOKEN`. The job runs on Mondays at 05:15 local time. A GitHub failure files nothing and the next Monday retries.

## Where to read it
- Weekly review: `papercut_line`, for example "3 papercuts, 1 recurring" (recurring: a cluster with a papercut that week and in another week); null when none were logged that week.
- Hub data dashboard: "Papercuts: logged per week by card" and "Papercuts: clusters filed as issues", read through the views `grafana_papercut` (when, screen, card, device, dismissed; never the note, the events or the build) and `grafana_papercut_cluster` (filing time only).
