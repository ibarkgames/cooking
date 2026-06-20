# Instructions — Weekly Cooking List Workflow

This file defines the repeatable process for generating a weekly meal plan for this family. Follow these steps in order each time a new weekly list is requested.

---

## Prework (done by the user, not part of this process)

1. The user starts a conversation and points Claude to this `D:\Cooking` folder, asking for the next week's plan, and states how many lunches and dinners are needed this week (default, if not specified: 4 lunches + 5 dinners).

---

## Process

1. **Read this file (`instructions.md`) first.**

2. **Read `context.md`** to refresh on the family's situation, dietary requirements, taste profile, kitchen setup, and shopping pattern. Pay special attention to anything marked as currently in flux (e.g. tolerance trials) — don't assume static facts that may have changed; check with the user if anything seems out of date.

3. **Read `recipes.md`** to see the full known recipe pool: every recipe tried or added so far, with status, tags, and notes.

4. **Check the previous 2 weeks of cooking-list files** under `weekplan\<year>\weekXX.md` (e.g. `weekplan\2026\week24.md`, `weekplan\2026\week23.md`, or whatever the prior two are — note a 2-week lookback may span a year boundary, e.g. week 1 of a new year should also check the last weeks of the previous year's folder) to identify which recipes were used recently. "Used" means the recipe appeared in that week's list file — it doesn't matter how many days the leftovers actually lasted.
   - Exclude these recently-used recipes from the candidate pool for this week, to avoid repetition.

5. **From the remaining (non-recently-used) known recipes**, select **at most 50%** of this week's planned meals from `recipes.md`.
   - Only select recipes rated `good` or `ok`. **Never select a recipe rated `not again`** — these are permanently excluded from selection.
   - If there aren't enough eligible known recipes to fill 50%, that's fine — it just means more new recipes are needed this week.

6. **Search Cookidoo.be for new recipe candidates** to fill the remaining slots, matching:
   - The family's taste profile (Italian/Mediterranean lean, openness to Hungarian and Venezuelan dishes, comfort-food register)
   - Dietary constraints (cow milk allergy — see `context.md` for current swap guidance; no broccoli; no shellfish, fish is fine)
   - Reasonable easy/medium difficulty — nothing overly ambitious for a weeknight unless explicitly tagged as a weekend-batch candidate

7. **Build the week's meal list** using the lunch/dinner counts stated by the user in prework (default: 4 lunch-style meals + 5 dinner-style meals), based on the family's established lunch/dinner rhythm (see `context.md`). The split between weeknight and weekend-batch meals within that count is a judgment call based on the week's total, unless the user specifies otherwise.

8. **Present new recipe candidates to the user before finalizing.** For each *new* recipe (not already in `recipes.md`), show:
   - Title
   - Cookidoo link
   - Short description
   - Wait for the user's validation. If they don't accept one or more, adjust and re-propose rather than proceeding.
   - Known recipes being reused don't need re-validation — just list them as part of the plan.

9. **Add newly-accepted recipes to `recipes.md`**, with status `untried`, and the same structured fields as existing entries (see `recipes.md` for the format).

10. **Create the week's cooking list file** at `weekplan\<year>\weekXX.md`, where `<year>` is the current year and `XX` is the current ISO week number (e.g. `weekplan\2026\week26.md`). Confirm the year and week number rather than assuming — create the year folder first if it doesn't exist yet. The file should contain, per recipe:
    - Title
    - Cookidoo link only (no full ingredient breakdown per recipe — that lives in the aggregated list)

    Followed by **one aggregated shopping list** for the whole week, with duplicate ingredients merged into a single line (e.g. "Onions — 3 total"), excluding water, organized into these categories:
    - Vegetables & Herbs
    - Fruits
    - Meat & Fish
    - Dairy & Substitutes
    - Pantry & Dry Goods
    - Spices & Condiments
    - Other

---

## After Work (ongoing, not a one-time step)

Whenever the user has tried a recipe, they can report back a review. Update the corresponding entry in `recipes.md` with one of these statuses:

- **`good`** — happy with it, keep it in rotation
- **`ok`** — occasionally fine, lower priority than `good` but still eligible
- **`not again`** — permanently excluded from all future selection (see step 5)
- **`untried`** — default status for anything not yet cooked/reviewed

---

## Notes on Tags Used in `recipes.md`

- **Type:** `lunch` or `dinner` — which slot the recipe is meant for
- **Pace:** `weeknight` (quick, low-effort) or `weekend-batch` (longer cook, good for freezing/leftovers — generally recipes over ~1 hour total time, though use judgment over a strict cutoff)
- **Toddler note:** any required swap or adjustment to make the dish safe/appropriate for the son (e.g. "swap milk → oat milk", "hold back chilli sauce on his portion") — kept permanently per recipe so it doesn't need to be re-derived each week

---

*Last updated: 2026-06-20 (week 25)*
