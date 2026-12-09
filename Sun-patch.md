# Sun patch

In a Danish December the sun stands low and reaches a room for an hour or two. The hub combines where the sun is with the hourly direct sunlight forecast and tells you when it lands in one of your windows, and stays silent on grey days.

## Settings

- `HOMESERVER_SUN_WINDOWS`: your windows as `name:azimuth_from-azimuth_to@min_height_deg`, comma separated, for example `kitchen:200-250@6,balcony:230-290@4`. The azimuth is a compass range (0 = north, clockwise; a range may wrap through north), the height is the lowest sun elevation in degrees that clears the neighbouring buildings. Blank turns the feature off; a malformed value stops startup.
- The location is the home coordinates and timezone already used for the weather source. No new data source: the sun position is computed, the hourly sunlight comes from the weather fetch.

## Data

- The weather source stores `sun_hours` in each `weather` / `current` record: hour (UTC), direct normal irradiance (`dni`, W/m2), direct radiation and sunshine seconds, for about the next two days.
- A window counts at a moment when the sun is inside its azimuth range, above its clearing height and the hour's direct normal irradiance is above 120 W/m2 (the WMO sunshine threshold). Patches are computed per minute; a patch is "free" when at least 15 minutes of it lie in a free calendar gap.

## Where it shows

- REST: `GET /sun-patch` (status `off`, `unknown`, `none` or `ok`, patches per window, and `text`).
- MCP tool: `get_sun_patch`.
- The Day screen note and the daily brief line, only for a free patch of 20 minutes or more that is not over: "Sun in the kitchen 11:20-14:05, clear sky. Your calendar is free 12:00-13:00: coffee in the sun?"
- Grafana, Hub data dashboard: "Sun patch: sunny forecast minutes per day". It counts the hours with direct normal irradiance above 120 W/m2 per day from the newest stored forecast for each hour, so it is the upper bound: a window only gets sun while the sun is also inside its compass range and above its clearing height. No new view was needed; the `weather` source is already in the `grafana_records` whitelist. See [[Grafana and observability|Grafana-and-observability]].
