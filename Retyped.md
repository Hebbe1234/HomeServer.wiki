# Retyped

> Derived from source `claude_usage` transcripts · off by default · `HOMESERVER_RETYPED_ENABLED=true` to switch on

Finds the same instruction you keep typing to the coding agents, so it can become a permanent memory line, command or issue.

## What is read
- Only your own typed prompts, locally: the user messages in the private transcript copy the Claude usage source already keeps (`HOMESERVER_CLAUDE_USAGE_DIR`).
- Skipped: tool results, system reminders, slash-command wrappers, sidechains and pasted blocks (over 600 characters or with fenced code).
- Nothing leaves the box and nothing goes to a model; clustering is token similarity only.

## What is kept
Table `retyped_pattern`: fingerprint, count, first and last seen, status (`new`, `accepted`, `dismissed`), an editable draft line and at most two quotes of 120 characters. No other prompt text. A pattern needs 3+ occurrences in 3 different ISO weeks within 28 days.

## Schedule
A weekly job (Sunday night). With the flag off, or no transcript directory, it reads nothing.

## How to switch it off
Set `HOMESERVER_RETYPED_ENABLED=false` (the default) and restart the hub. To forget stored patterns: `DELETE FROM retyped_pattern;`.

## Grafana
Hub data panels "Retyped: patterns by status" and "Retyped: new patterns over time" read the view `grafana_retyped_pattern`: status, count, first and last seen only, no fingerprint, quotes or drafts.

## Related
[[Source-Claude-usage]] · [[Sources]]

_Code: `src/homeserver/retyped.py`, `src/homeserver/retyped_job.py`; docs: `docs/retyped.md`_
