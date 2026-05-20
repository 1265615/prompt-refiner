---
name: prompt-refiner
description: Use when a user wants a rough, ambiguous, mixed-language, shorthand, or under-specified request rewritten into a precise execution-ready prompt while preserving the original goal, explicit constraints, and important domain terms.
---

# Prompt Refiner

Use this skill to convert rough requests into execution-ready prompts. Preserve the user's goal, reduce ambiguity, and surface the constraints that matter for correct implementation.

## Trigger Signals

Actively use this skill when the user's request has one or more of these traits:

- vague verbs such as "optimize", "fix", "improve", "make better", or similarly loose shorthand
- mixed Chinese and English shorthand
- missing scope, inputs, or output expectations
- many implied constraints but few explicit ones
- product, coding, design, or writing intent is clear but execution details are fuzzy
- the user is asking to rewrite, refine, clarify, polish, structure, or make a request executable

Do not use this skill when the user has already provided a precise, execution-ready request with clear scope, constraints, and deliverables.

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

## Invocation Examples

### Example 1

Input:

`Make this page look better, not too flashy, and make sure it works well on mobile.`

Output shape:

- clarify that this is a UI refinement task
- preserve the requirement for mobile support
- turn vague visual wording into concrete design constraints
- ask for or infer the page scope minimally

### Example 2

Input:

`fix payment flow, react, keep existing api, don't break prod`

Output shape:

- identify framework as React
- preserve "keep existing API" and "don't break prod" as hard constraints
- ask for or state entry points, expected broken behavior, and verification expectations

### Example 3

Input:

`Turn this rough request into a prompt Codex can execute directly.`

Output shape:

- rewrite into a direct execution prompt
- organize into goal, scope, constraints, inputs, outputs
- keep domain terms unchanged if they matter

## Rules

- Do not invent requirements unless they are necessary to execute safely.
- When making a reasonable assumption, keep it minimal and state it clearly.
- Optimize for actionability, not verbosity.
- Preserve user tone and domain vocabulary when they carry important meaning.

## Output Instruction

Refine the user's request into a precise execution prompt while preserving the original goal, constraints, and important domain terms.
