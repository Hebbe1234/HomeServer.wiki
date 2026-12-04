# Nature radar (GBIF birds)

> Source `nature` · on by default

Birds logged near home, counted per species and ISO week, from the open GBIF occurrence API.

## Where the data comes from
GBIF (`https://api.gbif.org/v1/occurrence/search`), no key. Birds only (classKey 212), human observations inside a bounding box of `HOMESERVER_NATURE_RADIUS_KM` (default 10) around the home coordinates, a 14-day window starting on a Monday so every touched week is complete. A failed fetch raises and the stored records stay.

## GBIF terms and lag
GBIF data is open, licensed per dataset (CC0, CC BY or CC BY-NC). The occurrence search is free for polite use; the hub calls it once a day and stores only counts and the nearest distance, never observer names. Records reach GBIF with a lag of about 10 days (on Dec 1 the newest observation was from Nov 21), so any line built from it says "last two weeks", never "today", and the newest week is always incomplete.

## Turning it on
Settings (prefix `HOMESERVER_`): `NATURE_ENABLED` (default `true`), `NATURE_RADIUS_KM` (default `10`, max 50), `NATURE_INTERVAL_MINUTES` (default `1440`, minimum 1440) and `NATURE_MAX_AGE_MINUTES` (default `2880`).

## Schedule
once a day, stale after 48 h.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `species_week` | `<species>-<ISO week>` | `species`, `week`, `count`, `nearest_km` |
| `species_week_baseline` | species, year and week | `species`, `year`, `week`, `count` (same ISO weeks of the previous 3 years, one-off backfill) |

## How to read it
- Source status: `GET /sources`, MCP `source_status`
- Grafana: panels "Nature radar: sightings and species per week" and "Nature radar: last run" on the Hub data dashboard
- Repo docs: `docs/nature.md`

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/nature/`_
