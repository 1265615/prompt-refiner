# Prompt Refiner

`Prompt Refiner` is a skill for turning rough user requests into precise, execution-ready prompts.

It is useful when the original request is:

- vague
- mixed-language
- shorthand-heavy
- missing scope
- missing output expectations
- carrying important constraints that are implied rather than explicit

Its job is not to "make wording nicer." Its job is to reduce ambiguity and produce a prompt another agent can execute more reliably.

## When It Should Trigger

This skill should be used when the request includes signals like:

- vague verbs such as `optimize`, `fix`, `improve`, `clean this up`
- mixed Chinese and English shorthand
- many constraints but poor structure
- unclear scope, inputs, or deliverables
- requests such as:
  - `rewrite this into a prompt`
  - `make this clearer`
  - `turn this into something Codex can execute`
  - `keep my intent but make it precise`

This skill should not be used when the user already provided a precise, execution-ready task.

## Conservative Follow-Up Mode

This repository includes a conservative follow-up design:

- ask follow-up questions only when ambiguity materially affects execution
- ask at most 2 rounds
- ask only 1 question per round
- prefer 2-4 concrete options instead of open-ended questioning
- if ambiguity remains after 2 rounds, output:
  - a conservative refined prompt
  - explicit assumptions

This is meant to reduce random guessing without turning every refinement into a long interview.

## What the Skill Produces

The refined prompt usually makes these parts explicit:

- Goal
- Scope
- Constraints
- Inputs
- Expected Output

## Installation

### Option 1: Copy into your local skills directory

Place the whole `prompt-refiner` folder under your local skills root.

Common location for Codex:

```text
~/.codex/skills/prompt-refiner/
```

The folder should contain:

```text
prompt-refiner/
├─ SKILL.md
└─ agents/
   └─ openai.yaml
```

### Option 2: Clone with Git

```bash
git clone https://github.com/1265615/prompt-refiner.git
```

Then move the `prompt-refiner` folder into your local skills directory.

## Usage

### Passive trigger

In many skill-aware environments, you can simply ask naturally:

```text
Turn this rough request into a prompt Codex can execute directly.
```

```text
Keep the original intent, but rewrite this into a clearer execution prompt.
```

```text
Do not solve it yet. First refine the request into something precise.
```

### Explicit trigger

If your environment supports direct skill naming:

```text
Use $prompt-refiner to refine this request.
```

## Invocation Examples

### Example 1: UI request

Input:

```text
Make this page look better, not too flashy, and make sure it works well on mobile.
```

Expected refinement behavior:

- clarify that this is a UI refinement task
- preserve the mobile requirement
- translate vague style wording into concrete design constraints
- keep assumptions minimal

### Example 2: Technical bugfix request

Input:

```text
fix payment flow, react, keep existing api, don't break prod
```

Expected refinement behavior:

- preserve React as a hard constraint
- preserve existing API compatibility
- preserve production safety
- clarify entry points, failure behavior, and verification expectations

### Example 3: Mixed-language prompt cleanup

Input:

```text
Help me make this prompt more clear, but do not change what I actually mean.
```

Expected refinement behavior:

- preserve original intent
- improve clarity
- convert the request into a structured execution prompt

## Principle

The principle is simple:

1. extract the real goal
2. surface the real constraints
3. replace vague wording with operational wording
4. structure the request so another agent can execute it safely

That is why the value of this skill is not "prettier writing." The value is lower execution ambiguity.
