# Garden Audit Findings (round 2: vegetable and flower gardens)

**App version audited:** v15.5 · **Started:** 2026-12-31 · Companion files: `Garden_Content_Audit_Plan.md`, `Garden_Claims_Register.xlsx`, `Garden_Discrepancy_Log.md`

No changes have been made to the app. Each finding waits for the developer's decision (step 8).

---

## Step 3 summary (claims register)

818 statements checked against the publications. Verdicts:

| Verdict | Count |
| :-- | --: |
| Matches | 410 |
| Calculated (checked in Part 2) | 267 |
| Paraphrase drift | 65 |
| App judgment | 24 |
| Unsourced | 24 |
| Wrong citation | 16 |
| Wrong | 12 |

(Final counts after Rutgers FS626, the Part 2 range checks, the Part 4 source checks and the independent review.)

The 24 rows still "Unsourced" are statements with no source named (e.g. "avoid late-season N"), product notes, and crops with no VCE publication (okra, sweet potatoes, asparagus). They are checked in Part 4. Each crop's schedule is compared once, in the register's "Crop schedule" sheet.

The main new reference is *Soil Test Recommendations for Virginia* (July 2026), p.91. VCE gives every vegetable garden, flower garden and rose bed (codes 210, 211, 212) the same recommendation: a complete fertilizer supplying about **0.2 lb N per 100 sq. ft.**, target pH 6.5 (comments *221–*225).

---

## Findings

### GF-1 Onions: sidedress timing is the opposite of VCE (Wrong)
VCE 426-411 (2026): onions, "Sidedress one to two weeks after bulb enlargement begins"; garlic gets two sidedressings; shallots one after bulbing starts. The app times the onion sidedress at 4–6 weeks after planting and says "Stop N once bulbs begin to enlarge." VCE's no-soil-test onion preplant is 4–5 lb 10-10-10 per 100 sq. ft. (0.4–0.5 lb N), twice the app's default. Claims G0398, G0414; Crop schedule "onion".

### GF-2 Squash and pumpkins: one sidedress at the wrong time (Wrong)
VCE 426-406 (2026): "Sidedress one week after blossoming begins… repeat three weeks later." The app gives one sidedress "before vines start to develop," which is in neither VCE nor Rutgers FS626 (FS626: 1.0 lb N at 4 weeks after emergence). The app labels squash a medium feeder (VCE: heavy).

### GF-3 Potatoes: timing and count differ (Wrong)
VCE 426-413 (2026): "Sidedress 1 or 2 times after tubers begin forming." The app says one only, 4 weeks after emergence, which is Rutgers FS626 (2003). VCE is the primary and newer source. Claims G0139, G0301.

### GF-4 Preplant lime is split into applications months apart (Wrong)
Note 19, preplant: above 10 lb per 100 sq. ft., "disk, rototill, or spade one-half of lime 5 inches deep into the soil and work the remainder into the top 2 inches." That is one application, split by depth. Only established beds are limited to 5 lb per application, 1–6 months apart. The app (`gardenLimeHTML`, `limeMaxPer = 10` for new beds) splits preplant lime into applications "spaced 1–6 months apart" and says preplant "shouldn't get more than 10 lbs/100 sq. ft. at one time." The glossary repeats it. Claims G0106, G0119, G0795.

### GF-5 Low calcium with no lime: Note 19's gypsum rule is missing (Wrong / gap)
Note 19: "If limestone is not recommended, add 10 pounds of gypsum" for low Ca. The Ca row was removed in v3.7 on the reasoning that lime covers calcium, which is true only when lime is recommended. One amendment note still points to "the Ca amendment above" (G0437), and the About source entry says the gypsum rate is used in the panel (G0487).

### GF-6 Reference to a removed specific-gravity field (Wrong)
The Vegetable Garden volume table says "use the specific-gravity field in the calculator above if you have the product's MSDS/SDS." That field was removed July 26, 2026 because specific gravity is not an acceptable density input (rule 23). G0637.

### GF-7 "Agricultural (calcitic) limestone" wording missed in round 1 (Wrong)
Round 1 (F-21) changed the lime wording to say "agricultural" means either calcitic or dolomitic (Note 1). Three strings still say "Agricultural (calcitic) limestone is recommended": two on the Soil Test cards (lines ~5797, ~5824) and one on the garden lime card (~7404). The lawn register captured it (L0637) but gave no verdict.

### GF-8 Cup measures cited to the wrong publication (Wrong citation)
"Volume sourced from VCE Note 19" and the volume table's "VCE Note 19" column: Note 19 has no cup measures, and the 2026 edition of 426-323 doesn't either. The figures come from *Soil Test Recommendations for Virginia*, comment *225. Calcium nitrate (2.0 cups/lb), ammonium sulfate (2.5) and urea (2.5) agree with it. **Nitrate of soda does not:** the guidebook gives 1.25 lb = 2 cups (1.6 cups/lb); the app uses 1.75.

### GF-9 Organic matter credit cited to publications that don't contain it (Wrong citation)
The OM nitrogen note cites "VCE Note 19" in the Compact Edition and "Rutgers FS626" in the full version. The credit comes from UMD, confirmed by Penn State and NC State. Note 19 only says compost worked in shortly before planting means little or no more nitrogen.

### GF-10 Flower rates cited to Note 19 (Wrong citation, minor)
Annual and perennial amounts carry "(UMD Extension; VCE Note 19)" while another line correctly says Note 19 gives no flower rate. Cite Note 19 for timing only.

### GF-11 Crop schedules drift from the 2026 VCE crop publications (Paraphrase drift)
- **Tomatoes:** VCE begins 1–2 weeks after the first cluster starts to develop, then two weeks after the first ripe tomato, then a month later (three applications). The app uses the older "half-dollar" trigger and "4 weeks after #1." The About summary still quotes the older edition.
- **Peppers:** VCE sidedresses only after the first fruit sets (light-to-medium feeder). The app says "4 weeks after transplanting or at fruit set." Eggplant (same app entry) is a heavy feeder in VCE with a 3–4-week sidedress.
- **Lettuce:** VCE sidedresses only if deficiencies show; the app schedules one at half grown.
- **Leafy greens:** VCE gives one at 4–6 in tall; the app gives two, 3–4 weeks apart.
- **Beets and root crops:** VCE sidedresses beets, parsnips and turnips with 1 lb 10-10-10 per 100 sq. ft. (≈1.0 lb N/1,000). The app gives 0.5–0.75. It also says turnips "generally do not" benefit, which contradicts VCE (upgraded to Wrong after the independent review).
- **Carrots:** VCE allows ½ lb 10-10-10 per 100 sq. ft. if needed; the app says none.
- Corn, cole crops, cucumbers, melons and beans match VCE timing.

### GF-12 Feeding levels differ from VCE (Paraphrase drift)
VCE (2026): peppers light to medium (app heavy); cucumbers, squash and melons heavy (app medium); beans medium (app light); lettuce and spinach medium-heavy; cabbage medium (app heavy). Because heavy and medium share one rate in the app, only the light-feeder labels change any amount (GF-13). The labels are attributed to the Mid-Atlantic commercial guide.

### GF-13 Light feeders get half of VCE's nitrogen (Paraphrase drift)
The app's default for beans, carrots and root crops is 0.1 lb N per 100 sq. ft. VCE gives 0.2 for every garden (comments *221–*225). VCE's root-crop publication also uses 2 lb 10-10-10 per 100 sq. ft. (0.2 lb N) without a soil test. The Vegetable Garden intro says heavy feeders need "several times more" nitrogen than beans or carrots (G0324), which VCE doesn't support.

### GF-14 The VCE sample-form statement is out of date (Paraphrase drift)
Several About sentences say VCE's submission form has "only one generic code" for vegetable gardens. That was true of the 2021 paper form. The 2026 paper form (452-125, SPES-856NP) has no plant codes; crop choice moved online. VCE also has separate codes for flower gardens (211) and roses (212), all with the same recommendation. Suggested wording: "VCE gives one recommendation for every vegetable garden." G0009, G0674.

### GF-15 "Calcium nitrate preferred — reduces tip burn" overstates (Paraphrase drift)
VCE 426-408 lists tip burn as caused by "irregular moisture or lack of calcium." The same overstatement was corrected for blossom end rot on July 30; these crop notes (broccoli, spinach, lettuce) were missed. Neither VCE publication names calcium nitrate as the preferred sidedress source.

### GF-16 Rose schedule wording (Paraphrase drift, minor)
Note 19: "each month from March though August" (sic). The app runs March, then April through early August, with an August 15 cutoff that Note 19 doesn't state. The app's quotation changes "though" to "through." The cutoff may be right, but it needs its own source.

### GF-17 Brand name on the About page (rule 16)
A bulb source entry says the page "notes Bulb Booster as an acceptable alternative." Remove the brand name.

### GF-18 Medium P or K called "a modest amendment" (Paraphrase drift)
Soil Test cards (G0399, G0400) say a "modest" amendment may help at Medium. Note 19 gives the same amount at Medium as at Low (10 lb bone meal or greensand per 100 sq. ft.).

### GF-19 Copper wording on the nutrient rows (Paraphrase drift)
"VCE describes copper deficiency as seldom a problem…" (426-323) is accurate but understates VCE's current position. The guidebook says copper is not recommended for any Virginia crop; the Soil Test card already says so.

### GF-20 Opportunity: sourced cup measures for 10-10-10 and 5-10-5
The guidebook gives cup measures for 10-10-10 (2 lb = 4½ cups), 5-10-5 (4 lb = 9 cups), 5-10-10 (4 lb = 10 cups), potassium nitrate, DAP, superphosphate and muriate of potash (1 lb = 1¾ cups; the app uses NMSU's 1.6). These would meet rule 23, so the complete-fertilizer mode could show volumes again.

### GF-21 Unused product entry with an unsourced density
`GARDEN_PRODUCTS['dried-cow-manure']` has 1.5 cups/lb cited to Rutgers FS626, which gives no densities. It doesn't appear in any dropdown; remove it or drop the density.

### GF-22 Rutgers FS626 is cited for crops it doesn't cover (Wrong citation)
FS626 Table 2 (Heckman and Reiners, rev. 2003) gives sidedress amounts for seven crops only: tomatoes (1.0 lb N at first bloom, 1.0 four weeks later), potatoes (1.5 at 4 weeks after emergence), sweet corn (2.0 at 12 in), cabbage (1.0 at 4 weeks after transplant), squash, peppers (1.0 at 4 weeks after emergence) and beans (0.5 at 4 weeks). The app cites FS626 for broccoli, beets, spinach, lettuce, onions, cucumbers, melons, sweet potatoes, carrots, root crops and asparagus, and for its default schedule. FS626 has nothing on them. Where FS626 does cover a crop, the app's timing sometimes differs: tomatoes ("half-dollar" fruit vs FS626's first bloom), peppers ("4 weeks after transplanting or at fruit set" vs 4 weeks after emergence), squash (see GF-2). The tomato note "Do not sidedress before fruit set" is cited to FS626, which starts at first bloom. FS626 gives no preplant N rate and never mentions calcium nitrate.

### GF-23 Cottonseed meal: the app disagrees with itself
The About entry for Rutgers FS626 says "Cottonseed meal N% corrected to 7% per this source," which matches FS626 Table 1 (7-3-2). The product data still uses 6-3-2. (UMD lists 6-2-1, so either figure has a source; the two parts of the app just need to agree.) Soybean meal is 7-1.5-2 in FS626; the app has 7-2-1 (P and K swapped). These change only the pounds of product shown.

---

## Step 4 summary (calculations)

52 checks run against the real page (`audit/gpart2.js`), each against a hand calculation; 12 golden examples set up (`Garden_Calculation_Checks.xlsx`). The arithmetic is correct throughout: preplant and sidedress amounts, Note 19 fixed rates, flower schedules, VCE flat rates, Waypoint report-number sizing for all nine nutrients, sulfur coverage, lime (CCE, applications, bags, Waypoint ÷10), the organic matter credit, ENR conversions, the complete-fertilizer mode and the pounds-and-ounces formatting. The Vegetable tab, Flower tab and Compact Edition share one form and one set of functions, so they agree by construction. One figure fails: nitrate of soda's cup measure (GF-8).

### GF-24 Rows don't always add to the total shown (minor)
Each row and each total are rounded separately. Example: six rose applications of 10.4 oz each (62.4 oz, or 3 lb 14.4 oz) with a season total of 3 lb 14.6 oz. Tomatoes at 200 sq. ft.: rows 2 lb 9.3 oz + 2 × 1 lb 4.6 oz = 5 lb 2.5 oz, where the exact total is 5 lb 2.6 oz. The lawn round fixed the same issue (F-7/F-17) by summing the rounded rows.

### GF-25 Garden pH range stated as 6.0–6.8 (Paraphrase drift)
Soil Test cards give the garden target as 6.0–6.8 (one card writes "6–6.8"). 426-323 (2026): "Most vegetables do best between pH 6.0 and 7.0"; the guidebook's garden target is 6.5. No source is named for 6.8. The organic matter range (5–10%) matches 426-323.

### GF-26 About page gives the wrong NMSU sulfur figure (Paraphrase drift)
The calculation uses 9.4 oz per cup, NMSU H-119's figure for "90% soil acidifier" — the product the app lists — and is correct. The About source entry says "Elemental Sulfur (10.2 oz/cup, granular loose)," a different form in the same table.

---

## Steps 5–6 summary (gray areas and other checks)

**Sources checked:** Rutgers FS626 and FS1220, UMD (annuals and perennials; vegetables), NC State (Franklin County bulbs; manganese), Clemson (vegetables), NMSU H-119, Waypoint Agronomy Facts 8. Confirmed: the 0.1 lb N rate for annuals and perennials (UMD), the bulb rate (NC State: 4 lb 10-10-10 per 100 sq. ft. at planting and at emergence), no fertilizer after bulbs flower (FS1220), the manganese rate (NC State: 20–25 lb manganese sulfate per acre), Clemson's 30–40% preplant split and sandy-soil split, the liquid borax method and the OM credit (UMD).

**Accessibility:** axe found no violations on the full-version Vegetable and Flower tabs (all three samples, every section open) or the Compact Edition garden paths; no sideways scrolling at 380 px.
**Project rules:** no personal information. One brand name visible to users ("Bulb Booster", GF-17); the shrub list keeps a brand only as an internal key.
**Still to do:** the external link check needs Chrome (not connected this session), as in round 1.

### GF-27 Elemental sulfur offered to correct low sulfur (Wrong)
Waypoint Agronomy Facts 8: low sulfur "should be addressed with sulfate fertilizer applications. Elemental sulfur does not provide readily available sulfur." Rutgers FS626 names sulfate of potash, ammonium sulfate, compost or manure. The app's sulfur row lists elemental sulfur (90%) first, with gypsum second. Elemental sulfur is also a soil acidifier, so it lowers pH, which the guidebook uses it for (comment 630) and which a bed may not need.

### GF-28 Nitrogen levels attributed to UMD that UMD doesn't give (Paraphrase drift)
The About page says UMD is the source for "N rates by feeding level (heavy/medium/light feeders)." UMD (Fertilizing Vegetables, rev. April 2026) gives two levels: 2 lb N per 1,000 sq. ft. in general and 3 lb for heavy feeders such as tomatoes, broccoli and beets. It gives no light-feeder level. The app's heavy feeders get 0.2 lb per 100 sq. ft. (UMD's general rate, and VCE's) and its light feeders 0.1 (no source). See GD-4.

---

## Step 7 summary (independent review)

A separate reviewer re-judged 110 statements (20% of the non-calculated claims, including every one marked Wrong or Wrong citation) and answered eight source questions, without seeing these verdicts. Results are in the register's "Independent review" sheet.

- **Agreement:** 80 of 110 (73%). Most differences came from sources the reviewer couldn't open (UMD's vegetable page, Rutgers FS1220, Waypoint report comments), which were checked directly here.
- **Source questions a–h:** the reviewer's readings agree with GF-1 to GF-5, GF-8, GF-22 and GF-27.
- **Adopted:** turnips upgraded to Wrong (VCE sidedresses them); bulb spring feeding (GF-29); bulb "no fertilizer after flowering" cited to Note 19 (Wrong citation); the glossary lime line and the corn and squash cautions changed to Paraphrase drift; cottonseed (GF-23) restated.
- **New gray area:** VCE's report gives flower beds the same 0.2 lb N per 100 sq. ft. as vegetables (code 211); the app's annual and perennial default is 0.1 (UMD). See GD-19.

### GF-29 Spring bulb feeding described as carrying this year's flowers (Wrong)
NC State Wayne County: fertilizing bulbs won't improve this season's flowers, because the bulb already has its food stored; it helps future seasons. The app says the emergence application "carries the bulb through flowering and fuels bulb-rebuilding." The second half is supported; the first isn't.

---

## Pending for later steps

- Part 4: external link check (needs Chrome).

## Step 8: fixes made (app v15.6, 2026-12-31)

Developer's decisions: all plain fixes; follow VCE's crop timing; new-bed lime per Note 19, gypsum for low calcium, sulfate first for low sulfur, garden pH 6.0–7.0; nitrogen defaults follow VCE and go on the soil-scientist list.

- **Nitrogen default (GF-13, GD-4, GD-19):** 0.2 lb N per 100 sq. ft. for every vegetable, annual and perennial (was 0.1 for beans, carrots, root crops, annuals and perennials). Roses stay 0.15 per month; bulbs stay 0.4.
- **Crop schedules (GF-14 to GF-17, GF-22):** feeding levels and sidedress timing follow the 2026 VCE crop publications — tomatoes three sidedressings, squash two, onions after bulbing, lettuce and carrots only if needed, radishes none, garlic/shallot/eggplant/chard notes. Per-area amounts still Rutgers FS626 (GD-3 open). The annual mid-season application is half the new preplant amount.
- **Lime (GF-4):** new bed gets it all before planting; above 10 lb per 100 sq. ft., half 5 inches deep and half in the top 2 inches. Established beds 5 lb per application, 1–6 months apart. The Soil Test tab card describes both cases.
- **Calcium (GF-5):** full version, VCE reports: a Calcium row by rating; gypsum 10 lb per 100 sq. ft. when Ca is low and no lime is recommended (Note 19).
- **Sulfur (GF-27):** gypsum listed first; elemental sulfur marked not the best choice (Waypoint AF8).
- **pH (GF-25):** vegetable and flower gardens 6.0–7.0; Mn and Fe lines keep NC State's 6.0–6.8.
- **Products (GF-6 to GF-9, GF-20 partly):** cottonseed 7-3-2, soybean 7-1.5-2; dried cow manure removed; nitrate of soda 1⅝ cups per lb and ammonium nitrate 2⅛ cups; synthetic volumes cited to the 2026 guidebook comment *225. 10-10-10 and 5-10-5 volumes not restored (GF-20 rest).
- **Wording and citations (GF-1 to GF-3, GF-10 to GF-12, GF-18, GF-19, GF-21, GF-23, GF-26, GF-28, GF-29):** OM-credit citations no longer credit Rutgers or Note 19; rose and flower quotes paraphrased with the right source; P/K Medium cards; copper no-rate note; OM target 5–10% (426-323); bulb emergence message; "Bulb Booster" and the trials reference removed; About crop summaries, publication authors and years corrected; VCE form statements updated for SPES-856NP.
- **Flower season total (GF-24):** now adds the rows as shown.
- **Checks:** syntax clean; 56 of 57 Part 2 checks pass (C15 is a test artifact, confirmed by hand); new C12b, C18–C21 pass; axe 0 on garden screens; lawn tests unchanged (card, plan, safety warnings, axe). Changed sentences: `v15.6_changed_sentences.md`.
- **Still open:** GD-3 amounts and the light-feeder and rose rates (soil-scientist list); GF-20 complete-fertilizer volumes; external link check (needs Chrome).

**Follow-up, app v15.7 (2027-01-01):** roses now use VCE's 0.2 lb N per 100 sq. ft. per monthly application (was 0.15). GF-20 complete-fertilizer cup measures: not to be added (developer decision). External link check still open (Chrome extension did not connect).
