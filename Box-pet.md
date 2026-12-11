# Box pet

> Not a collector: the pet is computed from existing health data · part of epic [#1122](https://github.com/Hebbe1234/HomeServer/issues/1122)

A small creature that shows how the home server is doing. It never dies; the worst state is "unwell". The mood always comes with a one-line truth.

## Meters and thresholds
Constants live in `src/homeserver/box_pet.py`.

| Meter | Low when | Mood when low |
|---|---|---|
| fed | newest backup older than 26 h, or no backup found | hungry |
| rested | load per core above 1.0, or under 15 % memory available | sleepy |
| clean | any failed systemd unit (when the metrics report it), or a disk at 70 % or more | dirty |
| well | server metrics stale, or any stale source | unwell |

A meter whose input is missing is "unknown" and never counts as low. With no `server` metrics at all the mood is `unknown`.

## Mood and cause
Mood = the worst low meter, in the order unwell, hungry, dirty, sleepy; all ok gives `happy` with no cause. The cause is `<mood>: <reason>`, for example `hungry: backup 3 days old`. When more than one meter is low the line names the others too: `unwell: stale source: todoist; also hungry (backup 3 days old)`.

## Streak and accessories
A job at 23:55 local time stores the day's final mood in `box_pet_day` (one row per day, idempotent). A healthy day is a `happy` one; an `unknown` day or a day without a row is not healthy. The streak is the run of healthy days ending today (if stored) or yesterday; a sick day resets it but the longest streak is kept.

| Streak | Accessory |
|---|---|
| 3 days | scarf |
| 7 days | hat |
| 14 days | glasses |
| 30 days | crown |

## How to read it
- REST: `GET /pet` returns `mood`, `cause`, `meters`, `as_of`, `streak`, `longest_streak`, `accessories`.
- MCP tool: `get_box_pet` ("how is the box?"), same payload.
- Day screen: a compact pet in the sidebar on tablets and laptops (hidden on phones in portrait); the Admin (hub) page shows a larger card with the meters and the streak.
- Grafana, Hub data dashboard: "Box pet: mood per day" and "Box pet: streak length", over the view `grafana_box_pet_day` (day, mood, healthy only; never the cause).

## Settings
None of its own. It uses the existing server-health settings (`HOMESERVER_BACKUP_DIR` for the backup check, the source `max_age_minutes` values for stale sources). Failed systemd units only count if the `server` metrics carry a `failed_units` field; the collector does not report one yet, so that part of the clean meter is unknown today and only the disk check applies.

## Related
[[Sources]] · [[Source-Server-health]] · [[Source-Runway]] · [[Grafana-and-observability]]

_Code: `src/homeserver/box_pet.py`, `src/homeserver/box_pet_job.py`, `src/homeserver/api/pet.py`, `web/src/components/BoxPet.tsx`_
