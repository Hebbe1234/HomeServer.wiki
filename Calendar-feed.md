# Calendar feed

The hub publishes a read-only ICS feed of what it derives itself: library loans due and reservations ready for
pickup, upcoming birthdays (plus a "buy gift" nudge 7 days before), and goal period ends. Subscribe once and the
events show up in the normal calendar app with the phone's own alarms.

1. Open **Access** in the web app (signed in with Google) and tap **Create feed link** in the Calendar feed section.
   The `webcal://` link is shown once: tap **Copy link** and send it to the phone (for example by a note to yourself).
2. iPhone/iPad: Settings -> Calendar -> Accounts -> Add Account -> Other -> Add Subscribed Calendar, paste the link.
   Android (Google Calendar): the app cannot add a subscription itself; on calendar.google.com choose Other calendars
   -> From URL, paste the same link with `webcal://` changed to `https://`, and it syncs to the phone.
3. Which kinds are included is set on the server: `HOMESERVER_FEED_INCLUDE_BIRTHDAYS`, `_GOALS`, `_LIBRARY` (default
   on) and `HOMESERVER_FEED_INCLUDE_TITLES` (default off: events say "Library: loan due" without the book title).

Privacy: the link carries a token and anyone who has it sees these events. It opens only `/feed/calendar.ics`, nothing
else. **Rotate** makes a new link and kills the old one; **Revoke** kills it (a revoked link answers 401, so the
calendar app shows an error until you subscribe again). The token expires after a year.

## What is included

| Kind | Event | Notes |
|---|---|---|
| Library loans | all-day event on the due date, with an alarm | title only with `HOMESERVER_FEED_INCLUDE_TITLES=true` |
| Reservations ready | event on the pick-up-by date | same title rule |
| Birthdays | all-day event, plus a "buy gift" nudge 7 days before | |
| Goals | event on the goal period end | |

Cinema and theatre picks are not in v1. The feed is cached for 15 minutes (`Cache-Control: max-age=900`), so changes
take a while to show; the calendar app also decides how often it refreshes a subscription.

## Under the hood

- Route: `GET /feed/calendar.ics?token=hs_...`. Calendar apps cannot send headers, so the token is in the query string.
- The token has scope `feed:read` and works on that one route only; every other route answers 401 to it.
- Access page API (browser session only): `POST /auth/feed-token` creates or rotates, `GET /auth/feed` shows the
  included kinds, `DELETE /auth/tokens/{id}` revokes. Feed tokens are listed on Access under Calendar feed, not under
  Machine tokens.
