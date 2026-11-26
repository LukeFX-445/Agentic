# brief-expander

## Purpose

Expand a short, vague, or typo-ridden task prompt into a complete engineering brief **before** any build work begins, so execution runs against a clear specification rather than a guess. The cost of a one-minute expansion is far lower than the cost of an agent building the wrong thing for an hour.

## When to use

- A task prompt is a sentence or two and under-specified.
- Work is about to be handed to an agent or a fleet that cannot ask clarifying questions mid-run.
- The build is non-trivial enough that an unstated assumption would be expensive to unwind.

## What it produces

A single structured brief containing:

1. **Restated objective** — the task in precise terms, with implicit goals made explicit.
2. **System topology** — the components involved and how they connect.
3. **Tools and dependencies** — what the build needs, flagged if missing.
4. **Build plan** — atomic, independently reviewable steps in execution order.
5. **Caching and efficiency notes** — where repeated work can be avoided.
6. **Verification plan** — how each step and the whole will be checked.
7. **Kickoff command** — a single CLI command to start the build.

## Method

1. Parse the literal request and correct obvious typos without changing intent.
2. Infer the missing context a competent engineer would assume, and mark each inference as an assumption rather than a fact.
3. Structure the work into atomic steps, ordering by dependency.
4. Surface ambiguities explicitly rather than resolving them silently.
5. Emit the brief in a fixed format so downstream agents consume it predictably.

## Design note

The expansion never writes implementation code. Its only job is to make the task unambiguous, so the boundary between planning and building stays clean.
