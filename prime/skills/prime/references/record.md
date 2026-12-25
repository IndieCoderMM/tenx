# The effort record

Each fact lives in one file. Prime writes everything except the reports and the
bots' own log rows.

```
~/claude-artifacts/<effort>/
  brief.md          prime: goal, outcome, rules, Needs you, Now
  tasks.json        prime: one card per task, shown on the board
  log.tsv           prime and bots, only through prime-log
  bots/<bot>.md     prime: each bot's brief
  reports/<bot>.md  each bot: overwritten at the end of every turn
  reports/.<bot>.sent  prime-relay: touched when a message goes out, to tell a new report from an old one
  tasks/<task>/     request.md, plan.md, mockups (see task-docs.md)
  setup.sh          optional: prepares a new worktree; prime-spawn runs it
  board.html        written by prime-board; never edit it by hand
  desk/<page>/      report pages, when the user asks for one: prime-desk writes page.json and report.md,
                    prime writes prime.md, the desk server writes answers.jsonl
                    (see desk.md)
  <bot>-rN-*        bot outputs (analyses, screenshots, diffs, drafts), named by round
```

## brief.md

```markdown
# <Effort title>

## Goal
<1-3 lines: what this effort makes or learns, and for whom>

## Outcome
<what is true when it is done, in a line or two>

## Rules
<what every bot must know and can't find by looking: what the user said, shared
resources and their limits, the check commands (lint, type check, tests), where
outputs go. Write only facts the user stated, and mark anything inferred.>

## Needs you
- <one line per thing waiting on the user, most unblocking first>

## Now
<one line, overwritten: what is running · what waits on whom · next>
```

## bots/<bot>.md

```markdown
# Bot <bot>

kind: planner | builder | verifier · tasks: <task ids> · branch: <branch or -> · port: <n or ->
builder: <the builder whose work it checks; verifier only>

## Goal
<what this bot plans, builds, or checks, and why, in 1-3 lines. Link the ticket.>

## Context
<what the user said, decisions that bind it, what to read first>

## Scope
<what it may change; everything else is read-only. A planner writes only its
tasks' folders. A verifier changes no code.>

## Done when
<what the user will check, and the checks that must pass>
```

Add steps or stop points only when the user asks for them.

## tasks.json

An array, in the order the user should read it. Each text field is one short
sentence of about 80 characters. The details live in the ticket, the PR, and the
report.

```json
{
  "id": "eng-101-search",
  "title": "Product search",
  "ticket": "ENG-101",
  "ticketUrl": "https://linear.app/...",
  "bot": "search-build",
  "stage": "build",
  "pr": "https://github.com/acme/shop/pull/12",
  "what": "Add a search box to the product list.",
  "why": "Shoppers scroll the whole list to find one product.",
  "how": "Filter by name first, then by category.",
  "gain": "",
  "next": "Waits on the user: review the mockup."
}
```

`stage` is one of `todo`, `plan`, `build`, `verify`, `pr`, `merged`, `live`,
`closed`, `dropped`. `pr` is a URL or a number, and `prime-board` reads its state
from GitHub. `gain` says what got better for real, once something has.

## log.tsv

Write it only with `prime-log`. Only agents read it.

```bash
prime-log <effort> <kind> "<text>" [--bot <bot>] [--by human|prime|bot] [--proof "<line>"]
```

Columns: `time  bot  kind  by  text  proof`.

| kind | When |
|---|---|
| `decision` | A call the user or prime made, with its reason |
| `check` | A check that matters beyond one bot passed or failed |
| `shipped` | A commit, a PR, a merge, a deploy |
| `finding` | Something learned that changes the plan |
| `problem` | Something broke and how it was handled |

`--proof` holds the output line that proves the row. The board shows the last ten
decisions made by the user or prime.

## setup.sh

Optional. `prime-spawn --branch` runs it inside the new worktree, with `MAIN` set
to the main checkout, and writes its output to `<bot>-setup.log`. A typical one:

```bash
cp "$MAIN/apps/web/.env" apps/web/.env
pnpm install --frozen-lockfile
```

## reports/<bot>.md

The `bot` skill has the format and each kind's statuses. Prime reads the
`status:` line first.
