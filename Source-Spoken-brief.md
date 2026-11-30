# Spoken brief (podcast feed)

> Source `spoken_brief` · on by default (`HOMESERVER_SPOKEN_BRIEF_ENABLED`)

Every morning the hub reads the daily brief out loud with Piper (local text to speech, no cloud) and keeps the MP3s. They are served as a private podcast feed and as a "Listen" button on the brief card.

## Where the data comes from
The hub's own daily brief (`GET /brief`). Nothing is fetched from outside except the Piper voice at image build time. The audio is for private use only (voice licence), never publish the files.

## Turning it on
Settings (environment variables, `HOMESERVER_` prefix): `SPOKEN_BRIEF_ENABLED` (default `true`), `SPOKEN_BRIEF_HOUR_LOCAL` / `SPOKEN_BRIEF_MINUTE_LOCAL` (default 06:30 in `HOMESERVER_TIMEZONE`), `SPOKEN_BRIEF_KEEP` (default 14 files), `PIPER_VOICE`, `PIPER_PYTHON`. Files live in `HOMESERVER_BRIEF_DIR` on the host (default `/opt/homeserver-brief`, writable by uid 10001).

## Schedule
Nightly job at 06:30 local time. A failed run keeps old files and never affects `/health`.

## What is stored
Files `YYYY-MM-DD.mp3` in the brief folder (newest 14 kept) and one record per day:

| Kind | External id | Payload |
|---|---|---|
| `run` | day (`YYYY-MM-DD`) | `day`, `bytes` (MP3 size), `seconds` (synthesis time) |

## Subscribing in a podcast app
- `GET /brief/feed.xml?token=...`: RSS 2.0 with iTunes tags, one item per stored MP3, enclosure URLs carry the token.
- `GET /brief/audio/YYYY-MM-DD.mp3?token=...`: the MP3, range requests supported.
- The token is a read-only `feed:read` token (`homeserver token create podcast --scope feed:read`, or the calendar-feed token from the Access page). It works on the calendar feed and these two routes only. `POST /auth/feed-token` returns both paths (`path` and `podcast_path`).
- Reachable on the home network only until remote access (#484) lands.

## How to read it
- Source status: `GET /sources`, MCP `source_status`
- Day screen: "Listen" button on the brief card when today's file exists (`audio_url` in `GET /brief`)
- Grafana: panels "Spoken brief: run time (s) and size (KB)" and "Spoken brief: last success and source health" on the Hub data dashboard
