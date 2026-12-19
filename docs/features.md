[MealMap](../README.md) / Product guide

# From choosing a dish to cooking dinner

## 1. Find a recipe

Anyone can [browse the catalog](https://mealmap-production-e78a907c.up.railway.app/recipes) without signing in. Search by a dish or ingredient, narrow the results using filters, then compare cooking time, calories and protein per serving.

**Switch languages without losing your place.** MealMap starts in English. Select the globe button to use the [Arabic layout](../screenshots/02-egyptian-recipe-ar.jpg), then select **English** to switch back. The button stays visible as you scroll, including inside weekly reviews, swaps, quick logging and cooking mode. Changing languages keeps your entries and timer. The browser remembers your choice unless local storage is blocked.

The catalog had **398 recipes** at verification. The [gym collection](https://mealmap-production-e78a907c.up.railway.app/gym) groups 156 of them into 13 families. A single baked oats card, for example, opens a choice of bases and toppings. Changing the combination updates the photo, ingredient weights, estimated nutrients and URL together. A friend can open the shared link directly on the selected variation.

[View the search screen](../media/tour/02-Find-a-recipe.jpg) · [Try baked oats with apple and walnut](https://mealmap-production-e78a907c.up.railway.app/recipes/gym-baked-oats-carrot-apple-walnut)

## 2. Adjust a portion

On [shakshuka](https://mealmap-production-e78a907c.up.railway.app/recipes/shakshuka), set the number of people to two, then adjust just the tomato weight. MealMap scales the ingredient list and recalculates the estimates. In **Start cooking**, the cook can move through the instructions one step at a time and start a timer on timed steps.

[See serving controls](../media/tour/03-Adjust-portions.jpg) · [See cooking mode](../media/tour/06-Cook-with-a-timer.jpg)

## 3. Plan the week

Sign in to keep a plan. Set the usual household size, time available to cook, meals per day, ingredients to avoid and personal preferences. A new account starts with an empty plan. Suggestions stay separate until the user adds or saves them.

| When you need to… | What MealMap does |
| --- | --- |
| Decide what to eat now | Suggests up to three compatible choices using time and remaining personal targets when available. |
| Review the week | Shows existing meals and proposed additions together. Change a dish or day before saving. |
| Compare a swap | Shows the difference in time, protein or estimated cost. A cost comparison needs prices. |
| Add a side dish | Keeps multiple dishes in one slot. The same recipe can appear only once per day. |
| Repeat a day | Copies compatible dishes to another date and reports what was skipped. |
| Cook once for several days | Splits a batch across dates. For example, prepare four portions and schedule two on Sunday and two on Tuesday. |
| Fill gaps | Keeps existing dishes and proposes additions for empty slots over one or seven days. |

[See the weekly planner](../media/tour/04-Plan-the-week.jpg) · [Read how a preview is saved](architecture.md#saving-a-week-safely)

## 4. Shop for what is missing

The list groups ingredients by grocery section. It combines the quantities required by every planned dish and subtracts pantry stock. Check off purchases, hide completed items, share a text list or export an English or Arabic CSV.

Enter pack sizes and prices to estimate the cost in Egyptian pounds. For example, buying 540 g in 500 g packs at EGP 20 each requires two packs and costs EGP 40. Missing prices remain visible, so the user can distinguish a partial estimate from the full cost. Prices come from the household.

[See the shopping screen](../media/tour/05-Shopping-list.jpg) · [Review a verified example](api.md#the-tomato-example)

## 5. Keep a personal diary

- Log a portion of a planned dish or add a quick entry for a food eaten outside the plan. Recent items make repeat entries faster.
- Compare planned and logged calories, protein, carbohydrates and fat. A custom entry can leave unknown values blank.
- Record water, weight, body measurements and activity. Activity records can also come from CSV, GPX or TCX files.
- Review weekly progress, logging streaks and monthly summaries. Set reminder times and opt into browser notifications on supported devices.

Nutrition values are estimates based on the quantities and ingredient information available. Filtering uses recorded ingredients and user preferences. Check the recipe and product labels for any ingredients you need to avoid.

## 6. Account tools and support

| Access | What is available |
| --- | --- |
| Account holder | Manage preferences, favorites, recipe feedback, recovery key, password and account deletion. |
| Catalog editor | Maintain bilingual recipes, ingredient records, photos and cooking instructions. Revision checks protect against conflicting edits. |
| Support administrator | Review hourly page views, filter support tickets, update their status and export reports. Page views count visits to screens, so one person can generate multiple views. |

Photo search uses a server-side image classifier to suggest labels and recipes for review. Voice input depends on browser support. Neither flow automatically records a meal.

[Deployment and service availability](testing.md#live-site-checks) · [Return to the project](../README.md)
