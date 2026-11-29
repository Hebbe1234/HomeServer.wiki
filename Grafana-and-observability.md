# Grafana and observability

Grafana runs as an optional compose overlay (`compose.observability.yaml`, enabled via `COMPOSE_FILE`). It is fully provisioned from `grafana/provisioning/` and `grafana/dashboards/`.

## Dashboards
- **Agent runs** (`agent-runs.json`): timeline of the cron agents (exit code 0 ok, 1 failure, 124 timeout).
- **Hub data** (`hub-data.json`, uid `hub-data`): panels per source plus the last success, attempt and error per source.

## Read-only database access
Grafana reads through a separate Postgres role `grafana_ro`. It can only read the view `grafana_records` and the table `source_status`, never the raw `records` table. The view only exposes the sources listed in `deploy/grafana-view.sql`: `weather`, `todoist`, `electricity`, `server`, `fuel`, `library`, `github`, `garmin`, `instapaper`, `ynab`, `whats_on`, `checkin` (without its note text), `commute`, `claude_usage`, `storygraph` (books, no review text) and `letterboxd` (films, no review text) and `runway` (days left per expirable).

`deploy/deploy.sh` re-applies that file after every healthy deploy, so new sources show up without manual steps.

Full details: `docs/observability.md` in the repo.
