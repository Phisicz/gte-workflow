# gte-workflow

Private skill set for applying the GTE ecommerce advertising workflow with AI agents.

Use it for ecommerce research, avatar/desire work, Meta ad copy, static ads, advertorials, creative testing, scaling, and troubleshooting.

The skills are designed to slow down when inputs are missing. They should not invent research, proof, customer quotes, claims, or launch-ready copy from a blank prompt.

## Install

```bash
npx skills add https://github.com/Phisicz/gte-workflow.git
```

The installer will ask which agent and which skills to install. In most cases, install all `gte-*` skills.

To see what is available first:

```bash
npx skills add https://github.com/Phisicz/gte-workflow.git --list
```

To update later:

```bash
npx skills update
```

After installing or updating, restart your AI agent or open a fresh thread.

## What's Included

| Skill | Use for |
| --- | --- |
| `gte-strategy-chief` | Product problem, market awareness, competitor gaps, avatar, desire, UMP, UMS, and pre-copy foundations. |
| `gte-copy-chief` | Hooks, static ads, native MSLs, angles, advertorials, copy critique, and claim-safe rewrites. |
| `gte-media-buyer` | Desire tests, angle tests, creative tracker, scaling, inconsistency, targets, columns, and restriction triage. |

## Repository Layout

The published package is intentionally small:

```text
skills/
  gte-strategy-chief/
  gte-copy-chief/
  gte-media-buyer/
```

The private local source workspace may also contain raw transcripts, extracted source docs, reviewed lesson summaries, validation notes, and archives. Those source materials are used to build and refine the skills, but they are not required at runtime and should not be published as part of the install package.

## Source Policy

The v2 skills are distilled from both source layers and packaged into each skill's `references/source-pack.md`:

- clean transcripts for nuance, examples, oral reasoning, warnings, and practical interpretation;
- extracted resources for exact prompts, SOPs, frameworks, definitions, and checklists.

Runtime skills package the operating judgment from both layers. They should not depend on `workspace/` paths after installation.

## How To Use

Ask normal ecommerce questions. You do not need to mention GTE terms.

Good prompts include the product, country, offer, proof, landing page, customer research, ad examples, or campaign metrics when you have them.

If you do not have those inputs yet, say so. The skills should help you find the next useful step instead of pretending the strategy is complete.

## Example Prompts

```text
I want to launch a digestion gummies brand. What should I research before writing ads?
```

```text
I sell a cat water fountain in Canada. Find the strongest marketing angles.
```

```text
My avatar is women 25-45 who care about skincare. Is that enough to write ads?
```

```text
Create 5 static ad concepts for a baby humidifier. Include primary text, headline, image direction, CTA, and claim notes.
```

```text
I have 5 validated desires, the same images, target CPA $30, and break-even CPA $42. Build the desire test plan.
```

```text
I have high CTR, cheap CPC, lots of add-to-carts, but almost no purchases. Diagnose the likely bottleneck.
```

```text
Target CPA is $30, break-even CPA is $42, and the last 7 days are $22.50 CPA on 40 purchases. Should I scale?
```

## What Good Behavior Looks Like

The skills should:

- ask for missing inputs before launch-ready copy
- separate evidence from assumptions
- avoid unsupported supplement, beauty, medical, weight-loss, or financial claims
- reject demographic-only avatars
- avoid treating cheap clicks or CTR as buying intent
- preserve current doctrine over legacy or superseded material
- diagnose tests with funnel metrics, not isolated surface metrics
- use clean transcripts for nuance/examples and extracted resources for prompts, SOPs, frameworks, and checklists

If the agent writes finished ads from almost no context, invents proof, or gives risky account-restriction advice, treat that as a failure to refine.

## Validate

```bash
find skills -maxdepth 2 -name SKILL.md -print
```
