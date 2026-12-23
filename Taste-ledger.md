# Taste ledger: what the hub has learned about your taste

The hub keeps a small ledger of how you treated the ideas the agents proposed (issues labelled `idea`), so the ideas and breakdown agents can stop suggesting things you keep turning down. It is a record, not a recommender.

## What is stored
Table `taste_decision`, one row per idea issue:

| Column | Meaning |
|---|---|
| `outcome` | `approved`, `rejected`, `parked` or `waiting` |
| `themes` | theme tags from a fixed keyword list (money, weather, media, ...), `other` when none match |
| `created_at`, `decided_at`, `days_waited` | when the idea arrived, when you decided and how long it waited |
| `title` | the issue title |
| `owner_quote` | your latest own comment on the issue, trimmed to 200 characters |
| `struck` | true when you struck the row out |

Only your own words are quoted, never an agent's or anybody else's. A theme with fewer than 3 ideas is marked "too few" and its approval rate is shown muted: approved divided by approved plus rejected.

## How to strike a row
Open the Admin page. The section "What I have learned about your taste" shows per-theme bars and the recent decisions with your quote. Press **Strike out** on a decision to leave it out of the stats (and out of what the agents read); press **Restore** to bring it back. Striking is logged in the audit trail and can be repeated safely.

## Where it shows up
- `GET /taste` (stats and recent decisions; `?include_struck=true` also lists struck rows) and `GET /taste.md` (short markdown for the agents), plus the MCP tool `get_taste`.
- The Admin page section above.

## Hub data dashboard
Panels **Taste ledger: idea outcomes per week** and **Taste ledger: approval rate per theme** read the view `grafana_taste_decision`: outcome, themes, created and decided dates only. It has no title, quote or issue number, and struck rows are left out.

See also [[Grafana and observability|Grafana-and-observability]].

## Used column
Approved idea rows carry `used: keep|unused|too_early|-` from the [[Idea autopsy|Source-Idea-autopsy]] verdicts (in `GET /taste` as `used`, in `GET /taste.md` as `[used: ...]`).
