# Facts ledger

One registry of the personal assumptions the hub runs on: home coordinates, timezone, work days and hours, commute route and windows, bin schedule, sleep window and similar. Each fact lists where it lives (an env setting, a database table or a code constant), which features depend on it and how often it should be re-checked.

- **Admin page, "What the hub believes":** every fact with where it lives, when it was last confirmed and its dependents. Due facts come first.
- **Day screen, "Still true?":** one card at most, showing the most overdue fact. **Yes** resets its review clock and the card goes away; **No** opens the Admin page. A private card: guest mode hides it.
- **API:** `GET /facts`, `POST /facts/{key}/confirm`; MCP tool `get_facts`.
- **Storage:** table `fact_confirmation` (key, confirmed_at). The fact text itself lives in code (`homeserver/facts.py`); a test fails when a personal setting is missing from the registry.
- **Grafana (Hub data):** panel "Facts ledger: days since last confirmed" from the view `grafana_fact_confirmation` (registry key and time only).
