---
name: gte-scale-and-troubleshoot
description: Use when deciding whether to scale, hold, or reduce Meta spend, diagnose funnel inconsistency, set Ads Manager columns, troubleshoot tests, or handle account restrictions.
---
# GTE Scale And Troubleshoot

## Purpose

Use this skill for God Tier Ecom scaling decisions, inconsistent Meta account performance, Ads Manager column setup, desire-test troubleshooting, and account restriction recovery. It turns target CPA, multi-day windows, full-funnel data, and asset-layer diagnosis into clear next actions.

Account restriction tactics preserved in source doctrine are not policy-proof advice. Before execution, check current Meta policy, platform risk, legal risk, payment risk, and the business's risk tolerance.

## When To Use

Use when the user asks whether to scale, hold, reduce budget, use bid caps or cost caps, diagnose inconsistent performance, set up performance columns, troubleshoot a desire test, or recover from a restricted Meta profile, business manager, ad account, page, or pixel.

Do not use this skill to rescue weak research, unvalidated desires, generic copy, unreliable tracking, a poor offer, or a broken landing page with budget increases, CBO duplication, bid caps, or cost caps.

## Required Inputs

- AOV, cost of goods, shipping, break-even CPA, target CPA, and profit-target CPA if available.
- Last three to seven days of campaign data excluding today for scaling decisions.
- 1, 3, 7, 14, and 21 day views for inconsistency diagnosis, with today's incomplete data separated.
- Ads Manager columns: campaign setup, spend, purchase value, ROAS, delivery, CPM, frequency, CPC, cost per link click, CTR, quality rankings, link clicks, ATC, checkouts, purchases, costs per event, and cost per purchase.
- Campaign structure, budgets, bid strategy, campaign age, creative launch history, landing-page changes, offer changes, and tracking status.
- Desire-test data: spend, CPC, CPM, CTR, ATC, checkouts, purchases, ad copy, native images, landing page, product page, avatar, desire, awareness, UMP, UMS, and hypothesis.
- Restriction message and affected asset candidates: profile, business manager, ad account, page, and pixel.
- Current policy, platform risk, legal risk, payment risk, and risk tolerance before any restriction recovery action.
- Spend, purchase count, conversion confidence, or the user's minimum evidence threshold for budget and bid decisions.

If target CPA, tracking, or funnel columns are missing, set them up before making scaling claims.

## Workflow

1. Establish target CPA. Calculate AOV, cost of goods including shipping, break-even CPA, profit-target CPA, and a conservative reference CPA about 20% below break-even when useful. Use a 30% profit target as a common starting target when no better business target exists.
2. Build the required columns. Include campaign setup, spend, purchase value, ROAS, delivery, CPM, frequency, CPC, cost per link click, CTR, quality rankings, link clicks, ATC, checkouts, purchases, costs per event, and cost per purchase. Use columns to diagnose bottlenecks, not decorate reports.
3. Read full-funnel ratios before blaming a single surface metric. Check whether performance moved at CPM, CPC, CTR, ATC, checkout, purchase rate, CPA, ROAS, tracking, offer, landing page, or creative level.
4. Make scaling decisions from the last three to seven days excluding today, only after checking spend, purchase count, conversion confidence, and tracking reliability. If the sample is thin, classify the result as inconclusive and collect more data or launch controlled creative tests rather than making a hard budget move.
5. If CPA is below target across the window, increase budget about 20% while keeping winners running and watching full-funnel stability.
6. If CPA is at target, hold budget and launch three to four new creative tests. Do not force budget increases when the account needs more creative surface area.
7. If CPA is above target, reduce budget about 20% and launch new creative tests. Diagnose funnel and offer issues before assuming more spend will fix performance.
8. Use bid caps or cost caps by default only for proven campaigns that need more control. If the user is asking about a limited-budget or risk-control exception, label it as an exception, keep the test small, change only bidding strategy, and require target CPA, tracking, and stop conditions before launch. For bid caps, set the ceiling commonly 10-20% above true target CPA and judge over seven days. For cost caps, set the desired average CPA and judge over seven days.
9. Diagnose inconsistency with 1, 3, 7, 14, and 21 day windows while excluding today's incomplete data from final judgment. Decide whether the issue is normal variance, regression to the mean, creative fatigue, weak new tests, landing-page friction, tracking issue, budget or bid pressure, offer weakness, or account-structure fragmentation.
10. Keep the account structure simple. Check for unnecessary fragmentation, duplicated CBO confusion, too many simultaneous variables, weak creative cadence, and missing landing-page testing.
11. Troubleshoot desire tests by classifying the failure first. For early high CPC or no buying signal, inspect native image, content feel, hook, lead, language, avatar empathy, awareness congruency, CPM, CPC, CTR, ATC, checkouts, purchases, landing page, offer, and tracking. For viable clicks but no winning desire, inspect product and landing-page redundancy, lead, desire strength, UMP, UMS, avatar, priority problem, product performance, proof, and offer.
12. Relaunch desire-test fixes with one primary variable changed and the hypothesis logged. Do not change desire, angle, image, landing page, awareness, bid strategy, and offer in the same relaunch.
13. Diagnose restricted accounts by asset layer before replacement. Capture the restriction message and identify whether the affected layer is profile, business manager, ad account, page, or pixel.
14. For profile restriction, treat the profile, business manager, ad accounts, pages, and pixels underneath as compromised. For business manager restriction, keep the profile only if it remains advertising-capable, then identify the affected business-manager assets. For ad account, page, or pixel restriction, identify the lower-level asset and prepare for possible escalation.
15. Before any recovery execution, preserve the caveat: source-described tactics are operational notes, not policy-proof advice. Pause before recommending any action that could look like circumvention, purchased-asset use, identity evasion, payment evasion, or account evasion. Check current Meta policy, platform risk, legal risk, payment risk, and risk tolerance.
16. Output one primary action plus prerequisites: increase budget, hold and test creatives, reduce budget, run bid cap/cost cap test, diagnose funnel, relaunch desire test, simplify account structure, test landing page, repair tracking, identify the affected restriction layer, or pause for policy/risk review.

## Doctrine References

- Reference: `references/gte-doctrine.md`
- Reference: `references/glossary.md`
- Reference: `references/frameworks.md`
- Reference: `references/workflows.md`
- Reference: `references/prompt-patterns.md`
- Reference: `references/anti-patterns.md`
- Reference: `references/legacy-and-supersession.md`

## Quality Bar

- Scaling decisions use target CPA and multi-day data excluding today.
- Scaling decisions require enough spend, purchase volume, conversion confidence, and reliable tracking; thin samples are labeled inconclusive.
- Below-target CPA means controlled budget increase; at-target CPA means creative testing; above-target CPA means budget reduction plus new tests.
- Bid caps and cost caps are reserved for proven campaigns by default; any limited-budget or risk-control exception is explicitly labeled, small, and governed by stop conditions.
- Full-funnel columns are present before diagnosing creative, landing page, bid strategy, product, or offer.
- Inconsistency diagnosis considers regression to the mean and 1, 3, 7, 14, and 21 day context.
- Desire-test troubleshooting classifies the failure before generating new ads.
- Restricted account recovery starts with profile, business manager, ad account, page, or pixel layer diagnosis.
- Restriction guidance pauses before anything that could look like circumvention, purchased-asset use, identity evasion, payment evasion, or account evasion, and preserves policy, platform, legal, payment, and risk-tolerance caveats.

## Failure Modes

- Scaling from one good day or today's incomplete data.
- Making hard budget or bid decisions from thin spend, too few purchases, unreliable tracking, or unresolved conversion noise.
- Increasing budget when CPA is only at target and the account needs more creative tests.
- Using bid caps, cost caps, or CBO duplication to compensate for weak creative, offer, tracking, product page, landing page, or unvalidated desire.
- Diagnosing inconsistency without multi-day windows or full-funnel columns.
- Treating CPC, CTR, or CPM alone as the problem without checking ATC, checkout, purchase, CPA, ROAS, landing page, offer, and tracking.
- Relaunching desire tests with multiple uncontrolled changes.
- Replacing every asset before identifying the restricted layer.
- Presenting source-described restriction tactics as compliant or risk-free advice.
- Recommending recovery steps that could look like circumvention or evasion before policy and risk review.
