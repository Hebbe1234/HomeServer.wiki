# Backlog map (search the backlog before proposing something new)

> Table `backlog_index` · needs the GitHub admin token (same as the GitHub source) · nightly sync at 03:45 local

A searchable index of every GitHub issue (idea, epic, task), open or closed, so an agent or the owner can check whether an idea already exists or was rejected before proposing it again.

## How it is built
- A nightly job (`backlog_map`, 03:45 local) reads the issues changed since the newest stored `updated_at` and upserts one row per issue. Reruns are idempotent; a GitHub error leaves the table untouched.
- Kind: label `epic` (or an "Epic:" title) is an epic, label `idea` an idea, everything else a task.
- Fate: open stays `open`; closed as "not planned" is `rejected`; any other close is `built`.
- Gist: the first body line that is not a heading or a "Part of #N" line, cut at 200 characters. "Part of #N" gives the parent epic.
- Search vector: Danish full text over title and gist, unaccented (`tsv`, GIN index).

## Threshold and soft warning
- Query terms are OR-ed, so a reworded duplicate still matches on shared words. Similarity is `ts_rank_cd / (ts_rank_cd + 1)` (0-1).
- Hits under similarity 0.05 are dropped, so an unrelated query returns nothing. One matching term in a short title lands near 0.1, two or more well above 0.2.
- A rejected hit carries a soft `warning`: "Rejected before (rejected <date>): check #N for why before proposing it again." It is advice, nothing is blocked.

## How agents use it
- MCP: `search_backlog(q, limit=5)` (read-only; `limit` 1-50). Returns `hits` with `number`, `title`, `kind`, `fate`, `gist`, `similarity` and `warning`.
- REST (admin scope): `GET /admin/backlog/search?q=...&limit=5`, same payload.
- Idea and breakdown agents search before proposing; on a rejected or near-duplicate hit they read that issue first.

## Grafana, Hub data dashboard
Views `grafana_backlog_index` (kind, fate, closed and updated times; no number, title or gist) and `grafana_backlog_search` (time and ok flag of `search_backlog` MCP calls; no token, arguments or timings). Panels:
- "Backlog map: index size by kind and fate"
- "Backlog map: rejected share" (rejected of closed ideas)
- "Backlog map: last sync" (newest issue update seen and rows indexed)
- "Backlog map: searches per day" (MCP calls only; the admin endpoint is not logged)

## Related
[[Sources]] · [[Source-GitHub]] · [[Grafana-and-observability]]

_Code: `src/homeserver/backlog.py`, `src/homeserver/backlog_job.py`, `src/homeserver/api/backlog.py`_
