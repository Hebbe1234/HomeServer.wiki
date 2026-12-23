# Idea autopsy

Thirty days after an approved epic ships, the hub checks whether its card or MCP tool is actually used and stores a verdict: `keep`, `unused` or `too_early` (not enough days of data yet).

- **Source id:** `autopsy`, record kind `verdict`, one record per epic number (overwritten by the nightly job `idea_autopsy`).
- **Input:** `docs/feature-keys.yaml` (epic, title, closed date, the card names and MCP tools it added) and the usage counts the hub already keeps (`ui_event_daily`, `mcp_call_daily`). Only counts and names, no text from issues or PRs.
- **Verdict rule:** a card needs 20 views and 3 actions in 30 days, a tool 3 calls; one key earning its place keeps the epic.
- **REST:** `GET /autopsy` (admin token).
- **Admin page:** section **Idea autopsy**, lists epics with unused first and a one-line reason. It only suggests; there is no retire button. Never shown on the kitchen tablets.
- **Taste ledger:** every approved idea row in `GET /taste` (field `used`) and `GET /taste.md` (`[used: keep|unused|too_early|-]`) carries the verdict; `-` when there is none. Other outcomes carry no `used` marker.
- **Hub data dashboard:** panel **Idea autopsy: verdicts per epic** reads the whitelisted `grafana_records` source `autopsy` (title and keys are stripped from the payload).
- **Turn off:** remove entries from `docs/feature-keys.yaml`.

See also [[Taste ledger|Taste-ledger]].
