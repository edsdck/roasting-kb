# Changelog

Every change the Builder makes to the knowledge base, newest first.

## 2026-12-08 — Fixes: brewing ruled out, next step is a different green
- **CORRECT** [Experiments](skywalker/experiments.md) — was: next step "a reference tasting (no roasting)" against a bought light roast, to tell the coffee from the tasting → now: one roast of a different, fresh-crop green from another supplier on the id46 plan, with the plan written out and an if/then table. Reason: the owner drinks store-bought coffee on the same setup and it tastes clearly different, so brewing is not the cause.
- **CORRECT** [Findings](skywalker/findings.md) and [id46 details](skywalker/findings-detail.md#id46-colombia-2026-11-22-the-cleaning-roast) — was: still open "how you taste" → now: brewing ruled out; the open causes are the green coffee and the first part of the profile. The V60 vs side-by-side difference stays as a note on comparing roasts with one brew.
- **EXTEND** [Experiments — background § 12](skywalker/experiments-detail.md#12-reference-tasting-is-it-the-coffee-or-the-tasting-added-build-15) — marked not needed; § 13 is the next step.
- **CORRECT** [Defects § Skywalker](kb/defects.md) — was: "Still open: … the tasting itself. The next check is a blind cup against a good bought light roast" → now: still open are the green and the profile; the next check is a different green on the same plan.
- **EXTEND** `gaps.md` — item 18: the tasting and water angle dropped to low priority; the two owner questions about the tasting brew and the store-bought coffee removed.

## 2026-12-08 — Build 15: blind tasting, cleaning roast id46
Sources integrated: none (no new sources) · Roasts parsed: 1 new (id46) · Cupping notes: 1 new file (id46, covering the 2026-11-29 blind tasting of id44/id45/id46 and a 2026-12-08 V60)
- **ROASTS** [findings](skywalker/findings-detail.md#id46-colombia-2026-11-22-the-cleaning-roast) — id46 (Colombia, first roast after a deep clean, id44's plan) added: first crack 8:29 (id44 8:25), development 1:29, +11.1 °C above first crack, loss 14.0 %. Third run of the plan (n = 3), and the clean drum ran the same.
- **ROASTS** [findings](skywalker/findings.md#blind-tasting-result-id44-id45-id46) — blind tasting result: id46 ≈ id44 (acidic, citrus-ish), id45 different with less acidity; the "infamous" flavour was in all three. Cupped roasts table now n = 8; medians refreshed (n = 46).
- **CORRECT** [findings](skywalker/findings.md) — was: "The longer roast tasted better both times so far" and "Still open: the roaster itself (never cleaned)" → now: the 1:00 vs 1:30 lead stands (two non-blind pairs), but 1:30 vs 2:14 blind gave no winner; roaster cleanliness ruled out. Reason: owner's blind tasting of 2026-11-29.
- **EXTEND** [Experiments](skywalker/experiments.md) — the clean-and-taste plan replaced by its result and a new next step: a blind reference tasting against a good bought light roast on the same brew (no roasting), then one roast of a different green on the same plan. Logging checklist adds the brew per tasting and the green's supplier, crop year and purchase date.
- **EXTEND** [Experiments — background](skywalker/experiments-detail.md) — results added to experiment 2 (2:15 arm) and 11 (arm D, cleaning); new experiments 12 (reference tasting) [S0056](sources/S0056-cooper-hoos-2019-can-you-taste-the-roasting-system.md) [S0005](sources/S0005-coffeemind-rate-of-rise-bad-reference.md) and 13 (different green, same plan).
- **EXTEND** [Development § Skywalker](kb/development.md) — cups so far n = 8 with the blind 1:30 vs 2:14 result [S0006](sources/S0006-alstrup-2020-development-time-sensory.md) [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md).
- **CORRECT** [Defects § Skywalker](kb/defects.md) — was: "the roaster has never been cleaned, so a before/after cleaning test is the next thing to try" → now: cleaning changed nothing (blind); next is a reference tasting. Reason: owner's blind tasting.
- **EXTEND** [Temperature adjustment](kb/temperature-adjustment.md) — anchor re-checked with 46 roasts: median first crack still 184.5 °C, no re-fit.
- **EXTEND** `gaps.md` — item 18 rewritten: what is ruled out, and three open causes in order (green age, tasting/water, the profile's first part) with search angles; item 3 count; new owner questions (green supplier and crop year, brew used in the blind tasting, whether the reference store-bought coffee is a light roast).
- **FIX** `tools/roastlog.py` — roasting notes showed `\xb0C` instead of "°C" (id44–id46); the parser now converts it and the pages are regenerated.
- **SKIP** `inbox/` — not a Builder input; its three PDFs appear to be already extracted as S0048, S0063 and S0064. Left for the Gatherer to move to `inbox/done/`.

## 2026-11-20 — Build 14: experiments page rewritten as a plain checklist
- **EXTEND** [Experiments](skywalker/experiments.md) — owner found the status board with numbered experiments and "arms" unusable. Rewritten as: this weekend (clean the roaster, roast the id44 plan once, with the plan written out), a tasting day (about 2026-12-05, id44 vs id45 vs the cleaning roast, with an if/then table), the logging checklist, what is already done, and a short list of later ideas. The numbering and full reasoning stay in [Experiments — background](skywalker/experiments-detail.md).
- **EXTEND** [Findings](skywalker/findings.md) — "Do next" matched to the new page. Links of the form "experiment N" in other pages now point to the background page.

## 2026-11-20 — Build 13: findings and experiments restructured
Sources integrated: none · Roasts parsed: 0 new · Layout change only — no cited statement was removed
- **EXTEND** [Findings](skywalker/findings.md) — rewritten as a short page: where things stand, what to do next, one table of the five cupped roasts, the id44 vs id45 test, the typical-roast table, and a one-row-per-pattern table. The long write-ups moved unchanged to [Findings — details](skywalker/findings-detail.md), with the bold pattern paragraphs turned into headings so they can be linked.
- **EXTEND** [Experiments](skywalker/experiments.md) — rewritten as a status board plus the two live experiments (2 and 11), a per-roast logging checklist, and one short paragraph for each of the rest. The full text moved unchanged to [Experiments — background](skywalker/experiments-detail.md). Experiment 5 marked done in effect (id44 replayed id42's plan).
- **EXTEND** [My Skywalker](skywalker/index.md) and the nav (`.pages`) — links to the two detail pages. Changelog links to the id44/id45 sections now point at the detail page.
- Reviewed twice as two cold readers (the roaster deciding what to do; an auditor checking numbers and consistency); fixes after the first round: glossary link, shorter table cell, experiment 5 wording, index links. After the second: a note on each detail page that the short page is current, and the stale "do this first" on the brew arm.

## 2026-11-20 — Fixes: id44/id45 coffee
- **CORRECT** [findings](skywalker/findings.md) — was: "if Santa Barbara is a different green lot from id41/id42, id44/id45 can't be compared with them" → now: same coffee as id41/id42 (owner's confirmation); those four roasts form one series at 1:01 / 1:30 / 1:30 / 2:14 development.

## 2026-11-20 — Build 12
Sources integrated: none · Roasts parsed: 1 new (id44) · Cupping notes: none new
- **ROASTS** [findings](skywalker/findings-detail.md#id44-colombia-santa-barbara-washed-2026-11-20-the-130-partner) — id44 (Colombia Santa Barbara Washed, 1:30 development, drop 193.8 °C, +12.1 °C above first crack, loss 13.7 %) added as the 1:30 partner of id45, with a side-by-side table. It reproduces id42 closely; id45 reached first crack 29 s later. Medians table refreshed (n=45).
- **CORRECT** [findings](skywalker/findings.md) — was: "the 1:30 roast planned for today is not in the folder" and a separate id45 summary bullet → now: id44 is in the folder, same coffee label as id45; one pair bullet replaces them. The open question left: whether Santa Barbara is a different lot from id41/id42.
- **EXTEND** [experiments § 2](skywalker/experiments.md) and [Development](kb/development.md) — both arms roasted; cup comparison due about 2026-11-30 to 12-04.

## 2026-11-20 — Build 11
Sources integrated: none · Roasts parsed: 1 new (id45; the planned 1:30 partner is not in the folder) · Cupping notes: none new
- **ROASTS** [findings](skywalker/findings-detail.md#id45-colombia-santa-barbara-washed-2026-11-20-the-215-test) — id45 (Colombia Santa Barbara Washed, 2:14 development, drop 200.5 °C, +17.4 °C above first crack, loss 15.1 %) added with a RoR check against the plan; not cupped. Medians table refreshed (n=44).
- **EXTEND** [experiments § 1](skywalker/experiments.md) — lamp lag measured from logs: ~15–30 s dead time, mostly settled by 60 s, ~0.35 °C/min per heater point after first crack (rough, n=5; id45 suggests slightly less).
- **EXTEND** [experiments § 11](skywalker/experiments.md) — new arm D (clean the roaster, repeat the 1:30 plan); status note: store-bought coffee tastes fine, storage and cooling match, charred beans already picked, so brewing/storage/cooling are unlikely causes.
- **CORRECT** [Defects § Skywalker](kb/defects.md) — was: "check your brew with a one-step change … cooler water is untested" → now: brewing looks fine; test the roaster before/after cleaning. Reason: owner's statements of 2026-11-20.
- **EXTEND** [Development](kb/development.md) and `gaps.md` — id45 noted; roaster-cleanliness angle added to item 18.
- **OPEN** id45's label (Santa Barbara) differs from id41/id42 (Striped Red Bourbon); the 1:30 roast (numbering skips id44) is missing. Pair comparison waits on both.

## 2026-11-20 — Build 10
Sources integrated: none · Roasts parsed: 0 new · Cupping notes: 1 new (id40, a grind test)
- **ROASTS** [findings](skywalker/findings.md#cupped-roasts) — id40 now has notes: usual grind vs 10 micro-steps coarser. Coarser was more acidic with similar or little bitterness; a second taster picked the finer cup blind (more body). Five cupped roasts (n=5).
- **CORRECT** [findings § id40](skywalker/findings.md) — was: "no cup notes" → now: brew-test notes from 2026-11-20 (day 35); the in-short and table updated. "Grind may be the cause" from Build 9 is weakened, not ruled out (one brew, one blind call).
- **EXTEND** [experiments § 11](skywalker/experiments.md) — arm B coarser-grind half done, with the result; next is cooler water, then arm A.
- **EXTEND** [Development](kb/development.md), [Defects](kb/defects.md) and `gaps.md` — counts (n=5) and the grind result.

## 2026-11-20 — Build 9
Sources integrated: none (no new sources) · Roasts parsed: 0 new · Cupping notes: updated for id42 (day 9) and id43 (days 3, 10, 11)
- **ROASTS** [findings](skywalker/findings.md#cupped-roasts) — now four cupped roasts (n=4). id43 cupped fruity with balanced acidity and "more fruit-ish" than id39/id40, despite the owner's "too dark for 1:30" note; id42 day 9: almost no acidity, light smoky/ashy bitterness. Roast pages regenerated from the notes.
- **EXTEND** [findings](skywalker/findings.md#cupped-roasts) — bitterness in all four cups (mildest in id43), "smoky/ashy" as a lead on the "infamous" flavour, the owner's own doubt about brewing/grind, and the shorter-development-was-worse pattern now on two coffees (id39 vs id43; id41 vs id42). Rest caveat: id43 had 11 days against id39's 41.
- **CORRECT** [findings](skywalker/findings.md) — was: id43 "Not cupped yet"; id39 rest "5 d" only; "three cupped roasts" → now: id43 cupped (days 3–11); id39 also tasted at 41 days; four cupped roasts. The id43 "what to do" (cup at 7–14 days first) is replaced by the cup result.
- **EXTEND** [Development § Skywalker](kb/development.md) and [Defects § Skywalker](kb/defects.md) — cups-so-far updated to n=4; check the brew before blaming the profile.
- **EXTEND** [experiments](skywalker/experiments.md) — experiment 11 arm B (brew split) now first, with a same-method rule; experiment 2 lead updated (1:30 has won twice).
- **EXTEND** `gaps.md` — items 3 and 18 updated (four cups; smoky/ashy; brew/grind question).
- **SKIP** `inbox/` (3 PDFs: a Foods paper, "Annes Roast Level/Flavour Profile Strategies", Smrke et al. 2022 on storage) — not a Builder input yet (the inbox is a Gatherer to-do, see TODO.md); left untouched for the Gatherer.
- Note: dates in `roasts/id42.md` read "2016/11/08" and "2016/11/11"; read as 2026.

## 2026-11-08 — Fixes: id42 Artisan file
- **CORRECT** id42 Artisan file (owner's confirmation): beans set to Colombia Washed - Striped Red Bourbon, batch 400 → 350 g; roasted weight unknown, left blank. Roast page and [roast log](skywalker/roast-log.md) regenerated; [findings](skywalker/findings.md) no longer ask for the fix. Original file backed up outside the repo before editing.

## 2026-11-08 — Fixes: cupping notes renumbered, roast id43
Roasts parsed: 1 new (id43) · Owner renumbered his note files: the "flat or baked" note was id41's, the multi-day notes and the 41-vs-42 comparison were id42's; id40 has no notes.
- **CORRECT** [findings](skywalker/findings.md#cupped-roasts) — was: four cupped roasts, id40 "flat or baked", id41 tasted at 18–23 days, "acidity follows development" → now: three cupped roasts (id39, id41, id42), id41 "flat or baked" at 13 days, id42 tasted at 1–6 days; "shorter development was the worse cup both times" replaces the acidity trend, which no longer holds with the right labels. id40 keeps only its log observations (lowest first-crack reading, high fan, shortest Maillard).
- **CORRECT** [Defects § Skywalker](kb/defects.md) — was: "Your id40 … cupped flat or baked" → now: id41, with its own numbers (RoR 10.3 → 8.8, development 1:01, Maillard 3:03) and the better 1:30 repeat; bitterness "all four" → "all three".
- **CORRECT** [Development § Skywalker](kb/development.md) — "Your cups so far" rewritten for n=3 and id43.
- **CORRECT** [experiments](skywalker/experiments.md) and [gaps.md] — id40 references moved to id41; counts and rest days fixed.
- **ROASTS** id43 (Costa Rica Sarchimor, the new earlier-cut plan) parsed: RoR at first crack 9.1 vs id39's 11.5 °C/min, first crack at the same time (8:33), development 1:30, weight loss 14.6 % (highest of five Costa Rica roasts); added to findings with the owner's "too dark for 1:30" note; medians table refreshed (n=43).
- **TOOLS** `tools/roastlog.py` — Artisan roasting notes typed with literal `\n` now render as line breaks.

## 2026-11-08 — Fixes
- **CORRECT** [findings](skywalker/findings.md#cupped-roasts) — was: "id42 (400 g) vs id41 (350 g): batch, development, drying and rest all differed, coffee unlabelled" → now: same Colombia, 350 g, only development changed (1:01 → 1:30), per the owner; 1:30 sweeter and less bitter is the cleanest development pair so far; the logs' later heater step in drying and the rest difference are noted. Owner's statement over the Artisan file, which says 400 g with no beans.
- **CORRECT** [Charge & batch](kb/charge-and-batch.md) — removed "Your first 400 g roast (id42)": it wasn't a 400 g roast. Experiment 4 no longer counts it as a data point.
- **EXTEND** [experiments](skywalker/experiments.md) — experiment 2: the 1:00 and 1:30 arms are done (id41, id42); add 2:15 and repeat 1:30.

## 2026-11-08 — Build 8
Sources integrated: S0065–S0071 · Roasts parsed: 1 new (id42) · Cupping notes: 2 new (id40, id41)

- **EXTEND** [Development](kb/development.md) — a trained-panel write-up (10 panellists, Agtron 75, 1:15–6:32) agrees that body doesn't change and that development matters much less than colour; noted that it is probably the same roast series as the 90–390 s study (shortest given as 1:15 vs 90 s) [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md) [S0006](sources/S0006-alstrup-2020-development-time-sensory.md)
- **CONTEST** [Development](kb/development.md#contested) — "Does development change sweetness and bitterness at equal colour?": 46 tasters yes [S0006](sources/S0006-alstrup-2020-development-time-sensory.md) vs trained panel not significant [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md); the "In short" bullet now says so. New row in [Myths & contested](kb/myths-and-contested.md).
- **CORRECT** [Development § Open questions](kb/development.md#open-questions) — was: "Controlled sensory data below 1:30 development — still none" → now: "below 1:15 — still none", with the 1:15 point and its limits (medium colour, no grassy attribute) [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md); the myths row "no controlled test below 1:30" updated the same way.
- **ADD** [Measurement & Artisan](kb/measurement-and-artisan.md) — probe thickness moves turnaround by about a minute and a thin probe exposed a post-crack negative RoR on slightly baked batches [S0067](sources/S0067-hoos-our-world-through-a-keyhole-thermocouple-limits.md); MaKoMo's counterpoint (3 mm compromise, thin probes noisier, Hoos's test method questioned) [S0068](sources/S0068-makomo-artisan-blog-on-idle-noise-rtd-vs-tc-ror-delay.md). Mirrored in [Rate of rise](kb/rate-of-rise.md) and [Defects § Baked](kb/defects.md#baked). New myths row.
- **ADD** [Measurement & Artisan](kb/measurement-and-artisan.md) and [Roast phases](kb/roast-phases.md) — colour at colour change / first crack / second crack is nearly profile- and origin-independent (ground L* ≈ 62 / 30 / 20), and colour scales don't transfer between meters [S0066](sources/S0066-anokye-bempah-2025-universal-color-curve-roasted-arabica.md); colour-only vs development-only tasting contrast [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md).
- **ADD** [Measurement & Artisan § Artisan](kb/measurement-and-artisan.md) — span, smoothing and sampling are one trade; lag = half the delta span; optimal smoothing is offline only; low-resolution signals add noise; idle-noise method [S0068](sources/S0068-makomo-artisan-blog-on-idle-noise-rtd-vs-tc-ror-delay.md) [S0069](sources/S0069-home-barista-on-idle-noise-thread-artisan-delta-span.md); other users' settings including one Kaleido owner's 20 s / 40 [S0069](sources/S0069-home-barista-on-idle-noise-thread-artisan-delta-span.md) [S0071](sources/S0071-home-barista-new-to-artisan-ror-curve-help-kaleido-m2.md). Window-lag note in [Rate of rise](kb/rate-of-rise.md).
- **EXTEND** [Measurement & Artisan § Skywalker](kb/measurement-and-artisan.md) — measure idle noise instead of guessing the span; the roast pages' 30 s RoR is ~15 s late; the smoothed NTC may hide post-crack dips (all **Inference — test it**) [S0068](sources/S0068-makomo-artisan-blog-on-idle-noise-rtd-vs-tc-ror-delay.md) [S0067](sources/S0067-hoos-our-world-through-a-keyhole-thermocouple-limits.md).
- **EXTEND** [Charge & batch](kb/charge-and-batch.md) — ~70 % of rating rule of thumb (350 g for 500 g) and a 77 % counter-example; batch size first, density second, low thermal mass, two-charge test [S0070](sources/S0070-home-barista-kaleido-m2-lite-charge-temperature-batch-size.md); your first 400 g roast (id42) added.
- **EXTEND** [Temperatures](kb/temperature-adjustment.md) — anchor re-fitted on 42 roasts: median first crack still 184.5 °C, shift rule unchanged; middle half now 182.8–188.8 °C.
- **SKIP** — Kaleido heat-source description (second-hand) and drum charge numbers in [S0070](sources/S0070-home-barista-kaleido-m2-lite-charge-temperature-batch-size.md); Mill City/Probatone noise values beyond the main point in [S0068](sources/S0068-makomo-artisan-blog-on-idle-noise-rtd-vs-tc-ror-delay.md); a* / b* values in [S0066](sources/S0066-anokye-bempah-2025-universal-color-curve-roasted-arabica.md); viscosity in [S0065](sources/S0065-alstrup-sca-body-roast-degree-development-time.md) (author says it doesn't prove a link to body).
- **ROASTS** [findings](skywalker/findings.md) updated (n=42, 4 cupped): new *Cupped roasts* section — bitterness in all four cups, acidity falling with development, id40 "flat or baked" with the shortest Maillard (2:50) and lowest first-crack reading (173.8 °C), id42 vs id41 side by side; medians table refreshed; three newest roasts have three of the four shortest Maillard phases.
- **ROASTS** [experiments](skywalker/experiments.md) — new experiment 11 (split one roast to hunt the bitterness: sort, brew, rest); experiment 0 now measures idle noise [S0068](sources/S0068-makomo-artisan-blog-on-idle-noise-rtd-vs-tc-ror-delay.md) [S0069](sources/S0069-home-barista-on-idle-noise-thread-artisan-delta-span.md) [S0071](sources/S0071-home-barista-new-to-artisan-ror-curve-help-kaleido-m2.md); leads from id40/id41/id42 added to experiments 2, 4 and 9; a "next up" order.
- **GAPS** [gaps.md] — items 1, 3, 4, 7, 10, 13 and 15 updated; new item 18 (bitterness and a recurring off-flavour in light lamp roasts); owner-side questions refreshed.

## 2026-10-18 — Build 7
Sources integrated: S0047–S0064 · Roasts parsed: 0 new

- **ADD** [Resting & degassing](kb/resting-and-storage.md) — storage after opening: in a 9-week test the bag's screw cap kept a freshness index best and a canister worst, with no taste data [S0048](sources/S0048-smrke-2022-coffee-storage-methods-after-opening.md); a 2012 review names oxygen as the main driver and finds loss steepest early [S0049](sources/S0049-sage-2012-shelf-life-roasted-coffee-staling-review.md). `conf: medium` for the closure ranking, `low` for the review figures.
- **CORRECT** [Resting & degassing](kb/resting-and-storage.md) — was: "storage and staling are not covered by any source yet" → now: oxygen and closure are measured and reviewed, taste data are still missing (own earlier text, stronger evidence).
- **EXTEND** [Airflow](kb/airflow.md) — five new airflow tests on other machines (Bullet half-batch, Roest, Sivetz fluid bed, held-ET gas drum, Hoos's exhaust-to-bean gap) [S0047](sources/S0047-sweet-marias-bullet-r1-airflow-test-rwanda-kageyo.md) [S0052](sources/S0052-desnudo-2026-conduction-vs-convection-taste.md) [S0053](sources/S0053-home-barista-desnudo-conduction-convection-thread-roest-airflow.md) [S0054](sources/S0054-home-barista-conduction-vs-convection-test-results-are-confusing.md) [S0058](sources/S0058-hoos-how-to-adjust-coffee-roaster-airflow-lighter-method.md); a new Skywalker section on why a fan step is also a speed step.
- **CONTEST** [Airflow](kb/airflow.md#contested) — lower air looked no worse [S0052](sources/S0052-desnudo-2026-conduction-vs-convection-taste.md) [S0053](sources/S0053-home-barista-desnudo-conduction-convection-thread-roest-airflow.md) against "most people set it too low" [S0058](sources/S0058-hoos-how-to-adjust-coffee-roaster-airflow-lighter-method.md) and a brighter high-air cup [S0047](sources/S0047-sweet-marias-bullet-r1-airflow-test-rwanda-kageyo.md); all single pairs on non-lamp machines. Added to [Myths & contested](kb/myths-and-contested.md).
- **EXTEND** [Development](kb/development.md) — recipe targets of 1:00–1:20 and 1:00–1:30 [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md) [S0063](sources/S0063-cooper-eqmr-roast-level-flavour-profile-strategies-chart.md) against a 2:00–2:15 forum baseline [S0055](sources/S0055-home-barista-underdeveloped-coffee-1kg-drum.md); the definition of development [S0060](sources/S0060-hoos-roasting-defects-vocabulary.md); which pop counts as first crack (a stray pop can lead by 5.6–8.3 °C) [S0055](sources/S0055-home-barista-underdeveloped-coffee-1kg-drum.md) [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md). 15–20 °F is shown as 8.3–11.1 °C; the recipe's "degrees" have no stated unit and are not converted.
- **CONTEST** [Development](kb/development.md#contested) — "How short is too short for a light roast?" added; no controlled test below 1:30 on either side. New row in [Myths & contested](kb/myths-and-contested.md).
- **EXTEND** [Defects](kb/defects.md) — vocabulary and cause details [S0060](sources/S0060-hoos-roasting-defects-vocabulary.md); one practitioner's baked / grassy / balanced Colombian trio showing weight loss does not separate them [S0051](sources/S0051-cho-2023-firescope-light-roast-colombian-washed-2.md); volatile fingerprints of "under" and "over" roasts [S0050](sources/S0050-rusinek-2022-roast-defects-volatile-compound-profile.md) (`conf: low`, start temperature only).
- **ADD** [Defects](kb/defects.md) — astringency from immature beans and quakers as a green-coffee explanation, relayed from a study that was not read [S0061](sources/S0061-hoos-decoding-defects-immature.md); a 350 g sorting check labelled **Inference — test it**.
- **CONTEST** [Defects](kb/defects.md#baked) — a seventh proposed cause of "baked" (long low-temperature roasting or heat/airflow out of balance) [S0051](sources/S0051-cho-2023-firescope-light-roast-colombian-washed-2.md) and a camp that drops the word [S0060](sources/S0060-hoos-roasting-defects-vocabulary.md).
- **EXTEND** [Green coffee](kb/green-coffee.md) — two practitioner weight-loss tables that agree [S0059](sources/S0059-hoos-why-take-weight-loss-percentage.md) [S0062](sources/S0062-sweet-marias-how-to-calculate-weight-loss.md); Hoos's 0.5-point repeatability rule and green-weight formula; origin outranks process in volatiles (46 lots, no sensory data) [S0064](sources/S0064-vezzulli-2023-volatile-compounds-origin-process-roast-level.md); process-dependent finish lengths [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md) [S0063](sources/S0063-cooper-eqmr-roast-level-flavour-profile-strategies-chart.md). Owner's loss (13.4 %, Ethiopian spread 12.3–14.5 %) set beside them.
- **EXTEND** [Roast phases](kb/roast-phases.md) — a 2026 light-roast phase grid (4:00–4:30 / 3:00–3:30 / 1:00–1:20) and a chart expecting less sweetness from a 3:30 Maillard [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md) [S0063](sources/S0063-cooper-eqmr-roast-level-flavour-profile-strategies-chart.md); owner's medians compared (`conf: low`).
- **EXTEND** [Heat transfer](kb/heat-transfer.md) — matched-profile pilot on a Probat, a Loring and a Diedrich IR-5 (about 30 % correct in triangles, chance 25–33 %) [S0056](sources/S0056-cooper-hoos-2019-can-you-taste-the-roasting-system.md); drum-speed test [S0054](sources/S0054-home-barista-conduction-vs-convection-test-results-are-confusing.md).
- **CONTEST** [Heat transfer](kb/heat-transfer.md#contested) — radiation share of a drum's heat: a fitted model puts it first [S0033](sources/S0033-bustos-vanegas-2025-bean-heating-model-heat-generation.md), a relayed 250 lb figure says 7 % [S0054](sources/S0054-home-barista-conduction-vs-convection-test-results-are-confusing.md); the source of the 7 % was not found. New rows in [Myths & contested](kb/myths-and-contested.md) (radiation share; does machine type change the cup at matched profiles; astringency from roast or green).
- **EXTEND** [Roast planning](kb/roast-planning.md) — matching time and colour across machines [S0056](sources/S0056-cooper-hoos-2019-can-you-taste-the-roasting-system.md), calling first crack consistently [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md), holding heat in an airflow test [S0054](sources/S0054-home-barista-conduction-vs-convection-test-results-are-confusing.md) [S0053](sources/S0053-home-barista-desnudo-conduction-convection-thread-roest-airflow.md), weighing every roast [S0059](sources/S0059-hoos-why-take-weight-loss-percentage.md), and blind-tasting recipe design [S0057](sources/S0057-cooper-2026-standards-and-the-mother-sauce.md).
- **EXTEND** [Measurement & Artisan](kb/measurement-and-artisan.md) — probe type moved a first-crack reading by about 11 °C [S0054](sources/S0054-home-barista-conduction-vs-convection-test-results-are-confusing.md); which pop is called [S0055](sources/S0055-home-barista-underdeveloped-coffee-1kg-drum.md); airflow may shift probe readings [S0053](sources/S0053-home-barista-desnudo-conduction-convection-thread-roest-airflow.md). Four non-coffee causes of first-crack spread listed for the owner's data.
- **EXTEND** [Glossary](kb/glossary.md) and [KB index](kb/index.md) — exhaust-to-bean gap, immature bean, quaker, staling, triangle test, under-/over-roasted; weight-loss bands; storage added to the resting row.
- **EXTEND** [My Skywalker findings](skywalker/findings.md) and [experiments](skywalker/experiments.md) — outside benchmarks for development, drop above first crack, weight loss and phases; first-crack marking added to the log list; experiment 2 arms now 1:00 / 1:30 / 2:15; new experiments 8 (fan step with heat held), 9 (Maillard 4:00 vs 3:30) and 10 (optional, storage portions).
- **SKIP** — shop-probe temperatures in [S0062](sources/S0062-sweet-marias-how-to-calculate-weight-loss.md), sample-roaster temperatures in [S0050](sources/S0050-rusinek-2022-roast-defects-volatile-compound-profile.md) and [S0064](sources/S0064-vezzulli-2023-volatile-compounds-origin-process-roast-level.md), and the Bullet's own-sensor temperatures in [S0047](sources/S0047-sweet-marias-bullet-r1-airflow-test-rwanda-kageyo.md) are not converted to Skywalker readings; the source files keep them as reported.
- `gaps.md` rewritten (in the repo, not part of the site): new gaps 16 (radiation shares, two unfound sources) and 17 (matched profiles on a small lamp roaster); gaps 1, 4, 5, 7, 9, 11, 12 and 14 updated.

## 2026-10-17 — Fixes
- **CORRECT** [Build 6 changelog entry](#2026-10-17-build-6) — was: a link to `../gaps.md`, which lies outside the docs folder and made the strict site build fail → now: plain `gaps.md`. The local link checker now also flags links that leave `docs/`.

## 2026-10-17 — Build 6
Sources integrated: S0029–S0046 · Roasts parsed: 0 new

- **ADD** [Resting & degassing](kb/resting-and-storage.md) — new page: light roasts degas little and slowly, darker roasts much more, roast speed matters at medium/dark but not light, ground coffee loses up to 75 % of its gas in 90 s; rest-time opinions (a week to 4–6 weeks) are contested and have no taste data; storage not covered [S0042, S0036, S0031]
- **ADD** [Heat transfer](kb/heat-transfer.md) — a fitted gas-drum model puts radiation ahead of convection (60–103 vs 16–17 W m⁻² °C⁻¹); evaporation outweighs the exothermic reactions; Biot numbers say the inside lags the surface; **Inference** that the lamp is a stronger version of the same mechanism [S0033](sources/S0033-bustos-vanegas-2025-bean-heating-model-heat-generation.md)
- **ADD** [Green coffee](kb/green-coffee.md) — roast loss ≈ moisture + degree (11–15 % typical, ~10 % very light); steam injection changed almost nothing; a dense Rwandan natural and its decaf tasted green/astringent until airflow was restricted (and a "soak" for the decaf) [S0030, S0031, S0032, S0039, S0040, S0041]
- **ADD** [Development](kb/development.md) — Gayo study (2:50 / 3:50 / 4:50, best score at the shortest but colour confounded); stretching first crack on a Probat (2:00–2:28 preferred for body and sweetness, shortest brightest); Hacea marks first crack at a fixed 385 °F [S0037, S0034, S0036, S0038, S0039]
- **CONTEST** [Development § Contested](kb/development.md#contested) — "is 20–25 % DTR needed?" gains Perger-thread views (Nordic roasts can't reach 20 %; 20 % with a hard charge is possible but hard) and a third strategy for ending the roast: a fixed first-crack marker temperature [S0044, S0036, S0038]
- **EXTEND** [Rate of rise](kb/rate-of-rise.md) — physics argument that RoR declines by itself and heat changes take 30 s+; reading the curve (probe spacing, smoothing, mounting); timed power schedules; a Quest owner's numbers; heavy gas drum vs light electric roaster; your own RoR for comparison [S0046, S0044]
- **EXTEND** [Roast phases](kb/roast-phases.md) — Hacea's four-phase scheme with marks adjusted to your probe (≈ 137 / 160 / 185 °C); drying ±35 s changed the cup; renatoa's operating rules; your dry end (median 4:40, 29 of 41 later than 4:30); a dehydrated-green test questions the "moisture drives first crack" picture [S0039, S0036, S0038, S0035, S0029, S0031]
- **EXTEND** [Charge & batch](kb/charge-and-batch.md) — Cenicafé: charge 170–230 °C changed roast time (~3 s per °C) but not the cup at medium colour; Quest charge examples; your charge vs time (r = −0.58, n=37); new **CONTEST** "does a cool charge hurt the cup?" against the Kaleido report [S0043, S0045, S0026]
- **CONTEST** [Airflow § Contested](kb/airflow.md#contested) — restrict airflow for longer (gas-drum natural and decaf) vs keep it high (Kaleido, V2 owner); on the Skywalker a lower fan also speeds the roast, so a fan-only test is confounded [S0040, S0041, S0026, S0027]
- **EXTEND** [Defects](kb/defects.md) — astringency from a dense/decaf seed and a fix with a soak plus restricted air; "baked" gains Perger's definition (second-hand) and a sixth proposed cause, first crack that stalls [S0041, S0044, S0034]
- **EXTEND** [Measurement & Artisan § Contested](kb/measurement-and-artisan.md#contested) — probe depth alone moved a Quest M6's first-crack reading by ~11 °C; a dehydrated-green test; your first-crack spread vs renatoa's ~7 degrees; renatoa's spy-only ESP32 add-on [S0045, S0031, S0029]
- **CORRECT** [Temperatures & adjustment](kb/temperature-adjustment.md) — was: ±4 °C of doubt on an adjusted value regardless of source → now: ±4 °C is the best case; probe depth and machine-to-machine differences (Bullets reported at ~182 and ~200 °C; Quest M3s +5.6 °C over a Proaster) add more where the probe is unknown. Seven new worked examples (Hacea marks, Gayo drops, Quest values, a charge range) [S0045, S0039, S0036, S0020, S0037, S0046, S0044, S0043]
- **EXTEND** [Roast planning](kb/roast-planning.md) — change one stage and hold the rest (Sweet Maria's design); use a sample kit as calibration; learn from a failed roast instead of rescuing it; rest all samples equally [S0034, S0035, S0036, S0046]
- **EXTEND** [Myths & contested](kb/myths-and-contested.md) — five new rows (cool charge; restricted vs high airflow; naturals' finish; which way fixes astringency; how long to rest) and added evidence on four existing rows; weight-loss targets across lots [S0043, S0040, S0041, S0036, S0044, S0045, S0046]
- **EXTEND** [Glossary](kb/glossary.md) and [Index](kb/index.md) — Caramelization phase (Hacea), Degassing, Soak, Probe depth; new Resting & degassing row; "not yet covered" now cupping at home, storage and staling, roast chemistry [S0039, S0041, S0042, S0045]
- **ROASTS** [Findings](skywalker/findings.md) — 0 new roasts; new patterns 6 (charge is a time lever) and 7 (dry end later than other owners'); weight loss by development bucket (12.6 → 14.2 %); context on first-crack spread, development and heater handling; id39 was cupped at only 5 days [S0043, S0029, S0032, S0030, S0034, S0037, S0044, S0042]
- **EXTEND** [Experiments](skywalker/experiments.md) — rest ≥ 1–2 weeks (taste at day 7/14/28) added to experiment 2; optional "soak" arm and a read-the-result note in experiment 7; probe depth and rest days added to the setup log and experiment 6 [S0036, S0041, S0043, S0045]
- **EXTEND** `gaps.md` — rewritten to 15 items: new charge-temperature-for-light-roasts gap, probe-depth and Bullet findings under first crack, resting folded together with storage
- **SKIP** — IKAWA set-points and humidity curves, the colour-meter readings and the steam-rig details (machine-specific, not transferable to a sealed lamp roaster); S0033's prose "80–90 % higher" overall coefficient disagrees with its own table, so the table values were used

## 2026-10-16 — Build 5
Sources integrated: S0023–S0028 · Roasts parsed: 0 new

- **ADD** [Development](kb/development.md) — a possible temperature threshold above first crack (vegetal note, ~10 °F, time-independent); how roasters end the roast (seconds vs temperature vs both); more light-roast reports (Hoos natural 1:00–1:10, V2 owner 85–100 s); phase ratios hide changes [S0023, S0024, S0025, S0027, S0028]
- **CONTEST** [Development § Contested](kb/development.md#contested) — fixed seconds or a temperature after first crack? Time-based (Theophilus, CarefreeBuzzBuzz) vs absolute drop temperature (Nunas, N3Roaster) vs both (EddyQ); no cup data [S0023, S0024]
- **EXTEND** [Development § Contested](kb/development.md#contested), [Myths](kb/myths-and-contested.md) — "20–25 % DTR needed?" gains Hoos's 1:00–1:10 natural and a V2 owner's 85–100 s on the "no" side; new Myths row for seconds vs temperature [S0025, S0027, S0023, S0024]
- **EXTEND** [Measurement & Artisan § Contested](kb/measurement-and-artisan.md#contested) — first-crack temperature: a third Quest account (200 °C ±2, check the probe) vs new-origin FC 9–10 °F higher and set-temperature marking; ground colour vs drop temperature logging idea [S0024](sources/S0024-home-barista-first-crack-temperature-changed.md)
- **ADD** [Heat transfer](kb/heat-transfer.md) — IR roasters tip and turn astringent easily (Kaleido user's higher-charge / low-power / small-step recipe); PID power swings; cool charge leaves the inside behind; fluid-bed measurement of how fast beans follow air temperature (`ctx` noted) [S0026, S0023, S0027]
- **ADD** [Defects](kb/defects.md) — vegetal note tied to temperature; astringency and its reported causes; colour can mislead on lamp roasters; astringent IR roasts [S0023, S0026, S0027]
- **ADD** [Airflow](kb/airflow.md) — Hoos reversed his view: airflow changes taste and the weight-loss curve (no data); relayed inlet-temperature mechanism; V2 owner raises fan for light roasts; Kaleido user runs max airflow [S0025, S0028, S0027, S0026]
- **ADD** [Green coffee](kb/green-coffee.md) — moisture and how hard to push; weight loss ~1–2 % above moisture for light roasts; cultivar and processing set timings; open question on your green moisture [S0025, S0024]
- **EXTEND** [Charge & batch](kb/charge-and-batch.md) — V1 stable at 400 g, V1 owners at 350–400 g, a V2 250 g charge example; Hoos: charge follows batch size; cool charge under-develops the inside [S0027, S0025, S0026]
- **EXTEND** [Roast phases](kb/roast-phases.md) — longer browning phase vs astringency; new "Phase ratios" note [S0026, S0023, S0028]
- **EXTEND** [Rate of rise](kb/rate-of-rise.md) — a V2 owner's RoR targets; crash and flick around first crack on gas drums and Kaleido [S0027, S0028, S0026]
- **EXTEND** [Roast planning](kb/roast-planning.md) — pick an end criterion and log ΔT above FC; weight-loss target [S0027, S0023, S0024, S0025]
- **EXTEND** [Glossary](kb/glossary.md) — Astringency, ΔT above FC [S0023, S0024, S0026]
- **ROASTS** [Findings](skywalker/findings.md) — new pattern 2b: median drop +8.3 °C above first crack (n=41), four roasts under +6 °C, id39 at +6.2 °C vs id40 +12.0 °C; context added to pattern 2 and the id39 section
- **EXTEND** [Experiments](skywalker/experiments.md) — experiment 2 gets a temperature-based variant (cup id39 vs id40 first); new experiment 7 (hotter charge, lower power, small steps); setup now logs green moisture and ΔT above FC
- **ADD** [Temperatures & adjustment](kb/temperature-adjustment.md) — new page: all temperatures in °C; other machines' temperatures shown as reported and Skywalker-adjusted (shift = reported − (source FC − 184.5 °C), default −15.5 °C; ±4 °C; one anchor, constant offset assumed) [S0019, S0020, S0024]
- **CORRECT** all KB pages — were: temperatures in °F and unadjusted other-machine numbers → now: °C with `adj. ≈` values (Development, Defects, Measurement, Charge & batch, Myths, Roast phases, Green coffee, Glossary; experiments and findings) — owner's rule; source files keep original units
- **EXTEND** [Development](kb/development.md#contested), [Rate of rise](kb/rate-of-rise.md), [Myths](kb/myths-and-contested.md) — Scott Rao's claims now labelled one practitioner's opinion (grade C), not a rule — owner's rule
- **RULES** `BUILDER.md` (°C + adjustment, Rao as grain of salt) and `GATHERER.md` (record source unit and the source machine's first-crack reading) updated so future runs follow them
- **GAPS** rewritten (14 items; new IR astringency and green moisture items)

## 2026-10-16 — Build 4
Sources integrated: S0015–S0022 · Roasts parsed: 0 new

- **CONTEST** [Development § Contested](kb/development.md#contested) — is a 20–25 % DTR needed? Rao (2014) vs light roasters at 13–16 % / 1:20–1:30 and Nordic ~45 s [S0018 vs S0020, S0021, S0022, S0015]
- **CONTEST** [Measurement § Contested](kb/measurement-and-artisan.md#contested) — does first-crack temperature depend on the coffee? Same reading for all beans on Quest/Bullet vs bean-dependent; your data checked (P) [S0020, S0019, S0017, S0015]
- **EXTEND** [Measurement & Artisan](kb/measurement-and-artisan.md) — Skywalker FC ~180–185 °C raised to `conf: high` (several owners) vs ~200 °C on convection machines; added-thermocouple comparisons (placement dominates); stock-probe tolerance, smoothing, resolution; consistency over accuracy; trier dips and data spikes; ET as FC warning; how to mark first crack; small-batch immersion (85 g FC 173 °C) [S0015, S0016, S0017, S0019, S0020, S0018]
- **ADD** [Development](kb/development.md) — development time depends on roast speed and RoR at first crack; what light roasters actually do; stretching to hit a % can taste under-developed; short finishes shift flavour; when development starts; other Skywalker owners' development and the low-momentum inference [S0015–S0018, S0020–S0022]
- **EXTEND** [Development](kb/development.md) — "Don't define the end by DTR alone" raised to `conf: medium` [S0011, S0021]
- **ADD** [Charge & batch](kb/charge-and-batch.md) — factory preheat behaviour, lamp-friendly manual preheat, the 100 % charge spike, renatoa's charge/power examples, heater % shifts with mains voltage and room temperature, batch size on a radiant roaster, cooling >430 g [S0015, S0016, S0017]
- **EXTEND** [Charge & batch](kb/charge-and-batch.md) — probe immersion raised to `conf: medium`; removed "not yet known: preheat/charge for 350 g" (partly answered for 250 g; 350 g still in gaps) [S0015](sources/S0015-homeroasters-skywalker-roasts-thread.md)
- **ADD** [Heat transfer](kb/heat-transfer.md) — NIR lamp; only the top layer absorbs (fast roasts dark outside, under-developed inside); plenty of power; drum darkening over time [S0015, S0016, S0017]
- **EXTEND** [Heat transfer](kb/heat-transfer.md) — empty-machine test (original post), lamp inertia, 5 % control steps [S0016, S0017]
- **ADD** [Roast phases](kb/roast-phases.md) — what first crack is; no "correct" time to first crack; other owners' phase tables; judging dry end under IR (~150 °C yellow) [S0015, S0016, S0019]
- **EXTEND** [Roast phases § Contested](kb/roast-phases.md#contested) — more practitioner weight on late Maillard [S0020, S0021, S0022]
- **ADD** [Rate of rise](kb/rate-of-rise.md) — typical Skywalker RoR numbers; reducing power from ~minute 4 in steps; panel RoR is a 1-minute average [S0015, S0016, S0017]
- **EXTEND** [Rate of rise § Contested](kb/rate-of-rise.md#contested) — renatoa's 2026 "flat RoR is the new normal" vs his 2023 advice for a declining RoR [S0015, S0017]
- **ADD** [Airflow](kb/airflow.md) — air mainly cools and removes smoke; fan as a finer development lever (limited margin at 90 %); ambient and drafts; factory fan schedule; contrast with high-airflow Nordic roasting `ctx: gas-drum` [S0015, S0016, S0017, S0022]
- **ADD** [Defects](kb/defects.md) — grainy / vegetal under-development; baked cause #5 (development out of proportion, Rao); a flat-RoR development without baked taste (anecdote); charcoal beans; dark-outside/under-developed-inside [S0015–S0019, S0022]
- **ADD** [Green coffee](kb/green-coffee.md) — moisture and first crack; processing vs FC temperature (contested); coffee type and very short development; factory presets by processing [S0015, S0016, S0019, S0020, S0022]
- **ADD** [Roast planning](kb/roast-planning.md) — practise on an empty machine; plan rather than steer; heater auto-stop temperature; borrowed recipes need scaling [S0015, S0016, S0017]
- **EXTEND** [Myths & contested](kb/myths-and-contested.md) — two new contested rows; flat-RoR row updated; temperature comparison and "development time without context" [S0015–S0021]
- **EXTEND** [Glossary](kb/glossary.md) — Auto/Assist/Manual, NIR, Nordic style, Preheat; DTR and First crack updated [S0016, S0017, S0018, S0019, S0020, S0022]
- **CORRECT** [Measurement & Artisan](kb/measurement-and-artisan.md) — was: batch-size bullet cited "[S0013](sources/S0013-melheim-2023-optimal-batch-size.md)" but linked to S0003's file → now links to S0013 — plain linking error
- **CORRECT** [Measurement & Artisan](kb/measurement-and-artisan.md) — removed open question "Exact Skywalker V1 probe type…": the type (NTC) and Artisan connection (TC4) are already answered on the page [S0009](sources/S0009-skywiki-putrid-upstairs-response.md)
- **ROASTS** [Findings](skywalker/findings.md) — first crack vs other owners and convection machines; checked FC time vs FC temperature (all r = 0.73; within Honduras 0.16, Ethiopia 0.05 — coffee and speed confounded); development vs practitioner norms; heater schedule vs renatoa's (n=41, no new roasts)
- **EXTEND** [Experiments](skywalker/experiments.md) — 0c lamp-friendly preheat; experiment 2 and 3 updated; **new experiment 6**: Honduras vs washed at matched first-crack time
- **GAPS** rewritten (13 items; Home-Barista via Chrome)

## 2026-10-16 — Fixes
- **FIX** Roast charts now use the temperature and RoR axis ranges from each Artisan file, so curves cross where they do in Artisan (previously a fixed 0–30 RoR axis shifted the crossing ~1.5 min earlier)
- **FIX** [Experiments](skywalker/experiments.md), [Roast phases](kb/roast-phases.md) — removed the incorrect "mark DRY END" advice; all roasts already have CHARGE, DRY, FCs and DROP marked

## 2026-10-16 — Build 3
Sources integrated: none · Roasts parsed: 41 new (id1–id41), 1 with cupping notes

- **ADD** [Roast log](skywalker/roast-log.md) — 41 roast pages with curves, phases and heater/fan changes
- **ADD** [Findings](skywalker/findings.md) — first crack ~184.5 °C; development shortened to ~1:00; development time drives weight loss; heater handling; id39 cupping analysis
- **EXTEND** [Measurement & Artisan](kb/measurement-and-artisan.md), [Development](kb/development.md) — personal evidence notes
- **EXTEND** [Experiments](skywalker/experiments.md) — development-time experiment promoted to "do next", tailored to current roasts
- **FIX** roast parser: handles Artisan's −1 dropouts, missing ET probe, kg weights, Skywalker heater/fan naming
- **GAPS** updated

## 2026-10-16 — Build 2
Sources integrated: S0009–S0014 · Roasts parsed: 0

- **ADD** [Roast phases](kb/roast-phases.md) — phases, checkpoints, matching phases across machines [S0011, S0012]
- **ADD** [Charge & batch size](kb/charge-and-batch.md) — capacity guidelines, readings shift with batch size, probe immersion, Skywalker 350–450 g [S0003, S0009, S0013, S0014]
- **ADD** [Green coffee](kb/green-coffee.md) — density vs elevation, dense vs light beans [S0014](sources/S0014-lee-2025-bean-density-roasting.md)
- **EXTEND** [Defects](kb/defects.md) — rewritten: objective (scorching, facing, tipping, chipping) and subjective (under/over-development, roasty) defects; baked causes listed [S0010, S0013]
- **CONTEST** [Defects § Baked](kb/defects.md#baked) — cause of "baked" now has four competing explanations [S0008, S0010]
- **CONTEST** [Roast phases § Contested](kb/roast-phases.md#contested) — importance of pre-first-crack phases [S0011 vs S0012]
- **EXTEND** [Development](kb/development.md) — colour is the strongest driver; multi-study support; under/over-development tastes; DTR alone isn't enough [S0010, S0011, S0012]
- **EXTEND** [Rate of rise](kb/rate-of-rise.md) — "don't roast the software", RoR window size, hardware noise [S0011](sources/S0011-cooper-cropster-rate-of-rise-production.md)
- **EXTEND** [Measurement & Artisan](kb/measurement-and-artisan.md) — V1 NTC probe and TC4 firmware; replaying events; batch-size effect raised to medium confidence [S0009, S0013]
- **EXTEND** [Heat transfer](kb/heat-transfer.md) — lamp position (in-drum vs outside) [S0009](sources/S0009-skywiki-putrid-upstairs-response.md)
- **EXTEND** [Roast planning](kb/roast-planning.md) — priorities (colour > development > time to FC), checkpoints [S0011, S0012]
- **EXTEND** [Myths & contested](kb/myths-and-contested.md), [Glossary](kb/glossary.md)
- **EXTEND** [Experiments](skywalker/experiments.md) — log density and DRY END; replay-a-roast experiment
- **GAPS** updated

## 2026-10-16 — Build 1
Sources integrated: S0001–S0008 · Roasts parsed: 0

- **ADD** [Heat transfer](kb/heat-transfer.md) — radiation vs convection; Skywalker heats mainly by radiation, air cooler than beans; lamp lag; empty-machine test; FIR lab study [S0001–S0005, S0008]
- **ADD** [Rate of rise](kb/rate-of-rise.md) — definition, speedometer use, crash/flick, probe artefacts, Artisan settings [S0001, S0002, S0005, S0007, S0008]
- **CONTEST** [Rate of rise § Contested](kb/rate-of-rise.md#contested) — "RoR crash causes baked" (Rao) vs "declining RoR is a weak reference" (Münchow) vs "flat RoR is normal on IR" [S0002, S0005, S0008]
- **ADD** [Development](kb/development.md) — development time at equal colour (sensory + chemistry); acidity peaks at first crack and declines after [S0006, S0007]
- **ADD** [Defects](kb/defects.md) — "baked": two different definitions [S0005, S0006, S0008]
- **ADD** [Measurement & Artisan](kb/measurement-and-artisan.md) — probe reads air–bean mix; Skywalker first crack ≈182 °C; batch size shifts readings; Artisan RoR settings [S0001, S0003, S0005, S0008]
- **ADD** [Roast planning](kb/roast-planning.md) — plan–execute–learn, one variable, equal colour, few deliberate power changes [S0001, S0005, S0006, S0008]
- **ADD** [Airflow](kb/airflow.md) — air removes heat on the Skywalker; keep airflow constant [S0001, S0003]
- **ADD** [Myths & contested](kb/myths-and-contested.md), [Glossary](kb/glossary.md)
- **ADD** [Experiments](skywalker/experiments.md) — lamp lag, development at equal degree, flat vs declining RoR, 350 vs 400 g
- **GAPS** updated: Skywalker practicals, IR RoR evidence, charge/batch, phases, other defects, green coffee

## 2026-10-16 — Setup
- Knowledge base created (empty).
