# Content and Calculation Audit Plan: Vegetable and Flower Gardens

**Date:** 2026-12-31 · **App version audited:** v15.5 (2026-12-31) · **Round 2** (round 1 was lawns: `Lawn_Content_Audit_Plan.md`)

Status key (filled in as work proceeds): ⬜ not started · 🔄 in progress · ✅ done

---

## Purpose and scope

This round checks that everything the app tells a vegetable or flower gardener matches the publications it cites, in words and in numbers. It uses the same eight steps and the same kinds of documents as the lawn round.

**In scope:**

- Soil Test Report tab: every interpretation card as it appears for VCE and Waypoint vegetable and flower reports (pH, lime, P, K, Ca/Mg, micronutrients, organic matter, soluble salts, ENR, CEC, base saturation, buffer).
- The shared garden form, in all three places it appears: the Vegetable Garden tab, the Flower Garden tab, and the Compact Edition (vegetable and flower paths). This covers crop and flower-type guidance, the nitrogen rate and source, the nitrogen plan (preplant and sidedress), the nutrient rows (VCE by rating, Waypoint by report number), sulfur coverage, lime, organic matter credit, ENR comparison, volume estimates, timing cards, printouts and the complete N-P-K mode (flower, full version only).
- The About page sections about gardens (Single-Nutrient Amendment Philosophy, retesting, rating conversion, lime help, crop and flower how-to steps), glossary terms shown on garden pages, and the README garden sections.

**Not in scope:** lawns (done), Shrubs & Trees and the Lime tab (round 3). Soil Test cards shared by every report type are checked here only for their garden wording; their lawn wording was checked in round 1.

**Who does what:** Claude carries out each check and records the findings. The developer reviews them and decides every gray area. Nothing in the app changes until the developer approves the fix.

**Earlier work this round builds on:** the August 2026 calculation audit (`Calculation_Audit_Plan.md`, garden target sizing, boron liquid method), the July 2026 bulk-density sourcing audit, and the flower report validation (`Conformance_Audit_Findings_Flower.md`, June 2026). Since then the garden form was rebuilt twice (v13.x Compact Edition, v14.4–v14.9 one form for both editions), so this round re-checks everything.

---

## Reference publications

Each check is done against the actual publication text. The VCE website blocks automated downloads, so VCE PDFs come from the developer's folder `Soil_Report_Assistant/Reference Docs`. Non-VCE sources are fetched directly and their links confirmed.

| Publication | Used for on the garden pages | Copy on hand |
| :-- | :-- | :-- |
| VCE Soil Test Note 19 (452-719 / SPES-687P), Vegetable and Flower Gardens (2025) | Flat P, K, Mg amounts by rating; lime limits per application; rose schedule; feeding levels | Have (SPES-687) |
| VCE 426-323 / SPES-803P, Fertilizing the Vegetable Garden (2026) | Preplant and sidedress method, S/Zn/Mn/Cu "seldom a problem", cup figures | Have (SPES-803) |
| Soil Test Recommendations for Virginia (Maguire and Heckendorn, July 2026) | Garden crop codes and comments *221–*225, micronutrient policy, molybdenum, lime trigger and credit | Have |
| VCE Soil Test Note 1 (452-701 / SPES-605, 2024) and SPES-384 | Rating terms, nitrogen not tested, soluble salts, cup figures, retesting | Have |
| VCE 452-125 soil sample form | What a VCE garden report contains (one vegetable code, no sulfur) | Have both: 2021 edition (expired Jan 2026) and the 2026 edition (SPES-856NP) |
| VCE 426-series crop publications (9: tomatoes, peppers/eggplant/potatoes, sweet corn, cole crops, leafy greens, cucurbits, root crops, beans and peas, onions/garlic) | Crop sidedress timing and amounts | Have (2026; beans 2025) |
| VCE 426-200 / SPES-802P, Annual Flowers | Annual flower fertilizing | Have (2026 revision) |
| VCE 452-510 / SPES-158, Sources of Lime | CCE, lime types, hydrated and pelletized lime | Have |
| VCE 420-350, Urban Nutrient Management Handbook | Fertilizer materials, garden nutrient management | Have |
| Virginia DCR Standards and Criteria (2014) | Regulatory limits relevant to gardens | Have |
| Waypoint Agronomy Facts 8 and Virginia submittal form | Waypoint ratings, ENR, Soil Fertility Guidelines, crop codes | Have |
| Rutgers NJAES FS626 (rev. Aug 2003) | Organic fertilizer analyses, sidedress Table 2 | Have |
| University of Maryland Extension (garden fertilizing; annuals and perennials; boron) | Feeding-level N rates, OM credit, liquid borax, flower rates | Fetch |
| Penn State Extension (two articles on soil organic matter and N) | OM credit sourcing | Fetch |
| Clemson HGIC, NC State Extension (calcium nitrate; Mn, Torres Quezada 2024; roses; bulbs, Franklin and Wayne County) | Sidedress source, Mn rates, rose rate 0.15, bulb rate 0.40 | Fetch |
| Ohio State FABE-550, NMSU Guide H-119 | Bulk densities for volume estimates | Fetch |
| Hood College FFSN, *Soil Amendments and Fertilizers* | Dissolving small amounts in water | Fetch |
| Rutgers NJAES FS1220 | No fertilizer on bulbs after flowering | Fetch |

**Edition rule:** where two VCE publications disagree, the most recent one is the standard, but a newer publication cannot raise amounts above DCR limits. Step 1 confirms each publication is the current edition.

---

## Part 1: Statements match the publications

Every sentence that states a fact, a number, a rule or advice gets one row in a claims register (`Garden_Claims_Register.xlsx`), with a verdict against its source. The 158 garden and shrub statements set aside during the lawn round are the starting point; the garden ones are re-captured from the current version.

**How the claims are collected.** The real page is run in a test browser through a scenario set, and every distinct sentence it shows is captured:

- both labs × vegetable and flower reports, in the full version and the Compact Edition;
- every crop in the crop list (about 24) and every flower type (annual, perennial, rose, bulb);
- nitrogen entered from the report vs. left blank (research default), each nitrogen product group (synthetic, organic, both, one product from the full list, VCE Note 19 fixed rates, complete N-P-K for flowers);
- every rating for P, K, Mg, S, B, Cu, Mn, Zn, Fe (VCE two-level and Waypoint five-level scales), Waypoint report numbers present and blank;
- lime yes/no, each lime type, new and established bed, organic matter at 3, 6, 12, 18 and 25%, ENR entered and blank;
- the four real garden samples (VCE vegetable, Waypoint vegetable, Waypoint flower, Compact Edition samples), and the printouts.

Static text (About, glossary, hints) is captured from the page as well.

**Verdicts** are the same as round 1: Matches · Paraphrase drift · Wrong · Unsourced · App judgment · Wrong citation.

**Extra checks in this part:**

- The same fact must say the same thing everywhere (for example a crop's nitrogen default on the crop note, the plan, the About page and the README).
- Advice must fit the situation: vegetable wording only for vegetables, flower wording only for flowers, VCE wording only on VCE reports, and no vegetable crop examples leaking into flower text (a bug found twice before).
- Each source name and number cited must exist and be the right publication.

---

## Part 2: Calculations match the publications

Each calculation is checked three ways: the formula against the publication, a worked example by hand, and the same example run in the real page. A mismatch counts only after both the current code and the source have been re-read.

| Calculation | Checked against |
| :-- | :-- |
| Nitrogen default by crop and feeding level (`CROP_FEEDING_LEVELS`) | Note 19; UMD; real VCE and Waypoint reports |
| Sidedress schedule per crop (`SIDEDRESS_GUIDE`), including corn vs. cucumber totals | Rutgers FS626 Table 2; VCE 426-series |
| Preplant product amount = N ÷ N% × bed size; Waypoint N ÷ 10 to per-100 sq. ft. | 426-323; Note 19 |
| VCE Note 19 fixed-rate products | Note 19 |
| Flower schedules (`FLOWER_APP_PLAN`: annual half mid-season, rose six monthly, bulb two, perennial one) | Note 19; UMD; NC State; Rutgers FS1220 |
| Nutrient rows, VCE: flat amounts by rating (P, K, Mg) and which ratings trigger them | Note 19; Note 1 |
| Nutrient rows, Waypoint: product = report number ÷ 10 × bed ÷ product % | Waypoint Soil Fertility Guidelines; product analyses |
| Product analyses (% P₂O₅, K₂O, Mg, S, B, Zn, Cu, Mn) for every amendment | Product standards, Rutgers FS626, sources cited in the app |
| Sulfur covered by sulfate of potash or ammonium sulfate | Product analyses |
| Lime per bed: CCE adjustment, 5 / 10 lb per 100 sq. ft. per application, bags; Waypoint ÷ 10 | Note 19; 452-510 |
| Organic matter nitrogen credit (0.4 lb per 1% OM per 1,000 sq. ft.) and its 5 / 15 / 20% tiers | UMD; Penn State; NC State |
| ENR conversion (lbs/acre ↔ lbs/100 sq. ft., ×43.56 and ÷435.6) | Arithmetic |
| Boron liquid method (1 tbsp per gallon per 100 sq. ft.) scaled to bed | UMD |
| Volume estimates (cups, tbsp, tsp) and bulk densities | Note 19 / 426-323 cup figures; OSU; NMSU |
| Pounds-and-ounces formatting and rounding | Arithmetic; parts add to totals |
| Complete N-P-K mode (flower): amount sized by N, P and K skipped as covered | Note 19 |

**Golden examples.** Start with the ones already established and add one per crop group, flower type and nutrient route:

- Waypoint vegetable, 870 sq. ft., P₂O₅ 1.5 → 2 lb 13.4 oz triple superphosphate; K₂O 2.0 → 2 lb 14.4 oz muriate of potash.
- Waypoint vegetable sample, 200 sq. ft.: calcium nitrate 1 lb 15.0 oz; sulfate of potash 12.8 oz; borax 1.2 oz; manganese sulfate 0.5 oz.
- Tomato, 32-0-8, 200 sq. ft. → 1.25 lb preplant.
- Rose, report N 1.5, urea, 200 sq. ft. → 0.65 lb × 6.
- Lime 5.0 lb per 100 sq. ft., 80% CCE, 150 sq. ft. → 6.25 rate, 9.4 lb total, 2 applications, 1 bag.

**Also checked:** the shopping list, the plan cards, the timing card and the printout agree; the Compact Edition matches the full version for the same entries; Vegetable and Flower give the same nutrient amounts for the same entries.

---

## Part 3: Gray areas and conflicting guidance

Each goes into `Garden_Discrepancy_Log.md` with the exact source wording, what the app does, who decided and when, and whether to ask a soil scientist. Known items to confirm:

| Topic | What the sources say | What the app does | Status |
| :-- | :-- | :-- | :-- |
| VCE garden comments *221–*225 | Complete-fertilizer combinations | Single-nutrient amendments from Note 19 | Never cross-checked |
| Waypoint report numbers | Waypoint prints a maintenance amount even at Optimum; VCE gives nothing at adequate ratings | Waypoint: report number decides, blank counts as 0 | Decided v13.8; confirm wording |
| Mn and B at Medium | No VCE rate; Waypoint scale | Medium counts as adequate | Decided v13.8 |
| P, K, Mg at Medium | Note 19 rates apply to Low and Medium? | Medium counts as low | Confirm against Note 19 |
| Tomato/pepper split preplant | Note 19: half before planting when P/K high (blended fertilizer) | Retired for single-nutrient use | Decided Aug 2 |
| Lima beans | Note 19 names them with tomatoes and peppers | Only "Beans & peas" | Open |
| Heavy vs. medium feeders | Both 0.20 lb per 100 sq. ft.; corn and cucumber both total 4.0 lb per season | As listed | Open |
| Organic matter credit tiers | UMD formula; no published upper limit | Qualitative above 15%, extreme tier at 20% | App judgment |
| ENR plateau | Waypoint confirmed a plateau; ENR not used in its own N rec | Comparison only | Decided Aug 15 |
| Copper | VCE: not recommended for any crop. Waypoint: broadcast copper sulfate | Offers copper only on Waypoint reports, with VCE caution | Decided v6.6 |
| Zinc, copper dissolving | No source found for a water method | Broadcast and mix | Open since v13.4 |
| Sulfur | Not on VCE's panel or recommendation list | Waypoint only | Decided |
| Rose rate | Note 19: monthly, no rate. NC State: 0.10–0.20 lb N | 0.15 lb | Decided F3 |
| Bulb rate | No VCE rate; NC State county pages | 0.40 lb per 100 sq. ft. at planting and emergence | Confirm source |
| Annual mid-season | Note 19 no rate | Half rate | Confirm source |
| Retest interval, gardens | Note 1: recommendations valid 2–3 years; 426-323 and Note 19 | Every 2–3 years | Confirm |
| Soluble salts for gardens | Note 1 thresholds | 640 / 844 ppm, seedling note | Confirm |
| Volume where no density is published | Rule 23 | Weight only plus density box | Decided |

**Output:** a short list of questions for a soil scientist or VCE horticulture specialist, source wording side by side.

---

## Part 4: Other checks

| Check | What it looks for |
| :-- | :-- |
| Source currency and links | Each publication current; every garden-related link opens the right document |
| Citation accuracy | Numbers, titles, authors, years |
| Product list | Every amendment's analysis, organic flag, fast/slow release flag, and density source |
| Regulations | Agreement with DCR rules where they apply to gardens |
| Waypoint versus VCE | App follows VCE and says so without calling Waypoint wrong |
| Safety limits | No path gives a toxic boron amount, lime over the per-application limit, or amounts for odd entries (0, blanks, very large beds) |
| Clear to a gardener | Each card readable without the publication; jargon defined |
| Project rules | No brand names, no personal information, volume only where density is sourced |
| Accessibility | axe zero violations on every garden screen and printout; keyboard-only run reaches a golden result |
| Independent review | A separate reviewer re-checks 20% of claims and all gray areas |

---

## Order of work and deliverables

No changes are made to the app during the audit. Fixes come after step 8 in approved batches, each with a version bump and a re-run of the golden examples.

1. ✅ Confirm editions. (2026-12-31: all VCE garden publications on hand and current — Note 19 2025, 426-323 2026, eight crop publications 2026, beans 2025, Annual Flowers 2026, Note 1 2024, guidebook July 2026, Waypoint Agronomy Facts 8 May 2023. SPES-856NP is the 2026 edition of the 452-125 sample form and replaces the 2021 edition. See step 1 notes below.)
2. ✅ Build the scenario set and capture every garden sentence and number. (2026-12-31: 426 scenarios + 3 full-version samples + Compact Edition garden paths, no page errors → 818 garden statements in `Garden_Claims_Register.xlsx`, plus 540 already checked in round 1, 404 labels, 1 shrub statement for round 3. Script `audit/gcapture.js`.)
3. ✅ Part 1: claims register. (2026-12-31: 818 verdicts — 375 matches, 267 calculated (to Part 2), 62 paraphrase drift, 61 unsourced (mostly non-VCE sources to fetch in Part 4), 24 app judgment, 19 wrong citation, 10 wrong; updated after reading Rutgers FS626. Findings GF-1 to GF-23 in `Garden_Audit_Findings.md`; 17 entries in `Garden_Discrepancy_Log.md`; crop-by-crop comparison in the register's Crop schedule sheet.)
4. ✅ Part 2: calculations and golden examples. (2026-12-31: 52 checks against the real page, 51 pass — nitrate of soda cup measure fails (GF-8); 12 golden examples in `Garden_Calculation_Checks.xlsx`; new findings GF-24 to GF-26. Mn scaling waits for the NC State page.)
5. ✅ Part 3: gray areas. (2026-12-31: GD-1 to GD-18 in `Garden_Discrepancy_Log.md`, each with source wording.)
6. ✅ Part 4: other checks. (2026-12-31: non-VCE sources read — FS626, FS1220, UMD, NC State, Clemson, NMSU, Waypoint AF8; axe 0 on all garden screens; no personal information; GF-27, GF-28. External link check waits for Chrome.)
7. ✅ Independent second review. (2026-12-31: 110 statements re-judged by a separate reviewer; 80 agree (73%); 7 changes adopted; GF-29, GD-19.)
8. ✅ The developer decides; approved fixes made and re-tested. (2026-12-31: all plain fixes, VCE crop timing, four advice fixes, VCE's 0.2 lb N default → app v15.6. Checks: syntax, 56 of 57 Part 2 checks (C15 is a test artifact: the ENR note sits in collapsed More options, confirmed by hand), new checks C18–C21 and C12b pass, axe 0, lawn output unchanged. Changed sentences in `v15.6_changed_sentences.md`.)

**Deliverables:** `Garden_Claims_Register.xlsx`, `Garden_Calculation_Checks.xlsx` plus test scripts, `Garden_Discrepancy_Log.md`, `Garden_Audit_Findings.md`.

---

## Step 1 notes (2026-12-31)

- **New VCE sample form (452-125, 2026, SPES-856NP).** The paper form no longer has plant codes or any crop question. Crop choice has moved to the online system (ANRLIMS.COM), which Claude cannot see. Organic matter ($4) and soluble salts ($2) are optional add-on tests; the routine test is $10. The app's statements that VCE's form has "only one generic code for all vegetable gardens" and that the report has no crop-specific nitrogen are based on the 2021 form, which expired January 2026. These statements go into Part 1 as needing re-wording or confirmation (developer may know what the online form asks).
- **Citation dates to correct (Part 4):** About lists 426-411 Onions, Garlic, and Shallots as VCE 2020 with Olsen as co-author; the current copy is 2026, authored by Relf and McDaniel, reviewed by Olsen. About lists 426-406 authors as McDaniel, Olsen, Relf; the copy lists Relf and McDaniel, reviewed by Olsen. One About entry for Note 19 has no year (the copy is 2025).
- Non-VCE sources (Rutgers, UMD, Penn State, Clemson, NC State, OSU, NMSU, Hood College) are fetched and link-checked in Part 4.
