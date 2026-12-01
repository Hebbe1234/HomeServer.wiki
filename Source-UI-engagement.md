# UI engagement (which cards get used)

> Source `ui_engagement` · always on (written by the web app and a weekly job)

The web app counts how often each card is seen and acted on, so cards nobody uses can be retired. It stores counts only, never content.

## What is collected
`POST /ui-events` accepts batches of events with exactly three fields: a card id (a slug such as `brief`), a kind (`view`, `tap`, `swipe`, `open`, `close` or `complete`) and a timestamp. Anything else is rejected. The hub stores them as daily counts per card, kind and device, where the device is a short non-reversible hash of the session, token or LAN address. No text, task titles, names or locations are stored, and individual events are not kept, only the day count.

## Retention
Daily counts older than 120 days are deleted by a nightly job. The weekly ranking records (below) are normal records and follow the regular record deletion policy.

## Weekly ranking
A weekly job writes record `ui_engagement` / `weekly` (external id = the day it ran), payload `window_days` (28), per card `views`, `actions`, `action_rate`, `dead`, `retired`, and a `dead` list. A card is dead when it was seen at least the minimum number of times in the window, was never acted on and is past its grace period. Protected cards are never flagged. `GET /ui-engagement` returns the live ranking.

## Turning collapsing on and off
There is no setting to switch the collection off. Hiding is the owner's decision per card: on the Admin page, "Cards nobody uses" lists dead cards with **Retire this** (the web app then hides the card) and a **Restore** button for retired ones. Both are idempotent and audited (`POST /ui-engagement/{card}/retire` and `/restore`). Protected cards cannot be retired.

## Deleting the data
Retention and the record deletion policy apply as above. Restoring a card brings it back immediately.

## How to read it
- Hub data dashboard in Grafana: panel "UI engagement: views and actions per card" (latest weekly ranking). The view `grafana_records` exposes the `ui_engagement` source.
- REST: `GET /ui-engagement`.
