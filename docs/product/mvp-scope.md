# Product scope – step 1: the guided test

> **For the presentation we build the demo first:** see [demo-mode.md](demo-mode.md).
> This file describes the full product idea. Use it as a guide for how a real version would work.

Goal: an owner can run the whole test with the app and ends with a list of ingredients tolerated in the test and a report for the vet.

Background: [PROJECT_KNOWLEDGE.md](../../PROJECT_KNOWLEDGE.md), sections 5 and 11.
Test rules: [test-logic.md](test-logic.md).

## User journey

| Phase | Duration | What the owner does in the app |
|---|---|---|
| Onboarding | Week 0 | Creates an account and a dog profile. Answers the warning-sign check. Vet rules out fleas, mange and infections. Scans the old food. Gets a test plan (one new protein + one new side + premix). Gets links to the partner packs. 7 days of baseline diary. |
| Switch | 5–7 days | Moves to the diet step by step. These days do not count. |
| Elimination | Up to 8 weeks (max 13) | Feeds only protein, side and premix. Fills in the diary every day (about 30 seconds). Logs slips and drugs. Ends in remission (held for 14 days without itch drugs), partial response or no response; the vet decides the next step. |
| Provocation | Up to 14 days | Feeds the old food again. Reaction → back to the diet until the dog is back at diet level → “reaction seen in the test”, vet confirms. No reaction → “no reaction in this test”, vet decides. |
| Single ingredients | About 3 weeks each | One ingredient at a time, dose ramp to a full portion, up to 14 days, then removed again. 7 days at diet level before each. Reaction → stop, recover, repeat once. |
| Result | After the last ingredient | Sees the list: tolerated / not tolerated / not tested. Downloads the vet report. Is offered the app plan (and later the food box). |

## Screens (tabs from the presentation)

### Today
- Big status: “Day 17 of 56”, current phase, current ingredients (“Horse. Nothing else.”).
- Progress bar across the phases.
- Status of yesterday’s diary (“Yesterday is logged – Itching: mild”).
- Actions: “Fill in today’s diary”, “Scan a new pack”.

### Diary
- Daily entry in about 30 seconds: itch slider without numbers (0–10), stool events (scale 1–7), vomiting, extra food given (yes/no), itch drugs, note, optional photo.
- Weekly: skin signs, ear signs, weight.
- Old values are hidden while the owner enters today’s value.
- History per day and per phase.

### List
- Ingredients with status: **tolerated in the test**, **reacted twice**, **reacted once**, **uncertain**, **not tolerated – severe**, **suspect (slip)**, **in test**, **not tested yet**.
- We never say “safe”: the test can miss things.

### Report
- Summary of the test for the vet as a PDF: dog, plan, phases, diary trends, result list.

## Features – must have (MVP)

- [ ] Account and login
- [ ] Dog profile (name, age, weight, breed, known reactions)
- [ ] Scan old food / packs by barcode → ingredients
- [ ] Test plan: choose a new protein and a new side the dog has not eaten (rules checked by a vet)
- [ ] Warning-sign check and vet work-up before the start
- [ ] Protein-free nutrient premix in the plan from day 0
- [ ] Phase logic as in [test-logic.md](test-logic.md): elimination, provocation, back to diet, single ingredients
- [ ] Reaction detection relative to the diet level (skin, gut, ears separately)
- [ ] Emergency stop and medical hold in every phase
- [ ] Pause, stop, restart and “ended” states
- [ ] Drug and slip log; marked weeks do not count
- [ ] Daily diary (about 30 seconds)
- [ ] Daily reminder notification
- [ ] Result list with the statuses above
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
| `test_steps` | id, test_plan_id, type (baseline / switch / elimination / provocation / recovery / single_ingredient), ingredient_id, start_date, end_date, result (tolerated / reacted_once / reacted_twice / uncertain / severe / void / open) |
| `diary_entries` | id, dog_id, date, created_at, rater, itch (0.0–10.0), note, photo_path |
| `stool_events` | id, dog_id, time, score (1–7), blood_or_mucus (bool) |
| `weekly_checks` | id, dog_id, week, skin_signs, ear_signs, weight_kg |
| `events` | id, dog_id, start, end, type (slip / drug / infection / other), details |
| `reports` | id, test_plan_id, created_at, file_path |

Every table with dog data needs Row Level Security: owners only see their own dogs.
