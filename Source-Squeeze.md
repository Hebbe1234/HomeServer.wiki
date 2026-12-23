# Squeeze gauge (how full the box is)

> Source `squeeze` · hourly pressure sample plus a daily Docker ledger · no key needed · on by default (`SQUEEZE_ENABLED`)

Answers "is the box being squeezed?" with numbers the hub did not record before: memory pressure, swap, the cron agents' footprint and Docker space nobody reclaims. Numbers and container names only; never command lines, paths or log text.

## What is sampled
- **Hourly (in the app):** Linux PSI from `/proc/pressure/memory` and `/proc/pressure/io` (some/full, avg10 and avg300; null without PSI), swap total/free/used, `MemAvailable`, and the count and summed RSS of `claude` processes. Kind `pressure`.
- **Daily (host script):** `deploy/squeeze-sample.sh` writes `squeeze-docker.json` with `docker system df` totals, the `docker buildx du` build cache (total and reclaimable bytes) and per-container memory use and limit from `docker stats`. The app cannot call Docker, so it reads the file through a read-only mount and stores one `docker_ledger` record per day.

## Settings
- `HOMESERVER_SQUEEZE_DIR` (host directory with the JSON file, e.g. `/var/lib/homeserver-squeeze`): unset means the Docker ledger is idle; the hourly pressure sample needs nothing.
- `BUILD_CACHE_CAP_GB` (default 10, `0` disables pruning and the cache rule): after a healthy deploy `deploy/deploy.sh` runs `docker builder prune -f --keep-storage <cap>GB` and prints `pruned build cache: <n> bytes`. A prune failure only warns; it never fails or rolls back a deploy.
- Rule thresholds: `HOMESERVER_SQUEEZE_SWAP_HOURS` (6), `HOMESERVER_SQUEEZE_SWAP_PCT` (80), `HOMESERVER_SQUEEZE_CONTAINER_PCT` (90), `HOMESERVER_SQUEEZE_AGENT_SHARE_PCT` (50).
- The daily sampler runs as a sudo cron job like `claude-usage-sync` (see the header of the script): `sudo install -d -o 10001 -g 10001 -m 755 /var/lib/homeserver-squeeze` once, then `40 3 * * * sudo -n /opt/homeserver/deploy/squeeze-sample.sh`.

## How to read the verdict
`GET /squeeze` and MCP `get_squeeze` return the latest numbers, the 7-day swap and build cache trend and `verdict`: the top squeezer with the single cheapest fix, or null on a healthy box. In order of priority:
1. **swap**: at or above the swap percentage for the whole swap-hours window. Fix: "fewer parallel agents" when agents hold most of the tracked memory, else "trim <biggest container> limit".
2. **container**: a container above 90% of its memory limit. Fix: trim its usage or raise its limit.
3. **build cache**: above the cap. Fix: "prune build cache".
4. **agents**: `claude` processes hold at least half of the tracked memory while swap is at the threshold. Fix: "fewer parallel agents".

Night shift shows a `squeeze` line only when the verdict is new since you last looked, not every night; the weekly review has `squeeze_line` ("Top squeezer: ..."), absent when healthy.

## What is stored
Source `squeeze`: kind `pressure` (PSI, swap, `MemAvailable`, agent count and RSS) and kind `docker_ledger`, external id `<day>` (build cache and reclaimable bytes; containers with name, memory bytes and limit bytes).

## Grafana
Hub data dashboard, panels "Squeeze: memory pressure (PSI)", "Squeeze: swap used and agent processes" and "Squeeze: Docker build cache against cap" (the cap line is the default 10 GB). View `grafana_squeeze`: hour, PSI memory some/full avg10, swap used %, agent process count, daily build cache and reclaimable bytes; no container names.
