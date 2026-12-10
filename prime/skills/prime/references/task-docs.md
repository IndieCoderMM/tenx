# Task documents

Each task has a folder, `~/claude-artifacts/<effort>/tasks/<task>/`, named after
its id in `tasks.json`. It holds two documents, and each has one writer at a time:

| File | Writer | Holds |
|---|---|---|
| `request.md` | prime | What the user wants and why, with the sources they gave |
| `plan.md` | the planner, then the builder | Current state, decisions, phases, acceptance. Once the build starts, the builder owns it: progress marks and phase changes |

The user's latest word wins, then a message from prime, then `plan.md`. A plan can
drop part of a request without anyone noticing, so the verifier checks the result
against `request.md`.

Write both with `craft:technical-writing`.

## request.md

```markdown
# Request: <topic>

<The user's task and desired result, in their words where possible.>

## Source pointers
<Exact tickets, paths, packages, and URLs the user gave.>
```

## plan.md

```markdown
---
sha: <git rev-parse HEAD where the planner read the code>
base: <the branch the builder starts from: origin/main, or another task's branch>
---

# Plan: <topic>

<Two or three sentences on the approach.>

## Desired end state
<What the user will see and be able to do after the change. For a large feature,
also how to tell after release that it helped.>

## Current state
### <A heading that states what is true: "Workers restore pending jobs before accepting new work">
<How it works, with file:line.>

**Tests:** <files, kind, fixtures and mocks, or "None found".>

## Decisions
### Product: <a choice about what the user sees>
### System: <a choice about how components interact>
### Program: <a choice about the shape of the code>
<Each: options, tradeoffs, and the planner's pick. Settle product choices before
system ones, and system before program.>

## Resolved
### <The choice>
<What was chosen, by whom, why, and why the other options lost.>

## Patterns to follow
<Each pattern: its role, source path, a short example, and how its tests work.>

## Depends on
<Other tasks this one needs or shares files with, and the order. "None.">

## Overview
- [ ] Phase 1: <testable result>
- [ ] Phase 2: <next testable result>

## Phase 1: <testable result>
<What it delivers and why it comes first.>

### Change
<The files, contracts, data shapes, and behaviour this phase touches, as the
smallest views that explain them. The tests it adds, following the patterns above.>

### Checks
- [ ] `<real command>`: <what it proves>
- Manual: <checks that need a person, or "None.">

## Acceptance
1. <A step the user could take>: <the result they should see>

## Code references
<Files grouped by area, one line on each one's role.>

## Open questions
<Unsettled scope or ordering, or "None.">
```

**Depth fits the task.** A clear fix needs current state, one phase, and
acceptance; leave out the sections it doesn't use. A feature with a few options
adds decisions. A large feature with open product questions settles the product
decisions, with mockups, before anything technical.

**Headings state findings.** Someone who reads only the headings should know what
is true and what was chosen. Keep tests you read apart from checks you ran. A
claim that a check passed carries its command and result.

**Show, don't tell.** Use the smallest view that makes the point, next to the
short text it supports:

| To show | Use |
|---|---|
| Logic or an algorithm | pseudocode |
| Runtime control flow | a call tree |
| UI structure | a component tree with the state and module boundaries that matter |
| File ownership or a broad refactor | a shallow file tree with one comment per entry |
| Interaction or data flow between parts | Mermaid |
| What changes in a shape that exists | a `diff` block of that tree, call tree, or code |
| A new shape | the whole target block |
| A UI choice, layout, or state comparison | `mockup-<what>.html` beside the plan, in the project's colours, type, and components, with real labels |

Prefer thin end-to-end phases over layers. Get a simple result working across the
boundaries first, then add the next behaviour, then the error paths. Every phase
leaves the code working and its checks passing. One phase is fine for a small
change.

The builder ticks a phase's checks as they pass, then its overview item, and
changes the heading to `## ✅ Phase N: ...` when the phase is done.
