# Demo mode – the main goal of this repository

**Goal:** In our next presentation we show live, for one dog, how the guided test works – with real inputs in the app.

- The app must **look and feel like a real app**.
- Publishing in the App Store or Google Play is **not planned** for now. It may never happen.
- So: everything we build serves the live demo first.

## Requirements

| # | Requirement | Why |
|---|---|---|
| 1 | Runs **without internet** (local demo data) | University Wi-Fi can fail during a presentation. |
| 2 | Runs in the **browser** (projector) and on a **phone** | Browser is the safe option on stage; a phone looks more real. |
| 3 | **No login** needed in the demo | No time to type passwords on stage. |
| 4 | **Time jump** to any day of the test | The real test takes about 4 months. The demo takes about 4 minutes. |
| 5 | **Reset** button | Every rehearsal and the real talk start from the same state. |
| 6 | Live inputs actually work | We type in the diary on stage, and the screen reacts. |
| 7 | No real purchases | “Buy” and “Order” buttons only show a confirmation screen. |
| 8 | Brand look from the presentation | Colours, fonts and the dog character, so the demo matches our slides. |

Demo controls (time jump, reset) are hidden from the normal screens, e.g. in a small panel opened by a long press on the logo.

## Demo dog: Bella

Taken from our presentations ([PROJECT_KNOWLEDGE.md](../../PROJECT_KNOWLEDGE.md)):

- Mixed breed, 4 years old, about 15 kg.
- Itching, ear infections and diarrhoea for two years.
- Known reactions reported by the owner: chicken, beef, potato.
- Test plan: **horse + millet** (elimination phase).
- Ingredients tested later: carrot, sweet potato, linseed oil (all tolerated), chicken (reaction).
- Final recipe idea for step 2: *Bella’s Mix* – horse 62 %, sweet potato 28 %, carrot 8 %, linseed oil 2 %.

## Demo script (about 4 minutes)

| Scene | Day | What we show | Live input |
|---|---|---|---|
| 1. Start | Day 1 | Create Bella’s profile. Scan her old food (simulated scan). The app finds chicken, rice and beef and picks **horse + millet**. It shows the two partner packs with a “Buy in shop” button. | Enter dog name, tap “Scan” |
| 2. Today | Day 17 of 56 | Home screen: “Elimination phase. Horse. Nothing else.” Progress bar. | – |
| 3. Diary | Day 17 | Fill in today’s diary in about 30 seconds: itching, ears, stool, extra food. | Tap the answers live |
| 4. Progress | Day 56 | Time jump. A chart shows the symptoms going down over 8 weeks. | Time jump |
| 5. Reintroduction | Week 9 on | One ingredient every 14 days: carrot ✓, sweet potato ✓, linseed oil ✓, chicken ✗ (itching goes up). | Time jump, one diary entry with a reaction |
| 6. Result | End | The list: what Bella can eat, and what she can’t. | – |
| 7. Vet report | End | Preview of the PDF report for the vet. | Tap “Create report” |
| 8. Outlook (step 2) | – | *Bella’s Mix* in the configurator. Failed ingredients are locked. Price per month. “Order this mix” shows a confirmation only. | Change one ingredient |

## Out of scope for the demo

- Real accounts, real payments, real shop orders
- Real barcode database (the scan returns prepared demo data)
- App Store / Google Play release
- Backend (Supabase) – only needed if we later want real accounts or shared data

## Brand (from the presentation – please confirm)

| Element | Value |
|---|---|
| Black | `#141414` |
| Yellow | `#FFD43B` |
| Light blue | `#8ECFF2` |
| Lilac | `#BBA6FF` |
| Orange | `#FF9A3C` |
| Cream | `#F4EFE6` |
| Headline font | Heavy, rounded display font (as in the slides) |
| Body font | Clean grotesk font (as in the slides) |
| Character | The Pawfection dog face with orange ears |

The exact colour codes and font names are estimates from the slides. Please replace them with the original values from our design files.
