# Agentic

Tooling and build-planning workflows for orchestrating multi-agent systems and offloading execution across model tiers. The focus is on taking a rough idea to a verified build with agents doing the work and humans kept at the review gates.

## Contents

- **`skills/brief-expander`** — turns a short or vague task prompt into a full engineering brief before any work runs.
- **`skills/fleet-build-planner`** — decomposes a research or build idea into a reviewable, fleet-ready task plan.
- **`skills/token-offload`** — a three-layer architect → spec → executor pipeline for cost-efficient agentic builds.
- **`plans/cursor-agent-fleet-buildout`** — reference architecture for standing up an agent fleet in Cursor.

## Operating principles

These run through every tool in the repo:

- **Atomic, independently reviewable steps.** A plan is a sequence of units each small enough to check on its own.
- **Explicit REVIEW gates** on any step whose output is numerically load-bearing.
- **Fresh-context sub-agents** for isolation, so an orchestrator's reasoning does not degrade as a task grows, and for parallelism across independent steps.
- **Independent verification.** One agent checks another's output. No agent grades its own work.
- **A mandatory review-and-verification phase** closes every plan before it is called done.

## How the pieces fit

`brief-expander` sharpens the idea, `fleet-build-planner` turns it into a dispatchable plan, `token-offload` runs that plan cheaply, and the Cursor build-out wires all three into a working fleet.
