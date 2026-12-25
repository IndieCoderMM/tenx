---
name: technical-writing
description: Use when writing or editing docs, READMEs, guides, design docs, changelogs, PR descriptions, commit messages, or any text an engineer reads to understand or act.
---

# Technical writing

Write so a tired engineer understands on the first read.

1. Use plain English. Pick the short, everyday word.
2. Skip jargon when a plain word will do. Don't invent terms. Say what a named pattern means the first time.
3. Spell out an acronym unless it is more common than its expansion, such as API or HTTP.
4. Write the real symbol, file, flag, or command name, not a synonym or a description of it.
5. Use American English spelling: color, behavior, organize. Keep the spelling of a code identifier as it is.
6. Make the text stand alone. Never mention a conversation, chat history, a review thread, an agent, or a work session.
7. When a rule makes a sentence worse, fix the sentence another way or leave it alone.

## Voice

- **Write like an engineer talking to another engineer.** No buzzwords, no figurative language, no idioms, no "please".
- **Talk to the reader as "you",** in the present tense.
- **Use active voice.** Say who does what. Passive is fine only when the actor is unknown or beside the point.
- **Be specific.** Not "schema changes can cause issues" but "a column rename fails the build".
- **Be honest.** When something is done for a reason, give the reason.
- **Don't assume context the reader may lack.** Engineers know engineering. They may not know this domain.
- **Keep reference text dry.** Opinion belongs only where you explain a decision.

## Word choice

- **Prefer simple verbs.** "use" not "utilize" or "leverage", "help" not "assist", "let" not "enable", "make sure" not "ensure".
- **Prefer verbs to nouns.** "We help users", not "We provide help to users".
- **Cut every word that does no work.** Drop the adverb that adds no information.
- **Never write "simply", "easy", "just", or "quickly".** They tell a stuck reader that the fault is theirs.
- **Call each thing by one name,** and each action by one word, everywhere.
- **Skip Latin abbreviations.** Drop "etc.".

## Sentences

- **One thought per sentence.** One instruction per sentence. Split an instruction longer than about 20 words and any other sentence longer than about 25.
- **Write instructions as commands.** Put the condition or the warning before the step it guards, and the common case first.
- **Keep "only" and "not" next to the word they change.**
- **Make every "it", "they", and "this" point at one obvious thing.** Never use "this" or "which" to point at a whole clause.
- **Keep the small words that show structure:** "the", "a", "that". Break up long noun strings.
- **Use periods, not semicolons or em dashes.** No slashes, and no "(s)".
- **Don't pre-announce.** Don't start consecutive sentences with the same phrase.

## Formatting

- **Headings carry the point, in sentence case.** One h1 per page, no skipped levels. Keep the hierarchy flat.
- **Code font** for filenames, commands, classes, functions, and identifiers. A code block for a command the reader runs and for an example longer than a line. Indent code snippets with tabs.
- **Numbered lists for sequences, bullets for everything else.** Introduce a list with a complete sentence. Keep items parallel.
- **Bold for UI elements.** When a block of text needs bold to have structure, restructure the text.
- **Link with words that say where the link goes.**
- **Dates in ISO 8601** (`2024-10-24`) or written out ("October 24, 2024"). Never `10/24/2024`.
- **No hard line breaks inside a Markdown paragraph.**
- **Use serial commas.**

## Stand-alone text

The reader was not in the work session and cannot open your local files.

- Never cite a plan file, a local document, or a task or phase id such as `P2`. Link a ticket or issue, or say the thing in words.
- Don't cite another commit by SHA. Name the earlier change in words.
- In commits, PRs, and issues, state facts, not arguments. Not "per-turn recovery adds nothing" but "with recovery on, a stuck call logs `timed out waiting for stable state` in a tight loop". Give the behavior you saw and let the reader conclude.
- Leave out a section that has nothing to say. Never write "There are no documentation changes".

## Repo specifics

- Apply `craft:unslop` to every text this skill touches. That skill owns the slop-pattern catalog: AI vocabulary, filler, hedging, formatting tells.
- A PR body is a briefing that a reviewer can read in under a minute. Do not paste swarm logs, SHA lists, or metric tables. Link them.
- Product UI strings are not documentation. Use your product's copy guidelines for those.
- Write real paths. Make every count or tree claim true at the commit that lands it, and include the command that regenerates it.
