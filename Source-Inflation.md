# Personal inflation (Statistics Denmark PRIS01)

> Source `inflation` · no key needed · off until `INFLATION_CATEGORY_MAP` is set

Monthly consumer price index per commodity group, so the hub can compare price changes with the groups you budget in YNAB.

## Where the data comes from
`POST https://api.statbank.dk/v1/data` with table `PRIS01`, format `JSONSTAT`, variables `VAREGR` (commodity groups, the mapped codes), `ENHED` (`100` index, `300` percent change against the same month a year earlier) and `Tid` (all months). One request per run. Figures are published monthly; the job polls once a day (24 h minimum interval).

## Attribution
"Source: Statistics Denmark (Statbank, table PRIS01, consumer price index)". Stored in every record and shown in the Grafana panel description.

## Settings
- `INFLATION_CATEGORY_MAP`: `YNAB category group=PRIS01 code`, separated by semicolons, for example `Groceries=02;Housing=04;Transport=07`. Empty (default): the source is not registered and nothing is stored. Codes are the `VAREGR` codes of PRIS01 (`000000` total, `01` food, `02` alcohol and tobacco ...).
- `INFLATION_INTERVAL_MINUTES` (1440), `INFLATION_MAX_AGE_MINUTES` (4320)

## What is stored
Kind `pris`, external id `code:YYYY-MM`, observed at the first of the month, payload `{group, code, label, period, index, yoy_pct, attribution}`. Reruns update the same rows (idempotent). A failed request or malformed payload raises and stores nothing.

## Grafana
Hub data panel "Personal inflation: index and change vs last year" (year-on-year percent per group); `inflation` is on the `grafana_records` view whitelist.
