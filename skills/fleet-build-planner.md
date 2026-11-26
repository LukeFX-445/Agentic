# fleet-build-planner

## Purpose

Turn a rough research or engineering idea into a fleet-ready build plan that a multi-agent system can execute, with every numerically load-bearing step gated for review. The plan is the contract between the person scoping the work and the fleet running it.

## When to use

Scoping systematic research or build work that a fleet of agents will carry out, for example:

- A backtest or a walk-forward / out-of-sample validation study.
- A sizing or risk study.
- A data-sourcing or research job that spans several steps.
- Any idea that needs turning from "let's test whether X" into something executable and checkable.

## Fleet roles

The planner assigns each step to a role rather than a single agent:

- **Architect** — scopes and sequences the plan, owns the spec.
- **Builder agents** — execute atomic steps, each in a fresh context.
- **Validation / red-team agent** — stress-tests assumptions and results independently.
- **Data / research agent** — sources inputs and verifies their identity before use.
- **Guardrail agent** — enforces hard constraints that must never be crossed.

## Output contract

- **Atomic steps**, each independently reviewable.
- **REVIEW flags** on any step whose output is numerically load-bearing.
- **Pass/fail criteria defined before results are seen**, to prevent fitting the conclusion to the output.
- **A mandatory final review-and-verification phase** before the plan is marked complete.

## Guardrails against self-deception

- Criteria are pre-committed, so a weak result cannot be re-framed as a pass after the fact.
- Small samples are treated as confirmation to investigate, never as proof.
- Data and feed identity are verified before any conclusion is drawn, because a mismatched input silently invalidates everything downstream.
