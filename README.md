# Cooking Folder — Overview

This folder runs a small, repeatable system for weekly meal planning, built around Cookidoo.be recipes and a Thermomix TM6 kitchen. The goal: decide less, repeat what works, retire what doesn't.

## How to start

Open a new chat with Claude and point it at this folder. For example:

> "Check `D:\Cooking` and give me next week's meal plan. I need 4 lunches and 5 dinners."

or, to use the default split:

> "Check `D:\Cooking` for this week's cooking list."

Each request starts a fresh conversation with no memory of past chats, so Claude works purely from what's written in these files. If anything's changed since the files were last updated (new dietary note, new dislike, anything in flux), mention it at the start so the relevant file gets updated before planning.

## Files in this folder

| File | Purpose |
|---|---|
| `README.md` | This file — what the folder is and how to use it |
| `instructions.md` | The step-by-step process Claude follows to build a weekly plan. Read this first, every time. |
| `context.md` | The family's situation: household, routines, kitchen setup, shopping pattern, dietary requirements, taste profile. Kept up to date as things change. |
| `recipes.md` | The master list of every recipe tried or added so far, with type (lunch/dinner), pace (weeknight/weekend-batch), toddler-safety notes, and review status. |
| `weekplan\<year>\weekXX.md` | One file per week (year = e.g. `2026`, XX = ISO week number, e.g. `week25.md`), containing that week's chosen recipes (title + Cookidoo link) and one aggregated, categorized shopping list. |

## The weekly cycle, in short

1. Claude reads `instructions.md` → `context.md` → `recipes.md`.
2. It checks the last 2 weeks' cooking lists to avoid repeating recent meals.
3. Up to 50% of this week's meals come from existing recipes rated `good` or `ok` (never `not again`).
4. The rest are new candidates found on Cookidoo.be, presented for approval before anything is finalized.
5. Approved new recipes get added to `recipes.md` with status `untried`.
6. A new `weekplan\<year>\weekXX.md` is created with the week's recipes and a combined shopping list.

## After cooking

Once a recipe's been tried, report back in any chat (e.g. "the carbonara was good, the potato soup was just ok") and Claude will update its status in `recipes.md`:

- **`good`** — keep in rotation
- **`ok`** — fine occasionally, lower priority
- **`not again`** — permanently excluded from future weeks
- **`untried`** — default, not yet reviewed

---

*Last updated: 2026-06-20 (week 25)*
