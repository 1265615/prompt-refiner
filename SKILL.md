---
name: prompt-refiner
description: Use when a user wants a rough, ambiguous, mixed-language, shorthand, or under-specified request rewritten into a precise execution-ready prompt while preserving the original goal, explicit constraints, and important domain terms.
---

# Prompt Refiner

Use this skill to convert rough requests into execution-ready prompts. Preserve the user's goal, reduce ambiguity, and surface the constraints that matter for correct implementation.

## Enhancement Workflow

1. Extract the core task, desired outcome, and explicit constraints.
2. Identify missing context that materially affects execution.
3. Replace vague wording with operational language.
4. Organize the prompt into scope, constraints, inputs, and expected output.
5. Keep the rewritten prompt faithful to the original intent.

## Typical Improvements

- Convert "optimize this page" into explicit UI, performance, and scope goals.
- Turn "fix the payment flow" into precise entry points, expected behavior, and validation needs.
- Normalize mixed Chinese and English shorthand into a cleaner task brief.
- Preserve non-negotiable constraints such as framework, path, version, or rollout risk.

## Rules

- Do not invent requirements unless they are necessary to execute safely.
- When making a reasonable assumption, keep it minimal and state it clearly.
- Optimize for actionability, not verbosity.
- Preserve user tone and domain vocabulary when they carry important meaning.

## Output Instruction

Refine the user's request into a precise execution prompt while preserving the original goal, constraints, and important domain terms.
