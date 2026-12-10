# The desk

The desk shows each bot report as a local page at
`http://127.0.0.1:7766/<effort>/<page>`. The user reads the page instead of a
summary in chat. A small server serves the pages from plain files and binds only
to `127.0.0.1`. Prime is the only poster.

The main page, `http://127.0.0.1:7766/<effort>/`, lists the open items from the
newest page of each bot, newest first, then every task in `tasks.json` with a link
to its newest page and to `board.html`. An item leaves the list once prime marks
it done. `http://127.0.0.1:7766/` lists the efforts that have pages.

## Commands

```bash
prime-desk post <effort> <bot>
```

Run it from the task's repo. It reads `reports/<bot>.md` and
`desk/<page>/prime.md` if one exists, and writes `desk/<page>/page.json` and a
copy of the report. It starts the server when nothing answers on port 7766, with
its log in `~/claude-artifacts/.desk/server.log`. It prints the page URL and the
item counts:

```
page     http://127.0.0.1:7766/checkout-week/cart-total-build-r6
items    4 decide · 0 do · 1 go · 0 decided
```

It exits 1 and writes no page when an item is missing a required line, and prints
one problem per line, such as `D2: no Not verified line`. Send those lines back to
the bot. A report without a `## Decisions` block, such as one written before the
desk existed, is refused.

The page id is `<bot>-r<round>`, the same prefix as the bot's own outputs.
Posting the same round again rewrites that page and keeps its answers.

```bash
prime-desk wait <effort>
```

Blocks until the user presses **Send** on any page of the effort, then prints
every Send you have not seen, one block per page, and exits 0. Only the answers
that changed since that page's last Send are listed. `open` lists the `decide`
and `do` items still unanswered. It exits 2 with `already waiting (pid N)` when
another wait runs for the effort.

```
desk     checkout-week · cart-total-build-r6 · sent 14:20 · http://127.0.0.1:7766/checkout-week/cart-total-build-r6
D1       pick 1 "Fix F1 and F2 locally before any push"
         note: also tell Sam F3 goes to a follow-up
D4       answer: ask Lee on Slack, not the PR
A2       done: exit 0
B1       overrule: keep the empty case too
G1       note: does the push re-request Lee?
open     D2 D3
```

```bash
prime-desk reply <effort> <page> <item> "<text>" [--done]
```

Shows `<text>` under the item. `--done` marks the item handled, and with no text
it only marks it. A handled `go` item shows "Go given in chat".

## What a page checks when it loads

- **Stale.** The branch in the report header has moved past the commit the page
  describes. The page shows the new head in a red banner.
- **Superseded.** A page from the same bot with a higher round exists. The banner
  links the newer page.

The page rechecks both every 5 seconds. The header shows the commit and the bot's
own note on it, such as "local, not pushed". It shows nothing about the remote.
What GitHub holds goes in the bot's On GitHub fact.

## The report blocks a page is built from

Bots write two fixed blocks in their report. The header's second line starts with
`round: r<N>`. The page reads a report from the top down to the
second `## Summary` heading, so earlier rounds kept below the current one are
ignored.

```markdown
## Facts
- **On GitHub:** Ready for review since 05:16Z. Shows conflicts until the next push.
- **Checks:** `npm test` exit 0 · 40 files passed. [Details](#checks)
- **Not verified:** Self-review round 2 was written before Sam's review.

## Decisions

### D1 · decide · How should this round handle Sam's review?
- **Why:** Sam's review is CHANGES_REQUESTED with two blocking findings.
- **Options:**
  1. Fix F1 and F2 locally before any push. One push answers the review and the conflict.
  2. Push the rebase package now. The pushed head has both blockers open.
- **Pick:** 1. One push answers the review and the conflict together.
- **If left open:** The push, Sam's re-review, and clearing the conflict.
- **Undo:** Both stay local until a push.
- **Not verified:** The bot has not rerun the tests on Windows.
- **Who else:** Sam, as reviewer.
- **Sources:** [Sam's review](#sams-review), [Description](prs/12-cart-total/description/cart-total-build-r6-pr-body.md), [PR #12](https://github.com/acme/shop/pull/12)
```

Each item's heading is `### <id> · <kind> · <title>`.

| Kind | Id | For | Lines it uses |
|---|---|---|---|
| `decide` | `D1` | A choice the user makes | Why, Options, Pick, If left open, Undo, Not verified, Who else, Owner, Sources |
| `do` | `A1` | A step only the user can take | Why, Steps, Expect, Result, If left open, Sources |
| `go` | `G1` | An outward action: push, post, mark ready, merge | Why, Steps, Undo, Not verified, If left open, Sources |
| `decided` | `B1` for the bot, `P1` for prime | A call already made that the user may overrule | Why, Sources |

- **Facts** needs a **Not verified** line. One that is empty or only `-` is
  refused, on Facts and on items. When the report checked everything, write
  "none, because" and the reason.
- `decide` and `go` items need **Not verified**. Every item except `decided`
  needs **Sources**.
- Label each source: `[Description](prs/12-cart-total/description/pr-body.md)`.
  A path is relative to the effort folder, and a row of labels reads
  "Description · Self-review round 3 · Evidence".
- An option's first sentence is its label. The rest of the option is its effect.
- **Pick** starts with the option number, then the reason. Without a number it is
  only the reason, as in "No pick. It is Lee's call."
- **Steps** is a numbered list. Put each command in a fenced block, indented under
  its step, so the page shows a **Copy** button.
- **Result** is the hint in the result box of a `do` item, such as "Done, or the
  error line. Never paste the value."
- **Owner** names who decides when it is not the user, such as "Lee decides".
- In any line and in the folded report, a labelled link or a path in backticks to
  a file under the effort folder becomes a link to that file. A `#anchor` opens
  that heading in the folded report. A URL stays a URL. A link to anything other
  than `http`, `https`, `/`, or `#` shows as plain text.
- `post` refuses a labelled file that does not exist, as in
  `G1: no file at prs/x.md under the effort folder`, and a `#anchor` that
  matches no heading in the current round, as in
  `D1: no heading for #sams-review in this round`.

## Answers

Each input saves as the user types. **Send** wakes the wait with everything
saved on that page.

| Kind | The user can |
|---|---|
| `decide` | Pick an option, or write their own answer |
| `do` | Mark it done or not done, and paste the result line |
| `go` | Ask a question. The go itself is given in chat |
| `decided` | Tick **Overrule** and say why |

Every item has a note box. A note goes to prime with the next Send, moves into
the item's thread, and the box clears. Prime's replies show in the same thread.
A note on its own can be sent.

An item is `open`, then `answered` once a Send carried a pick, a result, or an
overrule for it, then `done` once prime marks it. The top bar shows whether a
wait is running: "Prime is listening", or "Prime is not listening: answers wait
on disk".

A page never approves an outward action. A `go` item says "Ready for your go in
chat" and has no button.

## prime.md

Prime adds its own words in `desk/<page>/prime.md`, in the same format, before it
posts:

```markdown
### D1
- **Prime:** 1. F1 goes ahead locally. The empty cart text is yours: D2.

### P1 · decided · Round the total after tax
- **Why:** The receipt already rounds after tax.
```

A heading with only an id adds its lines to the bot's item of that id. **Prime**
works like **Pick**. A full heading adds a new item.

## Files

```
~/claude-artifacts/<effort>/desk/<page>/
  page.json     prime-desk post: header, facts, items
  report.md     prime-desk post: the report as posted
  prime.md      prime, optional: its picks and calls
  answers.jsonl the server: picks, results, notes, overrules, Sends (append-only)
  replies.jsonl prime-desk reply: prime's replies and done marks (append-only)
~/claude-artifacts/<effort>/desk/
  delivered.json  prime-desk wait: how many Sends per page it has printed
  wait.pid        prime-desk wait: its pid while it runs
~/claude-artifacts/.desk/server.pid, server.log
```
