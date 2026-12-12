# Project knowledge – Pawfection

This file collects what we know about Pawfection. Read it before you work on the app.

- **Sources:** our two presentations: the elevator pitch (18 Nov 2026) and the interim presentation (Dec 2026).
- **Source of truth:** the **interim presentation**. If the two presentations say different things, the interim presentation wins. Section 12 lists what changed.
- **Language:** English only, in plain words, so everyone in the team can read it.

---

## 1. Pawfection in one sentence

> **Know what your dog can eat.**
> Pawfection guides owners of allergic dogs through a proper elimination diet with an app. At the end they get a list of what their dog can eat and what it can’t. Later, we sell food that is made only from the safe ingredients.

Slogan: *“Because every dog deserves a food that is pawfection.”*

## 2. The problem

**Persona: Bella** (example persona)
- Mixed breed, 4 years old.
- Itching, ear infections and diarrhoea for two years.
- Reacts to chicken, beef and potato.

**Bella’s owner wants an answer.**
- She has tried three foods (standard dry food with chicken → hypoallergenic food with horse and potato → home cooking for two years, with nutrient gaps).
- She reads every label in the shop.
- She has paid for a vet, a test and a diet.

**Why it is hard**
- One wrong ingredient in a fixed recipe makes the whole food unsuitable, and the search starts again.
- Only **4 in 10 owners** follow the elimination diet strictly (Painter et al. 2019). But the elimination diet is the only method that works.
- Home allergy tests cost €40–170. In two studies they could not tell fake fur from a real dog (Bernstein et al. 2019; Coyner & Schick 2019).

## 3. The market

| Number | Meaning |
|---|---|
| 10 M | dogs in Germany (IVH & ZZF 2026) |
| 1–2 % | of dogs seen by vets have a food allergy (Olivry & Mueller 2017) |
| 100–200k | dogs with a food allergy, if that rate holds for all dogs |
| 64 % | of them react to more than one ingredient (Jeffers et al. 1996) |
| **64–128k** | **dogs like Bella – our target group** |

The rate comes from dogs at the vet. Applied to all dogs, it is an estimate, not a count.

**Market trends**
- Dogs are family: owners pay for fresh food. 300 Fressnapf stores now sell cooked menus.
- They buy online: 22 % of the pet market is already sold online.
- New proteins sell: horse, kangaroo, even insects are on the shelf.

## 4. Competition

**Food** – “More choice. Still guessing.”

| Type | Examples | Problem |
|---|---|---|
| Vet diets | Royal Canin, Hill’s, Purina | She runs the diet alone. |
| Sensitive food | FAVLY, Josera, Wolfsblut | Still 5 to 10 ingredients. |
| Custom food | futalis, Happy Bowl | Nobody says what is safe. |
| Pure meat | Tackenberg, Herrmann’s | A can is not a plan. |
| **Pawfection** | | **Tells her what is safe.** |

**Apps** (own search in the App Store and on the web, Dec 2026)

| App | What it does |
|---|---|
| Pet Health Log | A free diary for the diet. It records, and says it does not recommend foods. |
| Paw Relief | Tracks symptoms and triggers and makes a PDF report for the vet. |
| Pawsolids | A symptom tracker and food diary for dogs and cats. |
| **Gap** | No app picks the two ingredients, sends them, and ends in a list and a recipe. |

**Why big brands can’t copy this easily**
- Food brands sell a finished mix from day one. A test with only two ingredients would mean selling less.
- Home tests sell a result in a week, but the result is not reliable.
- Vets know the method, but cannot check on the dog every day.
- **Our edge:** a finished test for every customer – what the dog can eat, and what it can’t. Plus the data from every finished test.

## 5. The solution: three steps

> “The app is there from day one. What changes is the food.”

| Step | What | Food |
|---|---|---|
| **1 · MVP** | The app, plus packs from existing makers | Partner packs (single ingredients) |
| **2 · Custom mix** | The finished mix for each dog (“mymuesli for dogs”) | Our own mix, made by a co-packer (e.g. Landguth) |
| **3 · Expansion** | Same app, new markets: Austria, Switzerland, Benelux | Same as step 2 |

### Step 1: from guessing to a list (this is what we build first)

| When | What happens |
|---|---|
| **Day 1** | She scans Bella’s old food. The app picks a new protein and a new side the dog has never eaten (e.g. horse and millet). |
| **Week 1–8** | One meat, one side. Nothing else. 30 seconds of diary a day. |
| **Week 9 on** | One ingredient comes back every 14 days. |
| **After** | A list of what Bella can eat. And what she can’t. Plus a report for the vet. |

- The elimination diet lasts at least 8 weeks (Olivry et al. 2015).
- The whole test takes about **4 months** (8 weeks of diet, then one ingredient back every 14 days).
- *Update after the research (Dec 2026):* the vet literature needs a provocation with the old food first, and each ingredient takes about 3 weeks. Realistic: 3–4 months to the provocation result, 6–12 months for the full list. See [docs/product/test-logic.md](docs/product/test-logic.md).
- App screen from the presentation: “Day 17 of 56 – Elimination phase. Horse. Nothing else.” Tabs: **Today, Diary, List, Report**. Actions: “Fill in today’s diary”, “Scan a new pack (code on the back)”.

**Step 1 ecosystem – “Partners make. We guide.”**

| Who | Role |
|---|---|
| Makers | Pack single ingredients, e.g. Lunderland and Rinti. |
| Vets | Check the test plan, e.g. napfcheck. |
| The shop | Ships (e.g. zooplus). We hold no stock. |
| **Pawfection** | Builds the app, the test plan and the brand. |

Why makers and shops work with us:
- **No change:** they sell the packs they already make.
- **A loyal buyer:** she buys the same two products for at least eight weeks.
- **No contract:** we start through the shop’s normal partner programme (up to 3 % commission).
- **Later:** in step 2 we become a maker’s customer ourselves (full batches).

### Step 2: the finished mix

- The app suggests a recipe from the dog’s list. Or the owner builds her own, and the app keeps it safe and balanced (nutrient check).
- Configurator (web shop mock-up “Bella’s Mix”): pick 1 meat, 1–2 sides, 0–3 extras. Ingredients that failed in the test stay **locked**. Shows the recipe in % and the price (e.g. €84 a month). “Every mix is lab-tested”, “Bella’s name on every can”.
- Example: *Bella’s Mix* = horse 62 %, sweet potato 28 %, carrot 8 %, linseed oil 2 %. Nothing else.
- A large co-packer needs **10,000 cans per recipe** as a minimum order. For Bella alone that is 17 years of food.
- **35 dogs** sharing one recipe sell a full batch in six months. 24 recipes × 35 dogs = 840 customers.
- So our own food only starts at about **1,000 customers**.

## 6. Business model and prices

| Price | What |
|---|---|
| **€69** | Once, for the guided test. |
| **€5 / month** | The app plan. Only after the test. Free with the food box. |
| **€80 / month** | Food in step 1, paid to the maker (own assumption, 15 kg dog). |
| **up to 3 %** | Of that food order comes back to us as the shop’s commission. |
| **€79 / month** | The food box, from step 2. |

- “The test wins her. The food keeps her.”
- Total cost of the test for the owner: about €390 (€69 + food). About €320 of it is food she would buy anyway.
- €859 a year per customer, from step 2.

**Unit economics per food box (step 2):** price €79 − VAT €5.17 − food €26.40 − sides €3.00 − packing €4.50 − shipping €9.41 − payment €2.62 = **€27.90 stays**.

| | Value |
|---|---|
| Customer acquisition cost | about €90 (assumption) |
| Monthly churn | 6 % (assumption) → average stay 17 months |
| Margin per customer over that time | €465 |
| Ratio margin : acquisition cost | about 5 : 1, paid back after about 3 boxes |

## 7. Financial plan (base case)

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Food | Partner packs | Custom mix starts | Custom mix grows |
| Dogs | 1,000 | 2,800 | 6,200 |
| Revenue | €0.11 M | €1.29 M | €3.80 M |
| Food, packing, shipping | none | €0.74 M | €2.25 M |
| Marketing | €72K | €420K | €720K |
| Team, tools, admin | €144K | €360K | €528K |
| Result | −€0.11 M | −€0.23 M | **+€0.30 M** |

- **€72K** to set up step 1. No stock, no factory.
- One-off on top: €72K setup before the start, €300K stock in month 13.
- **Break-even in month 28.** Lowest cash point: −€740K in month 27.
- Year 1 is financed by grants of up to €170K (Hessen Ideen, EXIST) + €10K of our own.
- Step 2 needs about €0.6 M from outside, raised with the data from step 1.
- Expansion (step 3): €0.5–2 M per market from a new round, after year three.

**What if our assumptions are wrong?**

| Scenario | Year 3 | Break-even | Cash low |
|---|---|---|---|
| Base case | +€0.30 M | Month 28 | −€0.74 M |
| Only 50 % move on to the box (base 70 %) | +€0.03 M | Month 30 | −€0.83 M |
| A customer costs €120 (base €90) | −€0.08 M | Month 32 | −€0.98 M |
| 8 % leave per month (base 6 %) | +€0.14 M | Month 29 | −€0.80 M |
| All three together | −€0.37 M | After year 3 | −€1.25 M |

The plan survives one miss. It does not survive three.

## 8. Go-to-market – “We go where she is.”

| Channel | How |
|---|---|
| Communities | Facebook groups, forums, Reddit |
| Micro-influencers | Small accounts with an allergic dog |
| Search | Guides and ads for “dog keeps scratching” |
| Word of mouth | A dog that stops scratching |
| Vets | A pilot with 3–5 practices in Darmstadt |
| Sales | **Direct in the app** |

Is 1,000 dogs in year one realistic? €72K marketing ÷ €90 = 800 customers, plus about 200 through word of mouth and the vet pilot. This is an assumption. Step 1 is there to test it.

## 9. What step 1 has to prove (targets)

| Target | Value |
|---|---|
| Dogs in the test in year one | 1,000 |
| Cost to win one customer | €90 or less |
| Owners who want the food box after the test | 70 % |
| Dogs sharing one recipe | 35 |
| **If not** | We stop before buying stock. The loss is about €180K, mostly grants. |

## 10. Risks

| Risk | Our answer |
|---|---|
| **Owners quit** – only 4 in 10 follow the diet strictly | 30 seconds of diary a day. The app must make this easy. |
| **Not an allergy** | We do not diagnose. Vets check the plan, and the owner gets a report for her vet. |
| **Fewer stay** | We plan with 70 % moving on to the food box. At 50 % we still break even. |
| **Minimum order** | 10,000 cans per recipe. So custom food starts only with 1,000 customers. |

**What if the dog does not get better?**
- It is still an answer: if two new ingredients change nothing, food is probably not the cause.
- Eight weeks of diary go to her vet as a starting point.
- She saves money: no more special food that does not help.
- For us: she does not move on to the food box. That is inside the 30 % we plan to lose.

## 11. Rules for the app (derived from the above)

> **Current goal of the repository:** a live demo of the app for our next presentation ([docs/product/demo-mode.md](docs/product/demo-mode.md)). A store release is not planned for now. The rules below still guide how the demo should look and behave.

These rules follow from the presentations. Check them with the team before you build.

1. **We never diagnose.** The app guides a test plan that a vet has checked. Use words like “test”, “reaction”, “tolerated” – not “diagnosis” or “cure”. Health claims in advertising are legally restricted.
2. **The diary must take about 30 seconds a day.** This is our answer to the biggest risk (owners quit).
3. **The result is a list:** safe ingredients and not-safe ingredients. In step 2 this list locks ingredients in the configurator.
4. **The vet report is a core feature**, not an extra.
5. **Sales happen in the app.** Step 1: links to partner packs in the shop (affiliate). Step 2: the food box. (In the demo, buy buttons only show a confirmation.)
6. **Data from every finished test is our edge.** Store it cleanly and with consent (GDPR).

## 12. What changed between the two presentations

| Topic | Elevator pitch (Nov 2026) | Interim presentation (Dec 2026) – **current** |
|---|---|---|
| Food at the start | Our own custom food from day one | Step 1 uses packs from existing makers. No stock, no factory. |
| Why it changed | – | A co-packer needs 10,000 cans per recipe = 17 years of food for one dog. |
| Our own food | From day one | Only from about 1,000 customers, when 35 dogs share a recipe. |
| Test | One-time “Allergy Test Kit” with single ingredients | Guided test in the app: 8 weeks of diet, then one ingredient every 14 days. €69. |
| Revenue streams | Kit · subscription · treats | Test €69 · app plan €5/month · shop commission (step 1) · food box €79/month (step 2) |
| Price reference | ZZF average of €54 food per month | €80/month food (step 1), €79/month box (step 2) |
| Roles | Pawfection does everything | Ecosystem: makers pack, vets check the plan, the shop ships, we guide. |
| Configurator idea | Enter allergens → algorithm suggests a recipe → customise safely, with nutrient coverage | Same idea, now in step 2 and fed by the test result |

Still valid from the elevator pitch:
- Core question: “Why replace everything when only one ingredient needs to change?”
- Customisation with a nutrient check (protein, fat, fibre, carbs, vitamins).
- Upsell idea: safe treats (not in the interim numbers).
- Original next steps: build the MVP → online presence → find manufacturers → market entry → new markets.

## 13. Open questions for the team

- Which ingredients do we offer in step 1, and which partner packs (single protein, single side) exist for each?
- Who is our vet partner, and how exactly does the vet “check the plan”?
- How does the app pick the new protein and side? Simple rules first, or with a vet?
- How do we scan the old food: barcode → product database → ingredient list? Which database?
- What exactly is logged in the diary (itching scale, ears, stool, notes, photos)?
- When does an ingredient count as “not tolerated”? Who decides?
- Payment: how do we sell the €69 test and the €5 plan inside the app (App Store / Google Play rules)?
- Privacy: what data do we store, where (EU), and with which consent?

## 14. Glossary

| Term | Meaning |
|---|---|
| Elimination diet | The dog eats only one new protein and one new side for at least 8 weeks, until symptoms go down. |
| Provocation | The whole old food comes back for up to 14 days. A reaction, and improvement again on the diet, points to a food allergy. |
| Single-ingredient challenge | After the provocation, one ingredient at a time comes back (up to 14 days each) to build the list. |
| Novel protein | A protein the dog has never eaten before (e.g. horse, insect, kangaroo). |
| Partner pack | A single-ingredient food from an existing maker, bought in a shop. |
| Co-packer | A factory that produces food for another brand (e.g. Landguth). |
| Food box | Monthly delivery of the custom mix (step 2). |
| CAC | Customer acquisition cost – what it costs to win one customer. |
| Churn | Share of customers who leave per month. |

## 15. Sources (from the presentations)

- Bernstein, J. A. et al. (2019). Hair and saliva analysis fails to accurately identify atopic dogs or differentiate real and fake samples. *Veterinary Dermatology, 30*(2). https://doi.org/10.1111/vde.12716
- Coyner, K., & Schick, A. (2019). Hair and saliva test fails to identify allergies in dogs. *Journal of Small Animal Practice, 60*(2), 121–125. https://doi.org/10.1111/jsap.12952
- Industrieverband Heimtierbedarf & Zentralverband der Heimtierbranche (2026). *Der deutsche Heimtiermarkt: Struktur & Umsatzdaten 2025.*
- Jeffers, J. G., Meyer, E. K., & Sosis, E. J. (1996). Responses of dogs with food allergies to single-ingredient dietary provocation. *JAVMA, 209*(3), 608–611. https://doi.org/10.2460/javma.1996.209.03.608
- Landguth Heimtiernahrung (2026). *Private label* [Brochure].
- Mahr, M. (2026, 11 Sept). Gesünder, funktionaler, individueller. *Lebensmittel Praxis.*
- Mueller, R. S., & Olivry, T. (2017). CAT on adverse food reactions (4): Can we diagnose adverse food reactions with in vivo or in vitro tests? *BMC Veterinary Research, 13*, 275. https://doi.org/10.1186/s12917-017-1142-0
- Olivry, T., & Mueller, R. S. (2017). CAT on adverse food reactions (3): Prevalence. *BMC Veterinary Research, 13*, 51. https://doi.org/10.1186/s12917-017-0973-z
- Olivry, T., Mueller, R. S., & Prélaud, P. (2015). CAT on adverse food reactions (1): Duration of elimination diets. *BMC Veterinary Research, 11*, 225. https://doi.org/10.1186/s12917-015-0541-3
- Painter, M. R., Tapp, T., & Painter, J. E. (2019). Use of the Health Belief Model to identify factors associated with owner adherence to elimination diet trial recommendations in dogs. *JAVMA, 255*(4), 446–453. https://doi.org/10.2460/javma.255.4.446
- DHL Paket (2026). Sample business offer.
- Bundesministerium für Wirtschaft und Energie (2026). EXIST-Gründungsstipendium.
- TU Darmstadt (2026, 6 July). Hessen Ideen Stipendium für drei TU-Start-ups.
- futalis, Happy Bowl, zooplus (product and partner programme pages, retrieved 8 Dec 2026).
