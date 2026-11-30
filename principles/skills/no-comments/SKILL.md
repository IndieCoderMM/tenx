---
name: no-comments
description: Use when writing or reviewing code and about to add, keep, or judge a comment, docstring, section banner, or commented-out code.
---

# No comments

**Directive: Comments are a code smell. Avoid them.**

- **Default zero.** Code should be self-explanatory.
- No reasoning comments, no "why" or "how" comments.
- No section banners, no restating the next line, no "// Step 1".
- Never leave behind commented-out code or migration-narration comments ("previously we...", "changed to...").
- Allowed only when it is truly needed to explain a complicated edge case or decision.
