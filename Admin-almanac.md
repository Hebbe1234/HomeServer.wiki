# Admin almanac

A curated list of recurring Danish administrative dates (tax adjustment deadlines, bin days and similar) in `data/almanac.yaml`. Each entry has an id, title, source URL, a rule for its date (fixed day or nth weekday of a month, with per-year overrides), an `approx` flag and `verified_on`: the day it was last checked against its URL.

- **API and MCP:** `GET /almanac`, MCP tool `get_almanac`; entries can be dismissed or snoozed per year.
- **Yearly verification job (daily 05:45, `almanac_verification`):** every entry whose `verified_on` is more than 12 months old gets one Todoist inbox task "Verify almanac entry: <title>" with the URL and last verification day. The job is idempotent: it remembers the `verified_on` a task was made for, so a second run makes no duplicate. After you re-check an entry, bump `verified_on` in the file; a year later the cycle starts again. A failed Todoist call records nothing and is retried on the next run. Without a Todoist token the job only records status.
- **Storage:** table `almanac_status` (entry key, next date, verified_on, task id, the verified_on the task was made for), refreshed by the job. Entry text lives in the YAML.
- **Grafana (Hub data):** panel "Admin almanac: days until next date and verification age" from the view `grafana_almanac_entry` (entry key, dates and a task-open flag only; no titles, URLs or task ids).
- **Caveat:** the first seeded entries were not checked against their source URLs; `verified_on: 2026-12-11` is not a real verification.
