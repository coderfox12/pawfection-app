# Red-team review: test-logic.md as a state machine

Target: `docs/product/test-logic.md` (context: `mvp-scope.md`, `demo-mode.md`). No files edited.

Legend: **EB** = evidence-based (source given). **OP** = our proposal (no direct evidence, needs vet sign-off).

## 0. Implicit state machine (as written)

`WarningCheck -> VetWorkup -> Baseline(7d) -> Switch(5-7d) -> Elimination(<=8w) -> [Remission + drug washout] -> Provocation(<=14d) -> [Relapse] -> Dechallenge(until <2) -> Confirmed -> SI-loop(each: 7 symptom-free days -> challenge <=14d -> tolerated | suspected -> recover -> repeat once) -> Result -> Recipe`

Exits defined: warning signs at start, no remission by week 8, no relapse in provocation.
**Missing states:** Paused / Medical hold, Emergency stop, Inconclusive, Withdrawn (owner stops), Dog died, Restart-with-new-protein, Recovery-timeout. Many transitions below fall into these holes.

## Verified sources used

| Key | Source | URL |
|---|---|---|
| CAT1 | Olivry, Mueller, Prelaud 2015: >90 % remission by 8 w; <5 % needed up to 13 w | https://doi.org/10.1186/s12917-015-0541-3 |
| CAT9 | Olivry & Mueller 2020: 9 % flare day 1, 21 % by day 2, 50 % by day 5, 90 % by day 14; no standard protocol for amount, form (raw/cooked), escalation; day-1 flares under-reported | https://pmc.ncbi.nlm.nih.gov/articles/PMC7247231 |
| UV26 | Udraite Vovk, Widorn, Lehner, Mueller 2026: 11 dogs, 71 challenges, escalating 1/5/10/30 g protein; flare = PVAS +2, new lesions, or diarrhoea/vomiting; >=7-day washout; mean eliciting dose ~21 g (0.86 g/kg), 60 % reacted only at 30 g; mean time to flare 4.1 d; 6/11 dogs skin+GI, 1 GI only; **no placebo group**; owners declined repeats | https://doi.org/10.3389/fvets.2026.1767167 |
| ICADA15 | Hensel et al. 2015 diagnostic guideline (fleas, mites, infections first) | https://doi.org/10.1186/s12917-015-0515-5 |
| MERCK | Merck Vet Manual, cutaneous food allergy (elimination + challenge = reference standard; anaphylaxis is a rare comorbidity; beef, dairy, chicken, wheat, lamb) | https://www.merckvetmanual.com/integumentary-system/food-allergy/cutaneous-food-allergy-in-animals |
| VCA | VCA owner guidance: flavoured meds/toothpaste/chews break trial; if no improvement consider a **second trial with a different diet**; challenge: small amount of one ingredient each meal (~1 tbsp to 1/4 cup by size) | https://vcahospitals.com/know-your-pet/pet-health-articles/implementing-an-elimination-challenge-diet-trial-dog |
| COMP | Owner-compliance survey (2019): homemade trial diet must be formulated by a board-certified nutritionist; access to litter, garbage, prey breaks trials; GI signs resolve in ~6-8 w; only ~10 % of owners rechallenged | https://pmc.ncbi.nlm.nih.gov/articles/PMC6380261 |
| JEF96 | Jeffers et al. 1996: single-ingredient provocation, each protein tested separately; most dogs react to >1 | https://pubmed.ncbi.nlm.nih.gov/8755979/ |
| CATSM | Olivry & Mueller 2019 CAT storage mites: HDM/storage-mite cross-reactivity can confound challenges | https://bmcvetres.biomedcentral.com/track/pdf/10.1186/s12917-019-1880-2 |
| CAT2 | Mueller, Olivry, Prelaud 2016 (allergen frequencies) | https://doi.org/10.1186/s12917-016-0633-8 |
| CAT6 | Mueller & Olivry 2018: diet trial early in chronic vomiting/diarrhoea work-up | https://pmc.ncbi.nlm.nih.gov/articles/PMC6233561 |
| TUFTS | Tufts Petfoodology: 8-12 w for skin, 3-4 w for GI; vet diet or nutritionist-formulated; journal of slips | https://vetnutrition.tufts.edu/?p=10207 |
| PARTIAL | Practice review: 20-30 %+ of atopic dogs have concurrent AFR; if improvement <50 % extend trial or consider mixed AD+AFR | https://www.frontiersin.org/articles/10.3389/fvets.2025.1560806/full |

**Citation warnings (must fix before any vet review):**
- "Sofou et al. 2026, only placebo study, 6 of 12 dogs reacted to placebo" (doi 10.1111/vde.70041) could **not be verified** (publisher 403, no search hit). UV26, which the doc also cites, explicitly had **no placebo group**. Verify or drop the claim; the "repeat every positive" rule then needs a different justification (CAT9 states no standard protocol; repeat is still reasonable as OP).
- "Udraite Vovk 2026 (provocation, relapse rule)": UV26 uses a **single-observation** flare (PVAS +2 or lesions or GI signs), not a 2-day rule. The 2-day rule is correctly labelled "ours", but the source column should not suggest otherwise.
- "Sofou et al. 2024" (1 in 3 improvers do not relapse) exists (Vet Dermatol 35:418-431) but I could not open the abstract; check the exact number.

---

## A. Dog-related cases

| Case | Current rules | Problem | Proposed rule | Evidence |
|---|---|---|---|---|
| Dog refuses the diet | Nothing | Dead state. Switch phase is fixed 5-7 d. Owners abandon or add toppers (= slip). | Refusal >24 h (adult) -> tips (warm, texture), no toppers; refusal >48 h or any refusal in toy breeds/diabetics -> vet; switch phase may extend to 14 d; if still refusing -> Restart with other protein/side or vet hydrolysed diet. | Owner hesitancy when dog refuses the food is a known compliance barrier (COMP, MERCK review); thresholds OP |
| Weight loss on diet | Weight weekly, no threshold. Warning sign only at intake. | Home diets often under-dosed in energy; no stop. | Weekly weight vs start: >5 % loss -> recalc portion; >10 % loss or BCS drop -> vet, Medical hold. | OP (FEDIAF energy reqs as basis) |
| Vomits / diarrhoea from the switch | Switch days "do not count"; gut rule exists only in provocation | No GI safety rule in switch or elimination. | Any phase: blood in stool, watery diarrhoea >48 h, vomiting >2x/24 h, lethargy, not drinking -> vet now (Emergency/Medical hold). Mild soft stool in switch -> extend switch. | OP; red flags standard practice |
| Puppy / senior / pregnant / chronic disease | Excluded at intake only | No transition if dog becomes pregnant, gets diagnosed (CKD, pancreatitis, diabetes) mid-test, or a "puppy" not defined by age. Large-breed puppies need growth Ca/P; CKD dogs need protein/phosphorus restriction -> horse-heavy home diet unsafe. | Define puppy (<12 mo, <18 mo giant breeds). Any new diagnosis or pregnancy mid-test -> Medical hold, vet decides continue/stop. Senior >8 y: vet bloodwork before start. | OP; growth requirements per FEDIAF |
| Sick/injured mid-test, antibiotics, steroids, anaesthesia | Events "marked, weeks not used" | No Paused state; no rule on how many excluded weeks before the 8-week clock breaks. Post-op recovery diets / flavoured chewable antibiotics/NSAIDs are protein exposures. Systemic steroids mask provocation. | Medical hold state: diet continues if possible; clock frozen; on return: if steroid/oclacitinib given, washout rule applies again; if non-diet food was fed >3 d, restart elimination (OP). Ask vet for unflavoured drug forms. | Flavoured meds break trial (VCA, TUFTS); washout periods as in doc (Favrot 2019, Fischer 2021); rest OP |
| Dog dies | Nothing | Reminders keep firing; diary "missed". | Terminal state "Ended", stop all notifications, keep report exportable. | OP (UX/ethics) |
| Seasonal atopy flare (pollen) | Nothing (only listed events) | False positive in provocation/SI (flare from pollen), false negative in elimination (no remission). 20-30 %+ of atopic dogs have concurrent AFR. | Ask seasonality at intake; owner flags pollen weeks; avoid scheduling provocation/SI in known peak season if possible; positive needs dechallenge improvement + repeat (already). Seasonal history -> vet notes in report. | Concurrent AD common (PARTIAL); dechallenge criterion (CAT6 grading); scheduling OP |
| Flea infestation mid-test | "Missed flea protection" = event | No instruction; most chewable flea/tick products are flavoured (often meat) = protein exposure. | Mandate non-flavoured flea control (spot-on) from baseline; infestation -> treat, mark weeks, vet. | Flea control first (ICADA15); flavoured meds (VCA) |
| Ear infection / skin infection mid-test | Event, week excluded | Infections themselves itch -> fake relapse/no remission. Ear drops often contain steroids (itch drug). | Infection -> vet, Medical hold for decisions; steroid ear/skin topicals logged as itch drug with washout (OP 14 d). Relapse cannot be called while an untreated infection is present. | ICADA15 (infections confound); washout length for topicals OP |
| Heat cycle / pseudopregnancy | Nothing | Appetite and stool change; licking of vulva may be logged as itch. | Event type "heat"; vulvar licking excluded from itch instructions; decisions not blocked unless GI signs. | OP |
| Only GI signs | Gut relapse rule only in provocation; remission defined only by itch <2 | **Major gap.** GI dog has low itch at baseline -> "remission" is trivially true from day 1; no GI remission definition; and warning list (watery diarrhoea, vomiting >1/week, weight loss) **excludes** the typical GI patient at intake. Demo dog Bella (diarrhoea for 2 years) would be sent to the vet by the app's own rule. | Separate GI track: GI remission = stool score <=4 on >=6/7 days and <=1 vomit/week for 2 weeks (OP); GI trials 3-8 weeks (TUFTS, COMP); GI relapse relative to the dog's own remission stool level. Re-word intake: chronic GI signs -> vet work-up (parasites, bloods) first, then test allowed with vet ok. | CAT6, TUFTS, COMP; numbers OP |
| Only ear signs | Weekly ear yes/no | Recurrent otitis is a frequent and sometimes sole sign of CAFR, but no remission or relapse criterion for ears. | Ear score (head shaking, ear scratching, discharge, odour) daily or 2x/week; ear-only dogs: remission = no otitis episode 4 w + vet otoscopy (OP). | MERCK (otitis common in CAFR); criteria OP |
| Mixed signs | "Skin and gut judged separately" | Not defined whether relapse in either domain is enough, or how remission works if skin remits but gut not. | Remission requires all affected domains in remission; relapse = any domain meets its criterion. | UV26 flare definition = any of PVAS, lesions, GI |
| Partial improvement (itch 3-4, never <2) | Week 8 -> "probably no food allergy" | Wrong conclusion for mixed AD+AFR dogs. Absolute <2 target is a COSCAD normal-dog threshold, not a diagnostic remission rule. | If >=50 % drop from baseline but not <2: vet may extend to 10-13 w; provocation still possible with **relative** relapse rule (increase >=2 over the dog's diet-level mean). Result wording "partly food-related possible". | CAT1 (<5 % need up to 13 w); PARTIAL (50 % rule, mixed disease); Sofou 2024 critiques loose ">50 %" criteria -> vet decides |
| Improves then plateaus | Same as above | Same | Same | as above |
| Relapse during elimination without a known slip | Nothing | Could be hidden exposure, contamination (packs), storage mites, infection, atopy, or allergy to the new protein/side/premix. | Worsening >=2 over 2 weeks without event -> checklist (hidden foods, other pet food, pack batch, infection, season) -> vet; option Restart with different protein or vet hydrolysed diet. | Mislabelling (CAT5 in doc), storage mites (CATSM); restart OP |
| Anaphylaxis-like reaction on challenge (facial swelling, hives, collapse, vomiting within hours) | Warning signs only at intake. "Day 1 = early, uncertain" in SI loop. | **Safety hole.** No emergency stop during provocation or SI. Calling a day-1 reaction "uncertain" is backwards for acute IgE-type reactions. | Global Emergency state, any phase: these signs -> stop food, emergency vet now, ingredient marked "not tolerated - severe, do not re-test at home"; never repeat that ingredient at home. Day-1 *itch-only* may stay "early, uncertain". | Anaphylaxis is a rare but listed comorbidity (MERCK); early IgE reactions (CAT9); no-home-repeat OP |

## B. Owner-related cases

| Case | Current rules | Problem | Proposed rule | Evidence |
|---|---|---|---|---|
| Misses diary days | Weekly mean needs 4/7; missing days never filled | 2-day relapse rule undefined if the day between two high days is missing. Week-8 timeout vs excluded weeks undefined. | Missing day neither confirms nor breaks a run; next entry high -> prompt confirm. >=3 invalid weeks -> phase extended or vet. Safety prompts never depend on diary completeness. | OP |
| Enters wrong values | Nothing | Typos (10 instead of 1) trigger relapse. | Edit within 48 h with audit trail; jump >=4 points from yesterday -> "are you sure?" | OP |
| Changes rater / two owners disagree | `rater` field exists | PVAS is rater-dependent; switching raters mimics change. | One primary rater set at baseline; other entries stored but decisions use primary; rater switch flagged in report. | PVAS is owner-assessed (Hill 2007, Rybnicek 2009 in doc); rule OP |
| Slip (treat, stolen food, child feeds) | Log, watch 14 d, continue; relapse -> slip ingredient "noted" | (1) Elimination clock: is the slip week excluded? does week-8 timeout move? (2) A stolen sandwich has unknown ingredients -> "noted" ingredient is unreliable; one uncontrolled exposure is not a provocation (no dechallenge). (3) A slip in the 14 d before provocation contaminates the baseline. | Slip -> 14-day watch; slip weeks excluded; timeout extended accordingly (cap 13 w, then vet). Slip-reaction = "suspected, unplanned", never "not tolerated" without planned challenge. No provocation start within 14 d after a slip. | 14-day window (CAT9); compliance focus (COMP); rest OP |
| Multiple slips | No limit | Endless "continue" -> test never valid. | >=3 slips or >=2 slip-relapses in elimination -> "test not valid", coach, Restart. | OP |
| Owner lies / forgets | Daily "extra food yes/no" | Undetectable; report overstates certainty. | Report shows compliance stats (missing days, slips); results labelled "owner-reported". | OP |
| Pause (holiday, kennel, sitter) | Nothing | Kennel food = exposure; diary gap. | Paused state: if diet packs go along and sitter logs -> continue; if diet interrupted >1 d -> slip rule; >7 d off diet -> restart elimination (or restart SI step). | OP |
| Runs out of packs | Nothing | Substitution (other brand/protein) silently breaks the trial. | Stock reminder 10 d before empty; substitute only same protein+side verified source; otherwise = slip/Restart. | OP; mislabelling risk (CAT5) |
| Pack mislabelled / contaminated / recall | Partner packs lab-tested per batch | No path when a batch is found bad, or when relapse coincides with a new batch. | Log batch number per pack; relapse in elimination -> check batch; recalled batch -> weeks excluded, vet. | CAT5 (33-83 % mislabelled) |
| Wants to skip provocation | Not defined | Owner either quits or jumps to SI. Result would be over-claimed. | Allowed only as explicit "Skipped" path: result "improved on diet, food allergy not confirmed"; SI loop may still run but results labelled lower certainty. | Improvement without rechallenge = weak evidence (CAT6 grading; doc itself) |
| Wants to stop early | Not defined | No Withdrawn state. | Withdrawn: everything untested = "not tested"; report states phase reached; advise vet before changing diet. | OP |
| Wants to test 2 ingredients at once | Not allowed implicitly | Not enforced; no outcome rule. | Block in UI; if done anyway, a relapse marks both "suspected", no-relapse marks both "tolerated (combined)". | Each protein separately (JEF96) |
| Asks "is X safe?" | Never say "safe" | No answer template. mvp-scope goal text says "list of safe ingredients" - contradicts section 11. | Fixed answer: status from list ("tolerated in the test / not tolerated / not tested"), plus "ask your vet". Fix mvp-scope wording. | Doc section 11 |

## C. Logic cases

| Case | Current rules | Problem | Proposed rule | Evidence |
|---|---|---|---|---|
| Relapse baseline definition | Relapse = itch >=2.0 above **baseline** and >1.9 | **Ambiguous and possibly unusable.** If "baseline" = pre-diet diary (e.g. 6.5), relapse needs >=8.5: almost never triggers. Must be the level at end of elimination. | Reference = mean of last 7 valid days before the challenge (diet level). Relapse = >=2 above that and >1.9. | UV26 uses PVAS +2 from pre-challenge state; COSCAD thresholds (doc) |
| Relapse on day 1 vs day 14 | SI loop: day 1 = "early, uncertain"; provocation: no such rule | Inconsistent between phases. | Same rule in both phases; day-1 itch-only = uncertain; acute systemic signs = Emergency. | CAT9 (9 % day 1) |
| Relapse starts day 13-14 | Watch ends day 14 | If day 14 is high but day 15 not observed -> "no relapse". | If day 13 or 14 above threshold, extend observation to day 16 to complete the 2-day rule. | OP |
| Relapse on 1 day only | Not a relapse | Fine for itch, but a single severe GI event or new lesions is a flare in UV26. | Single day +4 or more, or new lesions/hives -> "suspected", stop and dechallenge. | UV26 (single-observation flare) |
| Relapse on 13th day that resolves without stopping | Not covered | Transient atopic spike vs true flare. | Still stop; dechallenge; repeat decides. | OP |
| Skin and gut both | Judged separately | See A (mixed). | Any domain -> relapse. | UV26 |
| Gut rule "stool >=5 on 2 days, vomiting twice" | Absolute | Dogs with baseline stool 5 relapse immediately; "vomiting twice" no time window. | Stool relative to diet-level (>=2 points worse) on 2 days; vomiting >=2 within 48 h. | OP |
| No baseline / baseline <5 valid days | Baseline required (our rule) | No exit if owner can't complete; some start diet immediately on vet advice. | Allow start without baseline with flag; remission judged absolute; report notes missing baseline. | OP |
| Baseline already low (itch ~1) | Nothing | Remission gate passed day 1; the test cannot show improvement; why test? | Itch baseline <3.6 (mild) and no GI/ear signs -> app asks for vet reason; route to GI/ear track if relevant. | PVAS bands (doc) |
| Remission with drugs, then washout | Remission + 14 d drug-free | Unclear whether remission must hold **during** washout. If itch rebounds in washout: no transition. | Remission must be met on the last 14 drug-free days. Rebound -> continue diet; count toward week-8/13 timeout; then vet. Lokivetmab 56 d can push beyond 13 w -> vet decides. | Washout (Favrot 2019, Fischer 2021 in doc); rest OP |
| Remission early (week 3) | Diagram "from week 5"; text "can start early" | Contradiction between diagram and text. | Pick one: earliest provocation week 5 (OP) or any time remission + washout holds; document. | CAT1 (50 % by week 3) |
| No remission by week 8 / 10 / 13 | Week 8 -> "probably no food allergy" | Ignores <5 % that need up to 13 w, and the option of a second diet. | Week 8 no remission: if partial improvement -> vet may extend to 13 w; if none -> vet; offer second trial (different protein or hydrolysed). Hard stop at 13 w. | CAT1; VCA (second trial) |
| Dechallenge never returns below 2 | "Back to diet until itch below 2" (no limit) | **Loop without exit.** Also "7 days below 2" gate in SI can be unreachable. | Recovery timeout 28 d (OP): if not back below 2 / within 1 point of diet level -> Medical hold, vet. Use "7 valid days with mean <2 and no day >3" instead of 7 consecutive. | Dechallenge improvement required for strong evidence (CAT6 grading); numbers OP |
| Repeat of a positive is negative | "Repeat once. 2nd relapse = confirmed" | Outcome of negative repeat undefined. | Result "inconclusive"; vet decides third challenge or avoid; never "tolerated". | OP; no standard protocol (CAT9) |
| Tolerated ingredient stays in bowl | Open question | Confounding: later relapse could be a delayed reaction (10 % flare after day 14) or cumulative dose of earlier ingredient; premix balance changes. | Default: remove tolerated ingredients during the next challenge (pure base); reintroduce all tolerated together at end as a final 14-day combo check. | Flares after day 14 (CAT9); combo check OP |
| Challenge **amount** not defined | "freshly cooked, up to 14 days" | **Major gap.** 60 % of reactions occurred only at 30 g/day; a teaspoon can give false "tolerated". | Escalate over 3-4 days to a target close to the long-term portion (OP: >=1 g protein/kg/day or the amount planned for the recipe), cooked as it will be fed. | UV26 (dose thresholds); CAT9 (form, amount not standardised); VCA (1 tbsp-1/4 cup per meal) |
| Slip during an SI challenge | Not covered | Attribution lost. | Challenge invalid; recover; restart the same ingredient. | OP |
| Premix itself causes reaction | Premix "protein-free" | Oils (plant/algae) and vitamin carriers may carry trace protein; premix is in the bowl from day 0, so can never be "ruled in". | Premix ingredients listed in report; if no remission or relapse in elimination, premix is a suspect -> vet. | OP |
| Protein or side itself is an allergen (worse on diet) | Nothing | No Restart path. | Worsening on diet -> vet; Restart with new protein/side; the old diet protein enters food history. | OP |
| Provocation positive, all single ingredients negative | Not covered | **Dead end.** Culprit may be an untested ingredient, additive, storage mites, or the challenge doses were too low. | Result "culprit not found"; list untested components of old food; option: re-provoke old food once; vet. | CATSM (storage mites); UV26 (dose) |
| Provocation negative but dog still itchy | Not covered (doc assumes itch <2 then) | If dog was only partly in remission, negative provocation can't rule out AFR. | Report "no reaction to old food in the test"; vet investigates atopy. | PARTIAL |
| All ingredients positive | Not covered | Possible non-specific flares (atopy) or true poly-sensitisation; nutritional dead end. | >=4 positives in a row -> pause, vet review; long-term = stay on base diet with nutritionist-approved formulation. | JEF96 (multiple reactions common); rest OP |
| Ingredient not available fresh | Not covered | Form (raw/cooked/processed) affects allergenicity. | Test in the form it will be fed; else "not tested". | CAT9 |
| Result list nutritionally incomplete | Recipe with FEDIAF check | Base diet + premix may be designed for elimination only; long-term on 2-3 ingredients risky. | Long-term recipe only after vet-nutritionist approval; if not possible, stay on approved base diet. | Stockman 2013 (doc); COMP |
| Restarting the test | Not covered | Food history must include the failed diet protein; baseline new. | Restart state with new plan; all prior data archived, not mixed. | OP |
| Second dog / cat in household | Not covered | Shared bowls, stolen food, cat food = common hidden exposure. | Intake question; separate feeding; other pet's food logged as slip if eaten. | Hidden sources (COMP) |

## D. Safety and legal

| Case | Current rules | Problem | Proposed rule | Evidence |
|---|---|---|---|---|
| When to stop and send to vet | Only at intake + week 8 | No global triggers. | Global red flags in any phase: facial/throat swelling, hives, collapse, breathing problems, blood in stool, watery diarrhoea >48 h, repeated vomiting, not eating >48 h, >10 % weight loss, lethargy, new lumps/wounds, infection signs. Each -> Medical hold or Emergency. | Red flags listed in doc intake; extension OP |
| Wording "Food allergy confirmed" | Section 11: only vet says "has food allergy" | Demo scene 5 shows "Food allergy confirmed by the test", section 1 "Food allergy confirmed", "No relapse -> no food allergy" (definitive negative). | Use "Reaction to the old food seen and gone on the diet. Talk to your vet." / "No reaction to the old food in this test." | Doc section 11; Sofou 2024 critique of loose criteria |
| "Safe ingredients" | Section 11 forbids "safe" | mvp-scope goal says "list of safe ingredients". | Fix mvp-scope. | Doc |
| Vet gate is a checkbox | "Vet rules out..." | App cannot verify. | Require vet confirmation captured (name/date or uploaded note) before Switch; report marks if missing. | OP |
| Data privacy | RLS per owner | Photos may contain EXIF location; owner + vet names are personal data (GDPR); report PDF sharing. | Strip EXIF; data export/delete; explicit consent before sharing report; no health data in logs/analytics. | GDPR general; OP |
| Unverified citations | Sofou 2026 placebo claim | Credibility risk in front of vets. | Verify or remove. | see above |

---

## Top 10 gaps (ranked)

1. **No emergency stop during challenges.** Acute reactions (swelling, hives, collapse, vomiting within hours) are only screened at intake; the SI loop even labels day-1 reactions "uncertain". Need a global Emergency state, no home re-test of that ingredient. (MERCK, CAT9)
2. **Relapse "baseline" is ambiguous.** If it means the pre-diet baseline, the provocation can almost never be positive. Must be the diet-level mean of the last 7 days before challenge. (UV26)
3. **Challenge dose not defined.** 60 % of flares occurred only at ~30 g/day protein; small tastes give false "tolerated". Define an escalation to a realistic portion and form. (UV26, CAT9, VCA)
4. **GI-only and ear-only dogs have no remission/relapse track, and the intake warning list excludes typical GI patients** (the demo dog Bella would be sent to the vet). (CAT6, TUFTS, COMP)
5. **Loops without exit:** dechallenge "until below 2" and "7 symptom-free days" have no timeout; no Medical hold / Paused / Withdrawn / Restart / Ended states. Add a 28-day recovery timeout and explicit states. (OP)
6. **Partial improvement and the week-8 cutoff.** Itch 3-4 is read as "no food allergy"; literature supports extension to 13 weeks, relative criteria, a second diet trial, and mixed AD+AFR. (CAT1, VCA, PARTIAL)
7. **Undefined outcomes:** negative repeat of a positive, provocation positive but all ingredients negative, all ingredients positive. Add "inconclusive" and "culprit not found" results. (CAT9, CATSM)
8. **Slip handling breaks the clocks:** no effect on week-8 timeout, no minimum gap before provocation, unknown-ingredient slips "noted" as culprits, no limit on repeated slips, no rule for slips during SI challenges. (CAT9, COMP)
9. **Drug and infection confounding:** remission may be reached on drugs with no rule for rebound during washout; flavoured flea chews, chewable antibiotics, steroid ear drops and recovery diets are not addressed; infections mid-test have no decision freeze. (VCA, TUFTS, ICADA15)
10. **Claims and citations:** "food allergy confirmed", "no food allergy", "safe ingredients" (mvp-scope) contradict section 11; the Sofou 2026 placebo claim could not be verified and UV26 had no placebo group. Fix wording and verify before any vet sees it.

Also worth fixing: tolerated-ingredient-in-bowl default (propose: remove, then final combo check), diagram vs text conflict on earliest provocation (week 5 vs any time), rater changes, pack batch tracking, second pet in household, weight-loss and food-refusal thresholds.
