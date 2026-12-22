# Sealed evening (a secret event pick once a month)

> Table `sealed_evening` · no key needed · job runs daily at 07:30 local and acts on days 1-3 of a month · `HOMESERVER_SEALED_EVENING_ENABLED=false` turns it off

Once a month the hub picks one evening from What's on that fits a free slot in your calendar and keeps it secret until two hours before it starts. The Day screen only says "Forseglet aften, tag en jakke på" with the date and a countdown; a pencilled block holds the evening in your calendar view without a title.

## Rhythm
- Days 1-3 of the month: the first run writes one row (`month` is unique), later runs do nothing. A vetoed month stays vetoed.
- `reveal_at` is the start of the event minus two hours.
- The pick uses the same scorer as the Quests (free evenings, venue/kind variety, film taste) plus one extra signal: your past ratings of sealed evenings.

## Masking rules
- Before `reveal_at` (or an early reveal) `GET /sealed` returns only `id`, `label`, `date`, `reveal_at`, `status`, `alternatives_left`: no title, venue, price, url or alternatives. The MCP tool `get_sealed` is masked the same way.
- Guest mode: only the clock lifts the mask. An early "Åbn nu" does not show the event while guests are around, and the Day card shows only the label (no buttons, no event).

## Using it (Today & home page)
- Sealed: label, date, countdown to `reveal_at` and three buttons: **Åbn nu** (reveal now), **Byt** (take the next of two alternatives, stays sealed), **Nej tak** (veto: no evening this month).
- Revealed: title, venue, time and drive time.
- After the evening starts the card asks for one to three thumbs. `POST /sealed/{id}/rate` with `{"rating": 1..3}`; a second rating is rejected with 409, and only a revealed evening can be rated.
- REST: `GET /sealed`, `POST /sealed/{id}/reveal|swap|veto|rate`.

## Taste feedback
Ratings feed the next picks per event kind: a 3 adds +1 to that kind's score, a 2 changes nothing, a 1 subtracts 1 (capped at ±2 in total). Evenings you swapped to, and vetoed evenings, have no effect. The reason shows up in the event's reasons ("you enjoyed film evenings before").

## Grafana, Hub data dashboard
Panel "Sealed evening: status and rating per month" on the view `grafana_sealed_evening` (month, evening, status, rating, event kind, swapped flag; never a title, venue, url or price).

## Turning it off
Set `HOMESERVER_SEALED_EVENING_ENABLED=false` in `.env` and redeploy: the job is not scheduled; an existing row stays visible until the month is over.

## Related
[[Sources]] · [[Guest-mode]] · [[Contrarian-pick]] · [[Grafana-and-observability]]

_Code: `src/homeserver/sealed.py`, `sealed_job.py`, `sealed_state.py`, `api/sealed.py`, `web/src/components/SealedCard.tsx`_
