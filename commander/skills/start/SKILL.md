---
name: start
description: Commander — write a track brief and start its agent in its own Herdr workspace, then wait for its first report in the background.
argument-hint: "<track> [worktree] [--model sonnet] [--split]"
disable-model-invocation: true
---

# Start a track

Runs in commander. Load the `commander` skill first.

Arguments: `<track>` (short kebab-case name; it becomes the agent's name),
optional worktree path, optional `--model`, optional `--split`.

## Steps

1. **Check.** The effort's `brief.md` exists. Count tracks already working
   (`herdr agent list`): two or more → ask the user before adding another.
2. **Worktree.** The track works in the given path, else in commander's
   directory. A new worktree is created the usual way before starting
   (`git worktree add`, then the repo's install step).
3. **Brief.** Write `~/claude-artifacts/<effort>/tracks/<track>.md` from what
   the user asked:

   ```markdown
   # Track <track>

   worktree: <path> · branch: <branch> · port: <n or —> · model: <opus|sonnet>

   ## Job
   <what this track makes or fixes, and why, in 1-3 lines>

   ## Scope
   <files and folders it may change; everything else is read-only>

   ## Steps
   <optional. Free-form. Mark each stop: "→ stop and report". No steps means
   iterate until Done when holds, then report.>

   ## Done when
   <what the user will check: the outputs, and the tests or lint that must pass>
   ```

   Show the user the Job, Steps and stops in a few lines. Start on their go; a
   request that already gave this content counts as the go.
4. **Start**, with `run_in_background: true`:

   ```bash
   commander-start <effort> <track> [--cwd <worktree>] [--model sonnet] [--split]
   ```

   The track gets a new workspace named after it; `--split` opens a pane beside
   commander instead, only when the user asks. Pass `--model` when the user
   asked or the brief says sonnet. Exit 3 means
   the agent is blocked at startup: show the printed dialog and tell the user
   to answer it with `herdr agent focus <track>`.
5. **Report** in two lines: the track is running, and `herdr agent focus <track>`.
   When it returns, follow "When a track wakes you" in the `commander` skill.
