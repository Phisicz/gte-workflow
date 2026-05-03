---
name: gte-doctrine
description: Use when asking what God Tier Ecom doctrine says, which reference governs a concept, or whether material is current, legacy, v1, superseded, or maybe_legacy.
---
# GTE Doctrine

## Purpose

Use this skill for general God Tier Ecom doctrine lookup, cross-file routing, conflict handling, and concise doctrine summaries. The goal is to answer from the local doctrine references, identify the correct doctrine owner, and avoid inventing rules that are not present in the copied references.

## When To Use

Use when the user asks what the doctrine says, where a concept belongs, how two doctrine files relate, whether guidance is current or legacy, or which reference should govern a workflow, prompt, definition, example, or conflict.

Do not use this skill to create new strategy, write ads, produce research, or override an owner file with a broader summary. Route those tasks to the relevant specialized workflow after explaining which doctrine reference governs.

## Required Inputs

- User question, requested concept, or disputed workflow.
- Any source, lesson name, prompt, or doctrine term the user wants classified.
- The intended output type: route, summary, conflict decision, boundary warning, or next-reference recommendation.

If the request is ambiguous, ask what decision the user needs to make and which doctrine term or workflow is in question.

## Workflow

1. Classify the request as navigation, definition, global doctrine, current-versus-legacy boundary, or conflict resolution.
2. Load only the local references needed for the classification:
   - Start with `doctrine_index.md` for ownership and routing.
   - Use `gte-doctrine.md` for global operating principles.
   - Use `glossary.md` for canonical definitions.
   - Use `legacy-and-supersession.md` for current, older, v1, and maybe_legacy boundaries.
3. Route to the narrowest owner that governs the request. Use global doctrine for shared principles, glossary for definitions, and legacy/supersession for source-status boundaries.
4. Summarize doctrine in the user's requested format without adding new rules, new stages, or unsupported interpretations. If the user asks for specialized workflow or prompt detail not present in the copied references, route to the owner skill instead of reconstructing the missing detail. If making an inference from multiple references, label it as an inference.
5. Preserve legacy boundaries explicitly when relevant:
   - Pain Diving is legacy-sensitive/maybe_legacy support and must not become current doctrine.
   - `4.0-new` remains a separate current creative strategy layer.
   - Desire-to-Scale System 2.0 wins over older or v1 material when there is conflict.
6. If two references appear to overlap, prefer the narrower owner for operational detail and `gte-doctrine.md` for global principles.
7. If the copied references do not answer the question, say that the local doctrine does not specify it and avoid filling the gap with invented doctrine.

## Doctrine References

- Reference: `references/doctrine_index.md`
- Reference: `references/gte-doctrine.md`
- Reference: `references/glossary.md`
- Reference: `references/legacy-and-supersession.md`

## Quality Bar

- Correctly identifies the doctrine owner before summarizing.
- Uses only local copied references as doctrine authority.
- Keeps specialized summaries limited to the copied references and routes deeper workflow, prompt, example, or anti-pattern questions to the owner skill.
- Keeps examples subordinate to canonical doctrine.
- Names current-versus-legacy boundaries whenever they affect the answer.
- Distinguishes direct doctrine from inference.
- Does not convert useful legacy material into current doctrine.

## Failure Modes

- Inventing doctrine because a user asks for a stronger answer than the references support.
- Treating Pain Diving as current doctrine or omitting its legacy-sensitive/maybe_legacy status.
- Merging older `4.0` preliminary research, `4.0-new` creative strategy, v1 Desire-to-Scale, and Desire-to-Scale 2.0 into one blended process.
- Letting broad global principles override a narrower owner file.
- Treating examples as rules when canonical doctrine says otherwise.
- Giving copywriting or research output when the task only needs doctrine routing.
