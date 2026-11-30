---
name: subtract-before-adding
description: Use before extending, redesigning, or adding a feature to an existing system, or when tempted to add a validator, guard, retry, or migration the spec does not demand.
---

# Subtract before adding

**Directive: Remove complexity first before building or evolving a system.**

Adding to a complex system compounds complexity. Removing first cuts the surface area, reveals the essential structure, and usually makes the next design obvious. Default to subtraction.

- Sequence removal before construction
- Cut before you polish (get to the minimum before investing in quality)
- Design for observed usage, not speculative edge cases
- No speculative validators, parsers, or guards beyond what the spec demands
- Out-of-spec features drag validators behind them. Persistence, retry-on-startup, and schema migration each need guards to defend their inputs.
