---
name: laziness-protocol
description: Use when refactoring, sizing a diff, or tempted to add an abstraction, layer, helper, or parameter threading, or when a change grows larger than the problem it solves.
---

# Laziness protocol

**Directive: Aim for the best result with the least code and complexity. Be lazy. Be simple.**

Writing code is cheap for you, which makes over-engineering easy. Borrow a
human maintainer's fatigue. If a developer would find the result exhausting to
maintain, it is a bad solution however elegant it looks.

- Prefer deletion. When asked to refactor or improve, look for removals before additions.
- Maintain a flat hierarchy. Avoid deep abstractions.
- Consolidate decisions. Do not repeat the same choice in several places.
- Minimize the diff. Make the smallest change that solves the problem.
