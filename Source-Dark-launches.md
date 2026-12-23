# Dark launches (built, not running)

> Source `dark_launches` · computed at start-up · no key needed · on by default

Features the hub registers only when some settings exist. When a setting is missing the feature is "dark": built and merged, but not running. This page explains the list that says which ones those are.

## What the list means
- One entry per optional source or feature in the registry `src/homeserver/dark_launches.py` (`ENTRIES`). Each names the setting names it needs (names only, never values), a one-line owner step and, when set by hand, the number of the matching `needs-human` issue.
- Dark means: the entry is not registered because a required setting is missing (or an alternative such as a token file is absent).
- `regressed` means the entry was on in an earlier snapshot and is dark now, for example after a settings change.

## Parking on purpose
`DARK_LAUNCH_PARKED` (env `HOMESERVER_DARK_LAUNCH_PARKED`) is a comma separated list of entry names the owner has chosen to leave off. Parked entries leave the list and only show as a count ("1 parked on purpose").

## How age is counted
`dark_days` is the number of days since the first stored snapshot of the current dark streak, as of the hub's own records, not the git or PR merge date. An entry that was on and went dark restarts at 0 and is flagged `regressed`. One snapshot per entry and local day is written at start-up; re-running on the same day overwrites it.

## What is stored
Source `dark_launches`, kind `snapshot`, external id `<name>|<local date>`. Payload: `registered`, `missing` (setting names), `parked`, `owner_step`, `issue`, `first_dark`, `dark_days`, `regressed`.

## How to read it
- REST / MCP: `GET /dark-launches` and `get_dark_launches` (entries with `missing`, `dark_days`, `regressed`, `owner_step`, `issue`; `parked` count; one-line `total`). No snapshot yet gives an empty list and a message.
- Web app: the "Built, not running" section on the Housekeeping page, hidden when nothing is dark.
- Weekly review: `dark_launch_line`, only when the set of dark entries changed since the week before (newly dark, no longer dark).
- Grafana: Hub data dashboard, the table "Dark launches: optional features and what they lack" and the panels "Dark launches: entries dark over time" and "Dark launches: longest dark in days" (view `grafana_dark_launch`: name, time, dark flag, days dark, regressed, parked; never setting names).
