# Prompt Patterns

## Metadata

- Status: complete
- Inputs: `source module syntheses: step-03.md`, `source module syntheses: step-04.md`

## Purpose

This file owns reusable prompt structures for research, avatar work, desire extraction, copy construction, angle generation, advertorials, troubleshooting, scaling, and inconsistency diagnosis. Prompts are doctrine-constrained starting points, not replacements for understanding.

## Doctrine

### Market Awareness Research

- Use when: You need to decide the dominant awareness level before writing ads or advertorials.
- Required inputs: Product, niche, country, primary competitor, optional product page, optional demographic screenshot.
- Prompt: Act as a direct-response market research strategist trained in Schwartz awareness stages. Research [PRODUCT] in [NICHE] for [COUNTRY]. Estimate the total addressable market split across unaware, problem-aware, solution-aware, product-aware, and most-aware customers. Cite behavioral evidence, customer language, search or discussion patterns, competitor messaging, top avatars, and ad implications. Recommend the dominant launch awareness level and explain what the hook and lead should assume the reader already knows.
- Expected output: Awareness-stage distribution, evidence, dominant awareness recommendation, avatar notes, message implications, and examples of awareness-congruent openings.
- Doctrine guardrails: Do not treat most-aware as likely for a new dropshipping brand without evidence. Do not write product-first openings for unaware or problem-aware audiences.

### Competitor Research

- Use when: You need to understand market messaging, proof, offers, weaknesses, and differentiation opportunities.
- Required inputs: Product, niche, country, primary competitor URL, optional additional competitor URLs.
- Prompt: Research DTC competitors selling [PRODUCT/CATEGORY] in [COUNTRY]. For each competitor, document target audience, funnel, landing pages, advertorials, ads, awareness stage, hooks, offers, pricing, proof, reviews, customer complaints, compliance risks, fulfillment or support weaknesses, and strategic opportunities. Separate what to learn from what to copy.
- Expected output: Competitor map, messaging patterns, gaps, proof standards, trust opportunities, offer insights, and warning notes.
- Doctrine guardrails: Competitor research does not replace avatar research. Do not copy competitor claims or weaknesses blindly.

### Avatar And Psychographic Research

- Use when: You need a specific buyer profile before writing copy or launching a test.
- Required inputs: Product, priority problem, competitor or community sources, demographic clue if available.
- Prompt: Conduct psychographic research for [PRODUCT] around [PRIORITY PROBLEM]. Identify distinct buyer avatars. For each avatar, map desire, experience, emotion, awareness, beliefs, behaviors, demographics, exact phrases, failed solutions, objections, and triggering events. Prioritize real public language over generic marketing summaries.
- Expected output: Multiple avatar profiles with seven factors, source-language patterns, objections, and copy implications.
- Doctrine guardrails: Do not stop at demographics. Do not chase melodrama if mundane accurate details are stronger.

### Master Research Document Creation

- Use when: You have awareness, competitor, and avatar research and need one reusable copy context.
- Required inputs: Awareness research, competitor research, avatar research, product, niche, country, priority awareness levels.
- Prompt: Merge these research inputs into one direct-response master research document for Facebook ads, native mini sales letters, advertorials, landing pages, and ad scripts. Preserve customer language, top avatars, dominant awareness levels, pains, hopes, promises, objections, tried solutions, failed solutions, competitor gaps, mechanisms, and message implications. Make it usable as the default context for future copywriting prompts.
- Expected output: Structured master research document with actionable customer language and copy strategy.
- Doctrine guardrails: Do not flatten distinct avatars into one generic customer. Do not remove awareness-stage implications.

### Desire Extraction

- Use when: You need validated candidate desires for the initial desire test.
- Required inputs: Product performance, product page or listing, competitor URL, master research document.
- Prompt: Analyze [PRODUCT] through product performances and mass desires. List direct performances, consequential performances, possible customer outcomes, and the deeper "I want" desires behind those outcomes. Score each desire for urgency, staying power, scope, emotional intensity, and product credibility. Rewrite the strongest desires as simple customer-language "I want" statements and identify which avatar carries each desire.
- Expected output: Ranked desire list, scores, avatar links, and top five desires for validation or launch.
- Doctrine guardrails: Do not output marketer-sounding desires. Do not detach desire from avatar.

### Avatar Pain Emotion Language Mining

- Use when: You need raw phrases, recognition details, and emotional logic for hooks, leads, or avatar profiles.
- Required inputs: Threads, reviews, comments, posts, competitor ads, or research excerpts.
- Prompt: Mine these sources for customer language. Extract complaints, symptoms, failed attempts, emotional statements, identity fears, relationship consequences, financial consequences, repeated phrases, odd behaviors, objections, and implied desires. Group findings by avatar and awareness level.
- Expected output: Quote bank or paraphrased language bank, emotion map, behavior cues, objections, and copy starters.
- Doctrine guardrails: Prefer pre-purchase discourse where possible. Use reviews carefully because post-purchase language may be revisionist.

### Problem Definition

- Use when: You need to choose the priority problem before avatar, desire, or copy work.
- Required inputs: Product performance, competitor context, research notes.
- Prompt: Given this product and research, describe what the product literally does for the customer. Reverse engineer every direct and downstream problem solved by that performance. Score each problem by pain, frequency, scale, commercial urgency, competitor saturation, and product credibility. Recommend one priority launch problem and explain which problems should be saved as future angles or avatar expansions.
- Expected output: Problem list, scores, launch problem, rationale, and future-problem backlog.
- Doctrine guardrails: Do not choose a weak problem just because the product technically solves it. Do not combine multiple unrelated problems into one launch foundation.

### Ad Copy Beginning Middle End Construction

- Use when: You need a native MSL outline or copy draft from existing research.
- Required inputs: Avatar, desire, awareness level, priority problem, UMP, UMS, product, proof, offer, CTA.
- Prompt: Build a long-form ad using beginning, middle, and end anatomy. Beginning: hook, lead, surface problem or symptom, deeper real problem, and breaking point matched to [AWARENESS LEVEL]. Middle: product discovery, UMP, UMS, and results in the order that fits the story. Ending: offer, guarantee, urgency, future pacing, and CTA as appropriate. Use the avatar's real language and avoid generic product claims.
- Expected output: Copy outline or full native MSL with labeled components.
- Doctrine guardrails: Do not introduce the product too early for the awareness level. Do not leave UMP and UMS disconnected.

### Hook And Angle Generation

- Use when: You have a validated desire and need hooks or distinct angle candidates.
- Required inputs: Winning or candidate desire, avatar, awareness level, UMP, UMS, research language, current control if any.
- Prompt: Generate hooks and fundamentally distinct angles for [DESIRE] carried by [AVATAR] at [AWARENESS LEVEL]. Each angle must preserve the desire while changing the story, realization, belief shift, UMP/UMS framing, or emotional turning point. Label which variable each angle changes and why it should affect CPA.
- Expected output: Hook options, angle concepts, mechanism notes, and launch hypotheses.
- Doctrine guardrails: Do not drift into a different desire. Do not present minor hook rewrites as new angles.

### Advertorial Generation

- Use when: A profitable angle exists and needs expansion into an advertorial.
- Required inputs: Winning angle, winning desire, avatar, awareness level, UMP, UMS, native MSL copy, master research, proof, offer, product details.
- Prompt: Create a 900-1,400 word advertorial from this winning ad angle. Use an article-like sales letter structure with headline, lead, background story, UMP, UMS, product reveal, proof, risk reversal, urgency, CTAs, and close. Keep the desire, avatar, angle, and mechanism intact. Provide headline, top-image, and lead test ideas after the draft.
- Expected output: Complete advertorial draft, structure labels, CTA notes, and optimization variants.
- Doctrine guardrails: Do not generate from a blank chat without research context. Do not invent proof, claims, reviews, or product facts.

### Troubleshooting Underperforming Desire Tests

- Use when: A desire test has high CPC/CPM, low spend quality, no buying intent, or no clear winner.
- Required inputs: Campaign spend, CPC, CPM, CTR, ATC, purchases, ad copy, native images, landing page, competitor/product context, research docs.
- Prompt: Diagnose this underperforming desire test. First decide whether it matches the early high-CPC/no-signal checkpoint or the viable-clicks/no-winning-desire checkpoint. Compare images, hook, lead, avatar empathy, desire, UMP, UMS, product problem, landing page, offer, and full-funnel metrics. Recommend the next controlled relaunch plan with one primary variable per test.
- Expected output: Checkpoint classification, likely causes, evidence, and relaunch plan.
- Doctrine guardrails: Do not move to angle testing without a winning desire. Do not assume cheap clicks mean buying intent.

### Scaling Diagnosis

- Use when: A campaign has enough purchase data and you need a budget or bid decision.
- Required inputs: Target CPA, break-even CPA, AOV, last three to seven days excluding today, spend, CPA, ROAS, campaign structure, current creatives.
- Prompt: Using target CPA [TARGET] and the last three to seven days of campaign data excluding today, decide whether to increase budget 20%, hold and launch creative tests, reduce budget 20%, or design a bid cap/cost cap test. Explain the decision using CPA, ROAS, spend, conversion volume, creative status, and risk. If recommending bid or cost caps, specify what changes and what stays constant.
- Expected output: Scaling decision, rationale, budget move, creative testing recommendation, and bid/cost cap plan if relevant.
- Doctrine guardrails: Do not scale from one good day. Do not use bid caps or cost caps to compensate for weak creative.

### Inconsistency Diagnosis

- Use when: Performance swings and you need to know whether to act or wait.
- Required inputs: 1, 3, 7, 14, and 21 day data, full-funnel columns, campaign structure, creative launch history, landing-page changes.
- Prompt: Analyze this account's inconsistency across 1, 3, 7, 14, and 21 day windows. Identify whether the current movement is normal variance, regression to the mean, creative fatigue, landing-page friction, tracking issue, budget/bid pressure, offer weakness, or account-structure issue. Recommend the next one-variable action and what data window should trigger the next decision.
- Expected output: Trend classification, likely cause, evidence, next action, and wait/act threshold.
- Doctrine guardrails: Do not treat today's incomplete data as final. Do not change multiple variables at once.

### Legacy Pain Diving Forum Mining

- Use when: You lack sufficient current research assets and need supplemental forum-language mining.
- Required inputs: Competitor demographic or avatar clue, product, priority problem, public forums or search terms.
- Prompt: Find public discussion posts from the likely customer group where people describe the emotional pain, frustration, fear, anxiety, failed attempts, or daily behaviors caused by the problem this product solves. Prioritize raw customer language and pre-purchase problem discussion. Summarize patterns by avatar, desire, awareness, and objections.
- Expected output: Forum/post source list, language themes, avatar clues, desire clues, and copy implications.
- Doctrine guardrails: Legacy-sensitive: use only when not superseded by newer 2.0/current guidance.

### Legacy Pain Diving Copy Chain

- Use when: Older Pain Diving prompt material is being used as supplemental copy structure after current research is unavailable or incomplete.
- Required inputs: Forum language analysis, avatar profile, desire list, UMP/UMS notes, product details, winning examples.
- Prompt: Using this customer language analysis and avatar profile, identify mass desires, create desire-testing copy, generate angle ideas, and outline advertorial structures. Preserve real customer language and connect UMP to UMS.
- Expected output: Desire copy, angle concepts, angle copy, and advertorial outline ideas.
- Doctrine guardrails: Legacy-sensitive: use only when not superseded by newer 2.0/current guidance.

## Application Rules

1. Attach or paste real research before asking for copy.
2. Require the prompt to state avatar, desire, awareness, UMP, UMS, and hypothesis when those variables matter.
3. Treat prompt output as a draft requiring human review for awareness congruency, mechanism logic, unsupported claims, and marketer language.
4. Label Pain Diving-derived prompt patterns exactly as legacy-sensitive and do not promote them to current doctrine.
5. Use troubleshooting prompts to classify the failure before generating new ads.

## Examples

### Awareness Prompt Example

For a cat fountain, the market awareness prompt should determine whether customers already know fountains exist. If solution-aware and product-aware segments dominate, copy can challenge existing fountains instead of educating from scratch about hydration.

### Inconsistency Prompt Example

A campaign with one bad day but profitable seven-day CPA should be diagnosed for variance and regression to the mean before budget cuts. A three-to-seven-day trend with rising CPC and falling purchase rate needs deeper funnel diagnosis.

## Mistakes To Avoid

- Using prompts as a substitute for conceptual judgment.
- Letting an LLM invent desires without market validation.
- Asking for hooks before selecting awareness level.
- Asking for advertorials before a profitable angle exists.
- Using legacy Pain Diving prompts without the required legacy-sensitive label.
- Accepting AI claims, proof, reviews, or medical-sounding mechanisms without validation.

## Source Coverage

- Module Synthesis: `step-03.md` - covered
- Module Synthesis: `step-04.md` - covered

## Synthesis Notes

Prompt patterns consolidate the reusable prompt ideas from both module syntheses and source summaries while preserving the current-versus-legacy boundary. Pain Diving patterns are included only as legacy-sensitive support and are explicitly subordinated to 2.0/current guidance.
