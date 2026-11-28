# Google Calendar

> Source `gcal` · needs OAuth consent

Upcoming events (next 14 days) from the primary calendar.

## Where the data comes from
Google Calendar API v3 (`.../calendar/v3/calendars/primary/events`), OAuth refresh token stored by the hub.

## Turning it on
- `HOMESERVER_GOOGLE_CLIENT_ID`, `HOMESERVER_GOOGLE_CLIENT_SECRET`, `HOMESERVER_GOOGLE_REDIRECT_URI`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 15 min, stale after 45 min.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `event_snapshot` | fetch time | `events`: the upcoming events |

## How to read it
- REST: `GET /events`, `GET /oauth/google/start` and `GET /oauth/google/callback` (one-time consent)
- MCP tools: `list_calendar_events`

## Notes
- Until the one-time consent has stored a refresh token the source does nothing and records no error.
- Cancelled events are omitted by Google, so they vanish from the next snapshot.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/gcal/`_
