# hubctl (`hub` command)

A stdlib-only command line client for the hub REST API. Full documentation lives in the repo:
[docs/hubctl.md](https://github.com/Hebbe1234/HomeServer/blob/master/docs/hubctl.md).

- Config: `~/.config/hub/config.toml` (mode 600) with `url`, `token`, `timeout`; `HUB_URL`, `HUB_TOKEN`, `HUB_TIMEOUT` override it.
- Commands: `hub today`, `hub brief`, `hub next`, `hub tasks`, `hub health`, `hub runway` (all take `--json`), `hub status-line` (one cached line for tmux, starship or PS1) and `hub completion bash|zsh`.
- Login message: opt-in installer `deploy/install-hub-motd.sh`.
- Security: use a read-only token (`homeserver token create hub-cli --scope read`); the client refuses a config file readable by others.
- Exit codes: 0 ok, 1 unreachable, 2 usage or config, 3 hub rejected the request.
