# Test logic – what happens when, and when which food is added

This file describes the rules of the guided test, based on the vet literature.
The app follows these rules. It does **not** diagnose: a vet checks the plan and the result.

**Labels**
- *study* – the rule or number is in a published study.
- *borrowed* – the number comes from another field (for example atopic dermatitis drug trials or human itch diaries).
- *our rule* – our own choice. Not tested in dogs. **A vet must confirm it.**

**Status:** checked on 2026-12-12 by three independent reviews (two fact-checks against the full texts, one edge-case review). See [docs/research/](../research/). **Not yet checked by a vet.** No real dog should follow these rules before that.

---

## 1. The big picture

The reference standard for food allergy in dogs is (Hensel et al. 2015; Olivry & Mueller 2020):

1. **Elimination diet** until the signs are clearly better (usually 5–8 weeks, at most 13).
2. **Provocation:** the old food comes back. If the dog gets worse within 14 days, and better again on the diet, a food allergy is likely.
3. **Single ingredients:** one ingredient at a time, to build the list.

- Blood, saliva and hair tests cannot diagnose food allergy (Mueller & Olivry 2017; Udraite Vovk et al. 2019; Bernstein et al. 2019). A vet may use a patch test to help pick diet ingredients (Mueller & Olivry 2017), but it does not replace the diet.
- Improvement alone proves nothing. In two small studies (22 and 19 dogs), about 1 in 3 dogs that improved on the diet did not relapse on the old food (Matricoti & Noli 2018; Sofou et al. 2024).
- Owner-run challenges are not blind. In the only placebo study, 6 of 12 dogs "reacted" to a placebo at least once, about 1 in 4 placebo challenges (Sofou et al. 2026). So every result is "seen in the test", never a final proof.

```mermaid
flowchart TD
    A[Intake: warning signs?] -->|yes| A1[See a vet. No home test.]
    A -->|no| B[Vet work-up:<br/>fleas, mites, infections,<br/>gut work-up if gut signs]
    B -->|vet OK recorded| BL[Baseline diary 7 days]
    BL --> C[Switch to the diet<br/>5–14 days, does not count]
    C --> D[Elimination diet<br/>protein + side + premix]
    D --> E{Clearly better?<br/>check from day 21}
    E -->|in remission| W[14 days without itch drugs<br/>and without slips]
    E -->|partly better at week 8| V1[Vet: extend to max 13 weeks,<br/>or provoke anyway]
    E -->|not better at week 8| V2[Vet: second diet or stop.<br/>Food allergy less likely.]
    V1 --> W
    W -->|still better| F[Provocation:<br/>old food back, up to 14 days]
    W -->|itch comes back| V3[Vet decides]
    F -->|no reaction| F1[No reaction to the old food<br/>in this test. Vet next.]
    F -->|reaction| G[Back to the diet<br/>max 28 days]
    G -->|back to diet level| H[Reaction seen and gone again.<br/>Vet confirms.]
    G -->|not back after 28 days| V4[Medical hold, vet]
    H --> I[Single-ingredient loop]
    I --> J[Result list + vet report]
    J --> K[Long-term recipe,<br/>approved by a vet nutritionist]
```

**In every phase**, emergency signs stop everything (section 9).

**Food is only added in two places:** the provocation (the whole old food) and the single-ingredient loop (one ingredient at a time). Everything else is the pure diet.

## 2. Before the diet

### Intake check
- **Emergency or vet first, no home test:** swelling of face or throat, hives, collapse, breathing problems, blood in stool, watery diarrhoea for more than 48 hours, vomiting more than once a day, not eating for more than 48 hours, weight loss, fever, lethargy. *our rule*
- **Only with a vet's approval:** puppies (under 12 months, giant breeds under 18 months), pregnant or nursing dogs, dogs with a chronic disease (for example kidney disease, pancreatitis, diabetes), dogs over 8 years (bloodwork first). A home diet for growth needs a vet nutritionist (Tufts). *our rule*
- **Chronic gut signs** (diarrhoea, vomiting for weeks) are not an exclusion. A vet first checks parasites and blood, then the test may start (Mueller & Olivry 2018). *study*
- **Seasonal itch** (worse in spring or summer): note it. Pollen can look like a relapse. The vet sees this in the report. *our rule*
- **Other pets** in the home: separate feeding, no shared bowls. *our rule*

### Vet work-up
- In this order: fleas, then mites (for example mange), then skin and ear infections (Hensel et al. 2015). *study*
- **Flea control continues during the whole test.** Use an unflavoured product (for example a spot-on), because many flea chews are flavoured with meat. *study (Hensel et al. 2015; VCA)*
- The app saves the vet's OK (name and date, or a photo of the note). Without it the report says "vet OK missing". *our rule*

### Food history
Everything the dog has eaten: food, treats, chews, table scraps, supplements, flavoured medicines, toothpaste, food used to hide pills.

### Baseline
- 7 days of diary before the diet, with at least 5 entries. *our rule*
- If the vet says "start now", the test can start without baseline. The report shows this. *our rule*
- If itch is already low (below 3.6) and there are no gut or ear signs, the app asks for the vet's reason to test. *our rule*

## 3. Choosing the diet

- **One protein + one side the dog has never eaten.** Example: horse + millet.
- **Related species are a risk.** Avoid lamb, goat and venison after beef or dairy. Avoid duck, turkey and fish after chicken. Horse is not guaranteed safe after beef. *study (lab data: Bexley et al. 2019; Olivry et al. 2022). Clinical proof is weak.*
- **Premix from day 0.** Protein + side alone is not a complete food. 95 % of home recipes from books and websites missed at least one nutrient (Stockman et al. 2013). *study*
  - The premix has only minerals, vitamins and one oil: for example calcium carbonate, zinc and copper sulfate, potassium iodide, selenium, vitamins A, D, E, B, choline chloride, refined oil or algae oil.
  - **Every item needs a carrier declaration.** Vitamins often come in gelatin, soy or corn carriers. *our rule*
  - **The oil dose stays the same from day 0.** Fatty acids can lower itch on their own and confuse the result (Udraite Vovk et al. 2026). *study*
  - No liver, yeast or gelatin.
  - **A vet nutritionist must approve the premix.**
- **The vet may choose a hydrolysed vet diet instead.** These were almost never mislabelled (Olivry & Mueller 2018). *study*
- **Packs from other makers are a risk.** In five small studies, 33–83 % of "novel" or "limited ingredient" foods contained ingredients that were not on the label (Olivry & Mueller 2018). It is unknown if this causes reactions. Partner packs get a lab test per batch, and the app logs the batch number of every pack. *our rule*
- **Dry food:** buy fresh bags, store closed and indoors. Storage mites can cause false reactions in mite-allergic dogs (Olivry & Mueller 2019). *study*

## 4. Switch (5–14 days)

- Move to the diet step by step over 5–7 days. These days do not count. *practice advice (Wilson & Datz)*
- Soft stool during the switch → switch may take up to 14 days. *our rule*
- **The dog refuses the food:**
  - More than 24 hours: tips (warm it, change texture). No toppers.
  - More than 48 hours, or any refusal in small dogs or diabetic dogs: vet.
  - Still refusing: restart with another protein or side, or a vet diet. *our rule*

## 5. Elimination diet (up to 8 weeks, at most 13)

- Only protein + side + premix. Nothing else. No flavoured medicines, chews or toothpaste.
- Daily diary (section 8). Check-ins on day 21, day 35 and day 56.

### When is the dog "clearly better"?
The skin and the gut are judged separately (section 8).

| Outcome | Skin rule | Gut rule |
|---|---|---|
| **Remission** | Weekly itch mean below 2.0, no new skin or ear signs that week. *our rule (normal PVAS range, borrowed from Rybnicek et al. 2009; Olivry et al. 2018)* | Weekly stool mean 3 or better on at least 6 of 7 days, no vomiting, no blood, stable weight, for 2 weeks. *our rule* |
| **Partly better** | At least 2 points and at least 50 % below baseline, but still 2.0 or more. *borrowed (≥50 %: CAT 1 studies; ≥2 points: Lewis et al. 2025)* | Stool at least 2 steps better, but not in remission. *our rule* |
| **Not better** | Less than that. | Less than that. |

- If the dog has skin **and** gut signs, both must be in remission. *our rule*
- **Ear-only dogs:** remission needs no ear episode for 4 weeks and a vet ear check. *our rule*
- About 50 % of food-allergic dogs are clearly better by week 3, over 85 % by week 5, over 95 % by week 8. Fewer than 5 % need up to 13 weeks (Olivry et al. 2015). *study* Gut signs often improve faster, within 2–4 weeks (Tufts). *practice advice*
- **The check starts on day 21.** Remission before week 8 allows an early provocation (Olivry et al. 2015). *study*

### At week 8
- **Remission** → go to the drug-free window.
- **Partly better** → the vet decides: extend up to week 13, or provoke anyway. Many dogs have food allergy and atopic dermatitis at the same time. They improve only partly. *study (Hensel et al. 2015)*
- **Not better** → "Food allergy is less likely." The vet decides: a second diet (other protein or a hydrolysed diet), or stop. *study (Olivry et al. 2015; VCA)*
- **Hard stop at week 13** → vet. *our rule*
- Weeks marked by events (section 8) do not count. The deadline moves by the same number of weeks, up to week 13. *our rule*

### The dog gets worse on the diet
- Itch at least 2 points above the dog's own level for 2 weeks, without a known slip → checklist: hidden food, other pet's food, pack batch, infection, season. Then vet.
- The diet protein, side or premix may itself be the problem. Option: restart with a different diet. The failed protein goes into the food history. *our rule*

### Itch drugs
- **Prednisolone** (vet-prescribed) may be used in the first 2–3 weeks to make the dog comfortable. *study (Favrot et al. 2019)*
- **Oclacitinib is less reliable for this.** In one study the short protocol found 95 % of allergic dogs with prednisolone, but only 63 % with oclacitinib (Fischer et al. 2021). *study*
- **Remission is only judged in the 14 days without itch drugs.** If the itch comes back in these 14 days, the dog is not in remission. *study (Favrot et al. 2019; Fischer et al. 2021)*
- **After lokivetmab or depot steroids:** wait at least 8 weeks before the provocation. *our rule (conservative). ICADA names at least 28 days for depot steroids before allergy tests.* The vet decides.
- **Steroid ear drops or skin creams** count as itch drugs: 14 days without them before the provocation. *our rule*

## 6. Provocation (up to 14 days)

### Before it starts
- Remission held in the last 14 days without itch drugs.
- No slip in the last 14 days. *our rule*
- **Diet level** = the mean itch (and stool) of the last 7 valid days. All relapse rules use this level, **not** the itchy level from before the diet. *our rule, following Udraite Vovk et al. 2026*

### What is fed
- The **whole old food**, in the same amounts as before, including the old treats. *study (Olivry & Mueller 2020)*

### Timing
- 9 % of dogs react on day 1, 21 % by day 2, 50 % by day 5, 90 % by day 14 (Olivry & Mueller 2020). Day-1 reactions are probably under-reported (Olivry & Mueller 2020; Shimakura & Kawano 2021). *study*
- **A day-1 reaction counts like any other.**

### What counts as a reaction
Stop the challenge if **any** of these happens:

| Sign | Rule | Label |
|---|---|---|
| Itch | At least 2.0 points above diet level, on 2 days in a row | +2 points: *study (Udraite Vovk et al. 2026)*. 2 days: *our rule* |
| Strong itch | At least 4 points above diet level on one day | *our rule* |
| Skin | New red patches, hives, or the owner says "clearly worse" | *study (Udraite Vovk et al. 2026; Sofou et al. 2026)* |
| Gut | Diarrhoea or vomiting: at least 2 times within 48 hours, or stool at least 2 steps worse than diet level on 2 days | Diarrhoea or vomiting as a sign: *study (Udraite Vovk et al. 2026)*. Numbers: *our rule* |
| Emergency signs | See section 9 | – |

- **A reading on day 13 or 14 that is above the line** → watch until day 16, to finish the 2-day rule. *our rule*
- A missing diary day neither confirms nor breaks a 2-day run. The next entry decides. *our rule*

### After the provocation
- **No reaction after 14 days** → "No reaction to the old food in this test." Food allergy is unlikely, but not ruled out: 14 days covers about 90 % of dogs. The vet decides the next step. *study*
- **Reaction** → stop the old food at once. Back to the pure diet.
  - Back at diet level (itch within 1 point of diet level, and gut normal) within **28 days** → "Reaction to the old food seen and gone again on the diet." The vet confirms. Then the single-ingredient loop.
  - Not back after 28 days → medical hold, vet. *our rule*

### The owner wants to skip the provocation
- Allowed, but the result says: "Improved on the diet. Food allergy not confirmed."
- The single-ingredient loop may still run. All its results are marked "lower certainty". *our rule*
- Many owners hesitate to bring back the old food (Udraite Vovk et al. 2026). The app explains from day 1 why this step matters.

## 7. Single-ingredient loop

```mermaid
flowchart TD
    S[Dog at diet level<br/>7 days, no rise, no new signs] --> N[Next ingredient<br/>plainly cooked, dose ramp over 4 days,<br/>then full portion, up to 14 days]
    N --> R{Reaction?<br/>same rules as provocation}
    R -->|emergency signs| EM[Emergency vet.<br/>Not tolerated, severe.<br/>Never re-test at home.]
    R -->|no, 14 days| OK[Tolerated in the test]
    R -->|yes| BAD[Reacted once<br/>stop at once]
    OK --> BACK[Remove it.<br/>Back to pure diet]
    BAD --> REC[Pure diet until diet level<br/>max 28 days]
    REC --> REP{Repeat once}
    REP -->|reacts again| TWICE[Reacted twice in the test]
    REP -->|no reaction| UNC[Uncertain. Vet decides.]
    BACK --> Q{More ingredients?}
    TWICE --> Q
    UNC --> Q
    Q -->|yes| S
    Q -->|no| COMBO[Final check: all tolerated<br/>ingredients together, 14 days]
    COMBO --> RES[Result list]
```

### Order
1. What the dog really ate before (from the food history).
2. Then common allergens. In older studies: beef 34 %, dairy 17 %, chicken 15 %, wheat 13 %, soy 6 %, lamb 5 % (Mueller et al. 2016). These numbers show what dogs were fed in the past, not the true risk. In newer blinded studies the rates were similar for all foods (Udraite Vovk et al. 2026; Sofou et al. 2026). *study*

### Before every ingredient
- 7 days at diet level: no itch rise of 2 or more, no new skin or gut signs. *study (Udraite Vovk et al. 2026)*
- This is relative to the dog's own level. A dog with atopic dermatitis does not need to be below 2. *study*
- Not reached within 28 days → medical hold, vet. *our rule*

### How much and how
- **Plainly cooked** (boiled, no seasoning), in the form it will be fed later. Portions may be frozen. *our rule (Sofou et al. 2026 boiled and froze the foods)*
- **Dose ramp:** small amounts on days 1–3, then the **full portion** from day 4, in every meal. The full portion is about the amount planned for the long-term recipe, at least about 1 g of ingredient protein per kg body weight per day. *our rule, based on Udraite Vovk et al. 2026: 60 % of reactions came only at the highest step (30 g protein per day). Median trigger dose 0.86 g per kg.* **The vet confirms the dose.**
- A tiny taste is not a test. It can give a false "tolerated".
- **Up to 14 days.** The two newest studies used 7 days. 14 days is the careful choice (Olivry & Mueller 2020). *study*

### After each ingredient
- **Tolerated → remove it again**, back to the pure diet before the next ingredient. All study protocols do this (Jeffers et al. 1996; Sofou et al. 2026; Udraite Vovk et al. 2026). About 10 % of reactions come after day 14. A kept ingredient could cause a late reaction that looks like a reaction to the next one. *study*
- **Reaction → repeat once** after recovery. Two reactions = "reacted twice in the test". This is still not blind proof (Sofou et al. 2026). *our rule*
- **Reaction, then no reaction in the repeat** → "uncertain". The vet decides: a third test, or avoid it. Never "tolerated". *our rule*
- **Emergency signs** → "not tolerated – severe". Never re-test this ingredient at home. *our rule*
- **A slip during a challenge** → the challenge is void. Recover, then test the same ingredient again. *our rule*
- Most allergic dogs react to more than one ingredient: 64 % in a small open study (Jeffers et al. 1996), 10 of 11 dogs in Udraite Vovk et al. 2026. *study*

### Final combination check
- At the end, all tolerated ingredients together for 14 days, as in the planned recipe. *our rule*

### Special results
- **Reaction to the old food, but no single ingredient reacts** → "Trigger not found." Possible reasons: an untested ingredient or additive, storage mites, or a too-small dose. The app lists the untested parts of the old food. The vet decides (for example: provoke with the old food again). *our rule*
- **4 or more reactions in a row** → pause, vet review. This can also be atopic dermatitis flaring. *our rule*
- **The owner wants to test 2 ingredients at once** → the app blocks it. If done anyway: a reaction marks both "reacted once", no reaction marks both "tolerated (tested together)". *our rule*

## 8. Diary and measuring

### Itch (daily)
- Same time every day, about the **last 24 hours**. *study (Forster et al. 2025)*
- A vertical slider **without numbers**, with the six PVAS descriptions next to it. Saved as 0.0–10.0 (Hill et al. 2007; Rybnicek et al. 2009). Numbers on the scale make owners less accurate (Rybnicek et al. 2009). *study* Before release we must check the original wording and the licence.
- Itch means: scratching, licking, chewing, rubbing.
- **Head shaking** and **scooting** are logged separately. They can come from the ears or the anal glands. *our rule*
- **The owner sees yesterday's value** while scoring. Owners who saw their old score agreed best with their own feeling (96 %, Young et al. 2019). *study*
- **One main rater**, chosen at baseline. Other people's entries are saved, but decisions use the main rater. A rater change is marked in the report. *our rule*
- Normal is below 2.0; normal-to-mild is below 3.6. These numbers come from atopic dermatitis drug trials, not from food trials. *borrowed (Rybnicek et al. 2009; Olivry et al. 2018)*

### Gut (as it happens)
- Each stool: Purina scale 1–7 with pictures, blood or mucus yes/no. Photo for scores 5 or worse. *our rule*
- Owner stool scores are rough: owners and vets agreed only fairly (kappa 0.38, Cavett et al. 2021). Single scores never decide anything. *study*
- Vomiting as an event, with "with retching or without".

### Weekly
- Skin signs (redness, fresh scratches, smell, greasy skin) yes/no.
- Ear signs (head shaking, ear scratching, smell, discharge, pain) yes/no.
- Weight on the same scale.

### Rules for the numbers
- A weekly mean counts only with at least 4 of 7 days. Missing days are never filled in. *borrowed (human itch diaries)*
- **No total score.** Skin, gut and ears are judged separately. A relapse in one of them counts. *study (Olivry et al. 2018; Udraite Vovk et al. 2026)*
- Changes below 2 points are not called better or worse. *our rule*
- A jump of 4 or more points from yesterday → "Are you sure?". *our rule*
- Entries can be fixed for 48 hours. Every change is saved. *our rule*
- Reminders never depend on how complete the diary is.

### Events (with a date)
Diet slips, itch drugs (start, end, dose), antibiotics, infections, missed flea protection, shampoo, travel, heat cycle, new pack batch.
- Weeks with a slip, a new infection or a drug change are marked. They are not used for decisions. *our rule*
- Weather and pollen are shown, never subtracted.

## 9. Situations that can happen in any phase

### Emergency (stop everything)
Swelling of face or throat, hives all over, collapse, breathing problems, vomiting many times within hours after a new food.
→ Stop the food. **Emergency vet now.** The food is marked "not tolerated – severe". It is never tested at home again. *our rule (acute reactions are rare but possible: Merck Veterinary Manual)*

### Medical hold (decisions paused, diet continues if possible)
Blood in stool, watery diarrhoea for more than 48 hours, repeated vomiting, not eating for more than 48 hours, weight loss over 10 % or a lower body score, lethargy, new infection, surgery, a new diagnosis, pregnancy.
- Weight loss over 5 % → the app recalculates the portion. *our rule*
- **The clock stops.** No relapse or remission is called during an untreated infection.
- Ask the vet for unflavoured medicines. Recovery diets and chewable tablets are food exposures.
- After steroids or oclacitinib, the drug rules apply again (section 5).
- Fed other food for more than 3 days → restart the elimination. *our rule*

### Slips
- Log what, how much and when.
- Watch for 14 days. The marked weeks do not count. The deadline moves, up to week 13.
- **A reaction after a slip** → the foods in the slip are "suspect". They are tested properly later in the loop. A slip is never a valid provocation: the dose and ingredients are unknown. *our rule*
- **No provocation within 14 days after a slip.**
- **3 or more slips, or 2 slips with a reaction, during the elimination** → "Test not valid." Coaching, then restart. *our rule*
- **Hidden sources:** other pets' food, rubbish, prey, children, dog sitters, guests, flavoured toys.

### Pause (holiday, kennel, dog sitter)
- Diet packs go along and the sitter logs → the test continues.
- The diet is broken for 1 day or more → slip rule.
- Off the diet for more than 7 days → restart the elimination (or restart the current ingredient test). *our rule*

### Running out of food
- A reminder 10 days before the packs run out.
- A substitute only with the same protein and side from a checked source. Otherwise it counts as a slip or a restart. *our rule*

### The owner stops
- State "stopped". Everything untested stays "not tested".
- The report shows the phase reached. The app advises talking to the vet before changing the food.

### The dog dies
- State "ended". All reminders stop. The report stays available.

### Restart
- New plan, new baseline. The failed diet protein goes into the food history. Old data is archived, not mixed.

## 10. Result

- List per ingredient: **tolerated in the test**, **reacted twice in the test**, **reacted once**, **uncertain**, **not tolerated – severe**, **suspect (slip)**, **not tested**.
- PDF report for the vet: plan, phases, diary charts, events, drugs, slips, missing days, rater changes, batch numbers, premix ingredients, vet OK, and the result list. All values are marked "owner-reported".
- **Long-term recipe** only from tolerated ingredients. A vet nutritionist approves it, checked against FEDIAF 2025 and NRC 2006. If that is not possible, the dog stays on the approved diet. *our rule*

## 11. How long it takes

These are estimates from our own rules. The app shows a live estimate from the planned number of ingredients.

- **Vet work-up** (treating fleas, mites, infections): often 2–8 weeks, before everything else.
- **Until the provocation result:** about **3–4 months** (baseline, switch, 5–8 weeks diet, 14 drug-free days, provocation, recovery). Longer after lokivetmab or depot steroids, or if the vet extends the diet.
- **Full ingredient list:** about **6–12 months** in total. Each tolerated ingredient takes about 3 weeks. Each reaction takes about 5–7 weeks (reaction, recovery, repeat).

## 12. What the app must never say

- "Your dog has a food allergy" or "Your dog has no food allergy". We say: "reaction seen in the test" or "no reaction in this test". Only the vet makes a diagnosis.
- "Confirmed" for anything the owner did alone.
- "Safe" for a food. We say "tolerated in the test".
- "Allergic to X" after a slip.
- That a blood, saliva or hair test can replace the diet.
- That improvement on the diet alone proves an allergy.

The fixed answer to "Is X safe?" is: the status from the list, plus "Ask your vet."

## 13. Privacy

- Photos: remove location data (EXIF).
- The owner can export and delete all data.
- The report is shared only after the owner agrees.
- No health data in logs or analytics.

---

## Sources

**Guidelines and reviews**
- Hensel et al. 2015, ICADA guideline – https://doi.org/10.1186/s12917-015-0515-5
- Olivry, Mueller & Prélaud 2015, CAT 1 (diet duration) – https://doi.org/10.1186/s12917-015-0541-3
- Mueller, Olivry & Prélaud 2016, CAT 2 (allergens) – https://doi.org/10.1186/s12917-016-0633-8
- Mueller & Olivry 2017, CAT 4 (tests) – https://doi.org/10.1186/s12917-017-1142-0
- Olivry & Mueller 2018, CAT 5 (mislabelled foods) – https://doi.org/10.1186/s12917-018-1346-y
- Mueller & Olivry 2018, CAT 6 (gut signs) – https://doi.org/10.1186/s12917-018-1656-0
- Olivry & Mueller 2019, CAT 8 (storage mites) – https://doi.org/10.1186/s12917-019-2102-7
- Olivry & Mueller 2020, CAT 9 (time to flare) – https://doi.org/10.1186/s12917-020-02379-3
- Olivry et al. 2018, COSCAD'18 (itch thresholds, from atopic dermatitis drug trials) – https://doi.org/10.1186/s12917-018-1569-y
- Merck Veterinary Manual, cutaneous food allergy – https://www.merckvetmanual.com/integumentary-system/food-allergy/cutaneous-food-allergy-in-animals

**Studies**
- Jeffers et al. 1996 (single-ingredient challenges, 25 dogs) – https://pubmed.ncbi.nlm.nih.gov/8755979/
- Hill et al. 2007 (PVAS) – https://doi.org/10.1111/j.1365-3164.2007.00616.x
- Rybnicek et al. 2009 (PVAS validation) – https://doi.org/10.1111/j.1365-3164.2008.00728.x
- Stockman et al. 2013 (home recipes) – https://doi.org/10.2460/javma.242.11.1500
- Matricoti & Noli 2018 (improvers without relapse) – https://doi.org/10.1111/vde.12680
- Bernstein et al. 2019 (hair and saliva kits) – https://pubmed.ncbi.nlm.nih.gov/30680834/
- Udraite Vovk et al. 2019 (saliva and blood tests) – https://pubmed.ncbi.nlm.nih.gov/30819419/
- Bexley et al. 2019 (chicken and fish cross-reactivity) – https://pubmed.ncbi.nlm.nih.gov/30378189/
- Favrot et al. 2019 (short protocol with prednisolone) – https://doi.org/10.1111/vde.12793
- Young et al. 2019 (showing previous scores) – https://doi.org/10.1111/vde.12761
- Fischer et al. 2021 (prednisolone vs oclacitinib) – https://doi.org/10.1111/vde.12940
- Cavett et al. 2021 (stool scoring by owners) – https://doi.org/10.1111/jsap.13283
- Shimakura & Kawano 2021 (early reactions) – https://doi.org/10.1111/vde.12953
- Olivry et al. 2022 (cross-reactivity across species) – https://pmc.ncbi.nlm.nih.gov/articles/PMC9804851/
- Sofou et al. 2024 (improvers without relapse) – https://doi.org/10.1111/vde.13247
- Forster et al. 2025 (24-hour PVAS) – https://pmc.ncbi.nlm.nih.gov/articles/PMC12420846/
- Lewis et al. 2025 (PVAS response) – https://pmc.ncbi.nlm.nih.gov/articles/PMC12097278/
- Sofou et al. 2026 (placebo-controlled challenges) – https://doi.org/10.1111/vde.70041
- Udraite Vovk et al. 2026 (single-protein challenges: dose, washout, time to flare) – https://doi.org/10.3389/fvets.2026.1767167

**Practice advice and standards**
- Tufts Petfoodology, elimination diet trials – https://vetnutrition.tufts.edu/?p=10207
- VCA, elimination-challenge diet trial – https://vcahospitals.com/know-your-pet/pet-health-articles/implementing-an-elimination-challenge-diet-trial-dog
- Wilson & Datz, Today's Veterinary Practice – https://todaysveterinarypractice.com/nutrition/diet-trial-to-identify-food-allergies-in-dogs-and-cats/
- FEDIAF Nutritional Guidelines 2025 – https://europeanpetfood.org/wp-content/uploads/2025/09/FEDIAF-Nutritional-Guidelines_2025-ONLINE.pdf

Most core numbers come from older reviews (2015–2020) or small studies (11 to 25 dogs). The CAT series was sponsored by Royal Canin. Several sources were only read as abstracts (see the fact-check reports). **A vet dermatologist and a vet nutritionist must check these rules before real users follow them.**
