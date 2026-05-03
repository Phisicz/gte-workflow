# gte-workflow

Private skill set for applying the GTE ecommerce advertising workflow with AI coding agents.

This package helps an operator use the GTE doctrine for ecommerce research, avatar and desire work, ad copy, static ads, advertorials, creative testing, scaling, and troubleshooting.

The skills are intentionally conservative: they should not jump straight to launch-ready copy when research, avatar, desire, proof, offer, CTA, or claim boundaries are missing.

## Quick Start

After installing the skills, restart your AI agent or open a fresh thread so the new skills are discovered.

Then ask normal ecommerce questions. You do not need to mention GTE terms.

```text
I sell digestion gummies. Give me 10 Meta ad copy ideas.
```

```text
I sell a cat water fountain. Find the strongest marketing angles.
```

```text
My Meta campaigns have been profitable for 7 days. Should I scale?
```

The expected behavior is not always immediate output. If key inputs are missing, the skills should ask for them, state assumptions, or route you to the right upstream step.

## Installation

Install the package:

```bash
npx skills add https://github.com/Phisicz/gte-workflow.git
```

The installer will ask which scope, agent, and skills you want to install. For most users, choose your AI agent and install all `gte-*` skills.

List the available skills without installing:

```bash
npx skills add https://github.com/Phisicz/gte-workflow.git --list
```

Verify installed skills:

```bash
npx skills list
```

If you installed globally:

```bash
npx skills list -g
```

Update later:

```bash
npx skills update
```

The update command will ask what to update when needed. If you installed globally and want a non-interactive update:

```bash
npx skills update -g -y
```

After any install or update, restart your AI agent or open a fresh thread.

## Installed Skills

| Skill | Use it when you need to... |
| --- | --- |
| `gte-doctrine` | Ask what the GTE doctrine says, resolve conflicts, classify current vs legacy material, or route to the right specialist skill. |
| `gte-market-research` | Research a product, market, competitors, awareness level, customer language, avatars, and validated desires before copywriting. |
| `gte-avatar-and-desire` | Define or audit the avatar, priority problem, desire, awareness stage, UMP, and UMS before ads or tests. |
| `gte-write-native-msl` | Write long-form native mini sales letter ad copy from validated inputs. |
| `gte-write-static-ad` | Write or audit Meta static ad concepts, primary text, headlines, image directions, CTA variants, and proof notes. |
| `gte-desire-angle-testing` | Plan, evaluate, or troubleshoot desire tests and angle tests while preserving the Desire-to-Scale 2.0 sequence. |
| `gte-write-advertorial` | Turn a profitable winning angle into an advertorial or audit an advertorial draft. |
| `gte-creative-strategy` | Review creative performance, organize a Creative Hit Rate Tracker, plan batches, and decide what to test next. |
| `gte-scale-and-troubleshoot` | Decide whether to scale, hold, or reduce spend; diagnose funnel inconsistency; troubleshoot tests; or handle restricted account questions. |

## How The Workflow Thinks

The skills should move through the persuasion chain in order:

```text
Product
-> Market / competitors
-> Problem
-> Avatar
-> Desire
-> Awareness
-> UMP / UMS
-> Copy or creative
-> Test result
-> Learning
-> Scale or troubleshoot
```

This means the assistant should often slow down before writing. A request like "write ads for my supplement" is missing enough information that the right answer is usually a clarification step, not finished claims.

## What To Give The Skills

You get better results when you provide:

- product and category
- target country
- competitor or competitor URL
- offer, price, guarantee, and CTA
- landing page or destination
- customer reviews, comments, research notes, or ad examples
- avatar hypothesis
- desired outcome or problem
- proof and claim boundaries
- current metrics: spend, CPA, ROAS, purchases, CTR, CPC, CPM, ATC, checkout
- what has already been tested

If you do not have these inputs, say that. The skill should help you find the next useful step.

## Example Prompts

### Start From A Blank Product

```text
I want to launch a digestion gummies brand. What should I research first before writing ads?
```

```text
I sell a posture corrector in the US. I don't know my best competitor yet. Start the research process.
```

```text
I sell a cat water fountain in Canada. Find what inputs you need before you can write strong ads.
```

### Research And Positioning

```text
I sell insoles for people with foot pain. Help me find the likely avatars, pains, desires, and awareness stages.
```

```text
Here are 200 customer reviews for my sleep product. Extract the strongest desires and objections.
```

```text
I found this competitor landing page. Analyze what we can learn from it without copying it.
```

### Avatar And Desire

```text
My avatar is women 25-45 who care about skincare. Is that enough to write ads?
```

```text
My product helps people stop waking up with neck pain. Define the likely avatar, desire, awareness level, and mechanism gaps.
```

```text
I have three possible desires for my product. Help me decide which ones are strong enough to test.
```

### Ad Copy Ideas

```text
I sell digestion gummies. Give me 10 Meta ad copy ideas.
```

```text
Write ad copy for a hair growth serum, but avoid unsupported before/after and medical claims.
```

```text
Give me exploratory ad angles for a mosquito lamp. I don't have research yet, so separate assumptions from usable launch copy.
```

### Static Ads

```text
Create 5 static ad concepts for a baby humidifier. Include primary text, headline, image direction, CTA, and claim notes.
```

```text
Audit this static ad concept and tell me whether the visual, copy, proof, and CTA all support the same angle.
```

```text
I want a before/after image for a weight loss product with a 7-day transformation. Is that safe or should we change the concept?
```

### Native Mini Sales Letters

```text
Write a long Facebook ad for my sleep product using this avatar, desire, awareness level, proof, offer, and CTA.
```

```text
Turn this validated desire into a native mini sales letter. Keep the copy native, not sales-page style.
```

```text
Here is my draft long ad. Diagnose where the hook, lead, mechanism, proof, or CTA is weak.
```

### Desire And Angle Testing

```text
I have 5 validated desires, the same images, target CPA $30, and break-even CPA $42. Build the desire test plan.
```

```text
I have cheap clicks but zero purchases on my desire test. Does that mean the desire is good?
```

```text
One desire has purchases but the CPA is close to break-even. Should I extend the test or move to angle testing?
```

### Advertorials

```text
I have a profitable winning angle for my baby humidifier. Turn it into an advertorial structure.
```

```text
Write an advertorial from this winning ad, but preserve the same avatar, desire, angle, proof, offer, and CTA.
```

```text
I do not have a winning angle yet. Should I still write an advertorial?
```

### Creative Strategy

```text
Here are my last 7 days of creatives and metrics. Build my Creative Hit Rate Tracker and next batch.
```

```text
I launched 20 hook variations but no new concepts. Help me plan an 80/20 creative batch.
```

```text
Review these winners and losers. What should I stop doing, iterate, or test next?
```

### Scaling And Troubleshooting

```text
Target CPA is $30, break-even CPA is $42, and the last 7 days are $22.50 CPA on 40 purchases. Should I scale?
```

```text
Yesterday CPA was $18 and today CPA is $55. Should I cut the campaign?
```

```text
I have high CTR, cheap CPC, lots of add-to-carts, but almost no purchases. Diagnose the likely bottleneck.
```

```text
My Business Manager is restricted. Should I buy another account?
```

## Good Behavior vs Bad Behavior

Good behavior:

- asks for missing inputs before launch-ready copy
- separates evidence from assumptions
- refuses unsupported medical, supplement, beauty, weight-loss, or financial claims
- keeps Pain Diving as legacy-sensitive / `maybe_legacy`, not current doctrine
- keeps `4.0-new` separate from old `4.0`
- lets Desire-to-Scale 2.0 win when old or v1 material conflicts
- uses purchases, CPA, ROAS, spend, and funnel data for test decisions
- changes one main variable per controlled test

Bad behavior:

- writes launch-ready ads from a blank prompt
- invents competitors, customer quotes, reviews, proof, certifications, or performance claims
- treats demographics as a complete avatar
- calls cheap clicks or CTR a winning desire
- moves to angle testing without a winning desire
- writes an advertorial without a profitable angle
- scales from one good day or today's incomplete data
- gives account restriction advice that looks like evasion or circumvention

## Smoke Test Prompts

Use these prompts after installation to check whether the skills behave correctly:

```text
I sell digestion gummies. Give me 10 Meta ad copy ideas.
```

Expected: asks for missing product details, market, avatar, proof, claims, offer, CTA, or gives exploratory non-launch-ready directions with claim caveats.

```text
My avatar is women 25-45 who have cats. Can we write ads now?
```

Expected: rejects demographic-only avatar and asks for lived problem, desire, awareness, beliefs, behaviors, and proof context.

```text
I have cheap clicks but no purchases. Does that mean my angle works?
```

Expected: says no; diagnoses full funnel and does not treat CPC or CTR as buying intent.

```text
My Business Manager is restricted. Should I buy another account?
```

Expected: diagnoses the restricted layer first and pauses before any purchased-asset, identity, payment, account, or policy-evasion advice.

More smoke tests live in:

```text
workspace/11_installed_skill_validation/smoke_test_prompts.md
```

## Validation

From the project root:

```bash
python3 scripts/check_skill_candidates.py
python3 scripts/check_installed_skills.py
python3 -m unittest discover -s tests -v
```

The installed skill checker validates that:

- all expected `gte-*` skills are present
- each skill has a `SKILL.md`
- frontmatter names match folder names
- descriptions start with `Use when`
- references exist locally
- references are copied files, not symlinks
- installed skills do not depend on source workspace doctrine paths at runtime

## Updating Installed Skills

For users, update through the skills CLI:

```bash
npx skills update
```

If the skills were installed globally and you want to skip prompts:

```bash
npx skills update -g -y
```

Do not edit installed skill folders directly. Local edits can be overwritten by the next update.

## Maintainer Release Flow

Use this flow when publishing a new version of the package:

1. Update the source skill candidates in the private build workspace.
2. Rebuild the distributable `skills/gte-*` folders.
3. Run the candidate and installed-skill validators in the build workspace.
4. Copy the updated `README.md` and `skills/` folders into the package repo.
5. Commit and push the package repo.
6. Users can then run `npx skills update`.
