# 🌱 Soil Test Report Assistant

![Version](https://img.shields.io/badge/version-5.6-2c5f3e) ![Build](https://img.shields.io/badge/build-single%20HTML%20file-3d8b5f) ![Sources](https://img.shields.io/badge/built%20from-VCE%20publications-b8862f) ![Region](https://img.shields.io/badge/region-Virginia%20%C2%B7%20Zone%207b-33688f)

> **No more guessing what to feed your lawn or garden.**

An interactive web tool for Virginia homeowners to interpret soil test results and calculate fertilizer and lime needs for **lawns, vegetable gardens, flower beds, and landscape shrubs and trees** — built entirely from official Virginia Cooperative Extension publications and peer-reviewed regional research.

> 🗂️ Single self-contained HTML file. No server, no build step, no external dependencies except Google Fonts.

---

## 🧪 Overview

The calculator accepts soil test reports from two labs. **One question** on the Soil Test tab — "what is this report for?" — tells the app both the lab (VCE / Virginia Tech or Waypoint Analytical) and the purpose (lawn, vegetable garden, flower garden, or shrubs & trees), and every rating scale, unit, and interpretation note adjusts automatically from that single answer.

> 🏛️ **VCE / Virginia Tech Soil Testing Laboratory** — reports in lb/A (P, K) and lbs/1,000 sq. ft. (lawn lime) or lbs/100 sq. ft. (garden lime).

> 🔬 **Waypoint Analytical** — reports in ppm (P, K, micronutrients), dS/m (salts), and lbs/1,000 sq. ft. (all lime). Rating bands use Waypoint's own published values from Agronomy Facts 8.

**The tool is gated by design.** Only the Soil Test Report and About & Instructions tabs are visible when you first open it — every calculator tab is hidden until you've entered a report and disclosed its purpose. This reflects a deliberate philosophy: you shouldn't be able to apply fertilizer without a soil test telling you your starting point. Once you answer that one question, the single matching calculator tab appears (Lime appears alongside Shrubs & Trees reports only; every other tab calculates lime itself).

---

## 🌱 Two Ways to Use It: Compact Edition and Full Version &nbsp; `new in README v3.9` · vegetable gardens `new in README v4.0` · flower gardens `new in README v4.1`

When you open the plain address, the page asks which version you want. A button at the top right switches between them at any time, and what you've typed stays put.

| | Compact Edition | Full version |
| :-- | :-- | :-- |
| **Reports** | Waypoint Analytical **lawn** reports (cool- and warm-season), **vegetable garden** and **flower garden** reports | Every report type: VCE or Waypoint; lawns, vegetable gardens, flower gardens, shrubs & trees |
| **What you enter** | *Lawn:* grass, lawn size, the report's annual N, P and K ratings, and lime. New lawn and "More options" (shade, clippings, lime CCE and bag size) are optional. *Vegetable garden:* bed size, a crop and/or the report's N, synthetic or organic N products, each nutrient the report's Soil Fertility Guidelines lists above 0 (tick it, type its number, choose a product), and lime. | Every value on the report, then the calculator tab for your purpose |
| **What you get** | *Lawn:* the "What to look for at the garden center" card (all three programs, grades seen locally, how much to buy and when to apply it) plus the lime plan. *Vegetable or flower garden:* preplant and side-dress (or flower-schedule) amounts for each nitrogen product, one amount and method per nutrient, and lime, in pounds and ounces. Both have a **Print shopping list** button. | Interpretation cards for every value, the same shopping card, a bag checker, custom application plans, and the garden and shrub calculators |

**Same numbers.** The Compact Edition calls the same functions as the lawn tabs and the Vegetable and Flower Garden tabs, so the same entries give the same capped N goal, program maximums, month-by-month amounts, grades, nitrogen plan, nutrient amounts and lime figures. It just asks fewer questions.

**Why the garden form asks for the report's numbers, not ratings.** On three real Waypoint garden reports, the Soil Fertility Guidelines number was the lab's actual instruction and the rating bar didn't predict it: magnesium rated Medium got 0, sulfur and boron rated Optimum still got amounts, and the numbers changed with the crop code. So the Compact Edition sizes each nutrient straight from the report's number. Very small amounts (boron, manganese) come with a dissolve-in-water instruction, and sulfur is marked "covered" when the sulfate of potash or ammonium sulfate on the list already supplies it.

**How the Compact Edition flows.** One page, no Next buttons. Each section appears once the one above it is answered, and a "Still needed" line lists what's missing until the shopping list can be shown. If you say your report is from VCE or is for shrubs and trees, it tells you so and offers a button to open the full version. Four sample buttons fill in real Waypoint reports (cool-season lawn, warm-season lawn, vegetable garden, flower garden) so you can see a finished example.

**Sharing a link.** Add `?mode=ce` to the end of the page address to send someone straight to the Compact Edition, or `?mode=full` for the full version. **Start Over** keeps you in whichever version you're using.

**Not in the Compact Edition (by design):** checking a bag you already have, custom application plans, soil test ratings for gardens, organic phosphorus and potassium products (their VCE rates are tied to a rating), the Complete N-P-K mode for flower gardens, VCE reports, and shrubs and trees.

**Flower gardens in the Compact Edition** (README v4.1) use the vegetable garden form with one change: step 2 asks for the kind of flower bed (annuals, perennials, roses or spring-flowering bulbs), which sets the schedule. A Waypoint flower report often prints two rows (for example "Garden-Home" and "Perennials"); use the row for your bed.

---

## 📋 The Tabs

Tab bar order: **Soil Test Report, About & Instructions** (always visible), then six calculator tabs that appear one at a time as your soil test discloses its purpose.

| | Tab | What it does |
| :-- | :-- | :-- |
| 🩺 | **Soil Test Report** | Interprets every value — pH, Buffer Index, P, K, Ca, Mg, organic matter, salts, CEC, base saturation, lime, micronutrients — each with a plain-English card and rating pill. An "Action" box only appears where a lab actually issued a recommendation tied to that value (P, K, Lime, the N-vs-ceiling check) — pH, Buffer Index, Base Saturation, CEC, Organic Matter, and Soluble Salts are diagnostic/educational only, since neither VCE nor Waypoint ties an action to those readings directly; their substance (e.g. "see the Lime Recommendation card") lives in plain prose instead of a styled box. One combined question ("what is this report for?") determines lab, units, and which calculator tab appears. Waypoint's Base Saturation field can be calculated in-place from a %H (Hydrogen Saturation) entry when your report doesn't print Base Saturation by name. **Continue to [X] Calculator** pre-fills that tab. The tab shows one step at a time `new in README v4.2`: report type, then size (plus grass type and lawn status for a lawn), then the values, split into "Main values" (pH, P, K, lime, and N on Waypoint lawns) and an open "Everything else on your report" section. Steps stay once shown, sample reports show everything they fill, and **Show all steps** shows the whole form. |
| 📖 | **About & Instructions** | Universal on-ramp (how the gating works), a per-tab mini-guide for each calculator, a dedicated explainer for the Vegetable Garden tab's single-nutrient philosophy, source documentation, and the WIN/program guide. |
| ❄️ | **Cool-Season Lawns** | Tall fescue, bluegrass, ryegrass, fine fescue. Up to 5 custom application slots, each with its own N-P-K and slow-release source (coated urea, methylene urea, stabilized, or none). Includes clipping-return and shade adjustments. Full CCE-adjusted lime math built in. Steps appear one at a time `new in README v4.3`: the nitrogen goal after the lawn size, P and K after the goal, then the shopping card and lime. "Help me choose my N goal" (open by default for VCE reports) and "More options" (clippings, shade) sit under the nitrogen box; the bag checker and custom plan are under "Plan my applications (optional)". **Show all steps** shows the whole form. |
| ☀️ | **Warm-Season Lawns** | Bermuda, St. Augustine, zoysia, centipede — distinct N ceilings per species. Clipping and shade controls; no nitrogen after August 15. Full CCE-adjusted lime math built in. Same step-by-step layout as Cool-Season Lawns. |
| 🪨 | **Lime** | For **Shrubs & Trees** reports only — Cool/Warm-Season Lawns, Vegetable Garden, and Flower Garden all calculate lime directly on their own tab now. Lime quantities adjusted by product CCE and bag size; schedules multiple applications; warns on gypsum. |
| 🥬 | **Vegetable Garden** | `new in README v4.5` Uses the same form as the Compact Edition, with the full version's extras. Seven steps that appear as you fill them in (**Show all steps** shows the whole form): bed size; crop and/or the report's nitrogen (with "About this crop": feeding level, target pH, side-dress timing); nitrogen products to compare (synthetic, organic, both, or one product from the full list including VCE Note 19 fixed rates); other nutrients, ticked from the Soil Test ratings — on a Waypoint report each amount comes from the report's Soil Fertility Guidelines number, on a VCE report from VCE's amendment for the rating; lime; new bed; More options (organic matter, lime CCE and bag size, Estimated N Release comparison). The shopping list gives each nitrogen product's full plan, every other nutrient's amount and how to apply it, and lime, in pounds and ounces, with a collapsed "Source and notes" and bulk-density box per product. Calcium is handled by lime. Values from the Soil Test tab fill in. |
| 🌸 | **Flower Garden** | `new in README v4.6` Uses the same form as Vegetable Garden and the Compact Edition: bed size; flower bed (annual, perennial, rose, bulb) and/or the report's nitrogen; nitrogen products (synthetic, organic, both, one product from the full list, or **one complete N-P-K fertilizer**, whose P and K rows then say they're covered); other nutrients ticked from the Soil Test ratings; lime (type checked against the magnesium rating); new bed; More options. Shopping list in pounds and ounces with the flower timing card. |
| 🌳 | **Shrubs & Trees** | Six plant types. Fertilize only on signs of deficiency. Steps appear one at a time. Application area = twice the canopy. P and K ratings come from the Soil Test tab. Lime, when needed, uses the standalone Lime tab. |

---

## ❄️ Cool-Season Lawn Limits

Annual N ceilings and per-application limits follow **VCE 430-011 (Tables 2–4)** and **DCR 2014**.

| Grass | Annual N ceiling | P1 /app | P2 /app | P3 /app |
| :-- | :-- | :-- | :-- | :-- |
| Tall fescue / bluegrass / ryegrass | 3.5 lbs/1,000 sq. ft. | 0.7 | 0.9 | 1.0 |
| Fine-leaf fescue | 2.0 lbs/1,000 sq. ft. | 0.7 | 0.9 | 1.0 |

🍂 Primary fertilization window: **September through November**.

---

## ☀️ Warm-Season Lawn Limits

| Grass | Annual N ceiling | Notes |
| :-- | :-- | :-- |
| Bermudagrass / St. Augustinegrass | 4.0 lbs/1,000 sq. ft. | Highest-N warm-season grasses |
| Zoysiagrass | 1.0–2.0 lbs/1,000 sq. ft. | Per Soil Test Note 18 / SPES-669 |
| Centipedegrass | **1.0–2.0 lbs/1,000 sq. ft.** ✳️ | Most fertilizer-sensitive grass in Virginia |

> ✳️ **Corrected in README v1.7:** centipedegrass was previously listed as 0.5–1.0 lb in error. The VCE annual ceiling is **1.0–2.0 lbs** (Soil Test Note 18 / SPES-669).

> 🛑 **Hard cutoff:** no nitrogen after **August 15** on any warm-season grass. Late-season nitrogen invites winterkill — especially in shade.

---

## 🍃 Site Adjustments &nbsp; `new in README v1.7`

Both lawn tabs now adjust the nitrogen plan for two real-world conditions, each grounded in **VCE 430-011**.

> ♻️ **Clipping return** — returning clippings recycles nitrogen. Toggle it on and the calculator reduces your annual target by up to one-third, capped at 1 lb/1,000 sq. ft. — the amount clippings actually return.

> ☁️ **Shade** — a three-position control (full sun / some shade / heavy shade) applies VCE's stated range: heavily shaded grass needs one-half to two-thirds the nitrogen of full sun. Shade reduction applies first, then clippings. Mixed-shade lawns should run the shaded zone as a separate calculation.

---

## 🛒 What to Look For at the Garden Center &nbsp; `new in app v10.6`

The lawn tabs tell you **what to buy**, not just how to enter it. A "What to look for" card sits at the top of the plan section, before "Build a plan for me." For **Program 1, 2 and 3** it lists the N-P-K ranges to look for and the **grades seen locally** that fit, each with how much to buy for the season and how much to apply in each month, for the lawn size entered in step 1 (lb N ÷ N% × 100 × lawn size ÷ 1,000; per 1,000 sq. ft. if no size is entered). Months that get the same amount are grouped, so a lighter November or spring application shows its real size (for example "32-0-10 — buy ~10.6 lbs for the season; apply ~2.8 lbs in September, October and April or May, ~2.2 lbs in November"). Each program box also shows the months it allows, the amount per month, the most it can deliver in a year, and whether that reaches your target. In **auto mode** the annual nitrogen target is **capped at Virginia's limit** (3.5 lbs tall fescue/bluegrass/ryegrass, 4.0 bermuda/St. Augustine) or **VCE's lower maximum** (2.0 fine fescue, zoysia, centipede) and the app says so; **Custom mode is not capped** and only warns. Lawn-tab notes show only the lab you chose (Waypoint or VCE). One **Print shopping guide & plan** button prints the card, the lime plan, and the application plan if one has been built.

**What narrows the list** *(changed in README v4.9 / app v15.5: follows VCE's own lawn report comments)*

The card now uses the fertilizer ratios VCE prints on its lawn reports for each phosphorus and potassium rating (*Soil Test Recommendations for Virginia*, July 2026, comments 201–209; the same for cool- and warm-season grasses). Each card line cites its comment number.

| P rating | K rating | VCE recommends (existing lawn) | Grades the card keeps |
| :-- | :-- | :-- | :-- |
| Low–Medium | Low | 1-1-1, 1-2-2 or 2-1-1 (10-10-10, 5-10-10, 16-8-8) — comment 205 | P₂O₅ and K₂O each at least 0.4 × N |
| Low–Medium | Medium–Very High | 2-1-1 (16-8-8) — comment 206 | P₂O₅ and K₂O each 0.3–0.75 × N (P at least 0.4) |
| High–Very High | Low | 2-0-1 or 3-0-1 (22-0-14, 32-0-10, 19-0-7) — comment 207 | P₂O₅ 0, K₂O at least 0.3 × N |
| High–Very High | Medium–High | phosphorus-free "turf-type" (25-0-7) — comment 208 | P₂O₅ 0, K₂O up to 0.35 × N |
| Very High | Very High | nitrogen only — comment 209 | P₂O₅ 0, K₂O 0 |

New lawns follow comments 201–204: low or medium P → a 1-2-1 starter (P₂O₅ at least equal to N); low/medium P with very high K → 0-46-0 plus nitrogen-only (or a 1-2-1 starter); high P with low/medium K → 0-0-50 or 0-0-60 plus nitrogen-only (or 2-1-2); both high → nitrogen only. A Waypoint **Optimum** rating is treated as needing no extra P or K, since Waypoint's own recommendation there is 0. Grass type and the annual N target set the per-application amount and flag programs that can't reach the target.

There is **no soil-type selector**. Chesterfield County soils are mostly clay, and sandy soils are farther east.

**Where the grades come from.** `LOCAL_SURVEY` in `index.html` holds 19 bag labels (fall 2026) photographed from a local distributor's website listing of in-stock products. Each bag's program is worked out from its label by source (see Nitrogen Programs below). When the soil test needs something not in the survey (for example straight potash or 0-46-0) the card says so and suggests asking at the counter. Stock changes, so grades are "seen locally," never a guarantee. A grade that appears under two programs (marked †) was seen with different slow-release sources on different bags: read the bag's footnote. The list also includes the **7 example grades from VCE 430-011 Table 1** not already in the survey (6-2-0, 10-10-10, 16-4-8, 28-0-4, 20-0-0, 38-0-0, 45-0-0), marked ‡. VCE gives the grade only, not its slow-release content, so following 430-011 ("if water-insoluble nitrogen is not listed... assume it is all water-soluble") they count as quick-release (Program 1). *Added README v3.4 (app v12.3).*

> ⚠️ **Reading the bag correctly** — The program is set by how much of the nitrogen is slow-release, as a **% of total nitrogen** (not % of bag weight), and **what the slow-release nitrogen comes from decides what counts** (coated urea: footnote figure; methylene urea: the Water Insoluble Nitrogen line plus the "slowly available nitrogen from methylene urea" footnote, added together; stabilized or nothing listed: not slow-release). Once you have a bag, the **Check my bag** step builds the full plan from it.

🌊 Apply P only when your soil test calls for it. No brands endorsed — the bag's guaranteed-analysis label is always the authority.

---

## 🔢 Nitrogen Programs (slow-release share)

Per **VCE 430-011, Tables 2–4**. The full publication defines three programs; the condensed Soil Test Notes 17/18 describe only the first two.

| Program | Slow-release % of total N | Cool-season, per application | Warm-season, per application | Notes |
| :-- | :-- | :-- | :-- | :-- |
| 🟡 **Program 1** | < 15% | 0.7 lb N | 0.7 lb N recommended (0.5 in April and August for bermudagrass / St. Augustine); Soil Test Note 18 says never more than 0.9 lb in one application; DCR and SPES-669 say 0.7 | Quick-release; more applications needed |
| 🟢 **Program 2** | 15–49% | 0.9 lb N (430-011 Table 3; Soil Test Note 17) | 1.0 lb N (0.5 in April and August for bermudagrass / St. Augustine) | Slow-release component on the bag |
| 🔵 **Program 3** | ≥ 50% | 1.0 lb N (low end of 430-011 Table 4's 1.0–1.5) | Bermudagrass / St. Augustine 1.0–1.5; zoysiagrass / centipedegrass 1.0 | Majority slow-release; fewest applications |

**Months and applications per program (app v11.3).** Each grass and program has its own list of allowed months, one application per month, taken from VCE 430-011 Tables 2–4, plus that program's seasonal limit (a hard cap). The "What to look for" card and the auto plan both use this one table, so they always agree; Custom-plan warnings use it too.

| Grass | Program 1 | Program 2 | Program 3 |
| :-- | :-- | :-- | :-- |
| Tall fescue / bluegrass / ryegrass | Sep 0.7, Oct 0.7, Nov 0.7 (opt.), Apr or May 0.5 (opt.) → 2.6 | Sep 0.9, Oct 0.9, Nov 0.7 (opt.), Apr or May 0.9 (opt.) → 3.4 | Sep 1.0, Oct 1.0, Apr–Jun 1.0 (opt.); capped at 2.8 |
| Fine-leaf fescue | Sep 0.7, Apr 0.7 (opt.) → 1.4 | Sep 0.9, Apr 0.9 (opt.) → 1.8 | Sep 1.0, Apr or May 1.0 (opt.) → 2.0 |
| Bermuda / St. Augustine | Apr 0.5 (opt.), May–Jul 0.7 each, Aug 0.5 (opt.) → 3.1 | Apr 0.5 (opt.), May–Jul 1.0 each, Aug 0.5 (opt.) → 4.0 | Apr–May 1.5, Jun–Jul 1.5, Aug 1.0 (opt.); capped at 3.2 |
| Zoysia / centipede | May 0.7, Jul 0.7 (opt.) → 1.4 | May 1.0, Jul 1.0 (opt.) → 2.0 | May 1.0, Jul 1.0 (opt.) → 2.0 |

Amounts are lb N per 1,000 sq. ft.; the number after the arrow is the most the program can deliver in a year. November allows up to 0.7 lb for Programs 1 and 2 (Soil Test Note 17; SPES-670; 430-011 shows 0.5); Program 3 has none (430-011 shows 0). Where VCE publications differ, the calculator follows the most recent one, but never above Virginia's DCR limits (decision, Dec 31, 2026). Remaining disagreements between sources are listed in `Lawn_Discrepancy_Log.md`. The Program 1 spring application is held to 0.5 lb (SPES-670). The plan uses the fewest applications that reach your target (required months first, then optional ones); if no program can reach it (tall fescue at 3.5 lbs, for example), the plan delivers the most it can and says which program comes closest. Never fertilize frozen soil; no warm-season nitrogen after August 15.


**Two numbers per application, kept separate.** The *recommended* amount (VCE 430-011, Tables 2–4) sizes the plan and the product quantities the app suggests. The *never-exceed* ceiling (Soil Test Notes 17 and 18) drives warnings — in the custom planner an amount between the two shows a soft "above VCE's recommended" note rather than an error. Centipedegrass follows VCE's combined zoysia/centipede column; an earlier flat 0.5 lb limit had no VCE source and was removed (Oct 2026).

**How the calculator counts the slow-release part** (entered by *source*, because the same label word, "slowly available," appears on different kinds of bag):

| Source named after "from" on the bag | Counts as | Example |
| :-- | :-- | :-- |
| Coated urea (polymer- or sulfur-coated) | The footnote figure | "6.3% controlled release urea nitrogen from polymer coated urea" → 6.3 |
| Methylene urea / urea-formaldehyde | The *Water Insoluble Nitrogen* line **plus** the "slowly available … from methylene urea" footnote | 0.5% WIN + "6.8% slowly available" → 7.3 (÷ 32 = 23%, Program 2) |
| Stabilized (dicyandiamide, NBPT) | Nothing — not slow-release | "28.9% stabilized nitrogen" → Program 1 |
| Nothing listed | Nothing — assume quickly available | Program 1 |

The counted figure is a percent of bag weight, so the calculator divides it by total N. Based on **VCE 430-011** (earlier edition CSES-135P), **Penn State Extension**, and M. Goatley's Virginia Tech slide deck (hosted by Virginia DCR), whose worked example adds the two methylene urea lines (5.6% + 5.7% on a 32% bag). *Changed in README v2.8: earlier versions counted only the WIN line.* The "How to read a bag label" panel now includes a made-up sample label worked through step by step. Checked against 15 retail bags photographed at garden centers: nine land in Program 1, five in Program 2, and one in Program 3 — and trusting the footnote word alone would have misclassified five of them.

---

## 🪨 Lime & CCE

Lime quantities are adjusted by the product's **Calcium Carbonate Equivalent (CCE)**, validated against **VCE 452-510**: the adjustment factor is simply 100 ÷ CCE.

> 🔀 **Lime now lives on each tab that needs it, not a separate tab.** The standalone **Lime tab** only appears for **Shrubs & Trees** reports. Cool-Season Lawns, Warm-Season Lawns, Vegetable Garden, and Flower Garden each do the complete CCE-adjusted calculation on their own tab instead — enter your product's CCE and bag size right there, no need to visit a separate tab. The underlying math is factored into a single shared `calcLimeForBed()` function so every tab uses the same formula.

> 🚫 **Gypsum is not lime** — gypsum (calcium sulfate) has a CCE of zero and does not raise pH. Every lime calculator warns if a near-zero CCE is entered.

> 💧 **Pelletized lime timing** — the pellet must absorb moisture and slake before it reacts, so apply it when soil moisture is reliable (fall/early spring or before rain), not into a dry summer lawn. For beds, work it in.

---

## 🥬 Vegetable Garden

Based on **VCE 452-719 / SPES-687P (Soil Test Note 19)** and **VCE 426-323 / SPES-803P (Fertilizing the Vegetable Garden)**, supplemented by UMD Extension, Clemson HGIC, Rutgers NJAES FS626, NC State Extension, Ohio State University Extension, Penn State Extension, and NMSU Cooperative Extension (see Primary Sources below).

### A single-nutrient system, not a blended fertilizer

Vegetable crops differ in how much nitrogen they need over a season and when they need it, but a complete N-P-K fertilizer locks all three nutrients into one fixed ratio, so applying enough of it to meet a crop's nitrogen need almost always over- or under-supplies phosphorus and potassium at the same time. Rather than recommending one N-P-K product for the whole bed, this tab addresses each nutrient that's actually low on its own — VCE Note 19's own approach. Pick a crop and one merged panel shows its feeding level, target soil pH, research-based nitrogen default, and sidedress timing together. Choose a nitrogen source (organic or synthetic, always single-nutrient). Phosphorus, potassium, calcium (full version, VCE reports by rating), magnesium, sulfur, and every micronutrient (zinc, manganese, copper, iron, boron) then each get their own row in the results — rating and amount pulled automatically from the Soil Test tab, with a choice between an organic and a synthetic source wherever both exist, so you're never forced to over-apply one nutrient to correct another. Lime is calculated on this same tab, CCE and bag size included.

If you have a Waypoint report, enter its "SOIL FERTILITY GUIDELINES" number for each nutrient in that nutrient's own row. **On a Waypoint report the number decides, not the rating** `changed README v4.1`: above 0, the product is sized to it; blank or 0, nothing is added, whatever the rating. (On real reports the numbers didn't follow the ratings: Medium got 0 for magnesium but amounts for sulfur and boron.) VCE reports don't print an equivalent number, so they use VCE Note 19's rating-based flat rates. Medium counts as low only for phosphorus, potassium and magnesium (Note 19); the manganese and boron flat rates apply only at Low. Amounts on the garden, flower and shrub tabs are in pounds and ounces (grams under 1 oz) `changed README v4.1`.

> ⚖️ **Tomatoes and peppers always get the full preplant nitrogen amount, regardless of P/K test level.** VCE Note 19 calls for splitting a *complete fertilizer* in half when soil already tests High/Very High in phosphorus or potassium — the only way to avoid over-applying P/K from a blended product is to reduce the whole dose, nitrogen included. That constraint doesn't exist here: nitrogen is its own separate product, and phosphorus/potassium are each already sized independently (and skipped entirely when adequate) by this tab's own single-nutrient system. So the preplant amount is never split — every crop gets the full amount, then the crop's sidedress schedule on top, same as every other crop on this tab.

| Feeding level | Crops |
| :-- | :-- |
Every crop starts from the same preplant rate, **0.2 lb N per 100 sq. ft.** (2 lbs per 1,000), the rate VCE's report gives every vegetable and flower garden (*Soil Test Recommendations for Virginia*, 2026, comments *221–*225) `changed README v5.0`. Feeding levels follow the 2026 VCE crop publications and mainly change the sidedress schedule:

| Feeding level | Crops |
| :-- | :-- |
| **Heavy feeders** | Tomatoes, potatoes, sweet corn, broccoli & cauliflower, spinach, lettuce, cucumbers, squash & pumpkins, melons, onions/garlic/shallots |
| **Medium feeders** | Peppers & eggplant, cabbage, beets & Swiss chard, leafy greens (kale, collards, mustard), beans & peas, sweet potatoes, asparagus |
| **Light feeders** | Carrots, root crops (radishes, turnips, parsnips) |

### Sidedress timing

The calculator applies VCE's three-to-four-week timing rule: a nitrogen application has its greatest effect three to four weeks after it is applied. Sidedressing too early pushes vegetative growth at the expense of flowering and fruiting. Crop-specific notes include:

`changed README v5.0`: timing and the number of sidedressings follow the 2026 VCE crop publications (426-series); amounts per area still come from Rutgers FS626 Table 2 (a question for a soil scientist).

- **Tomatoes** — three sidedressings: 1–2 weeks after the first fruit cluster begins to develop, 2 weeks after the first ripe tomato, and 1 month later.
- **Peppers** — after the first fruit sets; eggplant is a heavier feeder.
- **Potatoes** — after tubers begin forming (VCE allows a second).
- **Sweet corn** — when plants are 12–18 inches tall.
- **Onions** — 1–2 weeks after bulbs begin to enlarge.
- **Cucumbers** — one week after blossoming begins. **Squash** — twice, one week after blossoming and again later.
- **Lettuce** — only if deficiency shows. **Carrots** — only if plants look pale. **Radishes** — none.
- **Sweet potatoes, asparagus** — general guidance; no VCE or Rutgers publication on hand.

### Nitrogen sources

Both synthetic and organic sources are available. Calcium nitrate (15.5-0-0) also supplies calcium (blossom end rot and tip burn are mainly caused by uneven watering, not a soil calcium shortage). Organic options include blood meal (medium-rapid release), fish meal, feather meal (slow release), soybean meal (7-1.5-2), cottonseed meal (7-3-2), and poultry manure. Nitrogen content varies by brand, so each product has a box for the N % printed on your bag; it starts with a typical figure that you can change, and the amounts follow it `README v5.6`. Bat guano was removed (no source in the NC State or Clemson tables lists it as a nitrogen source). VCE Soil Test Note 19's own flat rates (e.g. 5 lbs blood meal per 100 sq. ft.) are offered as a bypass that skips the percentage calculation entirely.

### Volume estimates and bulk density

Where a product's bulk density is backed by a source meeting this project's sourcing standard (see Primary Sources), the calculator shows both weight and a cups/tablespoons volume estimate. Where no such source exists, it shows weight only and invites you to enter your own product's bulk density (lbs/ft³ or kg/m³, from the label or technical data sheet) for an estimate — **not** the specific gravity from an MSDS/SDS, which reflects the pure crystal or absolute compound density rather than the packaged granular form (confirmed with a real product: a Sulfate of Potash SDS lists SG 2.66 ≈ 166 lbs/ft³ absolute crystal density, while the actual granular product is 75–81 lbs/ft³ loose — using the SDS figure would understate the correct volume by roughly half).

### Organic matter nitrogen credit

Soil rich in organic matter releases meaningful nitrogen on its own, and applying a full fertilizer recommendation on top of that can oversupply nitrogen. Both Vegetable Garden and Flower Garden credit this using a University of Maryland Extension formula — 0.4 lbs N per 1% organic matter per 1,000 sq. ft. per season — built from two figures independently confirmed across multiple land-grant universities: soil organic matter holds roughly 1,000 lbs of nitrogen per acre for every 1 percentage point (Penn State Extension, NC State Extension), and roughly 60–80 lbs of that per acre becomes plant-available in a typical season through microbial mineralization (Penn State Extension).

If your report is from Waypoint, you'll also see their own printed "Estimated N Release" (ENR) figure, which can look different from this calculator's number. Comparing ENR against organic matter percentage across 22 real Waypoint reports showed why: below about 5.6% organic matter, Waypoint's ENR scales at close to the same rate as the university-sourced formula above (~18–19 lbs/acre per 1% OM), but at 5.6% and above it holds flat at exactly 150 lbs/acre regardless of how much higher organic matter actually goes — two reports at 6.5% and 13.4% OM both showed 150. We contacted Waypoint directly to ask about this, and they confirmed it: their model is linear up to a plateau, above which they attribute no further nitrogen-related crop response no matter how much higher organic matter climbs, and the guideline is not crop-specific (so it isn't unique to the "Garden-Home" crop code these reports happened to use). Waypoint also confirmed ENR is purely informational on their reports — it is not factored into their own printed nitrogen fertilizer recommendation. *(Correspondence with Waypoint Analytical, August 2026)* This calculator uses the UMD formula for every report, VCE or Waypoint, so the credit keeps scaling with your soil's actual organic matter instead of leveling off.

---

## 🌸 Flower Garden

For annual beds, perennial borders, rose gardens, and spring-flowering bulbs. The nitrogen field is **optional** — research-based defaults are used when left blank.

| Type | Default N rate | Key timing rule |
| :-- | :-- | :-- |
| Annual flowers | 0.20 lbs/100 sq. ft. preplant `changed README v5.0` | Optional mid-season application at half the preplant amount |
| Perennial flowers | 0.20 lbs/100 sq. ft. spring only `changed README v5.0` | Compost often sufficient once established |
| Roses | 0.20 lbs/100 sq. ft. each month `changed README v5.1` | Six applications, March–early August (VCE Note 19); none after early August (UMD Extension) `changed README v5.2`. Rate: VCE's report figure for roses |
| Spring-flowering bulbs | 0.40 lbs/100 sq. ft. (NC State); Clemson's lower 0.10–0.20 is shown for comparison `README v5.4` | At planting + at emergence (the emergence feeding helps next year's bulbs, not this season's flowers); **never after flowering** |

> 🌼 **Avoid excess nitrogen** — it produces lush foliage at the direct expense of blooms.

**Sources, corrected in README v4.1:** VCE Soil Test Note 19 gives flower *timing* (preplant; roses every month March–August) but no flower *rates*. Since README v5.0 the annual and perennial rate is the 0.2 lb VCE's report gives flower gardens (University of Maryland suggests 0.1); since README v5.1 the rose rate is VCE's 0.2 too (it was 0.15, the middle of NC State's range); since README v5.2 the stop date comes from UMD Extension (no rose fertilizer after early August), because NC State has withdrawn *Roses for North Carolina*. Earlier versions showed the full amount for the annual mid-season application and only two rose applications; both were fixed.

### One form, one extra choice `README v4.6`

Flower Garden now uses the same form as Vegetable Garden. Step 3 has one choice Vegetable Garden doesn't: **one complete N-P-K fertilizer** (10-10-10, 5-10-5, a few organic complete products, or any grade typed from the bag). Its amount is set by the nitrogen; the phosphorus and potassium rows in step 4 then say they're covered, so neither is added twice. Otherwise, nitrogen products and every other nutrient work as on Vegetable Garden (individual products, sized from the Waypoint report's numbers or VCE's amendment for the rating). VCE Note 19's fixed-rate nitrogen options aren't offered for flowers.

Lime uses the same CCE-adjusted calculation as Vegetable Garden, and the lime card checks the lime type against your magnesium rating.

**Volume estimates:** 10-10-10 and 5-10-5 used an unsourced 1.75 cups per lb, and a typed grade 1.75 or 2.5; these are now weight only, with a box for your product's bulk density (the app's bulk-density sourcing rule).

---

## 🌳 Shrubs & Trees

Based on **VCE Soil Test Note 20 (SPES-336P)** and **VCE 430-018 (HORT-120P)**.

> ✅ **Fertilize only on signs of deficiency.** Healthy plants — and plants next to a regularly fertilized lawn — typically need no supplement.

| Type | N range (lbs/1,000 sq. ft.) | pH target |
| :-- | :-- | :-- |
| Deciduous shrub | 3–6 | 5.5–7.0 |
| Evergreen shrub | 1–3 | 5.0–6.5 |
| Acid-loving shrub (azalea, rhododendron, camellia…) | 1–2 | 4.5–6.0 |
| Deciduous tree | 3–6 | 5.5–7.0 |
| Evergreen tree | 1–3 | 5.0–6.5 |
| Acid-loving tree (pin oak, red maple…) | 1–3 | 4.5–6.0 |

🌲 **Area:** enter canopy diameter or L×W — fertilizer is applied to twice the canopy area, since feeder roots extend well past the drip line (Note 20). **Turf adjacency:** overlap with a fertilized lawn caps each application at 1.5 lbs N/1,000 sq. ft. (430-018).

**Changes in `README v4.7` (app v15.0):** phosphorus and potassium ratings now come from the Soil Test tab instead of being asked again on this tab. Products are listed by grade and type, without brand names. Cups per pound are shown only where sourced (ammonium sulfate, urea and calcium nitrate, VCE Note 19); other products and a typed grade show weight, with a box for your product's bulk density. If no nitrogen is entered, the low end of VCE's range for the plant type is used, and the field says which number.

**Changes in `README v4.8` (app v15.1):** the steps appear one at a time, as on the lawn and garden tabs. Plant type comes first; the size step appears once a type is chosen; the lawn-nearby, nitrogen and fertilizer steps appear once there is an application area. A step stays visible once shown, a step holding a value is always shown, and **Show all steps** shows everything. Results and amounts are unchanged.

---

## 🌡️ How to Get a Soil Test

> 🏛️ **VCE / Virginia Tech Soil Testing Laboratory** — forms and sample boxes at your local Extension office. Mail to 145 Smyth Hall (MC 0465), 185 Ag Quad Ln, Blacksburg VA 24061. Fee (in-state): $10 routine, $4 organic-matter add-on. More at [soiltest.vt.edu](https://soiltest.vt.edu).

> 🔬 **Waypoint Analytical** — submit form at [waypointanalytical.com](https://www.waypointanalytical.com). Richmond lab: 7621 Whitepine Road, Richmond VA 23237 · 804-743-9401. Test codes: S1M (lawn) or S3M (garden, includes micronutrients).

🍂 Sample in fall or early spring for the most accurate results. Don't sample when soil is extremely wet. Take 10–12 sub-samples per area and mix before submitting.

---

## 📚 Primary Sources

<details>
<summary>🌿 <strong>VCE Core Publications</strong> (click to expand)</summary>

| Publication | Title |
| :-- | :-- |
| 430-011 / SPES-334P | Lawn Fertilization in Virginia **(authoritative for the 3-program structure)** |
| 430-018 / HORT-120P | Fertilizing Landscape Trees and Shrubs |
| 430-520 / SPES-223P | Fall Lawn Care |
| 430-522 / SPES-669P | Maintenance Calendar for Warm-Season Turfgrasses |
| 430-523 / SPES-670P | Maintenance Calendar for Cool-Season Turfgrasses |
| 452-717 / SPES-306P | Soil Test Note 17 — Cool-Season Grasses *(condensed)* |
| 452-718 / SPES-305P | Soil Test Note 18 — Warm-Season Grasses *(condensed)* |
| 452-719 / SPES-687P | Soil Test Note 19 — Vegetable and Flower Gardens |
| 452-720 / SPES-336P | Soil Test Note 20 — Home Shrubs and Trees |
| 452-701 / SPE-605NP | Soil Test Note 1 — Explanation of Soil Tests |
| 452-510 / SPES-158P | Sources of Lime for Acid Soils in Virginia `added README v1.7` |
| 426-323 / SPES-803P | Fertilizing the Vegetable Garden |
| 426-200 / SPES-802P | Annual Flowers: Culture and Maintenance |
| SPES-384NP | Your Soil Test Report Simplified |
| DCR 2014 | Virginia Nutrient Management Standards and Criteria |
| — | **Soil Test Recommendations for Virginia** — Master Recommendation Guidebook (Maguire & Heckendorn, VT Soil Testing Lab, July 2026) `added README v2.1` — the full reference behind every crop-code recommendation VCE's lab computer generates; used to confirm lawn N per-application caps, that sulfur/copper aren't on VCE's recommendation list for any crop, and to source the lime pH-trigger threshold and previous-lime-credit schedule |

Plus the per-crop 426-series vegetable guides (tomatoes, potatoes, sweet corn, brassicas, leafy greens, cucurbits, root crops, beans, alliums).

</details>

**Supplementary regional sources** — used only where VCE is silent; all from land-grant Cooperative Extension programs and consistent with VCE on material points:

- 🌿 **UMD Extension** — vegetable N rates by feeding level; organic-matter N credit; annual/perennial flower care; when to stop feeding roses (after early August); tree & shrub guidance; general water-soluble-fertilizer application method
- 🌿 **Penn State Extension** — *Turfgrass Fertilization: A Basic Guide* and *Enhanced Efficiency Nitrogen Fertilizers for Turfgrasses* (P. Landschoot): label names for slow-release nitrogen, stabilized urea is quick-release, release mechanisms of coated vs. methylene-urea products `added README v2.4`. Also independently confirms both halves of the organic-matter N credit formula: total N held per 1% organic matter ("Managing Soil Health: Concepts and Practices," C. White) and typical annual mineralization rate ("Nutrient Management to Improve Nitrogen Efficiency and Reduce Environmental Loss," D. Beegle) `added README v2.2`
- 🌿 **Clemson HGIC** — sidedress guidance; calcium nitrate; tree & shrub timing (ANSI A300)
- 🌿 **Rutgers NJAES** — FS626 organic fertilizer N% and release rates (NPK content only — not a bulk-density source); FS1220 spring bulbs
- 🌿 **Clemson HGIC** — *Spring-Flowering Bulbs*: a lower bulb rate (1–2 lb 10-10-10 per 100 sq. ft.), shown for comparison `added README v5.4`
- 🌿 **NC State Extension** — calcium nitrate rationale; blossom-end-rot framing; spring bulb rates (Franklin County Center article); pelletized-lime timing; manganese application rates and pH-availability guidance (Torres Quezada, 2024 — vegetable-crop-specific rate, cited as the closest sourced figure available, not separately validated for ornamentals)
- 🌿 **NC State Extension, supporting** — Gardener Handbook ch. 16 (sandy soils, okra side-dressings) and ch. 17 (typical organic fertilizer analyses); Vance County *Fertilizer Guide* (every side-dress amount in the app falls in its ranges); Franklin County *Fertilizing Trees in the Landscape* (no fertilizer for newly planted trees) `added README v5.6`
- 🌿 **Cornell Nutrient Management Spear Program, University of Maryland Extension, Michigan State University Extension** — independently corroborate the manganese pH-availability threshold (~6.5) as general soil chemistry, not tied to any one crop
- 🌿 **UT Extension** — Program 3 (>50% WIN) application-rate corroboration
- 🌿 **Waypoint Agronomy Facts 8** — rating labels, units, Buffer pH terminology, K optimum bands by CEC
- 🌿 **Hood College Center for Coastal and Watershed Studies (FFSN)** — general principle that a water-soluble fertilizer can be dissolved in water and applied to soil in place of a dry broadcast (used for small-quantity micronutrients like manganese and boron, where the calculated amount is often too little dry material to spread evenly by hand)

**Bulk density / volume conversion sources** — a narrow exception to the policy below, used only for physical density data (converting a weight into a cups/volume estimate), never for an agronomic rate or recommendation:

- 🌿 **Ohio State University Extension, Ohioline FABE-550** — bulk density for triple superphosphate and ammonium nitrate
- 🌿 **NMSU Cooperative Extension, Guide H-119** — direct oz/cup bulk density for muriate of potash, elemental sulfur, langbeinite

---

## ⚖️ Source Policy

VCE comes first; where VCE publications disagree, the newest one is the standard, but never above Virginia DCR limits. Where VCE is silent, sources are used in this order: NC State, Clemson, UMD, Rutgers, Penn State. When two of them disagree, the app follows the higher-ranked one and may show the other for comparison. `changed README v5.5` Sources outside the Mid-Atlantic land-grant network are not used, **except** for bulk-density/volume-conversion data specifically (Ohio State, NMSU above) — a narrow exception for physical measurements where no closer regional source publishes the equivalent figure, not a general policy change for agronomic recommendations. Where no source meeting this standard exists for a product's bulk density, the calculator shows weight only rather than an estimated volume, and never accepts an MSDS/SDS specific gravity as a substitute (see Vegetable Garden section above).

> 📐 **Conformance principle** — trace every figure to the **primary** publication, not a secondary or abridged one. The condensed Soil Test Notes (17/18) describe only Programs 1–2; the full **430-011** defines all three. When program structure or per-application caps are in question, 430-011 is the source of truth.

---

## ⚠️ Limitations

- **The tool is gated by design** — every calculator tab is hidden until you enter a soil test report and disclose its purpose on the Soil Test tab. You cannot reach a lawn, garden, or shrub calculator without a soil test's starting point; this is intentional, not a bug.
- **Lawn N cannot be estimated from a soil test** — VCE 430-011 is explicit. The N figure on a lawn report is a research-based guideline, not a measured deficiency. The same is true for vegetable and flower gardens — the nitrogen field is optional and falls back to a research-based default for your crop/flower type when left blank.
- **Healthy shrubs and trees do not need fertilizer** — VCE Note 20 is explicit.
- **Recommendations are valid for ~three years** — retest every 3–4 years for lawns, 2–3 for active vegetable beds.
- **Soil texture is never inferred** from CEC or Buffer Index values.
- **Virginia soils and climate** — primary audience is Chesterfield County and the Piedmont clay belt (Zone 7b); recommendations are appropriate statewide.
- **Flower Garden's complete N-P-K choice is not available on Vegetable Garden or in the Compact Edition** — a deliberate difference, not an inconsistency to be fixed.

---

## ♿ Accessibility

The calculator targets **WCAG 2.1 AA** conformance, the standard required by Virginia Tech Policy 7215 and ADA Title II (effective April 24, 2026).

> ⚠️ **The specific counts and automated-tool results below are from the July 6–7, 2026 audit and predate the July 21–29 restructure** (single-nutrient system, tab gating, report-type consolidation, Flower Garden's mode toggle, and related markup changes). The underlying practices remain in place and new instances of each pattern were applied to new markup as it was built, but the exact figures (23 headers, 39 links, etc.) and the axe/Lighthouse scores have not been re-run against the current build. Treat this section as "what the approach has been," not a current scorecard, until a fresh automated pass is run.

### What was done

- **Form labels** — every `<label>` is programmatically associated with its input via `for`/`id` pairing, including dynamically generated fields (application slots, per-nutrient amendment rows, inline Waypoint targets).
- **Tab widget** — full ARIA tab pattern (`role="tablist"`, `role="tab"`, `role="tabpanel"`, `aria-selected`, `aria-controls`). Every visible tab keeps `tabindex="0"` so plain sequential Tab reaches all of them — an earlier "roving tabindex" design (only the active tab in the Tab sequence, others reachable only by arrow key) was tried, found to cause a real, confirmed "Tab skips the next tab" bug via live testing, and reverted. Arrow-key navigation (Left/Right/Home/End) remains available as an additional way to move between tabs, filtered to only the tabs currently visible.
- **Live regions** — result panels use `aria-live="polite"` so screen readers announce updated calculations. Soil test input is debounced at 300ms to prevent announcement chatter.
- **Heading hierarchy** — card-header divs converted to semantic `<h3>` elements; visually hidden `<h2>` added to each tab panel; decorative emoji marked `aria-hidden="true"`. Interactive elements (e.g. sample-report buttons) are never placed inside a `role="heading"` element — this caused a real, confirmed focus-skip bug in Chrome and was fixed by moving the buttons into a sibling `role="toolbar"` region.
- **Color independence** — action boxes include screen-reader-only status prefixes ("Action needed:", "Monitor:", "Good:") so status is conveyed by text, not color alone.
- **Fieldset grouping** — related input pairs (P value + P rating, K, Ca, Mg) wrapped in `<fieldset>` with `<legend>`; micronutrient block grouped with a visible legend.
- **Hidden fields removed from tab order** — form blocks that are hidden until a report type is selected (e.g. the VCE/Waypoint field layouts, lawn-specific fields) carry `inert` alongside `display:none`, so their inputs can't be reached by keyboard while invisible.
- **External links** — `target="_blank"` links include a screen-reader-only "(opens in new tab)" notice and `rel="noopener"`.
- **Toggle buttons** — collapsible-section buttons have `aria-expanded` and `aria-controls`, synced in JavaScript on every open/close.
- **Contrast** — text is designed to pass 4.5:1 minimum contrast ratio against its background. One real failure from this gap was found and fixed July 30, 2026 (two card-header subtitles reused a color token designed for light backgrounds against a dark one, actual ratio 2.2:1) — every other color pairing introduced since the restructure was then checked by computing actual WCAG ratios and all pass, closest margins ~4.76–4.84:1. This was a manual, targeted check, not a full automated re-run — see warning above.
- **Font-size floor** — no text smaller than 0.75rem (12px).
- **Validation** — N-rate inputs linked to validation output via `aria-describedby`; ceiling violations set `aria-invalid="true"` and announce via `role="alert"`.
- **Skip link** — hidden "Skip to main content" link appears on first Tab keypress.

### Testing

**axe-core re-run (October 31, 2026, Compact Edition build, app v13.2):** 0 violations on the start screen, the Compact Edition (empty, filled with a sample, and the VCE "not covered" message), the full version, and the About tab at 1100 px and 380 px. A keyboard-only walk through the Compact Edition reaches only visible controls and can complete the form.

Automated (July 6–7, 2026, predates the restructure — see warning above): **axe-core 4.x** via Puppeteer — 0 violations, 42 rules passing. **Lighthouse** — 100 Accessibility. See [`Accessibility_Testing_Checklist.md`](Accessibility_Testing_Checklist.md) for the full manual testing plan.

**WAVE re-scan (August 10, 2026, app v8.0 build):** 0 errors, 0 contrast errors. 200 Features, 85 Structure, 140 ARIA. 76 alerts, in the same two accepted, deliberate categories as the July 2026 scan this replaces — "JavaScript jump menu" (every `onchange`-triggered select recalculates instantly rather than waiting for a submit button, by design, for the instant-feedback UX this tool depends on; mitigated via `aria-live` regions rather than adding confirm buttons to ~55 dropdowns) and "Link to PDF document" (external VCE publication links, which already carry a visible "(PDF)" indicator). Alert count rose from 60 (July 2026 scan) to 76 as new content was added — expected given several new interpretation-card rewrites and a new source document added since; not indicative of a new problem class. (AIM Score not visible in this scan's screenshot — not restated here rather than guessed.)

---

## 🗂️ Supporting Documents

| Document | Description |
| :-- | :-- |
| `CLAUDE.md` | Development context for AI-assisted sessions — implementation, source boundaries, critical rules, session log |
| `Accessibility_Testing_Checklist.md` | 34-item manual testing plan for WCAG 2.1 AA — keyboard, screen reader, visual, and automated tool checks |
| `Fertilizer_Grades_Table.md` | Brand-free garden-center grades table, organized by phosphorus need |
| `Lawn_Fertilizer_Product_Survey.md` | Full marketplace survey behind the grades table |
| `Liming_Materials_CCE_Survey.md` | CCE values for garden-center liming materials (validates the Lime tab) |
| `Calculator_Conformance_Audit_Plan_v2.md` | Audit methodology with translation / unit / data-flow phases |
| `Conformance_Audit_Findings_Round1.md` / `Round2.md` | Findings from validating against real soil test reports |
| `VCE_Calculator_Fun_Facts.docx` | Highlights for new users |
| `README.html` | Styled (color) version of this README for hosted use |

---

## 🙏 Attributions

- **Chantel Wilson** — Assistant Professor and 4-H STEAM Extension Specialist, Virginia State University
- **Michael Goatley Jr.** — Professor and Extension Specialist, Virginia Tech

Virginia Cooperative Extension is a partnership of Virginia Tech, Virginia State University, the U.S. Department of Agriculture (USDA), and local governments, and is an equal opportunity employer. For the full nondiscrimination statement, please visit ext.vt.edu/accessibility.

**Disclaimer:** Commercial products are named in this publication for informational purposes only. Virginia Cooperative Extension does not endorse these products and does not intend discrimination against other products that also might be suitable.

**Declaration of AI assistance:** During the preparation of this tool, the author(s) used Claude (Anthropic) to assist with code generation, content drafting, and document synthesis. After using this tool, the author(s) reviewed and edited the content as needed and take full responsibility for the content of this publication.

> 🌱 *This calculator is not an official VCE product. It is a homeowner tool built from VCE publications for personal use.*

**Changes in `README v4.9` (app v15.4–v15.5, Dec 31, 2026 lawn audit):** cool-season Program 2 September is 0.9 lb, not 1.0 (no source gave 1.0), so tall fescue Program 2 now tops out at 3.4 lb and fine fescue at 1.8; citations that credited VCE 430-520 with amounts it does not give were corrected. The yearly cap for fine fescue, zoysia and centipede is now called VCE's maximum, not a Virginia limit. A report that says "agricultural" lime means either calcitic or dolomitic limestone (VCE Note 1). Lawns: retest about every 3 years. The shopping card follows VCE's own fertilizer ratios for each P and K rating, and Medium P or K now reads "a moderate amount is typically recommended" (VCE Note 1). Numbers on screen are rounded, and plan rows always add up to the total. The About page adds the Urban Nutrient Management Handbook, the DCR Standards and 452-510 as sources, and a note that the tool is not a VCE publication. Full details: `Lawn_Audit_Findings.md`.

**Changes in `README v5.0` (app v15.6, Dec 31, 2026 garden audit):** vegetable and flower gardens start from VCE's 0.2 lb N per 100 sq. ft. (annuals and perennials were 0.1; roses stay 0.15, bulbs 0.4). Feeding levels and sidedress timing follow the 2026 VCE crop publications (tomatoes now get three sidedressings, squash two, onions after bulbing, carrots only if needed); amounts per area still come from Rutgers FS626. A new bed gets all its lime before planting, worked in half deep and half shallow when above 10 lb per 100 sq. ft. (Note 19); established beds stay at 5 lb per application. Low calcium with no lime recommended now gets gypsum (full version, VCE reports). For low sulfur a sulfate form (gypsum) is listed first (Waypoint). Garden pH target is 6.0–7.0. Cottonseed meal is 7-3-2 and soybean meal 7-1.5-2 (FS626 Table 1); the dried cow manure option was removed; nitrate of soda and ammonium nitrate cup figures were corrected. Citations that credited Rutgers or Note 19 with things they don't say were fixed. Full details: `Garden_Audit_Findings.md`.

**Changes in `README v5.2` (app v15.8, Jan 1, 2027):** link check of every About-page source. NC State withdrew *Roses for North Carolina*, so the rose stop date now cites UMD Extension ("after early August"); the Franklin County bulb article moved, so its citation now links the new address; four moved links (Rutgers FS626 and FS1220, Ohio State FABE-550, UMD vegetables) now point to their new addresses.

**Changes in `README v5.4` (app v16.0, Jan 1, 2027):** the bulb note, bulb timing card and About page now show Clemson Extension's lower bulb rate (1–2 lb of 10-10-10 per 100 sq. ft.) next to NC State's 4 lb, which the app still uses. The difference is on the soil-scientist list (`Garden_Discrepancy_Log.md`, GD-14). Removed a leftover mention of NC State's withdrawn rose publication.

**Changes in `README v5.1` (app v15.7, Jan 1, 2027):** roses now use VCE's 0.2 lb N per 100 sq. ft. for each monthly application (was 0.15).

**Changes in `README v5.6` (app v16.1, Jan 1, 2027):** every nitrogen product on the Vegetable and Flower Garden forms (both editions) now has an "N % on your bag" box that starts with the typical figure; the amounts and product names follow what the user enters. Bat guano removed. NC State Extension added as a supporting citation where it agrees (side-dress amounts, sandy soils, okra, newly planted trees). Reblooming roses' late-season feeding added to the soil-scientist list (`Garden_Discrepancy_Log.md`, GD-13); organic N% recorded as GD-20.
