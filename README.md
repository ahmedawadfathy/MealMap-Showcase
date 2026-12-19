[![MealMap — A week of meals. One shopping list. Plan, shop and cook in English or Arabic.](media/mealmap.jpg)](https://mealmap-production-e78a907c.up.railway.app/recipes)

<p align="center">
  <a href="https://mealmap-production-e78a907c.up.railway.app/"><strong>Open&nbsp;MealMap</strong></a> &nbsp; · &nbsp;
  <a href="https://mealmap-production-e78a907c.up.railway.app/recipes">Recipes</a> &nbsp; · &nbsp;
  <a href="https://mealmap-production-e78a907c.up.railway.app/gym">Gym&nbsp;recipes</a> &nbsp; · &nbsp;
  <a href="media/mealmap-tour.pdf">PDF&nbsp;tour</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-0B4036?style=flat-square&amp;logo=react&amp;logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-0B4036?style=flat-square&amp;logo=vite&amp;logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-0B4036?style=flat-square&amp;logo=python&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0B4036?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-0B4036?style=flat-square&amp;logo=sqlite&amp;logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0B4036?style=flat-square&amp;logo=docker&amp;logoColor=white">
  <img alt="Railway" src="https://img.shields.io/badge/Railway-0B4036?style=flat-square&amp;logo=railway&amp;logoColor=white">
</p>

MealMap helps households plan a week of meals around Egyptian food. Choose from **398 recipes**, adjust quantities for the people eating, and get a shopping list that accounts for what you already have at home. The app opens in English. Use the globe button to switch to right-to-left Arabic at any point, even while cooking.

## Start with a recipe

<a href="https://raw.githubusercontent.com/ahmedawadfathy/MealMap-Showcase/main/media/mealmap-demo.mp4"><img align="right" width="29%" src="media/mealmap-preview.gif" alt="Shakshuka demo showing a change from one serving to two and the cooking timer"></a>

**1. Cook for two.** No account needed. Open [shakshuka](https://mealmap-production-e78a907c.up.railway.app/recipes/shakshuka), change the number of people from one to two and watch the tomato quantity go from 150 g to 300 g. Open cooking mode to follow the steps with a timer.

**2. Compare variations.** In the [gym collection](https://mealmap-production-e78a907c.up.railway.app/gym), choose baked oats and change a topping. Each of the **156 variations** across **13 recipe families** has its own photo, ingredient amounts, nutrition estimates and shareable link.

**3. Build a week.** Sign in when you want to save a plan. Review the suggested dishes, swap one for a quicker option and check what you need to buy.

[Watch or download the demo (14s MP4)](https://raw.githubusercontent.com/ahmedawadfathy/MealMap-Showcase/main/media/mealmap-demo.mp4) · [Explore the features](docs/features.md)

<br clear="all">

## A week in six screens

<a href="media/tour/01-MealMap.jpg"><img src="media/tour/01-MealMap.jpg" width="32%" alt="MealMap product overview"></a>
<a href="media/tour/02-Find-a-recipe.jpg"><img src="media/tour/02-Find-a-recipe.jpg" width="32%" alt="Find a recipe by name or ingredient"></a>
<a href="media/tour/03-Adjust-portions.jpg"><img src="media/tour/03-Adjust-portions.jpg" width="32%" alt="Adjust the portions for your household"></a>
<a href="media/tour/04-Plan-the-week.jpg"><img src="media/tour/04-Plan-the-week.jpg" width="32%" alt="Review the weekly plan"></a>
<a href="media/tour/05-Shopping-list.jpg"><img src="media/tour/05-Shopping-list.jpg" width="32%" alt="Check the combined shopping list"></a>
<a href="media/tour/06-Cook-with-a-timer.jpg"><img src="media/tour/06-Cook-with-a-timer.jpg" width="32%" alt="Follow one step at a time with a timer"></a>

[Open the six-page tour (PDF)](media/mealmap-tour.pdf) or select any screen to see it at full size.

## How much tomato should you buy?

We tested a plan for two people with [shakshuka](https://mealmap-production-e78a907c.up.railway.app/recipes/shakshuka), [koshari](https://mealmap-production-e78a907c.up.railway.app/recipes/koshari) and [fattoush](https://mealmap-production-e78a907c.up.railway.app/recipes/fattoush). The three dishes need **300 g + 160 g + 200 g** of tomato. With **120 g** already in the pantry, MealMap puts **540 g** on the shopping list and in the CSV export.

Logging half a serving in the personal diary leaves the household list unchanged. If the pantry runs out after you check off the tomato, the item reopens because the quantity you need has increased.

[Follow this example through the API](docs/api.md#the-tomato-example)

## Engineering

The React app and FastAPI service share one origin on Railway. SQLite stores the plan, personal diary and pantry separately. That separation lets someone change what they ate without rewriting the household's grocery list.

| Guide | What it covers |
| --- | --- |
| [System architecture](docs/architecture.md) | How a request moves from the browser to the planner and database |
| [Database diagram](docs/data-model.md) | How recipes, ingredient quantities and weekly purchases fit together |
| [API reference](docs/api.md) | The app's 70 API operations, access rules and example responses |
| [Test results](docs/testing.md) | What we tested locally, what we checked online and where coverage stops |

**Verification** &nbsp; 74 Python tests passed · 4 JavaScript tests passed · 14 browser runs passed · Production build passed

## Team

| Team member | Area |
| --- | --- |
| Ahmed Awad | Database design and SQL |
| Ahmed Khalid | Data models and accounts |
| Ahmed Abdelmoez | Meal planning rules and validation |
| Ahmed Khalifa | Recipes and search |
| Ahmed Samy | Weekly planning |
| Ahmed Kamal | Shopping list and integration |

This public repository contains the product tour, diagrams and technical documentation. The application source code is private.
