# Sources

Every source implements the `Source` protocol (`src/homeserver/sources/base.py`): a `name`, an `interval_minutes`, a `max_age_minutes` (data older than this counts as **stale**) and an async `fetch()` that returns `Record`s. The runner stores a fetch atomically and tracks last success, last error and last attempt per source (`GET /sources`, MCP `source_status`).

| Source | What | Needs | Interval | Page |
|---|---|---|---|---|
| `weather` | Current weather at home. | always on | every 15 min | [Weather](Source-Weather) |
| `electricity` | Hourly spot prices for the Danish price area, today and tomorrow. | always on | every 60 min | [Electricity prices](Source-Electricity) |
| `fuel` | The petrol price at one OK station. | always on | every 6 h | [Fuel (OK petrol price)](Source-Fuel) |
| `todoist` | Active tasks. | needs a token | every 15 min | [Todoist](Source-Todoist) |
| `gcal` | Upcoming events (next 14 days) from the primary calendar. | needs OAuth consent | every 15 min | [Google Calendar](Source-Google-Calendar) |
| `library` | Current loans (with due dates and renewability) and reservations. | needs card + PIN | every 6 h | [Library (Aalborg Bibliotekerne)](Source-Library) |
| `storygraph` | Your book lists: one record per listed book with status and rating. | needs session cookie | every 6 h | [The StoryGraph (books)](Source-StoryGraph) |
| `letterboxd` | Films you have logged and rated. | needs a username | every 6 h | [Letterboxd (films)](Source-Letterboxd) |
| `arr` | Sonarr and Radarr calendar, download queue and health. | needs URL and API key per service | every 30 min | [Arr calendar](Source-Arr) |
| `ark` | Offline Wikipedia and Wiktionary zim files on the hub (name, size, article count, zim date; no content). | needs `ARK_URL` | daily poll | [Ark (offline Wikipedia)](Source-Ark) |
| `agent_runs` | When each scheduled agent ran, how it ended (no log text); joined with usage and GitHub events for agent yield. | needs the agent log directory | hourly | [Agent yield](Agent-yield), [traffic light](Agent-traffic-light) |
| `guest_mode` | Days on which guest mode was on, per reason (manual or calendar); no event titles. | none | when seen active | [Guest mode](Guest-mode) |
| `meter` | Daily smart-meter kWh and charges snapshot from Eloverblik; drives the monthly bill forecast. | token + metering point | every 1440 min | [Meter](Source-Meter) |
| `meals` | Own recipes, a dinner plan per date and the week's merged grocery list, pushed to Todoist once per item. | none (Todoist token for the push) | on demand | [Meal planner](Source-Meal-Planner) |
| `jellyfin` | Movies on your Jellyfin shelf and play state. | needs URL and API key | every 6 h | [Jellyfin (film shelf)](Source-Jellyfin) |
| `streaming` | Which Letterboxd watchlist films are on a Danish streaming service you pay for (TMDB/JustWatch). | needs TMDB key + your services | once a day | [Streaming radar](Source-Streaming) |
| `fjord` | DMI tide gauges: water level and water temperature around Aalborg and the Limfjord, with a storm-surge rule. | no key needed | every 10 min | [Fjord pulse](Source-Fjord) |
| `inflation` | Statistics Denmark consumer price index per mapped commodity group, monthly index and change vs last year. | no key needed, needs `INFLATION_CATEGORY_MAP` | daily poll | [Personal inflation](Source-Inflation) |
| `edition` | Morning headlines from DR and Nordjyske, built into a finite daily paper at 06:30 (Slow Saturday on Saturdays). Off by default. | no key needed | once a day | [The Edition](Source-Edition) |
| `instapaper` | Saved articles: one `bookmark` record per bookmark. | needs an access token | every 2 h | [Instapaper (reading list)](Source-Instapaper) |
| `ynab` | Budget aggregates only: no payees, memos or individual transactions. | needs token + budget id | every 30 min | [YNAB (budget)](Source-YNAB) |
| `garmin` | Activities and daily summaries (including sleep), backfilled gradually, then incremental. | needs login + token file | every 2 h | [Garmin (activities and sleep)](Source-Garmin) |
| `github` | Counts of issue/PR activity on the HomeServer repo, one record per run so counts build a history. | needs a token | every 30 min | [GitHub (dev activity)](Source-GitHub) |
| `commute` | Drive time between home and work, with the delay compared to no traffic. | needs key + addresses | see page | [Commute (TomTom traffic)](Source-Commute) |
| `commute` (derived) | Why a drive was slower than usual: event, weather, day kind or no known cause. | nightly job | nightly | [Slow drive](Slow-drive) |
| `shipped` (derived) | A few plain sentences about what shipped this week, from merged PRs after skip rules. | no key needed | Sundays | [Shipped log](Shipped-log) |
| `unblock` (derived) | The owner's `needs-human` issues ranked by what they unlock per minute; weekly counts only. | GitHub token (read) | Sundays | [Unblock desk](Unblock-desk) |
| `retyped` (derived) | Repeated instructions found in your own typed prompts (local, opt-in). | `HOMESERVER_RETYPED_ENABLED` | weekly | [Retyped](Retyped) |
| `mail_capture` | Mail from allowed senders to a dedicated IMAP mailbox becomes captures (links archived, text as notes). | needs a mailbox + app password + sender list | every 5 min | [Mail capture](Source-Mail-capture) |
| `claude_usage` | Hourly token usage per model and project, read from Claude Code session transcripts. | needs a transcript directory | every 10 min | [Claude Code usage](Source-Claude-usage) |
| `network` | Devices connected to the router, presence changes and a device-count history. | needs router login | every 5 min | [Home network (router)](Source-Network) |
| `server` | Host metrics: disk, memory, load, database size and age of the newest backup. | always on | every 5 min | [Server health](Source-Server-health) |
| `runway` | Hourly snapshot of days left until the certificate, disk, backup, Google token, Garmin session and StoryGraph cookie run out. | always on | every 60 min | [Runway](Source-Runway) |
| `space_weather` | NOAA planetary Kp index with its 3-day forecast, per 3-hour slot. | always on | every 3 h | [Space weather (NOAA Kp index)](Source-Space-weather) |
| `data_diet` | Weekly table sizes and rows, payload bytes per source and the size and duration of each nightly dump (counts only). | always on | weekly | [Data diet (table sizes and backup size)](Source-Data-diet) |
| `ship_clock` | Daily count of issues the agents closed, the open queue and hours from issue to merge; projects when everything approved lands (counts only). | needs GitHub token | once a day | [Ship clock](Source-Ship-clock) |
| `papercut` | Papercuts logged with the button, clustered weekly; a cluster seen in three distinct weeks is filed as a `papercut` issue (counts only on the dashboard). | needs GitHub token (for filing) | weekly | [Papercuts](Source-Papercuts) |
| `folketing` | Danish Parliament bills touching your topics, with stage history (Folketinget open data). | on by default | once a day | [Folketing watch (Danish Parliament bills)](Source-Folketing) |
| `nature` | Birds logged near home per species and ISO week (GBIF), with a baseline from earlier years. | on by default | once a day | [Nature radar (GBIF birds)](Source-Nature) |
| `spoken_brief` | Nightly spoken version of the daily brief (Piper), served as a private podcast feed. | on by default | daily 06:30 | [Spoken brief (podcast feed)](Source-Spoken-brief) |
| `checkin` | Your own daily answers. | always on (manual input) | see page | [Daily check-in](Source-Check-in) |
| `whats_on` | Events around Aalborg from many venues, merged and de-duplicated into one list. | on by default | see page | [What's on in Aalborg](Source-Whats-on) |
| `ui_engagement` | Weekly ranking of how often each web card is seen and acted on (counts only). | always on | weekly | [UI engagement](Source-UI-engagement) |
| `box_pet` | The server's health as a creature: four meters, one mood with its cause, a streak of happy days and accessories (computed, stores one row per day). | always on | daily 23:55 | [Box pet](Box-pet) |
| `company` | Evenings with company and shared meals per week, computed from network presence and the calendar (counts only, guest devices hashed). | network source | daily 23:50 | [Company ledger](Company-ledger) |
| `dead_series` | Recurring calendar series that are dying quietly, with keep / fortnightly / end answers (computed; stores the answers). | Google Calendar source | weekly | [Dead series](Dead-series) |
| `lumps` | Six-month look-ahead of big yearly expenses (insurance, car tax) from the YNAB history (computed; stores month, expected, low and high). | YNAB source, 14+ months of history | daily 05:25 | [Lumpy months](Lumpy-months) |
| `almanac` | Recurring Danish administrative dates with a yearly verification task in Todoist (computed; one status row per entry). | Todoist token for tasks | daily 05:45 | [Admin almanac](Admin-almanac) |
| `dark_launches` | Optional features that are built but not running because settings are missing (computed at start-up; setting names only, never values). | none | at start-up | [Dark launches](Source-Dark-launches) |
| `squeeze` | How full the box is: memory pressure (PSI), swap, agent processes and the Docker build cache against its cap (hourly; numbers and container names only). | none | hourly, ledger daily | [Squeeze gauge](Source-Squeeze) |
| `autopsy` | Did a shipped epic earn its place? Verdict keep / unused / too_early per epic 30 days after it closed, from usage counts (computed nightly; no text). | none | nightly | [Idea autopsy](Source-Idea-autopsy) |
