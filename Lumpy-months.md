# Lumpy months

> Computed, not a source · reads the `transaction` records of [[YNAB|Source-YNAB]] · stores one projection record per coming month (source `lumps`, daily 05:25)

A six-month look-ahead for the big irregular expenses (insurance, car tax, repairs). Monthly budgeting hides that the pain comes in a few spikes; this finds them in your own history and names the month before it arrives.

## Rules
- A **lump** is an outflow of at least `LUMPS_MIN_AMOUNT` (default 500 kr) in a category that is not regular. A category with a charge in 10 or more of the last 12 months (rent, groceries) is regular and never counts.
- Deleted rows, transfers, inflows, uncategorised rows and the YNAB groups Internal Master Category and Credit Card Payments are skipped. Split transactions count per split.
- A lump **repeats yearly** when a similar amount (within 25 %) occurs about 12 months earlier or later (within 20 days). Only yearly lumps are projected as expected; other lumps only widen the high end of the range.
- Per coming month (the six after the current one): `expected` is the sum of the yearly lumps of the same month a year earlier, `low` is 75 % of it and `high` is 125 % of it plus the one-off lumps.
- The monthly set-aside is the largest expected month divided by the months until it.

## History requirement
At least 14 months of stored transactions are needed (the YNAB source back-fills 730 days). With less, the state is `insufficient_history` and nothing is shown or guessed. With no transactions at all the state is `no_data`.

## Not used
YNAB's own category targets (goal amounts and due dates) are not used. Birthdays and gift dates are not merged in.

## Where it shows
- `GET /budget/lumps` and MCP tool `get_lumps`: state, reason, per month low / expected / high with per-category detail (category, amount, evidence dates, yearly flag), the set-aside and a summary. Category names, amounts and dates only; never payees or memos.
- Weekly review: the field `lumps_line`, "Næste store udgiftsmåned: marts ca. 2 520 kr (Forsikring); læg ca. 630 kr/md til side". It appears only when a month in the next six is at least 1.5 times the median month of the six; otherwise it is null.
- Web Budget (YNAB) page: the same line under the inflation line, via the `useLumps` hook. Hidden on `insufficient_history`, `no_data` or when no month is lumpy.

## Grafana
"Hub data" panel *Lumps: projected expensive months* (table of month, expected, low and high from now on). The daily job writes the numbers as `lumps/projection` records, which the read-only role sees through `grafana_records` (source `lumps` is in the view whitelist). Never categories or transactions.

## Turning it off
No setting except the threshold `LUMPS_MIN_AMOUNT`; without YNAB transactions there is nothing to project. To clear the chart, delete the `lumps` records.
