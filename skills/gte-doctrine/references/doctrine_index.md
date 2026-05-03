# Doctrine Index

## Metadata

- Status: complete
- Inputs: Phase 3 module syntheses

## Purpose

This file is the navigation and ownership map for Phase 4 skill generation. It explains which doctrine files are canonical, which files support execution, and how future skills should load or copy references without treating `local copied doctrine references/` as an installed skill folder.

## Doctrine

### Doctrine Ownership

`gte-doctrine.md` owns the global operating principles for God Tier Ecom: the commercial purpose of ads, the research-to-copy sequence, the connection between avatar, desire, awareness, mechanism, angle, advertorial, and the feedback loops that turn tests into doctrine.

`glossary.md` will own canonical definitions for terms such as problem, avatar, mass desire, awareness, UMP, UMS, angle, lead, hypothesis, native mini sales letter, advertorial, CPA, ROAS, and feedback loop.

`frameworks.md` will own relationship maps: product to problem to avatar to desire to awareness, UMP to UMS, desire to angle to advertorial, and research to launch to scaling.

`workflows.md` will own reusable step-by-step procedures for research, desire validation, launch, troubleshooting, advertorial testing, scaling, creative review, and restriction response.

`prompt-patterns.md` will own reusable prompt structures for research, avatar extraction, desire validation, copywriting, angle generation, advertorial creation, troubleshooting, and account review.

`examples.md` will own representative examples from the source syntheses, including cat fountains, posture correctors, cervical pillows, creatine gummies, hair regrowth copy anatomy, and Step 4 launch examples.

`anti-patterns.md` will own diagnostic warnings and mistakes, including generic copy, weak research, demographic-only avatars, unsupported mechanisms, unlogged tests, premature scaling, and changing too many variables at once.

`legacy-and-supersession.md` will own current-versus-older boundaries. It should preserve the distinction that `4.0-new` is the separate current creative strategy layer and Pain Diving is legacy-sensitive support, not the primary current doctrine.

### Phase 4 Loading Order

Phase 4 skill generation should load `doctrine_index.md` first to understand ownership, then `gte-doctrine.md` for the global doctrine, then the specialized doctrine files required by the specific skill being generated.

For most skills, the minimum loading set is:

1. `doctrine_index.md`
2. `gte-doctrine.md`
3. The specialized doctrine file that owns the skill's domain

Skill generation should avoid pulling every doctrine file by default. Load only the canonical global files and the specialized files needed for the skill's job.

### Canonical Versus Supporting Files

Canonical doctrine files are `gte-doctrine.md`, `glossary.md`, `frameworks.md`, `workflows.md`, `prompt-patterns.md`, `anti-patterns.md`, and `legacy-and-supersession.md`. These files define the rules future skills should preserve.

`doctrine_index.md` is canonical for navigation and ownership, not for domain-specific doctrine. `examples.md` is supporting: it provides reusable cases and illustrations, but it should not override canonical rules.

The source module syntheses in `Phase 3 module syntheses/` remain supporting evidence. They should be consulted when a doctrine decision needs traceability, but Phase 4 skills should treat `local copied doctrine references/` as the immediate doctrine layer.

### Build-Only Boundary

`local copied doctrine references/` is a build-only workspace. It is not an installed skill directory. Future installed skills must copy the doctrine references they need into each skill folder instead of linking to, importing from, or assuming runtime access to `local copied doctrine references/`.

## Application Rules

1. Start Phase 4 skill generation with `doctrine_index.md`, then `gte-doctrine.md`, then the relevant specialized doctrine.
2. Treat `gte-doctrine.md` as the global doctrine and specialized files as owners of operational detail.
3. Keep examples subordinate to doctrine; examples illustrate rules but do not replace them.
4. Keep legacy boundaries in `legacy-and-supersession.md`; mention them elsewhere only when needed to avoid mixing old and current guidance.
5. Copy required doctrine references into each generated skill folder. Do not depend on `local copied doctrine references/` at skill runtime.
6. When two files appear to overlap, prefer the narrower owner for operational detail and `gte-doctrine.md` for global principles.

## Examples

### Skill Loading Example

A skill for advertorial writing should load `doctrine_index.md`, `gte-doctrine.md`, `workflows.md`, `prompt-patterns.md`, `examples.md`, and `legacy-and-supersession.md` only if legacy boundaries affect the prompt or workflow.

### Ownership Example

If a future skill needs to define UMP and UMS, it should use `glossary.md` for definitions, `frameworks.md` for how they connect, and `gte-doctrine.md` for why mechanisms matter to profitable purchases.

### Build Boundary Example

If a generated skill needs the global sequence, copy that sequence into the skill's own reference material. Do not point the skill at `local copied doctrine references/gte-doctrine.md` as a runtime dependency.

## Mistakes To Avoid

- Loading all doctrine files for every skill when a narrower set is enough.
- Treating `examples.md` as a rule source when a canonical doctrine file gives the rule.
- Putting detailed legacy doctrine in global or workflow files instead of `legacy-and-supersession.md`.
- Treating `local copied doctrine references/` as an installed skill package.
- Generating skills that depend on workspace-relative doctrine paths.
- Mixing `4.0-new` creative strategy with older `4.0` preliminary research or Pain Diving without preserving the current-versus-legacy boundary.

## Source Coverage

- Module Synthesis: `step-03.md` - covered
- Module Synthesis: `step-04.md` - covered

## Synthesis Notes

This index assigns ownership so Phase 4 can generate focused skills without duplicating or scattering doctrine. The main decision is that `gte-doctrine.md` owns global principles, specialized files own reusable detail, `examples.md` supports rather than governs, and `legacy-and-supersession.md` is the single home for detailed current-versus-older guidance.

