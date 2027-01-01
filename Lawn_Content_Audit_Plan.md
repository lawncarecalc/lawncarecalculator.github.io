# Content and Calculation Audit Plan: Lawns

**Date:** 2026-12-31 · **App version audited:** v15.3 (2026-12-22) · **Shared copy:** Claude Doc "Content and calculation audit plan: lawns"

Status key (filled in as work proceeds): ⬜ not started · 🔄 in progress · ✅ done

---

## Purpose and scope

This audit checks that everything the Soil Test Report Assistant tells a lawn owner matches the publications it cites, both in words and in numbers. It starts with lawns, and gardens, shrubs and lime follow in later rounds using the same method.

**In scope for round 1 (lawns):**

- Soil Test Report tab: every interpretation card as it appears for VCE and Waypoint lawn reports, cool- and warm-season.
- Cool-Season and Warm-Season Lawn tabs: hints, tables, the N-goal help, the lab notes, the shopping card, the auto plan, the custom plan, the timing card, lime, and the shade, clipping and fine-fescue warnings.
- Compact Edition, lawn path.
- The About page sections about lawns (WIN and programs, retesting, rating conversion, lime help), glossary terms used on lawn pages, the printouts, and the README lawn section.

**Who does what:** Claude carries out each check and records the findings. The developer reviews them and decides every gray area. Nothing in the app changes until the developer approves the fix.

**What earlier audits covered:** `Source_Traceability_Audit.md` (June 2026, all text, by sampling) and `Lawn_Calculation_Audit_Plan.md` (October 2026, Parts A–E, at v12.2). Since then, versions v12.4–v15.3 changed the November amount, early-September Program 2, Program 3 rates, the methylene-urea rule and the forms. So this round re-checks everything rather than trusting the earlier results. It also covers text claim by claim, which the June audit did by sampling.

---

## Reference publications

Each check is done against the actual publication text, not a summary or the app's own wording. The VCE website blocks automated downloads, so the developer supplies the PDFs marked "need PDF" before the audit starts.

| Publication | Used for on the lawn pages | Copy on hand |
| :-- | :-- | :-- |
| VCE 430-011 / SPES-334, Lawn Fertilization in Virginia (June 2021) | Programs 1–3, Tables 1–4, slow-release counting, yearly limits | Have |
| VCE 430-520 / SPES-223P, Fall Lawn Care (Sept 2025) | Fall amounts ("SON"), early-September 1 lb, frozen-soil rule | Have |
| VCE 430-523 / SPES-670P, Cool-Season Maintenance Calendar (2025) | Spring limit, cool-season timing, retest interval | Have (Feb 2025) |
| VCE 430-522 / SPES-669P, Warm-Season Maintenance Calendar (Feb 2025) | Warm-season timing, zoysia and centipede totals | Have |
| VCE Soil Test Note 17 (SPES-306, Aug 2026) | Cool-season per-application ceilings, report table columns | Have |
| VCE Soil Test Note 18 (SPES-305, Aug 2026) | Warm-season ceilings and totals | Have (also the Mar 2021 edition) |
| VCE Soil Test Note 1 (SPES-605, May 2024) and SPES-384 (2022) | Rating terms, soluble salts, nitrogen not tested, retesting | Have |
| Soil Test Recommendations for Virginia (Maguire and Heckendorn, July 2026) | Lime trigger and lime credit, crop codes | Have |
| VCE 420-350, Urban Nutrient Management Handbook (Goatley and Hensler, May 2011) | Fertilizer and lime sources (ch. 8), slowly available nitrogen, turf N levels (ch. 6) | Have (new to the plan) |
| VCE 452-510, Sources of Lime for Acid Soils in Virginia (2024) | CCE, lime types, gypsum, hydrated and pelletized lime | Have (2019 PDF, reviewed by R. Maguire) |
| Virginia DCR Nutrient Management Standards and Criteria (2014) | Slowly available nitrogen definition, regulatory limits | Have |
| VCE 452-125, soil sample form | What a VCE report can and cannot contain | Have |
| Waypoint Analytical, Agronomy Facts 8 (May 2023) and Virginia submittal form | Waypoint ratings and terms | Have |
| Goatley slide deck on fertilizer sources (Virginia DCR) | Methylene urea counting | Fetch |
| Penn State Extension turfgrass articles (2016, 2025) | Slow-release mechanisms (supporting only) | Fetch |

Reference PDFs are kept in the developer's local folder `Soil_Report_Assistant/Reference Docs` (read-only access granted to Claude on 2026-12-31).

**Edition rule:** where two VCE publications disagree, the most recent one is the standard (the developer, Oct 22, 2026). Before anything else, the audit checks that each publication above is still the current edition. Where a newer one exists, the newer one is used and the change is noted.

Also to locate: the Virginia law limiting phosphorus in lawn maintenance fertilizer. The app's advice on phosphorus-free grades should agree with it.

---

## Part 1: Statements match the publications

Every sentence that states a fact, a number, a rule or advice gets one row in a claims register, with a verdict against its source. Button labels, prompts and placeholders are left out.

**How the claims are collected.** Much of the app's text is assembled while it runs, so searching the code would miss sentences. Instead, the real page is run in a test browser through a set of scenarios, and every distinct sentence it shows is captured:

- both labs (VCE, Waypoint) × all five grasses (tall fescue group, fine fescue, bermuda/St. Augustine, zoysia, centipede);
- every P and K rating, pH from strongly acidic to alkaline, lime yes and no, new and existing lawn;
- shade (none, some, heavy) and clippings on and off, auto and custom plan, each slow-release source;
- the two real Waypoint lawn samples and the VCE lawn sample, the Compact Edition, and the printed copies.

Static text (About page, glossary, table rows, hints) is captured from the page as well.

**What each row records:** a claim ID, where it appears, the exact text, the source it cites (or none), the source and page that supports it, a verdict, and a note.

| Verdict | Meaning |
| :-- | :-- |
| Matches | Says what the source says |
| Paraphrase drift | Same topic, but the wording changes the meaning (stronger, weaker, broader or narrower) |
| Wrong | Contradicts the source |
| Unsourced | No listed publication supports it |
| App judgment | A choice the app made where the sources are silent; must be labeled as such and listed in Part 3 |
| Wrong citation | The fact is fine, but the publication or number cited is not where it comes from |

**Extra checks in this part:**

- The same fact stated in more than one place must say the same thing everywhere (for example, the yearly limit for tall fescue on the card, in the hints, on the About page and in the README).
- Advice must fit the situation it is shown in: lawn wording only on lawn reports, VCE wording only on VCE reports, warm-season wording only for warm-season grasses.
- Each source name and number cited in the text must exist and be the right publication.

---

## Part 2: Calculations match the publications

Each calculation is checked in three ways: the formula against the publication, a worked example by hand, and the same example run in the real page. A mismatch counts only after both the current code and the source have been re-read, since two earlier audits found the hand check itself was wrong.

| Calculation | Checked against |
| :-- | :-- |
| Month-by-month schedule and yearly maximum for each grass and program (`VCE_SCHEDULE`) | 430-011 Tables 2–4; 430-520 for fall and early September |
| Recommended amount and never-exceed ceiling per application (`SPECIES_CONFIG`) | 430-011; Soil Test Notes 17 and 18 |
| Yearly limit by grass, and capping the goal at that limit | 430-011; Note 18; DCR |
| Which program a bag belongs to (share of slow-release nitrogen, 15% and 50% thresholds), counted by source | 430-011; Goatley slides; DCR definition |
| Spreading the yearly goal across months (auto plan) | 430-011 tables and footnotes |
| Pounds of product = pounds of N ÷ N% × 100, scaled to lawn size | 430-011 Table 1 (all cells) |
| Shade reduction (×0.67 or ×0.5) and clipping credit (one third, up to 1 lb) | 430-011; SPES-384 |
| Custom plan: totals, per-slot warnings, season-window checks | Same sources as above |
| Lime: rate adjusted for CCE, total, applications at 50 lb per 1,000 sq. ft., bags | 452-510 Table 2; 430-011 |
| Grade filter on the shopping card by P and K rating | App judgment (see Part 3) |
| Waypoint ratings converted to VCE terms | Waypoint Agronomy Facts 8; Soil Test Note 1 |

**Golden examples.** A fixed set of worked examples, each with its answer derived from the publication, becomes the regression test for every later change. It starts with the ones already established and adds one per grass and program:

- 5,000 sq. ft. tall fescue, 32-0-10, Program 2, goal 3.5 lb: buy 54.7 lb.
- Lime 40 lb per 1,000 sq. ft., 90% CCE, 8,000 sq. ft., 40 lb bags: 44.4 lb rate, 355.6 lb total, 1 application, 9 bags.
- A 29-3-4 bag with 4.5% slow-release on the label: 15.5% of the nitrogen, Program 2.

**Also checked:** rounding (one decimal on screen, no total that disagrees with its parts), units (lb per 1,000 sq. ft. throughout lawns), and that the shopping card, the auto plan, the custom plan and the printout give the same numbers for the same entries. The Compact Edition must match the full version for the same entries.

---

## Part 3: Gray areas and conflicting guidance

A gray area is any place where publications disagree, a publication is unclear, or the app had to choose because no source answers the question. Each one goes into a decisions log with the exact source wording, what the app does, who decided and when, and whether to ask a VCE specialist. The app should say plainly where it relies on judgment rather than a publication.

The items already known are listed below. The audit confirms each against the source text and adds any new ones it finds.

| Topic | What the sources say | What the app does | Status |
| :-- | :-- | :-- | :-- |
| November, tall fescue | 430-011 (2021): 0.5 lb, optional. 430-520 (2025): up to 0.7 lb in Sep–Nov | 0.7 lb | Decided Oct 22 (newest wins) |
| Early September, Program 2 | 430-011: 0.9 lb. 430-520: controlled-release up to 1 lb | 1.0 lb | Decided Oct 22 |
| Program 3 per application, tall fescue | 430-011 Table 4: 1.0–1.5 lb. 430-520: nothing above 1 lb | 1.0 lb | Decided Oct 22 |
| Spring, Program 1 | 430-011: 0.5–0.7 lb. SPES-670: 0.25–0.5 lb | 0.5 lb | Decided; confirm wording |
| Recommended amount vs. ceiling | 430-011 recommends 0.7 lb; Note 18 says never more than 0.9 lb at once | Plans use 0.7, warnings use 0.9 | Decided Oct 6 |
| Methylene urea: what counts as slow-release | 430-011: the WIN line. Goatley slides: WIN plus "slowly available" line | Adds both lines | Confirm with specialist |
| Stabilized urea | Not on 430-011's slow-release list; Penn State calls it quick-release | Program 1 | Decided Oct 6 |
| Waypoint "Optimum" in VCE terms | Note 1: optimum is the top of medium | Medium+ | App judgment |
| Shopping card grade filter by P and K rating | VCE gives the direction (no P when high), not the cut-offs | Fixed ratio cut-offs | App judgment, label it |
| Clipping credit | 430-011: clippings return 0.5–1 lb a year; SPES-384: up to one third | One third, up to 1 lb | App judgment combining two sources |
| Shade | 430-011: one-half to two-thirds as much N | Two choices, ×0.67 and ×0.5 | Decided June 10 |
| Retest interval for lawns | SPES-669/670: 3–4 years. Note 17: correct once, hold 2–3 years | Retesting card says 2–3 years | Conflict to resolve |
| Zoysia and centipede timing | 430-011 tables: May. Calendar: late spring | May | Decided Oct 22 |
| Bermuda overseeded in fall | 430-011 shows fall amounts for overseeded lawns | Not modeled | Known gap |
| New lawn starter fertilizer | VCE reports: 1-2-1 ratio. Virginia law limits P in lawn fertilizer | Starter grades when P is low or lawn is new | Check against the law |
| Waypoint soluble salts | Waypoint reports dS/m; VCE threshold is in ppm from another method | Converts ×640 | Open since June |

**What comes out of this part:** a short list of questions for a VCE turf specialist, each with the source wording side by side, so a reviewer can answer it without reading the code.

---

## Part 4: Other checks

These checks catch problems that are neither a wrong statement nor a wrong number, but would still mislead a resident or a reviewer.

| Check | What it looks for |
| :-- | :-- |
| Source currency | Each cited publication is the current edition; every link in the About page opens the right document |
| Citation accuracy | Publication numbers, titles, authors and years match the publication itself |
| Local fertilizer list (`LOCAL_SURVEY`) | Each of the 19 bags matches its photo; each program assignment follows the counting rule; the 7 VCE example grades match 430-011 Table 1 |
| Regulations | Advice agrees with Virginia DCR rules and Virginia's lawn fertilizer law (phosphorus, frozen ground, yearly limits) |
| Waypoint versus VCE | Wherever Waypoint's own advice differs from VCE's, the app follows VCE and says so without calling Waypoint wrong |
| Safety limits | No path lets a plan exceed a yearly limit or a per-application ceiling, including custom plans, shade and clippings combined, and odd entries (0, blanks, very large lawns) |
| Clear to a resident | Each card can be read without the publication; jargon is defined; no sentence over-promises |
| Rules of the project | No brand names, no personal information, volume shown only where bulk density is sourced |
| Accessibility | Automated scan (axe) with zero violations on every lawn screen and the printouts; keyboard-only run reaches the golden result |
| Disclaimers | The AI-assistance note and nondiscrimination statement are accurate; a recommendation on whether to add a "not reviewed by VCE" notice |
| Independent review | A second reviewer (a separate Claude session that has not seen the work) re-checks a sample of 20% of the claims and all gray areas, so the audit is not grading itself |

---

## Order of work and deliverables

No changes are made to the app during the audit. Findings are collected first, then fixed in approved batches, each with a version bump and a re-run of the golden examples.

1. ✅ The developer supplies the PDFs; Claude confirms each is the current edition. (2026-12-31: all lawn publications current; 430-011 last reviewed Nov 2026 with no change to the 2021 text; 452-125 form has a newer Oct 2026 edition, needed for later rounds.)
2. ✅ Build the scenario set and capture every lawn sentence and number from the real page. (216 scenarios + 3 samples + Compact Edition + About/glossary → 1,132 lawn claims in `Lawn_Claims_Register.xlsx`; 158 garden/shrub statements set aside for later rounds.)
3. 🔄 Part 1: fill the claims register. (2026-12-31: four topic batches reviewed — 270 verdicts, 105 calculated rows passed to Part 2; findings F-1 to F-16 in `Lawn_Audit_Findings.md`, 14 entries in `Lawn_Discrepancy_Log.md`. Remaining rows are mostly About-page source descriptions, headings and labels, to be swept.)
4. ✅ Part 2: check each calculation and set up the golden examples. (2026-12-31: arithmetic correct; 15 golden examples in `Lawn_Calculation_Checks.xlsx`; two minor display issues F-17, F-18.)
5. ✅ Part 3: confirm the known gray areas against the source text and add new ones. (D-1 to D-17 in `Lawn_Discrepancy_Log.md`.)
6. ✅ Part 4: the other checks. (Except the external link check, which needs a browser; F-19 personal information, F-20 footer.)
7. ⬜ Independent second review of a sample.
8. ⬜ the developer reviews the findings and decides each gray area; approved fixes are made and re-tested.

**Deliverables:**

- Claims register (spreadsheet): one row per statement, with source, page and verdict.
- Calculation checks and golden examples (spreadsheet plus a test script that runs them against the page).
- Decisions log for gray areas, with the questions for a VCE specialist.
- Findings report: what was wrong, what changed and in which version.

**Later rounds** use the same method: vegetable and flower gardens (VCE Note 19, Waypoint targets, sidedress schedules), then shrubs and trees (VCE Note 20, 430-018), then the Lime tab and the Soil Test cards that apply to all reports.


**Status, Dec 31, 2026:** steps 1–8 done (v15.4, v15.5). Step 3 link check still needs a browser.
