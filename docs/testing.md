[MealMap](../README.md) / Verification

# Test results

**19 December 2026** · We built a fresh checkout using the locked frontend dependencies and ran the automated suites locally with isolated data and test accounts. We also checked the public site without signing in.

| Check | Result | Scope |
| --- | ---: | --- |
| Python | **74 / 74** | Unit and integration tests across ten modules |
| JavaScript | **4 / 4** | Serving calculations, incomplete nutrient data, filtering and ranking |
| Browser | **14 / 14** | Five browser suites across English and Arabic layouts |
| Production build | **Passed** | The JavaScript and CSS files matched the live deployment byte for byte. |

The build reported two non-blocking warnings about `use client` directives in Lucide React. The compiled application was used for browser testing.

## Python coverage

| Test area | Cases passed |
| --- | ---: |
| Upgrades and compatibility | 19 |
| Kitchen workflows | 12 |
| Daily workflows | 11 |
| Local preview | 7 |
| Meal planning service | 7 |
| Database | 6 |
| Object models | 6 |
| Cross-module test cases | 2 |
| Push notifications | 2 |
| Welcome flow | 2 |
| **Total** | **74** |

The Python suite includes earlier repository and model tests alongside the web application tests.

## Browser coverage

Each run covers one suite at one viewport width and starting configuration. Widths are in CSS pixels.

| Suite | Configurations | What passed |
| --- | --- | --- |
| Recipe links | Arabic 375, English 1280 | Public recipe pages, gym filters, variations, photos, weight changes, calorie updates, copying links, navigation and sign-in prompts |
| Meal planning | Arabic 375, English 1280 | Personal suggestions, filters, adding to a slot, custom batch weights, repeated-date rejection and planning across two weeks |
| Daily workflow | Arabic 375, English 1360 and 320 | Plan previews, swaps, quick logging, shopping, timers and language switching within dialogs |
| Language selection | Fresh browser 1280, previous default 320, blocked storage 375 | English on first visit, both text directions, scroll access, unchanged form entries and saved choices when storage is available |
| Application walkthrough | Arabic 375 and 768, English 1360 and 320 | Account and profile flows, recovery, layout checks, support tickets and administrator views using synthetic records |

## A cross-check from plan to CSV

We ran the [tomato example](api.md#the-tomato-example) through the API with a temporary account. These observations cover both the normal path and changes after saving.

| Action | Observed result |
| --- | --- |
| Plan shakshuka, koshari and fattoush for two | One combined tomato row of 660 g |
| Add the same dish to a different slot on that day | `409 duplicate` |
| Try to save an earlier preview after changing the plan | `409 plan_changed` |
| Log half a portion in the personal diary | The household still needs 660 g |
| Set pantry stock to 120 g | The list and exported CSV both show 540 g |
| Check the item, then reduce stock to zero | The 660 g row reopens |

## Live site checks

- The [home page](https://mealmap-production-e78a907c.up.railway.app/), [catalog](https://mealmap-production-e78a907c.up.railway.app/recipes), [gym collection](https://mealmap-production-e78a907c.up.railway.app/gym) and linked recipe pages returned HTTP 200.
- The [health check](https://mealmap-production-e78a907c.up.railway.app/api/health) reported success. All 398 recipes, including 156 gym variations, matched the fresh build. Ingredient labels and nutrient records also matched.
- All 398 dish photos loaded, decoded successfully and matched the corresponding files in the project. Each photo had distinct file contents.
- The site opened in English with an Arabic browser locale. Switching to Arabic and back worked on the welcome page, public recipe pages and in cooking mode.
- Google sign-in configuration was present. A fresh Google sign-in and delivery of external notifications were outside this review.
- Email verification and email recovery were disabled at the time of the check. The application also supports a recovery key.

## How to check it yourself

Open [shakshuka](https://mealmap-production-e78a907c.up.railway.app/recipes/shakshuka) in a signed-out browser. Change from one person to two and check that the tomato quantity doubles. Open a baked oats variation in the gym collection and copy its link. In a new tab, verify the same photo, ingredients and selected variation appear. Switching language should preserve the recipe.

[Product guide](features.md) · [System architecture](architecture.md) · [Project overview](../README.md)
