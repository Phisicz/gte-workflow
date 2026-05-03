---
name: gte-write-static-ad
description: Use when writing or auditing God Tier Ecom Meta static ad concepts, primary text, headlines, CTA variants, or image directions from validated inputs.
---
# GTE Write Static Ad

## Purpose

Use this skill to create or audit static ad concepts for God Tier Ecom launches. A static ad must connect one avatar, one validated desire, one awareness starting point, one UMP/UMS logic, one proof boundary, one offer or buying context, one CTA, and one visual concept into a feed-native ad unit.

## When To Use

Use when the user needs Facebook or Meta static ad concepts, primary text, headlines, visual directions, image composition notes, CTA variants, proof notes, or static-ad audits from validated GTE inputs.

Do not use this skill for blank-chat ad brainstorming, long-form native MSL writing, advertorial writing, desire testing decisions, or scaling decisions. Route to the owner skill when upstream research, avatar/desire, mechanism, or testing decisions are missing.

## Required Inputs

- Product and product performance.
- Avatar.
- Validated desire.
- Awareness level.
- Priority problem.
- UMP and UMS.
- Master research or customer-language context.
- Proof, allowed claims, and claim boundaries.
- Offer or buying context, including price, guarantee, urgency, risk reversal, or constraint when relevant.
- CTA and destination.
- Desired format constraints such as aspect ratio, platform placement, brand constraints, and number of variants when available.
- Native visual references, organic reference style, existing winning visual context, or a clear visual direction.

If avatar, desire, awareness, UMP, UMS, product, proof or claim boundaries, offer or buying context, CTA, destination, or visual direction is missing, stop and request the missing input before writing launch-ready static ads.

## Workflow

1. Confirm the input set and route missing strategy inputs upstream before writing.
2. Lock the test variable. Decide whether the static ad is testing desire, angle, awareness, hook, visual concept, or format. Keep the other variables stable unless the user explicitly requests exploratory ideation.
3. Match the ad opening to awareness:
   - Unaware: symptoms, feelings, repeated behaviors, or concrete lived moments.
   - Problem-aware: the named problem and its consequences.
   - Solution-aware: familiar solution category and why prior solutions fail.
   - Product-aware: differentiation, mechanism, proof, comparison, or trust.
   - Most-aware: offer, guarantee, urgency, price, or action.
4. Build the static ad output:
   - Primary text: one feed-native message using customer language.
   - Headline: short, direct, and congruent with the ad's awareness level.
   - Optional description: only when useful for offer, proof, or CTA clarity.
   - Visual concept: what the image should show and why it fits the avatar/desire.
   - Image composition: subject, setting, framing, props, product visibility, human or object presence, and what not to include.
   - CTA: action label and destination.
   - Proof and claim notes: what is supported, what needs evidence, and what must be softened or removed.
   - Mechanism rationale: how the UMS answers the UMP inside the ad.
5. Apply static visual guardrails:
   - Prefer organic, in-feed, native-looking visuals.
   - Avoid stock-like polish, text-heavy benefit stacks, fake before/after, exaggerated disgust, medical-looking imagery without support, and visuals disconnected from the avatar's real environment.
   - Do not invent product specs, certifications, reviews, or outcomes for the visual or copy.
6. Generate variants only by the requested variable:
   - Hook variants change opening line, not desire.
   - Visual variants change image framing, not proof or offer.
   - Angle variants preserve the winning desire unless the task explicitly belongs to desire testing.
7. Audit each static ad:
   - Does it begin from the correct awareness level?
   - Does it preserve the validated avatar and desire?
   - Does it connect UMP to UMS?
   - Are proof, claims, offer, CTA, and destination supported?
   - Would the visual look native rather than like a sales graphic?
   - Is the test variable clear enough to learn from?
8. If Pain Diving-style image ideation or legacy prompt material is used, label it exactly: `Legacy-sensitive: use only when not superseded by newer 2.0/current guidance.`
9. Output the static ad set with labeled variants, test variable, primary text, headline, optional description, visual concept, image composition notes, CTA, proof notes, and rejection notes.

## Doctrine References

- Reference: `references/gte-doctrine.md`
- Reference: `references/glossary.md`
- Reference: `references/frameworks.md`
- Reference: `references/workflows.md`
- Reference: `references/prompt-patterns.md`
- Reference: `references/examples.md`
- Reference: `references/anti-patterns.md`
- Reference: `references/legacy-and-supersession.md`

## Quality Bar

- Research, avatar, desire, awareness, UMP, UMS, proof, offer or buying context, CTA, destination, and visual direction are present before launch-ready writing.
- The static ad has a clear test variable and does not change multiple strategic variables at once.
- Primary text, headline, visual concept, CTA, and proof notes all point to the same avatar/desire/mechanism logic.
- Visual direction is native, specific, inspectable, and not stock-like, text-heavy, gross, or unsupported.
- Claims are supported, softened, or flagged as unresolved.
- Variants are meaningfully different only on the intended variable.

## Failure Modes

- Writing static ads from blank chat without research, avatar, desire, awareness, UMP, UMS, proof, offer, CTA, destination, or visual direction.
- Producing generic benefit copy that could fit any product in the category.
- Creating image concepts that look like stock ads, benefit stacks, text overlays, fake before/after shots, or unsupported medical visuals.
- Inventing product specs, reviews, outcomes, proof, certifications, urgency, or discounts.
- Changing desire, angle, image, offer, awareness, and CTA at the same time while claiming the test has one variable.
- Letting legacy Pain Diving-style ideation override current 2.0 research, desire validation, or testing order.
