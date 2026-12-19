[MealMap](../README.md) / Engineering

# API reference

This is a guide to the 70 HTTP operations used by the MealMap web app. The examples use synthetic records from an isolated database. Personal actions require an authenticated session. The app does not issue third-party API keys.

[Worked example](#the-tomato-example) · [Accounts](#accounts) · [Planning](#planning) · [Shopping](#shopping) · [Diary](#diary-and-progress) · [Operations](#operations)

## The tomato example

A household of two plans three dishes on the same day. The first request adds shakshuka to the first slot.

**POST** `/api/plan/2026-12-19/meal_1`

```json
{"recipe":"shakshuka","servings":2}
```

The response is `200 OK` with `{"ok":true}`. Adding koshari to `meal_2` and fattoush to `meal_3` gives these quantities.

| Recipe | Per person | For two |
| --- | ---: | ---: |
| Shakshuka | 150 g | 300 g |
| Koshari | 80 g | 160 g |
| Fattoush | 100 g | 200 g |
| **Total** | **330 g** | **660 g** |

**GET** `/api/week/2026-12-19` includes this row in `shopping`.

```json
{"key":"tomato","qty":660,"checked":false}
```

**PUT** `/api/diary/2026-12-19/meal_1` with `{"recipe":"shakshuka","servings":0.5}` logs a personal portion. The list still shows 660 g.

**PUT** `/api/pantry/tomato` with `{"qty":120}` reduces the shortage to 540 g. **PUT** `/api/shopping/2026-12-19/tomato` with `{"on":true}` records that quantity as bought. The next weekly response includes the following row.

```json
{"key":"tomato","qty":540,"checked":true}
```

**GET** `/api/export/2026-12-19?lang=en` exports the weekly quantities. The relevant lines are shown here.

```csv
Ingredient,Quantity,Unit
Tomato,540.0,g
```

When stock returns to zero, the required quantity rises to 660 g. The previously checked 540 g no longer covers it, so `checked` becomes `false`.

## Reading the tables

- All paths below are relative to `/api`. For instance, the health check is [GET /api/health](https://mealmap-production-e78a907c.up.railway.app/api/health).
- The browser sends JSON bodies, a session cookie for signed-in actions and `X-MealMap: web` on writes. `X-MealMap-Zone` carries the browser's time zone for local diary dates.
- Dates use `YYYY-MM-DD`. A week starts on the supplied date and covers seven consecutive days. Months use `YYYY-MM`.
- A slot can be a numbered value such as `meal_1` or a named slot such as `breakfast`. A plan uses 1–20 people per dish. Optional `amounts` override whole-dish quantities in each ingredient's catalog unit.
- Successful requests return JSON unless the row specifies a CSV export. Each table states the access required.

## Public catalog and support

| Operation | Result or input |
| --- | --- |
| `GET /health` | Service and database status. |
| `GET /catalog` | Recipe records, ingredient labels, an ingredient-to-recipe index and nutrient data. |
| `POST /analytics/view` | Count a recognized page view in the hourly aggregate. |
| `POST /support` | Submit a category, subject, message, consent and optional contact email. |

## Accounts

| Operation | Access | Result or input |
| --- | --- | --- |
| `GET /google` | Public | Google client availability and sign-in challenge. |
| `GET /recovery/options` | Public | Whether email recovery and hosted verification are enabled. |
| `POST /email/request` | Public | Request an email verification challenge when configured. |
| `POST /email/confirm` | Signed in | Confirm a profile email with a challenge and code. |
| `POST /auth/{mode}` | Public | Register, log in or verify a Google credential. Modes are `register`, `login` and `google`. Success establishes a session. |
| `POST /logout` | Session | End the current session. |
| `GET /me` | Signed in | Current profile, preferences and access flags. |
| `PUT /preferences` | Signed in | Save profile and planning preferences. |
| `PUT /password` | Signed in | Add a username and password to an eligible Google-only account. |
| `POST /recovery/key` | Signed in | Verify the current password and generate a replacement backup key. |
| `POST /recovery/request` | Public | Start an email reset when delivery is enabled. |
| `POST /recovery/confirm` | Public | Present valid recovery proof and set a new password. |
| `DELETE /me` | Signed in | Delete the active account and end its session. |

## Planning

The following operations require a signed-in account.

| Operation | Result or input |
| --- | --- |
| `GET /dashboard/{week}` | Profile, conflicts, ranked matches and week data. |
| `GET /week/{week}` | Meals, diary, daily intake, shopping and suggestions. |
| `GET /recommendations` | Ranked suggestions using the current plan and preferences. |
| `GET /alternatives/{recipe_id}` | Up to eight eligible recipes ordered by shared ingredients, cooking time and ID. |
| `GET /plan-alternatives/{recipe_id}` | Supply `day`, `slot` and a `reason` of `faster`, `protein` or `budget`. Optional parameters include `servings`, `saved` and `exclude`. Returns a baseline and comparisons. |
| `GET /plan-preview/{start}` | Review saved and suggested rows, eligible candidates and the revision without writing. |
| `PUT /plan-preview/{start}` | Send `revision` and `changes` together. Returns the counts added and replaced. |
| `POST /plan/{day}/{slot}` | Add a dish alongside any other dishes in the slot. |
| `PUT /plan/{day}/{slot}` | Add to an empty slot or replace its only dish. |
| `PUT /plan/{day}/{slot}/{previous}` | Replace a specific dish and keep the other dishes. |
| `DELETE /plan/{day}/{slot}` | Remove the single dish or identify one using the `recipe` query parameter. |
| `DELETE /plan/{day}/{slot}/{recipe}` | Remove only the specified dish. |
| `POST /copy-day/{source}` | Copy to `destination`. Returns counts for added, existing and filtered dishes. |
| `POST /fill/{start}` | Fill open slots for `days` equal to 1 or 7. Returns the number added. |
| `POST /meal-prep` | Send `recipe`, optional `amounts_per_serving` and 1–31 allocations on distinct dates. Each specifies day, slot and servings. Success returns 201. |
| `PUT /favorites/{recipe}` | Set `on` to true or false. |
| `PUT /feedback/{recipe}` | Record a preference score of 1 or −1. |

## Shopping

The following operations require a signed-in account. Read the current list from `GET /week/{week}`.

| Operation | Result or input |
| --- | --- |
| `GET /pantry` | Stock and pack information keyed by ingredient. |
| `PUT /pantry/{ingredient}` | Set `qty` and optional `price` with pack quantity, EGP price and pricing date. |
| `GET /pantry/budget/{week}` | Budget, whole-pack cost estimate, unpriced items and completeness flag. |
| `PUT /pantry/budget/{week}` | Save `budget_egp` and recalculate the comparison. |
| `PUT /shopping/{week}/{key}` | Set `on` to record the current quantity or clear the check. |
| `GET /export/{week}` | Download a shopping CSV. Use `lang=en` for English or `lang=ar` for Arabic, the default. |

## Diary and progress

The following operations require a signed-in account.

| Operation | Result or input |
| --- | --- |
| `PUT /diary/{day}/{slot}` | Log a recipe and personal servings. Supports fractional portions. |
| `DELETE /diary/{day}/{slot}` | Clear a diary entry. Supply the `recipe` query parameter to target a dish. |
| `GET /quick-food/recent` | Recently used quick entries for reuse. |
| `POST /quick-food/{day}` | Submit an `ingredient` entry with grams or a `custom` entry with name and optional energy and macros. |
| `DELETE /quick-food/{day}/{entry_id}` | Remove the selected quick entry. |
| `POST /vision` | Submit image data. Returns predicted labels and possible recipe matches. |
| `GET /progress/{week}` | Weekly intake, hydration, activity and progress summaries. |
| `POST /water` | Add a volume in milliliters for a date. |
| `DELETE /water/{day}/{entry_id}` | Remove a water entry. |
| `PUT /weight` | Record a dated weight in kilograms. |
| `DELETE /weight/{day}` | Remove the weight for the specified day. |
| `PUT /body-metrics` | Store a dated body fat percentage or waist measurement. |
| `POST /activity` | Record a date, activity and duration in minutes. |
| `POST /activity/import` | Import file name and text content from CSV, GPX or TCX. Returns the count imported. |
| `GET /reports/{month}` | Monthly totals and logging summary. |

## Reminders

The following operations require a signed-in account. Delivery depends on browser support and user permission.

| Operation | Result or input |
| --- | --- |
| `GET /reminders` | Current account reminder settings. |
| `PUT /reminders` | Save enabled state and reminder times. |
| `GET /push/key` | Public application key for a browser subscription. |
| `PUT /push/schedule` | Save reminder times and a device subscription with its time zone and language. |
| `POST /push/status` | Check the supplied device subscription and last delivery attempt. |
| `POST /push/disconnect` | Disconnect the device from notifications. |

## Operations

The server checks the appropriate role for each request.

| Operation | Role | Result or input |
| --- | --- | --- |
| `GET /editor` | Catalog editor | Catalog counts and available photos. |
| `POST /editor` | Catalog editor | Create a bilingual recipe from a validated draft. |
| `POST /editor/ingredients` | Catalog editor | Add a bilingual ingredient with unit, nutrition and allergen information. |
| `POST /editor/photo` | Catalog editor | Upload image data and receive a photo reference. |
| `PUT /editor/{key}` | Catalog editor | Update a recipe using its current revision. |
| `DELETE /editor/{key}` | Catalog editor | Remove an eligible recipe using the required `revision` query parameter. |
| `GET /admin/overview` | Support administrator | Hourly traffic and ticket summaries with date range, pagination and filters. |
| `PUT /admin/tickets/{ticket_id}` | Support administrator | Set ticket status to `new`, `in_progress` or `resolved`. |
| `GET /admin/export.csv` | Support administrator | Download the filtered traffic and support report. |

## Handling a failed request

| Response | What the app can do |
| --- | --- |
| `401` or `403` | Check sign-in state and access to the requested action. |
| `404 missing` | Refresh the item list before editing again. |
| `409 duplicate` | Choose a different recipe for that day. |
| `409 choose_dish` | Identify the specific dish in a slot with multiple entries. |
| `409 plan_changed` | Reload the week and review changes before saving again. |
| `422` | Correct invalid input such as a repeated batch date or an invalid amount. |
| `503` for an optional provider | Check availability and use an enabled sign-in or recovery method. |

A swap comparison can also succeed with `status` set to `missing_prices`. The app can ask for prices before displaying a cost comparison.

[Data model](data-model.md) · [Verification results](testing.md) · [Project overview](../README.md)
