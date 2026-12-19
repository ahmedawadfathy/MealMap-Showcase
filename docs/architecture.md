[MealMap](../README.md) / Engineering

# System architecture

The browser handles exploration and editing. The Python service validates changes, ranks candidate dishes and calculates the week's shopping quantities. A single deployment serves both the React interface and the FastAPI routes.

[![A React client talks to FastAPI on Railway. The application uses SQLite, photo storage and ONNX Runtime, with optional identity, email and push services.](diagrams/architecture.png)](diagrams/architecture.png)

## What runs where

| Component | Responsibility |
| --- | --- |
| React 19 and Vite | Render the English and Arabic interfaces, manage navigation, calculate live previews and run cooking timers. |
| FastAPI and Uvicorn | Serve the built app, validate requests, check account access and return JSON or CSV. |
| Python planning services | Evaluate recipe conflicts, rank suggestions, compare swaps and calculate per-person estimates. |
| SQLite | Store accounts, catalog changes, plans, diary entries, stock and purchase markers. Each connection enables foreign keys. |
| ONNX Runtime | Run MobileNet on the server to suggest labels and matching recipes from a photo. The user reviews the results. |
| Docker and Railway | Build the web assets with Node.js and serve them from the Python 3.12 runtime. The database and editor uploads need persistent storage across deployments. |

## How a recipe link works

A direct link such as [shakshuka](https://mealmap-production-e78a907c.up.railway.app/recipes/shakshuka) loads the web app. React resolves the recipe ID against the public catalog. Switching a variation changes the recipe ID in the URL, so refresh, sharing and browser history can restore the same selection.

Changing the serving count or a weight updates the browser preview. Saving the dish requires a session. The server checks the submitted recipe, quantities and preferences again before it writes the meal.

## Saving a week safely

1. **Read the current week.** The preview combines saved dishes with proposed additions and returns a revision value. Reading the proposal leaves the stored plan unchanged.
2. **Review the choices.** The planner excludes conflicts and considers cooking time, previous feedback, favorites, pantry coverage, variety and available nutrition targets. The user can replace a suggestion before saving.
3. **Check for other edits.** During the save transaction, the service recomputes the revision from the start date, plan rows, preferences, recipes and eligible candidates. If another tab edited the plan, the server returns `409 plan_changed`. The app needs a fresh preview.
4. **Commit the changes together.** The service validates each requested change. A conflict rolls back the transaction, so the user never gets half of the requested edits.

Batch cooking uses a separate transaction. For four portions split across two dates, the service scales each date's ingredient amounts from the per-serving values and stores both allocations together.

## Why the diary and shopping list stay independent

The household plan drives the quantities to buy. An individual diary entry records a portion and the nutrient values that applied when the dish was logged. Editing next week's shopping quantities does not change those saved values.

The API calculates the list for the chosen seven days, subtracts available stock once per ingredient and checks the result against the quantity already bought. The screen and CSV use the same weekly calculation.

## Access and optional integrations

- **Sessions** use an HTTP-only cookie. The server identifies the account and checks editor or support permissions for restricted actions.
- **Sign-in** supports a password and a configured Google identity provider. Email codes depend on a separate delivery provider. See [current availability](testing.md#live-site-checks).
- **Reminders** use the device's time zone and an opt-in browser subscription. The scheduler sends notifications through Web Push.
- **Storage** combines bundled recipe photos with persistent editor uploads. A restore needs both the database and uploaded media.

[Explore the SQLite model](data-model.md) · [Read the API reference](api.md) · [View verification results](testing.md)
