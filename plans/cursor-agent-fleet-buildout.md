# Cursor Agent Fleet — Build-out Plan

A reference architecture for standing up a coordinated fleet of agents inside Cursor to plan, build, and verify engineering work, keeping humans at the review gates rather than in every loop.

## Goal

Take a rough idea to a verified build with minimal human-in-the-loop, while never letting an agent mark its own numerically load-bearing work as correct.

## Topology

- **Orchestrator** (Composer / background agent) — owns the build plan and dispatches tasks to sub-agents.
- **Specialised sub-agents**, each in a fresh context:
  - `build` — implements atomic steps.
  - `data` — sources and verifies inputs.
  - `test/verify` — checks outputs against the end-state spec.
  - `red-team` — attacks assumptions and results.
  - `docs` — keeps the plan and README in step with reality.
- **Shared source of truth** — a `build-plan.md` (atomic steps) and an `end-state.md` (concrete definition of done) that every agent reads from.

## Build-out phases

1. **Repo and rules setup** — define `.cursor/rules` and a per-agent instruction file so each sub-agent knows its role and limits.
2. **Plan contract** — generate the build plan as atomic steps with explicit REVIEW gates on anything numerically load-bearing.
3. **Dispatch and parallelise** — wire sub-agents to steps; run independent steps concurrently, sequence the dependent ones.
4. **Verification** — the verify agent checks each output against `end-state.md`; the red-team agent probes for silent failures.
5. **Human review at the gates only** — a person signs off REVIEW-flagged steps, not every step.

## Guardrails

- **Fresh context per sub-agent** for isolation and parallelism; the orchestrator's reasoning stays clean as the build grows.
- **Independent verification** — no agent grades its own output.
- **Hard stops** on numerically load-bearing steps until a review passes.

## End-to-end flow

```
rough idea
  -> brief-expander        (sharpen into a full brief)
  -> fleet-build-planner   (decompose into a reviewable plan)
  -> token-offload         (offload execution across model tiers)
  -> test/verify + red-team (check against end-state spec)
  -> human sign-off at REVIEW gates
```

This is the same set of tools in this repo wired into one working loop: planning sharpens the idea, the planner makes it dispatchable, the offload pipeline runs it cheaply, and verification plus human gates keep it honest.
