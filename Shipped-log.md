# Shipped log

> Derived from sources `github` (kind `merged_pr`) and `shipped` (kind `shipped_week`) · no extra setup · Sunday job at 08:00 local

A few plain sentences about what shipped this week, built from the merged PRs.

## Skip rules
A merged PR is left out when any of these holds:
- its title prefix (before the first colon, bracket or space) is `chore`, `test`, `tests`, `ci`, `deps`, `docs`, `refactor` or `bump`;
- it has the label `chore`;
- its author contains `dependabot`.

Only PRs merged in the last 7 days count. The rest are grouped by title prefix; each group becomes one sentence from the newest PR's cleaned title, plus "(+N more)". At most 8 sentences, newest group first.

## Area map
The title prefix picks the page the sentence links to: day screen / day `#/`, edition `#/edition`, away `#/away`, admin `#/admin`, access / exposure ledger `#/access`, backlog `#/backlog`, triage `#/triage`, inbox `#/inbox`, and ark, circle, meter, weather, electricity, fuel under `#/s/<name>`. Unknown prefixes give a sentence without a link.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `merged_pr` (source `github`) | PR number | `number`, `title`, `merged_at`, `author`, `labels` |
| `shipped_week` (source `shipped`) | ISO week, e.g. `2026-W49` | `week`, `generated_at`, `items` (`area`, `sentence`, `link`) |

Re-running in the same week overwrites the record; an empty week stores an empty list.

## Grafana
Hub data panels "Shipped log: PRs merged per week" and "Shipped log: sentences shown per week" read the view `grafana_shipped` (kind, time, count; no titles, sentences or links). The general view `grafana_records` strips `title` from `merged_pr` records.

## Related
[[Source-GitHub]] · [[Sources]]

_Code: `src/homeserver/shipped.py`, `src/homeserver/shipped_job.py`; docs: `docs/shipped-log.md`_
