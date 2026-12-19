[MealMap](../README.md) / Engineering

# SQLite data model

The diagram follows one household from a recipe to the shopping list. It shows seven central tables and selected columns. The verified schema contains 29 application tables in total.

[![Accounts own plans, diary entries, pantry rows and weekly purchase records. Plans and diary entries reference dishes. Each dish has many ingredient rows.](diagrams/data-model.png)](diagrams/data-model.png)

## The quantities that matter

| Table | What one row represents | How it is used |
| --- | --- | --- |
| `accounts` | One account | Holds identity and planning preferences. |
| `dishes` | One recipe or selected variation | The ID identifies the recipe. A JSON record carries the bilingual content, ingredients, photos and instructions. |
| `dish_ingredients` | One ingredient in one dish | The composite key prevents duplicate ingredients. A positive quantity specifies the standard amount. |
| `meals` | One dish scheduled for a date and meal slot | Stores the people count and optional ingredient overrides for the entire dish. |
| `meal_diary` | One person's logged portion of a dish | Allows fractional servings and retains a snapshot of the ingredient and nutrient basis. |
| `pantry` | One ingredient in an account's stock | Stores the available quantity and optional pack size, pack price and pricing date. |
| `bought` | One ingredient checked off for a particular account and week | Stores the quantity covered by the purchase. |

## Design decisions

**Separate recipe content from ingredient lookup.** Recipe content varies by language and number of steps. SQLite triggers keep the ingredient rows synchronized when a recipe is inserted or its data changes. Ingredient keys refer to the combined library of bundled ingredients and editor additions. That library supplies the display names and units.

**Allow side dishes.** The plan key combines `uid`, `day`, `slot` and `recipe`. A second uniqueness rule on `uid`, `day` and `recipe` prevents the same dish appearing twice on the same day. Two different dishes can share a slot.

**Distinguish a planned quantity from a logged portion.** The weekly calculation uses each dish's ingredient map. It takes the total override if one is present, otherwise it multiplies the standard amount by the number of people. The diary keeps its own snapshot and portion multiplier.

**Remember the amount bought.** The app adds up the weekly requirement by ingredient and subtracts stock. It hides ingredients with no shortage. A row is checked when the purchased quantity covers the current shortage. If the need rises from 540 g to 660 g, the row reopens and shows the full 660 g requirement.

## Full schema index

| Area | Tables |
| --- | --- |
| Identity and recovery | `accounts`, `sessions`, `google_nonces`, `recovery`, `email_challenges`, `hosted_otp` |
| Catalog and editing | `dishes`, `dish_ingredients`, `custom_ingredients`, `catalog_changes`, `catalog_editors` |
| Planning and preferences | `meals`, `favorites`, `recipe_feedback` |
| Diary and progress | `meal_diary`, `quick_food_log`, `water_log`, `weight_log`, `body_metrics`, `activity_log` |
| Shopping | `pantry`, `bought`, `weekly_budgets` |
| Reminders | `reminder_settings`, `push_devices`, `push_identity` |
| Operations | `support_admins`, `support_tickets`, `traffic_hourly` |

[Follow the tomato example](api.md#the-tomato-example) · [System architecture](architecture.md) · [Test results](testing.md)
