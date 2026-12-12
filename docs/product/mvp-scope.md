# Product scope – step 1: the guided test

> **For the presentation we build the demo first:** see [demo-mode.md](demo-mode.md).
> This file describes the full product idea. Use it as a guide for how a real version would work.

Goal: an owner can run the whole test with the app and ends with a list of safe ingredients and a report for the vet.

Background: [PROJECT_KNOWLEDGE.md](../../PROJECT_KNOWLEDGE.md), sections 5 and 11.

## User journey

| Phase | Duration | What the owner does in the app |
|---|---|---|
| Onboarding | Day 1 | Creates an account and a dog profile. Scans the old food. Gets a test plan (one new protein + one new side). Gets links to the partner packs. |
| Elimination | Week 1–8 (56 days) | Feeds only the two ingredients. Fills in the diary every day (about 30 seconds). Scans each new pack. |
| Reintroduction | From week 9 | One ingredient comes back every 14 days. Keeps filling in the diary. |
| Result | After the last ingredient | Sees the list: safe / not safe. Downloads the vet report. Is offered the app plan (and later the food box). |

## Screens (tabs from the presentation)

### Today
- Big status: “Day 17 of 56”, current phase, current ingredients (“Horse. Nothing else.”).
- Progress bar across the phases.
- Status of yesterday’s diary (“Yesterday is logged – Itching: mild”).
- Actions: “Fill in today’s diary”, “Scan a new pack”.

### Diary
- Daily entry in about 30 seconds: itching, ears, stool, other symptoms, extra food given (yes/no), note, optional photo.
- History per day and per phase.

### List
- Ingredients with status: **safe**, **not safe**, **in test**, **not tested yet**.

### Report
- Summary of the test for the vet as a PDF: dog, plan, phases, diary trends, result list.

## Features – must have (MVP)

- [ ] Account and login
- [ ] Dog profile (name, age, weight, breed, known reactions)
- [ ] Scan old food / packs by barcode → ingredients
- [ ] Test plan: choose a new protein and a new side the dog has not eaten (rules checked by a vet)
- [ ] Phase logic: 56 days elimination, then one ingredient every 14 days
- [ ] Daily diary (about 30 seconds)
- [ ] Daily reminder notification
- [ ] Result list (safe / not safe)
- [ ] Vet report (PDF)
- [ ] Links to partner packs in the shop (affiliate)
- [ ] Clear note: “Pawfection does not diagnose.”

## Later (not in the MVP)

- Payment for the €69 test and the €5/month plan inside the app
- Vet accounts (vet checks the plan in the app)
- Step 2: recipe suggestion and configurator with nutrient check; failed ingredients stay locked
- Food box subscription
- More languages and markets (Austria, Switzerland, Benelux)

## First draft of the data model

| Table | Main fields |
|---|---|
| `profiles` | id (= auth user), name, created_at |
| `dogs` | id, owner_id, name, birth_date, weight_kg, breed |
| `ingredients` | id, name, type (protein / side / extra) |
| `products` | id, barcode, name, maker, shop_url |
| `product_ingredients` | product_id, ingredient_id |
| `food_history` | dog_id, product_id or ingredient_id, source (scan / manual) |
| `test_plans` | id, dog_id, protein_id, side_id, start_date, status |
| `test_steps` | id, test_plan_id, type (elimination / reintroduction), ingredient_id, start_date, end_date, result (tolerated / reaction / open) |
| `diary_entries` | id, dog_id, date, itching (0–3), ears (0–3), stool (0–3), other_food (bool), note, photo_path |
| `reports` | id, test_plan_id, created_at, file_path |

Every table with dog data needs Row Level Security: owners only see their own dogs.
