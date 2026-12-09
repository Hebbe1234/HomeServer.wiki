# Priorities mirror (stated versus lived)

> Derived feature (no source of its own) · reads Google Calendar history, completed Todoist tasks and your goals

Hours per life area for a calendar month, set next to the goals you stated. Numbers and plain sentences only: no score, no advice.

## Turning it on and off
- Set `HOMESERVER_PRIORITIES_FILE` to a YAML rulebook. Blank (the default) switches the whole feature off: `GET /priorities/mirror` answers 404, the MCP tool says it is not configured and the weekly review has no section.
- To drop the feature, blank the variable (and delete the file if you like). Nothing is stored for it, so there is nothing to clean up.

## Rulebook format
```yaml
areas:
  work:
    keywords: [standup, meeting]   # matched case-insensitively inside the event or task text
    todoist_labels: [job]          # matched case-insensitively against a task's labels
    goal_ids: [3]                  # goals this area serves (optional)
  health:
    keywords: [therapy]
    private: true                  # optional; the area never appears in any output
```
- Areas are tried in the order written; the first match wins, so put specific areas above broad ones.
- Anything that matches no area counts as "unmapped".

## Privacy switch
An area with `private: true` still takes part in the matching order (so its time is not misfiled under another area) but vanishes from every output: its hours, its name, its goal links and the unmapped remainder.

## Where it shows
- REST / MCP: `GET /priorities/mirror?month=YYYY-MM` and `get_revealed_priorities` (default: the previous month).
- Weekly review: `priorities_line`, a section "Stated versus lived" in the review whose Sunday is the first Sunday of a month (day 1-7); it mirrors the month that just ended. Other weeks, a switched-off feature or a month without stored events and completed tasks leave it out.

## How the hours are counted
Calendar events come from the stored `event_history` records, completed tasks from recorded completions plus completions derived from snapshot differences. Tasks without a duration are counted separately ("had no duration"), not guessed.
