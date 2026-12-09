# Guest mode

> Source `guest_mode` (records only) · REST `GET` and `POST /guest-mode` · status also in `/today` (`guest`)

While visitors are in the house the shared tablets hide private cards and show a calm guest face (clock, weather, tonight's plan). The hiding happens in the web app only; REST and MCP data are unchanged. The mode is global for all displays.

## What switches it on
- One tap on the discreet "Guests" chip (`POST /guest-mode` with `{"on": true}`). It expires at 04:00 local the next morning. Switching it off by hand also holds the calendar trigger back until then.
- A calendar event whose title contains a keyword, from one hour before it starts until it ends.

## Changing the keyword list
The keywords are the setting `HOMESERVER_GUEST_KEYWORDS`, comma separated, matched case-insensitively as a substring of the event title. Default: `gæster,fødselsdag,middag hos os`. Set it empty to turn the calendar trigger off. Edit the value in `.env` on the server and restart the app.

## Which cards are private
The one central list is `web/src/sensitivity.ts` (`SENSITIVITY`); this page mirrors it. A card id missing from the list is public. Private (hidden in guest mode):
- Gift ideas (`birthday`), budget (`budget`), runway (`runway`), the cooling-off drawer (`wish`)
- Sleep and health: `garmin`, `checkin`, `welfare`
- Summaries and task views: `brief`, `tripwires`, `graveyard`, `triage`, `rhythms`, `tomorrow-preview`
- `circle`, `reentry`, `night-shift`, `search`, `admin`, `sources`
- Any calendar event or task whose title contains `privat` (guest plan and lists leave it out)

Public (stay visible): weather, price, commute, film-night, arr-shelf, fresh-air, light, sun-patch, bridge-day, nature, novelty, unusual, fjord, edition, week-margin, sky, library, horizon, quest, health, source-notes.

To change it, edit `SENSITIVITY` in `web/src/sensitivity.ts` and this page together.

## What is stored
Each time guest mode is seen active, one record `guest_day` is written per local day and reason (`manual` or `calendar`), keyed `YYYY-MM-DD:reason`, payload `day` and `reason`. Never event titles. The manual switch itself is a single record of kind `manual`.

## Grafana
Hub data dashboard, panel "Guest mode: days per month by reason", from `grafana_records` source `guest_mode`, kind `guest_day`.

## Related
[[Sources]] · [[Grafana-and-observability]]

_Code: `src/homeserver/guest_mode.py`, `src/homeserver/api/guest_mode.py`, `web/src/sensitivity.ts`_
