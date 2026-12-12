# Meal planner (recipes, dinner plan, grocery list)

> Source `meals` · recipes and plan are always on; the Todoist push needs the Todoist token

Your own recipes, a dinner plan per date and a merged grocery list for an ISO week, which can be pushed to Todoist as one task per item. Nothing is fetched from outside: you (or Claude through MCP) enter the data.

## Setting
- `HOMESERVER_GROCERY_PROJECT_ID` (optional): the Todoist project that receives the grocery tasks. Blank means the Todoist inbox.
- The push also needs the Todoist token (see [[Source-Todoist]]). Without it the push answers 503 `todoist is not configured`.

## What is stored
| Where | What |
|---|---|
| table `recipe` | name, servings, ingredients (name, qty, unit), notes, created time |
| table `meal_plan` | one row per date: a recipe id, free text, or both |
| records `meals` / `grocery_push` | one record per pushed item. External id `<ISO week>\|<item text>`, payload `{"week": ...}` |

Deleting a recipe keeps plan entries that have free text and removes the ones that only used the recipe.

## Grocery list rules
Ingredients merge when name and unit match (case-insensitive); quantities are summed and multiplied by `factor` (default 1) and rounded to two decimals. Free-text dinners add nothing. Item text is "milk 2 l" (no quantity when it is zero).

## Idempotent push
Pushing creates one Todoist task per item not yet pushed for that week. Each created item is recorded at once under `<week>|<item text>`, so pushing again after changing the plan only creates the new items (`created` and `skipped` count them). If Todoist fails half way (502) the items already pushed stay recorded and a retry creates only the rest. An item whose text changes (for example a different quantity) counts as new.

## How to use it
REST (all under `/meals`):
- `GET /meals/recipes`: list recipes
- `POST /meals/recipes`: add a recipe (201)
- `PUT /meals/recipes/{id}`: replace a recipe (404 if unknown)
- `DELETE /meals/recipes/{id}`: delete a recipe (204, 404 if unknown)
- `GET /meals/plan?from=YYYY-MM-DD&to=YYYY-MM-DD`: plan entries in the range (422 if `to` is before `from`)
- `PUT /meals/plan/{date}`: set the dinner of a date with `recipe_id` and/or `free_text` (422 if neither, 404 unknown recipe)
- `DELETE /meals/plan/{date}`: clear a date (204, 404 if nothing planned)
- `GET /meals/grocery?week=2026-W51&factor=1`: the merged list, pushes nothing (week defaults to this week)
- `POST /meals/grocery/push?week=2026-W51&factor=1`: push to Todoist, returns `week`, `created`, `skipped`

MCP tools:
- `get_meal_plan` (read): the plan of an ISO week with all recipes (including notes) and the grocery list
- `add_recipe` (write): add a recipe (`name`, `servings`, `ingredients`, `notes`)
- `plan_meal` (write): set the dinner of a date to a recipe id, free text or both
- `push_grocery_list` (write): the same idempotent push as the REST endpoint (default: this week)

## Grafana, Hub data dashboard
Panels "Meals: recipes" (recipes added per week), "Meals: planned dinners per week" and "Meals: grocery pushes per week". The views `grafana_recipe` (added time and servings) and `grafana_meal_plan` (date and whether it came from a recipe) hold no names, ingredients, notes or free text. `meals` is whitelisted in `grafana_records`, with the external id cut to the ISO week so the item text stays out.

## Related
[[Sources]] · [[Source-Todoist]] · [[Grafana-and-observability]]

_Code: `src/homeserver/meals/`, `src/homeserver/api/meals.py`_
