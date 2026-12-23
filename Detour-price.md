# Detour price

> Source `detour` (kind `detour`) · needs the TomTom key already used for the commute · no extra setup

Which Todoist errands cost almost nothing on the drive home today.

## How it works
- A place table (from YNAB payees plus one OpenStreetMap lookup per new name) gives each errand a coordinate. Errands are Todoist tasks with the errand label that name a known place.
- On work days from 15:00 an afternoon job asks TomTom for the drive home with that place as a waypoint and stores one record per place per day (extra seconds and metres).
- At read time, places whose extra time is at or under `DETOUR_THRESHOLD_MINUTES` (default 6) are shown; places within ~150 m of each other count as one stop.

## Where it shows
- Day screen, "Today & home": `Netto: +3 min on today's drive home, 4 errands in one stop`. Hidden when there is nothing; hidden in guest mode (it names errands).
- Daily brief: `Detour: Netto +3 min on the drive home, 4 errands in one stop.`
- `GET /detour`, and `detours` on the MCP tool `get_commute`.

## Grafana (Hub data)
"Detour: places priced per day" and "Detour: median extra minutes". Counts and minutes only, no place names.

## Turning it off
The source only runs when the TomTom key and the commute home and work addresses are set; remove one of them to switch it off. The threshold is `DETOUR_THRESHOLD_MINUTES`.
