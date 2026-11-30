---
name: jot
description: Keep one living plan file per prototype or quick task in the repo's .claude/plans/, so a fresh session can pick up the intent, decisions, and next step.
argument-hint: "[slug] [intent]"
disable-model-invocation: true
---

# Jot

One file holds the task: `.claude/plans/<slug>.md` at the repo root.

**Slug:** the argument; else the most recently modified file in `.claude/plans/`;
else the current branch name.

## Run

- **No file yet:** create it from the intent in the format below. No intent given →
  ask one question: what are we building or learning?
- **File exists:** read it, run `git log <last>..HEAD --oneline`, print the Resume
  line, then continue from `next`.
- **While working:** after each milestone, tick the task, add any decision with its
  reason, and rewrite Resume.
- **Run again mid-task** (e.g. before `/clear`): rewrite Resume with the current sha.

## Format

```markdown
# <slug>

stage: proto
branch: <branch>

## Goal
1-3 lines: what we're building or learning.

## Decisions
1. <choice> — <why>

## Tasks
- [x] …
- [ ] …

## Resume
<done so far> · next: <one step> · last: <short sha>
```

## Rules

- About one screen. Decisions and their reasons, not a log of events.
- Don't copy what git holds (diffs, commit lists); point at the sha.
- Rewrite Resume each time, never append to it.
