# Home network (router)

> Source `network` · needs router login

Devices connected to the router, presence changes and a device-count history.

## Where the data comes from
The home router's own admin API (model i4882, `POST /index.cgi`). Details of the protocol are in `docs/router-source.md` in the repo.

## Turning it on
- `HOMESERVER_ROUTER_URL`, `HOMESERVER_ROUTER_USER`, `HOMESERVER_ROUTER_PASSWORD`

All settings are environment variables with the `HOMESERVER_` prefix (see `src/homeserver/core/config.py`).

## Schedule
every 5 min, stale after 30 min.

## What is stored
Records go to the generic `records` table, upserted by `(source, kind, external_id)`.

| Kind | External id | Payload |
|---|---|---|
| `device` | MAC | ip, hostname, dhcp, vendor, online, first_seen, last_seen |
| `presence_change` | `mac@time` | `mac`, `online` |
| `snapshot` | 15-minute slot | `online` (count) |

## How to read it
- REST: `GET /network/devices`
- MCP tools: `get_network_overview`

## Notes
- The router lists only clients connected now, so a stored device absent from a successful read is re-emitted `online=false`, never deleted.
- Device names and the *known* flag are the hub's own (table `network_device_label`), never part of these records.
- Vendor comes from the MAC prefix, offline.

## Related
[[Sources]] · [[Adding-a-source]]

_Code: `src/homeserver/sources/network/`_
