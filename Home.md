# HomeServer wiki

HomeServer is a personal data hub on the home server: it collects data from the apps and services I use, keeps the history in Postgres, and exposes it through a REST API, an MCP server for Claude and a React web app on the tablets, phone and laptop.

## Start here
- [[Sources]]: every data source, what it stores, how to turn it on, how to read it
- [[Adding-a-source]]: the checklist for a new source (and for keeping this wiki current)
- [[Grafana-and-observability]]: dashboards and the read-only database view
- [[Data-completeness]]: which days each source collected data, permanent gaps and the backfill window

## In the repo
`README.md`, `docs/` (spikes and research per source) and `docs/superpowers/` (design specs and plans).
- [[Hubctl]]: the `hub` command line client
- [[Tripwires]]: "let me know when ..." rules over source values
- [[Drop-box]]: share links and notes to the hub from the phone
- [[Source-Mail-capture]]: or send them by email to a dedicated mailbox
