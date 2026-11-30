---
name: guidebook
description: Index of coding principles. Lists each principle, when it applies, and the leaf skill that holds it. Load before writing, refactoring, or reviewing code to pick which principles to read.
---

# Principles

Read the leaf skill in full for any principle you apply. Each entry names when it applies. Each leaf is the skill named after its title in kebab case, hyphens kept and other punctuation dropped, unless the entry gives its name.

## Core

- **Laziness Protocol.** Refactoring, sizing a diff, or tempted to add abstractions, layers, or signal threading. Bias to deletion and the smallest change that solves the problem.
- **Subtract Before Adding.** Extending, redesigning, or adding a feature to an existing system. Remove complexity first; build for observed usage, with no speculative features or guards.
- **No Comments.** Writing or reviewing code and about to add a comment. Default to zero; make the code explain itself and keep a comment only for a truly non-obvious edge case.
- **Be Pragmatic.** A local change with system-level reach: copied knowledge, wide fan-out, hard-to-reverse decisions, errors or state crossing boundaries. One source of truth, reversible steps, explicit cleanup ownership, proof before trust.
- **Fix Root Causes.** Debugging a bug, a failing test, or unexpected behavior, or tempted to add a guard, retry, or catch where the symptom surfaced. Fix the first wrong decision, and every place with the same fault.
- **Foundational Thinking.** Starting a feature, designing types or data structures, sharing state between actors, or ordering the phases of a build. Data shape before logic, isolate concurrently modified state, scaffold first.
- **Model the Domain.** A feature grows an if/else chain by one more branch, a second boolean must stay in sync with the first, or branching for one concept spreads across files. Encode the domain in a structure that makes invalid states unrepresentable; keep boring code when the shape is clear and local.
- **Outcome-Oriented Execution.** A planned rewrite or migration with phase boundaries, or tempted to add temporary compatibility code to keep every step green. Converge on the end state; allow planned, scoped, reversible breakage and verify fully at completion.
- **Redesign From First Principles.** A new requirement changes an existing design, or tempted to bolt it on beside the current structure. Design as if it had been there from the start, propagate it through every reference, deliver incrementally.
- **Test Behavior.** Writing, reviewing, or fixing tests. Assert what callers observe through the interface; keep a test that fails when behavior breaks and survives an internals change.
