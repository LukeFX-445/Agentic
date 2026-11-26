# token-offload

## Purpose

Turn a rough project idea into one precise orchestration prompt that produces a `build-plan.md` and an `end-state.md` specification, **never implementation code directly**, so that cheaper executor models can carry out the build against the spec. Expensive reasoning is spent on architecture; execution is offloaded to lower-cost tiers.

## Why

In a long build, the costly part is reasoning, not typing. If a high-capability model writes a precise enough spec, far cheaper models can implement it faithfully. The pipeline keeps the expensive layer small and the cheap layer busy.

## Architecture: three layers

1. **Architect layer** (high-capability model) — turns the idea into `build-plan.md` (atomic steps) and `end-state.md` (what "done" looks like, concretely).
2. **Orchestration prompt** — a single precise prompt that hands the spec down.
3. **Executor layer** (cost-efficient, open-weight coder models) — implements the spec step by step.

## Executor tiering

Steps are assigned to a tier by complexity:

- **Large tier** — complex, multi-file or cross-cutting steps.
- **Mid tier** — routine implementation against a clear spec.
- **Lightweight tier** — mechanical edits and boilerplate.

Matching step to tier keeps cost down without putting a hard step on a model that will fumble it.

## Rules

- The architect layer emits **specs, not code**, keeping the planning / building boundary clean.
- Every step is **atomic and independently reviewable**.
- **REVIEW flags** mark numerically sensitive steps for human or senior-agent checking.
- A **mandatory review-and-verification phase** runs before anything is called finished.
