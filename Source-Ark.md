# Ark (offline Wikipedia)

> Source `ark` · needs `HOMESERVER_ARK_URL` (Kiwix stack enabled)

An offline copy of Danish Wikipedia and Wiktionary served by `kiwix-serve` on the hub, so lookups work without the internet. The `ark` source only records what zim files are installed (size and age), never any article content.

## Where the data comes from
The Kiwix OPDS catalog, `GET <ARK_URL>/catalog/v2/entries`. Link lookups for the Day, event, nature and film screens use the same server's `/suggest` endpoint (see below).

## Turning it on
1. Create the zim directory and fetch the files: `sudo install -d -m 755 /opt/homeserver-ark`, then `sudo ARK_ZIM_DIR=/opt/homeserver-ark bash deploy/ark-fetch.sh` (sha256 checked).
2. In `.env`: append `compose.kiwix.yaml` to `COMPOSE_FILE`, set `HOMESERVER_ARK_URL=http://kiwix:8080`, deploy.
3. Optional: `HOMESERVER_ARK_INTERVAL_MINUTES` (1440, 24 h is the minimum), `HOMESERVER_ARK_MAX_AGE_MINUTES` (2880).

Blank `HOMESERVER_ARK_URL` means Ark is off: the source is not registered and nothing makes a network call. Full details: `docs/ark.md` in the repo.

## Schedule
once a day, stale after 48 h. A failed poll leaves the source stale and the stored records untouched.

## What is stored
| Kind | External id | Payload |
|---|---|---|
| `book` | `ark:<book name>` | `name` (for example `wikipedia_da_all_maxi`), `size_bytes`, `article_count`, `zim_date` |

The record time is the zim date, so a re-run rewrites the same rows.

## Notes on the source status
When a book's zim is older than 90 days, `GET /sources` and `source_status` carry `notes: ["zim older than 90 days: <book> (<date>)"]` for `ark`. The key is absent otherwise.

## How to read it
- REST: `GET /ark/link?title=&lang=` returns `{url}` (a Kiwix article URL, or `null`); MCP tool `get_ark_link`.
- Event dossiers (`ark_url` when the event title is an article), nature species and film lists carry an optional `ark_url`; the web app shows a small "Read locally" link when it is present.
- Grafana: Hub data dashboard, panels "Ark: zim size and age per book" and "Ark: source health" (`ark` is in the `grafana_records` view whitelist).

## Monthly update chore
Kiwix publishes new zims monthly. Once a month: bump the dates in `ARK_ZIMS`, run `deploy/ark-fetch.sh`, restart kiwix (`docker compose up -d kiwix`), then delete the old zim files by hand once the new ones serve correctly. The "zim older than 90 days" note and the age column on the Grafana panel tell you when it is due.

## Related
[[Sources]] · [[Adding-a-source]] · [[Grafana-and-observability]]

_Code: `src/homeserver/ark.py`, `src/homeserver/sources/ark/`_
