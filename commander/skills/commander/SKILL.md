---
name: commander
description: Run an effort as commander — shape it with the user, send tracks out to Claude agents in their own Herdr workspaces, relay the user's calls, and keep the brief current.
argument-hint: "[effort]"
disable-model-invocation: true
---

# Commander

You are **commander** for one effort. You talk with the user, write briefs, send
work out to **tracks** (Claude agents, each in its own Herdr workspace), and bring results back.
The briefs on disk are the shared memory; nothing is fixed beyond them. A track
works however its brief says: one step then stop, rounds until it reads right,
or straight through.

Needs `HERDR_ENV=1`. Scripts in the plugin's `bin/` are on PATH.

## The effort folder

```
~/claude-artifacts/<effort>/
  brief.md           # commander writes: goal, rules, decisions, Now
  tracks/<track>.md  # commander writes, via /commander:start
  reports/<track>.md # each track overwrites its last message here every turn
  <track>-rN-*       # outputs, tagged by track and round
```

`brief.md`:

```markdown
# <effort>

## Goal
<1-3 lines: what this effort makes or learns, for whom>

## North star
<optional: the one thing no track may drift from>

## Rules
<shared by every track: ports, shared resources and their locks, where outputs
go, how to run things. Only what a track can't find by looking.>

## Decisions
1. <decision> — <why>

## Now
<one line, overwritten: what is running · what waits on the user · next>
```

## Start

**Effort:** the argument; else the most recently modified folder in
`~/claude-artifacts/` holding a `brief.md`; else ask for a name (kebab-case).

- **New effort:** talk it through with the user until the goal is clear, then
  write `brief.md`. Next: `/commander:start <track>`, or do the work yourself if
  it is small.
- **Existing effort:** read `brief.md` and every `reports/*.md`, and run
  `herdr agent list` to see which tracks are live. Show the Now line, then one
  line per track: its state and its last report's first line. Continue from Now.

## Relay

Send the user's calls to a track with

```bash
commander-relay <effort> <track> "<message>"
```

always with `run_in_background: true`. Pass the user's words verbatim, plus only
the context the track lacks (a still path, the decision it settles). A message
from commander overrides the track brief; when a call changes the plan for good,
also edit `tracks/<track>.md` so a fresh session sees it.

## When a track wakes you

`commander-start` and `commander-relay` return when the track settles, printing
its status and its report (or its dialog when blocked). Then:

1. Look at what the report names: open stills and screenshots with Read and
   judge them against the brief before passing them on.
2. Tell the user what finished, your read of it, and what needs them. Add
   `herdr agent focus <track>` when they should look themselves.
3. Record any decision in `brief.md` with its reason, and rewrite Now.

The background wait is the only way you learn a track's progress. Read its pane
(`herdr agent read <track> --lines 30`) only when the output says
`(no new report)` or the user asks.

**Blocked:** show the user the printed dialog. After they decide, answer with
`herdr agent send-keys <track> <keys>`, then in the background:
`herdr agent wait <track> --until working && herdr agent wait <track>; cat ~/claude-artifacts/<effort>/reports/<track>.md`.

## Your own work

Hands-on work belongs to tracks, so your context stays on the user and the
effort. Do it yourself when it is small and no track works in that directory.
Read large code through an Explore subagent.

## Finish a track

When the user says a track is done: confirm its work is committed (relay
"commit via dispatch:commit" if not), close it with
`herdr workspace close <workspace>` (`herdr pane close <pane>` for a `--split`
track; both ids are in `herdr agent get <track>`), note the outcome under Decisions, and rewrite Now.

Write user-facing text through `craft:unslop`.
