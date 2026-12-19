# MealMap

MealMap is a bilingual meal planner built by a six-person team around a familiar question in Egyptian kitchens: what should we cook this week, and what do we need to buy?

[**Browse the recipes**](https://mealmap-production-e78a907c.up.railway.app/recipes) · [**Try lemon ful medames**](https://mealmap-production-e78a907c.up.railway.app/recipes/ful) · [**Open the weekly planner**](https://mealmap-production-e78a907c.up.railway.app/)

![MealMap, an Arabic and English meal planner, with lemon ful medames](screenshots/mealmap-cover.jpg)

## Try it in one minute

1. Open the [gym collection](https://mealmap-production-e78a907c.up.railway.app/gym) and find **Baked oats**. Change the base or topping. The image, ingredients and nutrition values update with the selection.
2. Open [lemon ful medames](https://mealmap-production-e78a907c.up.railway.app/recipes/ful). Change an ingredient weight and see the recipe totals update. Use the language switch to read the same recipe in Arabic.
3. Sign in to plan meals across the week. Open **Shopping list** to see the combined ingredient quantities, check off items, or export a CSV.

Recipe browsing and direct recipe links work before sign-in. Each saved recipe variation has its own shareable URL.

## Inside the app

| Browse recipes in English | Cook from the Arabic recipe | Shop from the plan |
| --- | --- | --- |
| [![English recipe collection with filters and dish photos](screenshots/01-recipe-catalog.jpg)](screenshots/01-recipe-catalog.jpg) | [![Arabic recipe page for lemon ful medames with ingredient weights and cooking steps](screenshots/02-egyptian-recipe-ar.jpg)](screenshots/02-egyptian-recipe-ar.jpg) | [![A sample shopping list split by grocery section, with quantities for each ingredient](screenshots/03-shopping-list.jpg)](screenshots/03-shopping-list.jpg) |

The catalog contains **398 recipes**, including **156 gym recipes**. The shopping screenshot uses a sample household plan.

## How it works

The **React** interface supports English and right-to-left Arabic. A **Python / FastAPI** backend reads recipe ingredients and serving weights, calculates estimated nutrition, and aggregates ingredients across the weekly plan. If the same ingredient appears in two recipes, its quantities are combined in the shopping list. **SQLite** stores accounts, plans and shopping data. The application runs on **Railway**.

This repository is the project's public showcase.
