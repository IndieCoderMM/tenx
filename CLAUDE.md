# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Tenx is a collection of Claude Code plugins (skills) for the agentic development lifecycle (ADLC), curated from the author's workflow. Each top-level directory containing `.claude-plugin/plugin.json` is one plugin. Currently: `flow` (HQ + aoe work sessions, idea to PR), `hq` (the same workflow on Herdr panes), `prime` (a chief-of-staff session that runs independent bots in Herdr workspaces), `adlc` (approval-gated feature lifecycle), `craft` (how code and prose get written and verified), `principles` (coding principles, one skill each, indexed by `guidebook`), `dispatch` (what gets published for others to read), `retro` (weekly review of the workflow itself), and `tutor` (learning technical topics in depth).

## Commands

```bash
./link.sh                              # symlink every plugin into ~/.claude/skills/ (edits are live; re-run after adding a plugin)
claude plugin validate ./flow --strict # validate one plugin — same check CI runs (.github/workflows/validate.yml)
```

`--strict` turns warnings into errors so a misspelled manifest field or bad skill frontmatter fails loudly instead of silently dropping a component.

## Plugin layout convention

```
<plugin>/
├── .claude-plugin/plugin.json   # manifest (discovery hinges on this file existing)
├── skills/<name>/SKILL.md       # the skill entry point
├── skills/<name>/references/    # detail docs the skill loads on demand (schema.md, logging.md)
├── agents/<name>.md             # subagents the skills delegate to (frontmatter: tools, model, effort)
└── bin/                         # executables — the harness puts this dir on PATH, so call them by bare name
```

Flow, retro, and tutor state lives under `~/.tenx/<plugin>/`. ADLC artifacts live in the project-local `.adlc/` directory.

SKILL.md is kept short; anything with templates, caps, or verbatim rules lives in `references/` and the skill instructs readers to load it before acting.

## The craft plugin

Cross-cutting standards, loaded by name rather than auto-triggered. `proof` (manual verification cases), `recover` (failure diagnosis), `navigator` (guided implementation), `unslop` (prose cleanup), `technical-writing` (docs, guides, PR and commit text: Diátaxis mode first, then sentence rules), `prompt` (system prompt review and rewrite), `vet` (anti-sycophantic validation of a raw idea, with a cold-read subagent that never sees the pitch), and `size` (sizes a task XS to XL from the files it really touches, never in hours or days) load on trigger. `agents/cleaner.md` (Sonnet) deletes comments the code doesn't need, rewrites the docs a change touched, and compacts log and error strings; it flags code that needs a comment to be understood and never changes behaviour. `sharpen` is user-invoked: it rewrites a task prompt into a deeper version of the same task (what a top professional adds, the raw material, the methods, the outside judge) and has the rewrite prototype what experiments can settle. `jot` is user-invoked only: one living plan per prototype or quick task in the repo's `.claude/plans/<slug>.md` (goal, decisions, tasks, Resume line), so a fresh session can continue without flow's HQ. Skills here are curated forks, not vendored copies: rewrite them to match these preferences rather than tracking an upstream.

## The principles plugin

The `guidebook` skill is the index: every principle with when it applies. Each principle is its own leaf skill, named after its title in kebab case (`laziness-protocol`, `subtract-before-adding`, `no-comments`, `be-pragmatic`, `fix-root-causes`, `foundational-thinking`, `model-the-domain`, `outcome-oriented-execution`, `redesign-from-first-principles`, `test-behavior`). Add a principle as a new leaf plus an entry in the guidebook. Builders load `principles:guidebook` first.

## The dispatch plugin

Outbound artifacts: `commit`, `pr`, `issue`. Plus `monitor`, which is read-only and runs in two passes: a **scan** — one batch of five list queries across Linear and GitHub, paired issue-to-PR from the payload alone and reported as in-progress/stale/new — then a **drill** into one named item on request, which is the only place per-item calls like `gh pr view` are allowed. Keeping the fan-out out of the scan is the point; it routes to whichever skill acts on the item (tracker rewrites go through `dispatch:issue`). It queries `gh` and the Linear MCP tools directly — there is no helper script. What separates these from `craft` is that they leave the machine — they touch `gh` or Linear and need credentials. `pr` and `issue` draft in chat and post only on approval, and both update in place when given a link rather than creating a duplicate; `commit` skips approval because a commit is local and amendable.

## The retro plugin

A weekly check on the workflow, not on any one task. `/friction <text>` captures a note mid-work; `/retro` measures the last 7 days, judges last week's experiments, proposes at most five changes, records the picked ones, and renders `~/.tenx/retro/dashboard.html`. All data lives in `~/.tenx/retro/` (`friction.tsv`, `weeks/<week>.json` from the script, `weeks/<week>.review.json` from the skill). `bin/retro` is the only reader of Claude Code's own files (`~/.claude/history.jsonl`, session transcripts) and of flow's `~/.tenx/flow/` — it reads, never writes them. Skill names stay unique across tenx because `link.sh` flattens them into `~/.codex/skills/`.

## The tutor plugin

A personal technical tutor for learning topics in depth — general technical knowledge, not the current codebase. The spec it implements lives outside the repo (`personal-technical-tutor-agent-specification.docx`). `tutor` is the core: the teaching method (context → mental model → mechanism → reasoning → application → evaluation → connection, stages picked per concept), the interaction rules, and the start/resume lifecycle for a topic. `/quiz` is hint-free recall on covered concepts, `/challenge` a realistic problem combining them, `/recap` the session record. State is one markdown file per topic in `~/.tenx/tutor/<topic-slug>.md` (roadmap with mastery level and review schedule, misconceptions, gaps, exercises, sessions); `references/state.md` is the authority on its format, mastery evidence, and review intervals. Mastery comes from demonstrated evidence, never self-report. `checkpoint` was renamed `recap` because flow already owns that skill name.

## The flow plugin

Flow (v2) splits work between one **HQ** session per feature, started in the feature's worktree, and **aoe work sessions** spawned into that same worktree. HQ runs `/flow:ideate` (discussion → prototype → ticket), `/flow:shape` (ticket → `plan.md`), `/flow:spawn` and `/flow:board`. Work sessions run `/flow:proto`, `/flow:build`, `/flow:review` and `/flow:ship`. One file per feature, `~/.tenx/flow/<repo>/<slug>/plan.md`, carries the state between them. v1 (contract/tasks/qa/logs, nine commands) is archived in `archive/flow-v1/`; `link.sh` and CI skip it.

Design rules to preserve when editing flow:

- **Single writer per section** of `plan.md`; `skills/flow/references/plan.md` is the authority — keep it and the skills consistent.
- **One code writer per worktree.** Review and HQ never edit code. Parallelism is across features only.
- **HQ stays light**: it reads code only through Explore subagents and learns about work sessions from `plan.md` and `flow-wait`, never by polling.
- **aoe mechanics live in `bin/`** (`flow-spawn`, `flow-wait`, `flow-board`), not in skill prose. `CLAUDE_PLUGIN_ROOT` is not exported to Bash, so skills call them by bare name. aoe names a new worktree's directory after the session title, and `-P <parent>` overrides `-g`; derive the repo from git, never from the aoe group.

## The hq plugin

A fork of flow (v2) that runs HQ and its work sessions as Claude agents in Herdr panes instead of aoe sessions, so HQ and the builder sit side by side. Same `DIR`, same `plan.md` format, same single-writer rules; flow stays untouched until hq ships a real feature.

| flow | hq |
|---|---|
| `ideate`, `shape`, `spawn`, `board` | `comms`, `chart`, `probe`, `radar` |
| `proto`, `build`, `review`, `ship` | `scout`, `builder`, `reviewer`, `launch` |
| aoe titles `proto-`/`build-`/`review-<slug>` | Herdr agent names `scout-`/`builder-`/`reviewer-<slug>`, capped at 32 chars |
| `flow-spawn`, `flow-board` | `hq-probe`, `hq-radar` |
| — | `land` + `hq-land`: after merge, closes work-session panes and removes the scout worktree; HQ stays |

Differences from flow:

- Scripts refuse to run without `HERDR_ENV=1`. Herdr only controls its own session from inside it.
- `hq-probe` splits a pane beside HQ (a route scout gets its own Herdr worktree workspace), starts Claude with `herdr agent start`, and waits with `agent prompt --wait`. That one background call replaces both `aoe send` and `flow-wait`.
- A blocked agent rejects prompts. HQ shows `agent read` to the user and answers with `send-keys` only after the user decides.
- No session colours. Herdr's sidebar already shows working, done, and blocked.

## The prime plugin

One **prime** session per effort is the user's chief of staff: the user talks to it to monitor, discuss, and make critical calls. Every session prime manages is a **bot** (`/prime:bot`), an independent Claude agent in its own tab of prime's Herdr workspace (its own workspace only when the user asks), of one of three kinds; the bot reads its kind from its brief and loads `skills/bot/references/<kind>.md`. A **planner** researches the code and writes `plan.md` for one or more related tasks, settling decisions in layers (product, then system, then program) and running real design choices with the user in its own pane when prime sends them there; it never edits code. Adapted from humanlayer's RPI. A **builder** checks the approved plan against the code, builds it phase by phase, reviews with an Opus subagent running `code-review`, cleans up with `craft:cleaner`, commits, and stays on the task through push, CI, and review comments until the PR merges with no follow-ups. A **verifier** runs in the builder's worktree, walks the plan's acceptance steps locally from the user's side, holds the result against `request.md`, and never edits code. Prime splits the work into tasks, approves plans, routes verify results back to the builder (two failed rounds go to the user), and never does hands-on work; everything hard to undo or seen by others (push, merge, deploy, PRs, issues, reviewer replies, Linear, closing a bot) is the user's. Bots stay alive until the user asks to close them. Names: the task id is `<ticket>-<topic>` and names the task folder and branch (so the worktree too); bots are `<topic>-<kind>`; tab labels are `<icon> <topic> · <ticket>` with Nerd Font icons ( planner,  builder,  verifier), and each bot's pane is named after the task in a few words.

Bots run on Opus; their subagents default to Sonnet and use Opus for demanding work. Subagents in `agents/`: `code-analyzer` (how code works, file:line), `pattern-finder` (existing patterns and their tests), `web-researcher` (docs for the version the repo uses, with quotes and links); all describe and never judge. Task documents (`request.md` by prime, `plan.md` by the planner, then the builder): `skills/prime/references/task-docs.md`.

The record lives in `~/claude-artifacts/<effort>/` (`brief.md`, `tasks.json`, `log.tsv`, `bots/`, `reports/`, `tasks/`, `setup.sh`, `board.html`); `skills/prime/references/record.md` is the authority on its formats. Mechanics live in `bin/`: `prime-spawn` (worktree off `--base` at Herdr's path, setup, labelled tab in prime's workspace or `--workspace` for its own, named pane, agent, first prompt; `--worktree-of` puts a verifier in a builder's checkout), `prime-relay` (send and wait; keeps waiting while a report says `status: working`), `prime-close` (closes the bot's pane or workspace; removes a linked worktree no other live agent uses, refusing unpushed work), `prime-log` (the only writer of `log.tsv`), `prime-board` (renders `board.html` from `templates/board.html`, phase progress from `plan.md`, and PR state from GitHub). Both skills load the `herdr` skill.

## The ADLC plugin

For new feature work, use `adlc` as the primary development lifecycle. Treat `.adlc/` artifacts as the persistent source of truth. Follow the discovery, architecture, specification, task planning, implementation, and verification gates. Wait for approval of the feature brief, consequential design decisions, and task plan before implementation. Use risk-based testing. Flow remains available for existing `~/.tenx/flow/` task histories and when a task explicitly uses its commands.
