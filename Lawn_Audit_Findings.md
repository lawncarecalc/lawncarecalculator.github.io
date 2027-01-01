# Lawn Audit Findings (round 1)

**App version audited:** v15.3 (2026-12-22) · **Plan:** `Lawn_Content_Audit_Plan.md` · **Register:** `Lawn_Claims_Register.xlsx`
**Gray areas and discrepancies** are logged in detail in `Lawn_Discrepancy_Log.md` (the developer's interim decisions, 2026-12-31: keep VCE table amounts with a DCR note; newer VCE publications do not raise amounts above DCR limits).
**Status:** in progress — Part 1, batch 1 (programs and slow-release) reviewed 2026-12-31.

Severity: **A** = a number or rule the app shows that the cited source does not support, or that exceeds a state limit · **B** = wrong or misleading citation, or wording that changes the meaning · **C** = minor wording or consistency.

---

## Step 1 — Editions (done)

| Publication | Copy on hand | Current edition | Note |
| :-- | :-- | :-- | :-- |
| 430-011 Lawn Fertilization in Virginia | 2021 (VT/0621) | Same text; web page says "last reviewed November 2026" | Current |
| 430-520 Fall Lawn Care | Sept 2025 | Same | Current |
| 430-522 / 430-523 maintenance calendars | Feb 2025 | Same | Current |
| Soil Test Notes 17, 18 | 2021 text (VT/0321) | Web dates Aug 12, 2026 (review); same text | Current. Note 18 2021 and 2026 PDFs have the same text |
| Soil Test Note 1 (452-701) | May 2024 | Same | Current |
| SPES-384 | 2021/2022 | Same | Current |
| 452-510 Sources of Lime | 2019 PDF, reviewed by R. Maguire | Web: "reviewed September 2024" | Current; app's 2024 date is the web review date |
| Soil Test Recommendations for Virginia | July 2026 | Same | Current |
| DCR Nutrient Management Standards and Criteria | Revised July 2014 | Same (cited by 4 VAC 50-85 as "revised July 2014") | Current |
| 420-350 Urban Nutrient Management Handbook | May 2011 | Same | Older; use where newer VCE publications are silent |
| 452-125 soil sample form | 2019 | **Newer: Oct 23, 2026 (SPES-856NP)** | Needed for the garden round, not lawns |

---

## Part 1 — Statements: batch 1, programs and slow-release

### F-1 (A) — The app's 430-520 citations do not match what 430-520 says

The app attributes three cool-season rules to VCE 430-520 (Fall Lawn Care, Sept 2025): November up to 0.7 lb for Programs 1 and 2; Program 2's early-September application up to 1.0 lb; and Program 3 held to 1.0 lb per application ("nothing in 430-520 exceeds 1 lb"). 430-520 actually says (p. 3):

> "Applications of 1/2 to 1 pound of water-soluble nitrogen per 1000 square feet on 4- to 6-week intervals are very beneficial during this time … Similarly, an early to mid-September application of a controlled release nitrogen source (a material that contains ≥ 50 percent water-insoluble nitrogen) at levels of 1.5 to 2 pounds nitrogen per 1,000 square feet provides similar benefits."

So:
- **Early-September Program 2 at 1.0 lb** — 430-520's early-September figure is for ≥50% sources (Program 3) at 1.5–2 lb. Nothing in 430-520 sets a 1.0 lb figure for 15–49% sources. 430-011 Table 3, Note 17, SPES-670 and DCR all give 0.9 lb for cool-season slow-release. **Unsupported; exceeds DCR's 0.9 lb per 30 days for cool-season grasses.**
- **Program 3 cool-season at 1.0 lb "because 430-520 has nothing above 1 lb"** — the reason is wrong: 430-520 gives 1.5–2 lb for ≥50% sources. (See F-2 for whether 1.0 is allowed.)
- **November 0.7 lb** — supported, but not by 430-520's wording alone: Note 17 Program 1 shows November 0.7 for high quality, and SPES-670 allows up to 0.7 lb water-soluble N every 3–4 weeks in the fall window. 430-011 Tables 2–3 show 0.5 optional. Citation should change; the number can stay for Program 1.
- **Earlier decisions affected:** CLAUDE.md v11.2, v12.5, v12.6, v12.7 all rest on this reading of 430-520.

Affected claims (examples): "November allows up to 0.7 lb for Programs 1 and 2, and Program 2's early-September application up to 1.0 lb (VCE 430-520, "SON")…"; "Program 2, some slow-release (15–49%): 0.9 lb per application, or up to 1.0 lb in early September"; "Most each program can deliver: Program 1 = 2.6 lbs, Program 2 = 3.5 lbs…"; fine fescue "Program 2 at 1.9"; the cool-season table row "0.9–1.0 (P2)".

### F-2 (A) — State limits (DCR Standards and Criteria, 2014, Section VI) are stricter than several app amounts

DCR Section VI (home lawns, pp. 96–98):

> "Do not apply more than 0.7 pounds of water soluble nitrogen per 1,000 ft² within a 30-day period. For cool season grasses, do not apply more than 0.9 pounds of total nitrogen per 1,000 ft² within a 30-day period. For warm season grasses, do not apply more than 1.0 pounds of total nitrogen per 1,000 ft² within a 30-day period."

> "Provided the fertilizer label guarantees that the product can be used in such a way that it will not release more than 0.7 pounds of nitrogen per 1,000 ft² in a 30-day period, no more than 2.5 pounds of nitrogen per 1,000 ft² may be applied in a single application. Additionally, total annual applications shall not exceed 80 percent of the annual nitrogen rates for cool or warm season grasses."

| App amount | Source the app uses | DCR limit | Conflict |
| :-- | :-- | :-- | :-- |
| Warm-season quick-release ceiling 0.9 lb (warnings, custom plan) | Soil Test Note 18 ("never exceed 0.9") | 0.7 lb water-soluble per 30 days (all turf). SPES-669 (Feb 2025) also says 0.7 | Yes — Note 18 disagrees with DCR and the newer SPES-669 |
| Cool-season Program 3 1.0 lb per application | 430-011 Table 4 (1.0–1.5) | 0.9 lb total N per 30 days, unless the label-guaranteed extended-release exception applies | Yes, by 0.1 lb |
| Bermuda/St. Augustine Program 3 up to 1.5 lb | 430-011 Table 4 | 1.0 lb total N per 30 days, same exception | Yes |
| Cool-season Program 2 early September 1.0 lb | none valid (F-1) | 0.9 lb | Yes |
| Zoysia/centipede Program 3 1.0 lb | 430-011 Table 4 | 1.0 lb | No |

430-011 Table 4 itself exceeds DCR's per-30-day caps unless the extended-release exception is used; 430-011 does not mention that exception. **Decision needed (gray area G-1):** follow DCR caps everywhere (0.7 water-soluble, 0.9 cool / 1.0 warm total), or keep 430-011 Program 3 amounts and explain the label-guarantee exception and the 80% annual rule.

The "80%" note found in Step 1 is this rule: it applies only to the 2.5 lb single-application extended-release option.

### F-3 (resolved gray area) — Methylene urea counting has a VCE source

VCE 420-350, *Urban Nutrient Management Handbook* (Goatley and Hensler, 2011, DCR-funded), ch. 13, pp. 13-22 to 13-23, works a 40-0-0 methylene urea label listing "Slowly Available Water Soluble 20%" and "Water Insoluble Nitrogen 14%":

> "40-0-0: (20% + 14%) ÷ 40% = 85% … In the last fertilizer, there are two different materials making up the slowly available component of the total nitrogen."

and: "Slowly available nitrogen will be listed on the label as 'coated slow release,' 'water insoluble nitrogen,' etc."

This supports the app's rule (WIN line + slowly available line). **Recommend:** cite 420-350 alongside the Goatley slides; logged as resolved (D-9). 430-011's sentence ("listed … as WIN") describes the common case and does not contradict it.

### F-4 (B) — Retest interval: every source says 3 or 3–4 years

| Source | Wording |
| :-- | :-- |
| 430-011 (2021) | "Soil tests taken every three or four years"; "Every third year or so for most native soils" |
| 430-520 (2025) | "at least once every three years" |
| SPES-669, SPES-670 (2025) | "test home lawn soils every 3-4 years" |
| Notes 17, 18 | low/medium P or K: "sample soils again in 3 years" |
| SPES-384 | "about every 3 years"; amendments are "for the life of the soil test (3 years)" |
| Note 1 (2024) | recommendations hold for the same crop "for two to three years"; lime "should last two to three" years |

The app's Retesting card says 2–3 years for lawns, and "Recommendations can be repeated for up to three growing seasons" appears on the lawn tab. **Recommend:** lawns 3 years (or "3–4 years," matching the calendars); keep Note 1's "two to three years" only where it describes how long a report's recommendations hold.

### F-5 (B) — Cool-season spring timing differs between sources

430-011: April–May, 0.5–0.7 lb (P1), 0.5–0.9 (P2). Note 17: May 15–June 15, up to 0.7 (P1) / 0.9 (P2), "if nitrogen was not applied the previous fall or to help a new lawn." SPES-670: spring is second-best timing, 0.25–0.5 lb every 4–8 weeks. App: "April or May," 0.5 lb (P1), 0.9 (P2). The app's choice is defensible (430-011 window, SPES-670 amount for P1) but the P2 spring 0.9 has no second-best-timing limit. **Gray area G-2.**

### F-6 (C) — Note 17 Program 2 has no November application

Note 17 Program 2: Aug 15–Sept 15, Oct 1–Nov 1, May 15–June 15 (0.9 each). 430-011 Table 3 shows November 0.5 optional. The app gives Program 2 a November 0.7 slot. Within DCR (0.9 slow-release), but 0.7 for Program 2 November is not in any VCE table. Fold into G-1/F-1 decision.

### Checked and matching (batch 1)

- Program thresholds <15% / 15–49% / ≥50% (430-011 Tables 2–4; DCR ≥15% definition).
- WIN formula and 16-4-8 / 20-10-10 examples; "no WIN listed = quick-release unless sulfur-coated urea"; coated urea counts though not listed as WIN; "contains 50% organic" does not count (430-011 p. 3).
- Slow-release source list (430-011 p. 2; Notes 17/18); quickly available list (urea, ammonium sulfate, calcium nitrate). Stabilized urea as quick-release rests on Penn State (supporting source) — consistent with DCR's definition of water-soluble N ("does not have a controlled release").
- Product formula lb N × 100 ÷ %N (430-011 p. 6).
- Programs 2 and 3 "allow more N per application, fewer applications" (430-011 p. 4, "Source of Nitrogen").
- Warm-season window April 1–August 15 (430-011 p. 3); bermudagrass fall program (430-520 p. 4: 1 lb water-soluble N in September, then ¼–½ lb every 4–6 weeks until frost) — **note:** that 1 lb September application exceeds DCR's 0.7 water-soluble cap and DCR's warm-season window ("ends no later than one month prior to the first fall average killing frost date"). Add to G-1.
- Program 1 "does not reach the seasonal maximum" statements (430-011 Table 2 footnote x).
- Notes 17/18 describe only Programs 1–2 (true).
- Zoysia/centipede 1–2 lb a year (Note 18; SPES-669); fine fescue 1–2 lb (Note 17).

---

## Part 1 — Statements: batch 2, nitrogen amounts, timing, shade and clippings (reviewed 2026-12-31)

### F-7 (A, display) — Unrounded numbers shown to residents

Seen in the auto plan's "Site adjustments applied" line and the plan header:
- "so the plan delivers **2.5999999999999996** lbs from fertilizer" (tall fescue, clippings or some shade)
- "so the plan delivers **1.7879999999999998** lbs from fertilizer" (some shade + clippings)
- "**1.667** lbs N annual target (from 2.5 after shade/clippings)"; "⚠ 1.667 lbs cannot be reached…"
- "returning clippings supplies about **1 lbs**" (grammar)

The math is right; the display isn't rounded. **Fix:** round to one decimal (or two where the plan uses two) everywhere these values are printed; "about 1 lb."

### F-8 (B) — "Virginia limits" used for VCE maximums that are not state limits

The app says "Virginia limits annual nitrogen for Fine-leaf fescue to 2 lbs" and "Virginia caps annual nitrogen…" for fine fescue, zoysia and centipede (2.0 lb), and "capped from 2.5 — Virginia limit." DCR §VI sets the state annual rates at 3.5 lb (cool) and 4.0 lb (warm) and only says lower rates are "more suited to the fine leaf fescues … and non-overseeded zoysiagrass." The 2.0 lb figures are VCE maximums (430-011 Tables 2–4, footnote x: "the upper limits represent the maximum amount of N that should be applied"; Notes 17/18: "perform best at 1 to 2 pounds"). **Fix:** say "VCE's maximum" for those grasses; keep "Virginia's limit" for 3.5 and 4.0.

### F-9 (B) — Wrong or loose citations in the lawn text

| Text | Problem | Fix |
| :-- | :-- | :-- |
| About: "Never more than 0.9 lb of quick-release nitrogen in a single application (VCE 430-011; Soil Test Note 18)" | 430-011 gives no 0.9 quick-release figure; it cites DCR's 0.7 (p. 2). Only Note 18 says 0.9 | Cite Note 18 only, and note DCR/SPES-669 say 0.7 (D-1) |
| About: "Cool-season: 1.0 lb … (VCE 430-520: controlled-release N up to 1 lb per application)" and "0.9 lb … or up to 1.0 lb in early September (VCE 430-520)" | 430-520 says no such thing (F-1) | Follow D-2 and D-4 |
| Warm tab: "Bermudagrass/St. Augustine: max 4.0 lbs | Zoysiagrass… (SPES-669, SPES-670, Soil Test Note 18)" | SPES-670 is the cool-season calendar | Drop SPES-670 here |
| Cool tab: "A single well-timed fall application can meet many lawns' full needs." | 430-520 says this only of the 1.5–2 lb ≥50% slow-release September option, which the app does not offer | Add the condition, or remove (D-2) |

### F-10 (B) — Lawn-situation tables are the app's own tiers

Cool tab: low-maintenance 1.0–1.5, average 2.0–2.5, higher quality 3.0–3.5 lb. Warm tab: average bermuda 2.0–3.0, higher quality 3.0–4.0. No publication gives these tiers. Notes 17 and 18 do tier by "quality desired," with different totals — Note 17 Program 1: low 0.7–1.4, medium 1.4–2.1, high 2.1–2.8; Program 2: low 0.9, medium 0.9–1.8, high 1.8–2.7. Note 18 Program 1: low/medium 1.8, high 3.6; Program 2: low 1.0, medium 2.0, high 3.0. The app's tiers sit within 430-011's seasonal ranges (2.0–3.5 cool, 2.0–4.0 warm), so they aren't unsafe, but they aren't VCE's tiers. **Logged as D-13.** Fix options: replace with Note 17/18's quality tiers, or label the table "calculator's suggestion within VCE's 2.0–3.5 / 2.0–4.0 range."

### Checked and matching (batch 2)

- Clipping credit: "up to one-third of the seasonal nitrogen requirement" (430-011 p. 5) and "about 0.5–1 pound of nitrogen annually" (SPES-384 p. 2). The app's combined rule (one-third, at most 1 lb) is an app judgment combining both — reasonable, now with both sources found.
- Shade: "one-half to two-thirds as much nitrogen"; time applications after leaves fall; fine fescue in heavy shade: reduce further or omit until leaf collection is finished (430-011 p. 5). Running a shaded zone separately is the app's own advice (Help Desk) and is consistent.
- Fall emphasis and carbohydrate/root/density benefits; avoid heavy spring N (430-520 p. 3; 430-011 p. 3).
- Annual ceilings 3.5 cool / 4.0 warm (DCR §VI; 430-011); zoysia and centipede 1–2 lb (Note 18; SPES-669); fine fescue 1–2 (Note 17; 430-011).
- Warm-season months, zoysia May + optional July (430-011 Tables 2–4).
- Nitrogen not soil-tested (Note 1; 430-011 p. 1).
- Lime "covers a three-year period" (SPES-384: "for the life of the soil test (3 years)"); Note 1 says "two to three" — consistent enough.
- "Excess nitrogen runoff is harmful to the James River watershed" — accurate for Chesterfield; general water-quality basis in 430-011 p. 1. No specific source; acceptable as plain fact.

---

## Part 1 — Statements: batch 3, lime, pH, phosphorus and potassium (reviewed 2026-12-31)

New source used: *Soil Test Recommendations for Virginia* (July 2026), lawn crop codes 201–204 (pp. 85–90), which list the exact fertilizer ratios VCE prints for each P and K rating.

### F-11 (B) — The shopping card's P and K rules differ from VCE's own lawn recommendations

VCE's lawn-maintenance comments (codes 202 cool and 204 warm, comments 205–209; pp. 87, 90), identical for cool and warm grasses:

| P rating | K rating | VCE recommends |
| :-- | :-- | :-- |
| L–M | L | "a 1-1-1, 1-2-2 or 2-1-1 ratio fertilizer (… 10-10-10, 5-10-10, 10-20-20, 16-8-8)" |
| L–M | M–VH | "a 2-1-1 ratio fertilizer (… 16-8-8)" |
| H–VH | L | "a 2-0-1 or 3-0-1 ratio fertilizer, such as 22-0-14, 32-0-10, 19-0-7" |
| H–VH (or H) | M–H (or VH) | "any phosphorus free maintenance 'turf-type' fertilizer … e.g., 25-0-7" |
| VH | VH | "a nitrogen-only fertilizer" |

The app's card rules (its own cut-offs):
- **Medium P:** "a little P is fine (middle number up to about half the N); a phosphate-free product also works." VCE puts Medium with Low: P at **at least** half the N (2-1-1 or richer). "Phosphate-free also works" contradicts VCE for Medium P.
- **Low K:** K₂O at least about a quarter of the N. VCE's 2-0-1 / 3-0-1 means at least a third to a half.
- **Medium K:** K up to about a third of N — close to VCE's turf-type example (25-0-7).
- **High P:** P = 0 — matches.

**Recommend:** base the card's filter on comments 205–209 (and 201–204 for new lawns) instead of the app's cut-offs, and cite them. This replaces an app judgment with a VCE rule. Logged as D-14.

### F-12 (B) — Medium phosphorus and potassium wording understates VCE

Note 1 (452-701, p. 1): "When soils test Medium, plants sometimes respond to fertilizer and a moderate amount of fertilizer is typically recommended to maintain fertility." The Soil Test card says "A fertilizer with phosphorus may be used" (Medium), and the lawn tab shows "Phosphorus: Not needed, but may be used" for M+. For VCE reports, Medium (including M+) gets a P-containing ratio (F-11); DCR §VI (p. 98) also lists 1–2 lb P₂O₅ for M ("use the lower side" for M+). **Recommend:** "a moderate amount is typically recommended" for VCE Medium. Waypoint "Optimum" (mapped to M+) may keep "not needed," since Waypoint's own rec is 0 there — so the app needs to tell a VCE M+ from a Waypoint Optimum (D-14).

### F-13 (C) — Glossary still says calcitic lime "supplies calcium only"

Listed in the June 2026 audit and still present: glossary "dolomitic" entry, "Compare with agricultural (calcitic) lime, which supplies calcium only." The cards say "contains little to no magnesium." **Fix:** "supplies calcium and little magnesium."

### F-14 (C) — Lawn target pH and lime trigger, for context

Guidebook codes 201–204: "Target pH = 6.5"; new lawns: "lime possibly recommended at pH of 6.4 or less"; existing lawns: "no lime recommended until soil pH is 6.2 or less" (pp. 85–90). The pH card's "ideal range 5.8–6.8" comes from SPES-384 ("Most plants prefer a pH between 5.8 and 6.8"), so a lawn at pH 6.0 reads "ideal" while VCE would recommend lime. The card already defers to the report's lime figure, so no wrong amount results. **Option:** add "VCE's target for lawns is 6.5" to the lawn version of the pH card.

### Checked and matching (batch 3)

- Lime-type help: CCE ranges calcitic 80–100%, dolomitic 95–108%, hydrated 120–135%, Virginia minimum 110% for hydrated lime (452-510 Tables 1 and 5) — match exactly. (The June audit's concern that these ranges were reversed does not hold against 452-510; no change needed.)
- Pelletized lime: popular with homeowners, spreads without dust, maintains pH but "not as effective in raising the pH of very acid soils because the granules dissolve and react in a localized area"; use where pH is kept above 6.0 (452-510 p. 5) — matches.
- Hydrated lime: calcium hydroxide, "builders' lime," made from burnt lime and water, quick-acting, unpleasant to handle; maximum effect in three to six months vs. one to three years (452-510 pp. 5–6) — matches. (452-510's skin/eye caution is written for burnt lime; applying it to hydrated lime is reasonable.)
- Gypsum CCE "None" (452-510 Table 1) — matches.
- CCE adjustment formula (452-510 Table 2 and formula, p. 3) — matches.
- Lime credit 75/50/25/0% at 1–6, 7–12, 13–18, >18 months; trigger 0.2 pH units below target (0.1 for new turf); minimum 0.50 T/A (guidebook pp. 84, 97) — matches the About text.
- Lime ≤ 50 lb per 1,000 sq. ft. per application, intervals 1–6 months (Notes 17/18 p. 1) — matches.
- Low: "plants almost always respond"; High–Very High: "usually do not respond"; Very High with nothing recommended: retest the following year (Note 1 p. 1) — matches.
- New lawn 1-2-1 ratio (e.g., 5-10-5); 0-46-0 plus nitrogen-only route (guidebook comments 201c/w, 202c/w) — matches.
- Medium P 12–35 lb/A, Medium K 76–175 lb/A (Note 1, confirmed June 2026).

---

## Part 1 — Statements: batch 4, soil test terms and remaining lawn text (reviewed 2026-12-31)

### F-15 (C) — CEC "typical range" is wider than Note 1

Soil Test card: "TYPICAL RANGE: Virginia soils: 1-20 meq/100g." Note 1 (p. 3): "Natural soils in Virginia usually range in CEC from 1 to 12 meq/100g. A very sandy soil will normally have a CEC of 1 to 3 meq/100g." **Fix:** 1–12 meq/100g, cite Note 1. (Note 1 also calls the calculated values "of little use to most growers," which supports the card's "background information" framing.)

### F-16 (C) — Two small wording issues

- Lime card: "Your total of 40 lbs requires 1 application (40 lbs in 1 application), spaced 1-6 months apart." Spacing only applies to two or more applications. **Fix:** drop "spaced 1–6 months apart" when there is one application.
- Glossary (nitrogen): "The soil test N recommendation is always a preplant amount." True for gardens; on lawn pages the figure is a yearly total. **Fix:** limit that sentence to gardens, or say "for gardens."

### Note for the garden round (not a lawn finding)

Note 1 (p. 3, "Conversion Factors"): "1 pound of 5-10-5, 5-10-10 or 10-10-10 fertilizer = 2 cups"; "1 pound of ground limestone or ground dolomitic limestone = 1.5 cups." This is a VCE volume figure for the grades whose volume estimate was removed in v14.7 as unsourced. Re-check in round 2.

### Checked and matching (batch 4)

- Organic matter: "0.5% to 2.5% are ordinary for natural, well-drained Virginia soils"; higher is beneficial (Note 1 p. 2).
- Soluble salts: injury may start "above 844 ppm," measured in a 1:2 soil-to-water extract; elevated salts mainly from heavy fertilizer use (Note 1 p. 2). The ×640 dS/m-to-ppm conversion for Waypoint is still unsourced (open since June; logged as part of the Waypoint salts gray area in the plan).
- Medium: "plants sometimes respond; a moderate amount is recommended to maintain fertility" (Note 1 p. 1) — matches the Soil Test card text. (F-12 is about other places that say "may be used.")
- Lime ≤ 50 lb per 1,000 sq. ft. at one time (Notes 17/18).
- Sandy/low-CEC soils: smaller, more frequent applications with quick-release N (430-011 p. 4).
- Lawn measuring help (Google Earth, Google Maps, tape measure): practical instructions, no agronomic claims.

---

## Part 1 summary (all lawn batches)

| Severity | Findings |
| :-- | :-- |
| A — unsupported number or over a state limit | F-1 (430-520 misquoted; Program 2 early-September 1.0 lb unsupported), F-2 (DCR per-30-day limits), F-7 (unrounded numbers on screen) |
| B — citation or meaning | F-4 retest interval, F-5 spring timing, F-8 "Virginia limits," F-9 citations, F-10 goal tiers, F-11 P/K shopping rules, F-12 Medium wording |
| C — minor | F-6, F-13 glossary lime, F-14 lawn target pH, F-15 CEC range, F-16 wording |
| Resolved | Methylene urea counting now has a VCE source (420-350) |

Remaining register rows without a verdict are headings, labels, source titles, examples and garden text that showed up on lawn pages; they are swept at the end. Calculated numbers are checked in Part 2.

---

## Part 2 — Calculations (checked 2026-12-31)

Method: the real page functions run in a test browser (`audit/part2.js`, `c9.js`, `ce.js`), compared with hand calculations from the publications. Results and 15 golden examples are in `Lawn_Calculation_Checks.xlsx`.

| Calculation | Result |
| :-- | :-- |
| Pounds of product = lb N × 100 ÷ %N, all 45 cells of 430-011 Table 1 | 40 exact; 5 differ by 0.1 lb because VCE's own table rounds inconsistently (e.g. 32-0-10 at 1.0 lb: exact 3.125, VCE 3.2). Pass |
| Auto plan across 5 grasses × 3 programs × 8 goals (120 cases) | Every slot within its cap, every total within the seasonal cap, total = the goal or the most the program can deliver. Pass |
| Program from the label, by source (coated, methylene urea, stabilized, none) | All match 430-011 and 420-350 worked examples. Pass |
| Shade (×0.67 / ×0.5) then clippings (one-third, at most 1 lb) | Matches the order and figures in 430-011 p. 5 and SPES-384. The clipping credit always takes the full one-third (the "up to" maximum) — app judgment, noted |
| Lime: CCE adjustment, total, 50 lb split, bag count | Golden example 44.4 / 355.6 / 1 / 9 confirmed; 120 lb → 3 applications. Pass |
| Waypoint → VCE ratings (VL→L−, LO→L, ME→M, OP→M+, VH→VH) | Works as designed; whether OP should equal M+ is D-14 |
| Shopping card, auto plan and printout for the same entries | Identical (53.1 lb in the golden example). Compact Edition identical to the full version for both samples. Pass |
| Yearly maximum per program | Match 430-011 Tables 2–4 except where F-1/D-4 apply: tall fescue P2 3.5 (Tables: 3.2; with Note 17's November 0.7: 3.4), fine fescue P2 1.9 (Tables: 1.8) |

### F-17 (C) — Per-application amounts don't always add to the displayed total

Each row is rounded separately, so the rows can be 0.1 lb off the "Total fertilizer to purchase" line: tall fescue 3.4 lb on 5,000 sq. ft. shows rows 14.1 + 14.1 + 10.9 + 14.1 = 53.2 but a total of 53.1; three of five test plans were off by 0.1. The N column can also add to 2.51 for a 2.5 goal (0.67 × 3 + 0.5). **Fix:** compute the total from the rounded rows (or round the rows so they sum to the total).

### F-18 (C) — A negative goal gives a negative amount inside the plan builder

`buildAutoSlots` returns −1 for a goal of −1. The input screens block negative entries before this point (`nRateAdjust` returns 0), so a resident shouldn't see it. **Fix:** guard the function anyway.

**Part 2 conclusion:** the arithmetic is correct. Every numeric problem found traces to an input amount (F-1/D-4 early-September 1.0 lb; D-2/D-3 Program 3 amounts vs DCR), not to the calculations.

---

## Part 3 — Gray areas (checked 2026-12-31)

Every gray area in the plan was checked against the source text. All are now in `Lawn_Discrepancy_Log.md` (D-1 to D-17) with exact quotes and page numbers. Status: 1 resolved (D-9 methylene urea), 2 app errors with proposed fixes (D-4, D-10), 8 interim decisions, 6 open questions for the soil scientist. New this step:

- **D-15 Virginia phosphorus law.** Code of Virginia § 3.2-3607 bans phosphorus in lawn *maintenance* fertilizer since Dec 31, 2013, but not in "lawn fertilizer" — products for new turf, repair, or turf whose soil test within three years shows a deficiency (2VAC5-405-10). The app's advice (P only for new lawns or Low/Medium P) is consistent. The DCR Standards are enforced on lawn-care companies (2VAC5-405); homeowners aren't named.
- **D-16 soluble salts conversion** (open since June) and **D-17 clipping credit default** logged.

---

## Part 4 — Other checks (2026-12-31)

| Check | Result |
| :-- | :-- |
| Source currency | All lawn publications current (Step 1) |
| Citation accuracy | Problems listed in F-1, F-9. Also: 452-510 is cited 15 times but never linked (C); 420-350 and the DCR Standards are not in the About source list (C) |
| Link check | **Not completed.** This workspace can't open the 53 external links directly. Can be done in your Chrome on the live site if you want it |
| Local fertilizer list | 19 bags: 5 Program 1, 11 Program 2, 3 Program 3 — each assignment follows the counting rule (re-run through the app's own function). The 7 VCE example grades all appear in 430-011 Table 1. Bag photos not available here, so label figures were not re-checked against photos |
| Regulations | DCR §VI limits (F-2, D-1–D-3, D-5, D-8); Virginia phosphorus law consistent (D-15) |
| Waypoint vs VCE | The app follows VCE where they differ, without calling Waypoint wrong (e.g. the ENR text, N recommendation cap) |
| Safety limits | Custom plan flags a 1.2 lb quick-release application ("Exceeds Program 1 max of 0.7 lb") and a season of 3.6 lb ("over 3.5 lb ceiling"); auto plan never exceeds caps (Part 2). Pass |
| Clear to a resident | Main issues: unrounded numbers (F-7), "Virginia limits" wording (F-8) |
| No brand names | Pass on screen. One internal code key is named `holly-tone` (not shown to users; rename for tidiness) |
| **No personal information** | **Fail (F-19)** |
| Volume only where sourced | Lawn pages show weight only. Pass |
| Accessibility | axe-core: 0 violations on the Soil Test tab and the lawn tab (custom plan, all sections open) for all three lawn samples |
| Disclaimers | Nondiscrimination statement, product disclaimer and AI-assistance declaration present (F-20) |
| Independent review | Pending (step 7) |

### F-19 (A, privacy) — A resident's street address and lab number are in the code

`index.html`, in the comment above the flower sample report: a resident's lab number and street address (not repeated here) The repository is public on GitHub, so this is published. `CLAUDE.md` mentions the address or lab numbers in 3 places. Project rule 12 is "No PII anywhere in code or comments." **Fix:** remove from both files. (Git history keeps old versions; removing it from history is a separate step if wanted.)

### F-20 (B) — The footer reads as an official VCE publication

The footer uses VCE's partnership and nondiscrimination statement and says "this publication," and the product disclaimer says "Virginia Cooperative Extension does not endorse these products." Given Extension's concern about the tool, a reader could take it as a VCE publication. There is no notice that VCE has not reviewed it. **Recommend:** add a plain line such as "This tool was built by a Master Gardener volunteer and has not been reviewed or endorsed by Virginia Cooperative Extension," and consider whether VCE's statements belong in the footer at all.


## F-21 · "Agricultural" lime means either type (found by the independent review)

VCE Note 1: a report's "agricultural" lime recommendation means calcitic or dolomitic limestone is fine. The app had described agricultural lime as calcitic only. **Fixed in v15.4** (dropdown "Agricultural (either type)", lime cards, lime-help box, glossary).

## Step 7 · Independent review compared

A second agent, not shown my verdicts, checked a sample of statements against the PDFs (`audit/independent_review.md`). It agreed with F-1 (430-520 misquoted), F-2 (DCR limits), D-1–D-3, F-8, F-11 and F-15. New from it: F-21 above, and that 430-520 does not mention shade (citation removed in v15.4). It could not read table shading in 430-011 (Program 3 spring through June; zoysia July optional); those stay as I read them and are on the soil-scientist list. Its tally: about 30 match, 8 drift, 8 wrong, 4 wrong citation, 3 app judgment, 1 unsourced — all covered by the findings above.

## Step 8 · Fixes applied

- **v15.4 (group 1, all approved):** F-19 PII; D-4 Program 2 September 0.9 (tall P2 max 3.4, fine 1.8); 430-520 citations; F-8 Virginia limit vs VCE maximum; F-7/F-17 rounding and rows = totals; D-10 lawn retest about 3 years; F-21; F-13, F-15, F-16, F-18; three sources added.
- **v15.5 (group 2):** F-11 card follows VCE comments 201–209; F-12 Medium wording (Note 1) and Waypoint Optimum; F-20 footer.
- **Not changed, by decision:** F-14 lawn pH target; F-10 goal-tier labeling; a DCR per-30-day note. Where DCR is stricter than a VCE table, the app keeps the VCE amount (interim decision); these are logged in `Lawn_Discrepancy_Log.md` for the soil scientist.
- **Still open:** link check of 53 external links (needs Chrome).
