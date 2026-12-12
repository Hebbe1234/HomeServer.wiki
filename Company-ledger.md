# Company ledger

> Computed, not a source · job `company` runs daily at 23:50 local time · needs the [[Home network (router)|Source-Network]] presence history

How often you had company at home: evenings with a visitor and shared meals, per week, compared with your own recent median. Numbers only; Claude writes any narrative from them.

## What is counted
- **Visit:** an unknown device (not marked known) that stays online 90+ minutes in the evening window (17:00-23:00) while one of your own devices is home. One visit per guest device and day.
- **Shared meal:** a calendar event with other attendees in a meal window (11:30-13:30 or 17:30-21:00), or an event with a meal word (middag, frokost, aftensmad, cafe, restaurant).
- **Evening with company:** an evening with a visit or a shared meal. A meal that overlaps a visit the same evening is counted once.

The job recomputes the last 8 weeks every night, so a second run changes nothing.

## Where it shows
- `GET /company` and the MCP tool `get_company`.
- Grafana "Hub data" panel *Company: evenings and shared meals per week* (bars per week plus a dashed line for the median of the eight weeks before), reading the view `grafana_company_week`.

## Privacy
- Guest devices are stored only as salted HMAC hashes, never raw MAC addresses.
- Visit-level rows (`company_day`) are pruned after 90 days. The weekly rollup (`company_week`) keeps counts and hours only.
- Grafana's read-only role sees only `week_start`, `evenings_with_company` and `shared_meals`: no hashes, no visit hours, no guest device counts.
- Caveat: phones with randomised (private) MAC addresses look like a new guest each time, so repeat visitors may be counted as separate devices. Evenings and meals are unaffected, because they are counted per day.

## Turning it off
There is no setting for it yet. Without network presence history the job writes nothing, so disabling the router source ([[Home network (router)|Source-Network]]) stops it. To erase what is stored, delete the rows of the tables `company_day` and `company_week`.
