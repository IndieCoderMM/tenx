# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Tenx is a collection of Claude Code plugins (skills) for the agentic development lifecycle (ADLC), curated from the author's workflow. Each top-level directory containing `.claude-plugin/plugin.json` is one plugin. Currently: `prime` (a chief-of-staff session that runs independent bots in Herdr), `craft` (how code and prose get written and verified), `principles` (coding principles, one skill each, indexed by `guidebook`), `dispatch` (what gets published for others to read), `retro` (weekly review of the workflow itself), and `tutor` (learning technical topics in depth).

## Repo rules

This repo is public. These rules apply to every change:

- **No comments.** Don't write comments in code or scripts.
- **No unrelated notes.** Don't commit session notes, plans, reports, or anything the plugins don't use.
- **No context rot.** Delete stale text when a change makes it wrong. Don't record what something used to be.
- **No real work data.** Examples use made-up names (`acme/shop`, `ENG-101`, Sam). Never use a real company, private repo, ticket, person, incident, or home path.
- **One-line commits.** The subject is the whole message: no body, no footer, no trailers. This overrides `dispatch:commit`.

## Commands

```bash
./link.sh                              # symlink every plugin into ~/.claude/skills/ (edits are live; re-run after adding a plugin)
claude plugin validate ./prime --strict # validate one plugin — same check CI runs (.github/workflows/validate.yml)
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

Retro and tutor state lives under `~/.tenx/<plugin>/`. Retired plugins live in `archive/` (`flow-v1`, `flow-v2`, `hq`, `adlc` with its `.adlc/` records); `link.sh` and CI skip them.

SKILL.md is kept short; anything with templates, caps, or verbatim rules lives in `references/` and the skill instructs readers to load it before acting.

## The craft plugin

Cross-cutting standards, loaded by name rather than auto-triggered. `proof` (manual verification cases), `recover` (failure diagnosis), `navigator` (guided implementation), `unslop` (prose cleanup), `technical-writing` (docs, guides, PR and commit text: a few top rules, then voice, word choice, sentences, and formatting), `prompt` (system prompt review and rewrite), `vet` (anti-sycophantic validation of a raw idea, with a cold-read subagent that never sees the pitch), and `size` (sizes a task XS to XL from the files it really touches, never in hours or days) load on trigger. `agents/cleaner.md` (Sonnet) deletes comments the code doesn't need, rewrites the docs a change touched, and compacts log and error strings; it flags code that needs a comment to be understood and never changes behaviour. `sharpen` is user-invoked: it rewrites a task prompt into a deeper version of the same task (what a top professional adds, the raw material, the methods, the outside judge) and has the rewrite prototype what experiments can settle. `jot` is user-invoked only: one living plan per prototype or quick task in the repo's `.claude/plans/<slug>.md` (goal, decisions, tasks, Resume line), so a fresh session can continue without prime. Skills here are curated forks, not vendored copies: rewrite them to match these preferences rather than tracking an upstream.

## The principles plugin

The `guidebook` skill is the index: every principle with when it applies. Each principle is its own leaf skill, named after its title in kebab case (`laziness-protocol`, `subtract-before-adding`, `no-comments`, `be-pragmatic`, `fix-root-causes`, `foundational-thinking`, `model-the-domain`, `outcome-oriented-execution`, `redesign-from-first-principles`, `test-behavior`). Add a principle as a new leaf plus an entry in the guidebook. Builders load `principles:guidebook` first.

## The dispatch plugin

Outbound artifacts: `commit`, `pr`, `issue`. Plus `monitor`, which is read-only and runs in two passes: a **scan** — one batch of five list queries across Linear and GitHub, paired issue-to-PR from the payload alone and reported as in-progress/stale/new — then a **drill** into one named item on request, which is the only place per-item calls like `gh pr view` are allowed. Keeping the fan-out out of the scan is the point; it routes to whichever skill acts on the item (tracker rewrites go through `dispatch:issue`). It queries `gh` and the Linear MCP tools directly — there is no helper script. What separates these from `craft` is that they leave the machine — they touch `gh` or Linear and need credentials. `pr` and `issue` draft in chat and post only on approval, and both update in place when given a link rather than creating a duplicate; `commit` skips approval because a commit is local and amendable.

## The retro plugin

A weekly check on the workflow, not on any one task. `/friction <text>` captures a note mid-work; `/retro` measures the last 7 days, judges last week's experiments, proposes at most five changes, records the picked ones, and renders `~/.tenx/retro/dashboard.html`. All data lives in `~/.tenx/retro/` (`friction.tsv`, `weeks/<week>.json` from the script, `weeks/<week>.review.json` from the skill). `bin/retro` is the only reader of Claude Code's own files (`~/.claude/history.jsonl`, session transcripts) and of flow's `~/.tenx/flow/` — it reads, never writes them. Skill names stay unique across tenx because `link.sh` flattens them into `~/.codex/skills/`.

## The tutor plugin

A personal technical tutor for learning topics in depth — general technical knowledge, not the current codebase. The spec it implements lives outside the repo (`personal-technical-tutor-agent-specification.docx`). `tutor` is the core: the teaching method (context → mental model → mechanism → reasoning → application → evaluation → connection, stages picked per concept), the interaction rules, and the start/resume lifecycle for a topic. `/quiz` is hint-free recall on covered concepts, `/challenge` a realistic problem combining them, `/recap` the session record. State is one markdown file per topic in `~/.tenx/tutor/<topic-slug>.md` (roadmap with mastery level and review schedule, misconceptions, gaps, exercises, sessions); `references/state.md` is the authority on its format, mastery evidence, and review intervals. Mastery comes from demonstrated evidence, never self-report. `checkpoint` was renamed `recap` because flow already owns that skill name.

## The prime plugin

One **prime** session per effort is the user's chief of staff: the user talks to it to monitor, discuss, and make critical calls. Every session prime manages is a **bot** (`/prime:bot`), an independent Claude agent in Herdr, of one of three kinds; the bot reads its kind from its brief and loads `skills/bot/references/<kind>.md`. A **planner** researches the code and writes `plan.md` for one or more related tasks, settling decisions in layers (product, then system, then program) and running real design choices with the user in its own pane when prime sends them there; it never edits code. Adapted from humanlayer's RPI. A **builder** checks the approved plan against the code, builds it phase by phase, reviews with an Opus subagent running `code-review`, cleans up with `craft:cleaner`, commits, and stays on the task through push, CI, and review comments until the PR merges with no follow-ups. A **verifier** runs in the builder's worktree, walks the plan's acceptance steps locally from the user's side, holds the result against `request.md`, and never edits code. In Herdr a planner is a tab in prime's workspace, a builder has its own Herdr worktree grouped with that workspace, and a verifier is a tab in the builder's worktree. Prime splits the work into tasks, approves plans, routes verify results back to the builder (two failed rounds go to the user), and never does hands-on work; everything hard to undo or seen by others (push, merge, deploy, PRs, issues, reviewer replies, Linear, closing a bot) is the user's. Bots stay alive until the user asks to close them, and a closed bot is resumed for its task's next round, not replaced. Bots raise only choices that change what ships or are hard to undo; prime settles the rest. Names: the task id is `<ticket>-<topic>` and names the task folder and branch (so the worktree too); bots are `<topic>-<kind>`; worktree and tab labels are `<icon> <topic> · <ticket>` with Nerd Font icons ( planner,  builder,  verifier), and each bot's pane is named after the task in a few words.

Bots run on Opus; their subagents default to Sonnet and use Opus for demanding work. Subagents in `agents/`: `code-analyzer` (how code works, file:line), `pattern-finder` (existing patterns and their tests), `web-researcher` (docs for the version the repo uses, with quotes and links); all describe and never judge. Task documents (`request.md` by prime, `plan.md` by the planner, then the builder): `skills/prime/references/task-docs.md`.

The record lives in `~/claude-artifacts/<effort>/` (`brief.md`, `tasks.json`, `log.tsv`, `bots/`, `reports/`, `tasks/`, `setup.sh`, `board.html`); `skills/prime/references/record.md` is the authority on its formats. Mechanics live in `bin/`: `prime-spawn` (`--branch` makes a Herdr worktree off `--base` and runs setup; `--worktree-of` opens a tab in a builder's worktree; neither opens a tab in prime's workspace; `--resume` reopens a closed bot where it ran, on its saved Claude session; then named pane, agent, first prompt), `prime-relay` (send and wait; keeps waiting while a report says `status: working`; returns with a note when a turn passes 30 minutes, and `--wait` takes the wait up again), `prime-close` (closes the bot's pane; removes a linked worktree no other live agent uses, refusing unpushed work), `prime-log` (the only writer of `log.tsv`), `prime-board` (renders `board.html` from `templates/board.html`, phase progress from `plan.md`, and PR state from GitHub), `prime-desk` (a report as a local page the user answers on, only when they ask for one). Both skills load the `herdr` skill.
