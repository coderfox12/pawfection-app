# Test logic – what happens when, and when which food is added

This file describes the rules of the guided test, based on the vet literature.
The app follows these rules. It does **not** diagnose: a vet checks the plan and the result.

Numbers marked *study rule* come from a published study. Numbers marked *our rule* are our own choice, built from several sources, and not tested in dogs. A vet should confirm them.

## 1. The big picture

The only proven way to find a food allergy in dogs is:

1. **Elimination diet** for at least 8 weeks.
2. **Provocation:** the old food comes back. If the dog gets worse within 14 days, and better again on the diet, it is a food allergy.
3. **Single ingredients:** test one ingredient at a time to build the list.

Blood, saliva, hair and skin tests do not work for food allergy (Mueller & Olivry 2017; Bernstein et al. 2019; Sofou et al. 2026).
Improvement alone proves nothing: about 1 in 3 dogs that improve on the diet does not relapse on the old food (Matricoti & Noli 2018; Sofou et al. 2024).

```mermaid
flowchart TD
    A[Check: warning signs?] -->|yes| A1[See a vet now. No home test.]
    A -->|no| B[Vet rules out fleas, mange, infections]
    B --> C[Switch to the diet<br/>5–7 days, does not count]
    C --> D[Elimination diet<br/>protein + side + premix<br/>daily diary]
    D --> E{Itch below 2?<br/>weekly mean, from week 5}
    E -->|not by week 8| E1[Probably no food allergy.<br/>Back to the vet.]
    E -->|yes, and 14 days without itch drugs| F[Provocation:<br/>old food back, up to 14 days]
    F -->|no relapse| F1[No food allergy]
    F -->|relapse| G[Back to the diet<br/>until itch below 2 again]
    G --> H[Food allergy confirmed]
    H --> I[Single-ingredient loop]
    I --> J[Result list + vet report]
    J --> K[Long-term recipe<br/>with nutrient check]
```

**Food is only added in two places:** the provocation (the whole old food) and the single-ingredient loop (one ingredient at a time). Everything else is the pure diet.

## 2. Before the diet

- **Warning signs → vet now, no home test:** swelling of face or throat, hives all over the body, collapse, breathing problems, blood in stool, watery diarrhoea, weight loss, vomiting more than once a week, puppy, pregnant dog, chronic disease.
- **Vet work-up first, in this order:** fleas, then mange, then skin and ear infections (ICADA, Hensel et al. 2015).
- **Food history:** everything the dog has eaten. Food, treats, chews, table scraps, supplements, flavoured medicines.
- **Baseline:** 7 days of diary before the diet, with at least 5 valid entries. *our rule*

## 3. Choosing the diet

- **One protein + one side the dog has never eaten.** Example: horse + millet.
- Avoid related species. Example: no lamb or venison after beef, no duck or turkey after chicken. *study rule (lab data), clinical proof is weak*
- **Premix from day 0.** Protein + side alone is not a complete food. 95 % of home recipes miss at least one nutrient (Stockman et al. 2013). The premix only has protein-free minerals, vitamins and oil (for example calcium carbonate, zinc and copper sulfate, potassium iodide, synthetic vitamins, choline chloride, plant or algae oil). No liver, yeast or gelatin. A vet nutritionist must approve it.
- **Packs from other makers are a risk.** 33–83 % of "single protein" foods for elimination diets contain ingredients that are not on the label (Olivry & Mueller 2018). Partner packs need a lab test per batch.
- Buy fresh packs, store them closed and indoors (storage mites can cause false reactions).

## 4. Elimination diet (week 1–8)

- Only protein + side + premix. Nothing else. Also no flavoured medicines or chews.
- **Daily diary** at a fixed time, about the last 24 hours (see section 7).
- **Check-ins:** day 21, day 35, day 56.
- **Remission** = weekly itch mean below 2.0 (PVAS). *study rule*
  - About 50 % of allergic dogs are better by week 3, over 80 % by week 5, over 90 % by week 8 (Olivry et al. 2015).
  - Remission can be reached before week 8. Then the provocation can start early.
- **No remission by week 8:** probably no food allergy. This is a result, not a failure. Back to the vet.
- **Itch drugs** are allowed at the start (short protocol). Before the provocation the dog must be **14 days free of prednisolone or oclacitinib**, 56 days after lokivetmab or depot steroids (Favrot et al. 2019; Fischer et al. 2021).

## 5. Provocation (up to 14 days)

- The **whole old food** comes back, including old treats.
- 9 % of dogs react on day 1, 50 % by day 5, 90 % by day 14 (Olivry & Mueller 2020). So we watch for 14 days.
- **Relapse (skin)** = daily itch at least 2.0 points above baseline **and** above 1.9, on **2 days in a row**. *study thresholds, 2-day rule is ours*
- **Relapse (gut)** = stool score 5 or more on 2 days in a row, or vomiting twice. *our rule*
- A relapse is first only a **"suspected"** result.
- **No relapse after 14 days → no food allergy.**
- **Relapse → stop the old food at once**, back to the diet until itch is below 2 again. Then the food allergy is confirmed.

This phase is where most owners drop out (Udraite Vovk et al. 2026). The app explains it from day 1 and shows why it matters.

## 6. Single-ingredient loop

```mermaid
flowchart TD
    S[Dog free of symptoms<br/>7 days below 2] --> N[Add next ingredient<br/>freshly cooked, up to 14 days]
    N --> R{Relapse?<br/>2 days in a row}
    R -->|no, 14 days| OK[Tolerated<br/>may stay in the bowl]
    R -->|yes| BAD[Suspected: not tolerated<br/>stop at once]
    BAD --> REC[Pure diet until<br/>7 days below 2]
    REC --> REP[Repeat once.<br/>2nd relapse = confirmed]
    OK --> Q{More ingredients?}
    REP --> Q
    Q -->|yes| S
    Q -->|no| RES[Result list]
```

- **Order:** first what the dog really ate before. Then the most common allergens: beef (34 %), dairy (17 %), chicken (15 %), wheat (13 %) (Mueller et al. 2016).
- **Up to 14 days per ingredient**, not a fixed 14 days. A relapse stops the test at once.
- **Before every new ingredient:** 7 symptom-free days (Udraite Vovk et al. 2026).
- **Repeat every positive once.** In the only placebo study, 6 of 12 dogs "reacted" to a placebo (Sofou et al. 2026).
- A relapse on day 1 is marked "early, uncertain".
- Most allergic dogs react to more than one ingredient (64 %, Jeffers et al. 1996). So "avoid chicken" is usually not the whole answer.

**Open question for the vet:** may tolerated ingredients stay in the bowl while the next one is tested? It makes the diet more varied, but the literature does not say if it is better.

## 7. Diary and measuring

- **Itch:** a vertical slider **without numbers**, saved as 0.0–10.0 (PVAS, Hill et al. 2007; Rybnicek et al. 2009). Normal is below 2.0, mild is below 3.6. Itch includes scratching, licking, chewing, rubbing, head shaking, scooting.
- **Hide the old values** while the owner enters today's value. Show the chart after.
- **Stool** as an event: Purina scale 1–7 with pictures, blood or mucus yes/no.
- **Vomiting** as an event.
- **Weekly:** skin signs (redness, fresh scratches, smell, greasy skin) yes/no, ear signs yes/no, weight.
- **Weekly mean** counts only with at least 4 of 7 days. Missing days are never filled in.
- **No total score.** Skin and gut are judged separately. Changes below 2 points are not called better or worse.
- **Events with a date:** diet slips, itch drugs (start, end, dose), infections, missed flea protection, shampoo, travel. Weeks with these events are marked and not used for decisions.

## 8. Slips during the diet

- Log it: what, how much, when.
- Watch for 14 days. The test continues.
- No relapse → nothing changes.
- Relapse → the slip ingredient is noted. It counts as an unplanned provocation.

## 9. Result

- List per ingredient: **tolerated**, **not tolerated**, **not tested**.
- PDF report for the vet: plan, phases, diary chart, events, result list.
- Long-term recipe only from tolerated ingredients, with a nutrient check (FEDIAF 2025).

## 10. How long it takes

- Until "food allergy yes/no": about **11–15 weeks** (switch, 8 weeks diet, provocation, back to diet).
- Full ingredient list: about **5–8 months**, depending on the number of ingredients and relapses.

## 11. What the app must never say

- "Your dog has a food allergy" – only the vet says this.
- "Safe" for a food – we say "tolerated in the test".
- That a blood, saliva, hair or skin test can replace the diet.
- That improvement on the diet alone proves an allergy.

## Main sources

- Hensel et al. 2015, ICADA guideline – https://doi.org/10.1186/s12917-015-0515-5
- Olivry, Mueller & Prélaud 2015, CAT 1 (diet duration) – https://doi.org/10.1186/s12917-015-0541-3
- Mueller, Olivry & Prélaud 2016, CAT 2 (allergens) – https://doi.org/10.1186/s12917-016-0633-8
- Mueller & Olivry 2017, CAT 4 (tests) – https://doi.org/10.1186/s12917-017-1142-0
- Olivry & Mueller 2018, CAT 5 (mislabelled foods) – https://doi.org/10.1186/s12917-018-1346-y
- Olivry & Mueller 2020, CAT 9 (provocation timing) – https://doi.org/10.1186/s12917-020-02379-3
- Olivry et al. 2018, COSCAD'18 (itch thresholds) – https://doi.org/10.1186/s12917-018-1569-y
- Udraite Vovk et al. 2026 (provocation, relapse rule) – https://doi.org/10.3389/fvets.2026.1767167
- Sofou et al. 2026 (placebo reactions) – https://doi.org/10.1111/vde.70041
- FEDIAF Nutritional Guidelines 2025 – https://europeanpetfood.org/wp-content/uploads/2025/09/FEDIAF-Nutritional-Guidelines_2025-ONLINE.pdf

Most core numbers come from older reviews (2015–2020) or small studies. The CAT series was sponsored by Royal Canin. A vet must check these rules before real users follow them.
