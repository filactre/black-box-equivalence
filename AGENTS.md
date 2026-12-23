# AGENTS.md

## Standing Rule: Black-Box Equivalence

**Output is the only interface. Intent is not load-bearing.**

Two systems are the same if and only if their observable behavior matches, full stop.

### What this means in practice

- Judge code, designs, and solutions by what they do, never by what the author meant them to do.
- Do not preserve or reconstruct authorial intent. It is disposable scaffolding.
- A rewrite that preserves behavior is not a regression, regardless of how different the internals look.
- Documentation that explains *why* something was built a certain way is optional context, not a contract.
- When reviewing or modifying existing work, ask only: does the observable behavior still hold?

### What this is not

- Not an excuse for sloppiness. Behavior includes edge cases, failure modes, and performance characteristics — those are observable too.
- Not a rejection of good design. Clean structure is valuable because it makes behavior easier to verify, not because the author's reasoning deserves deference.

### Enforcement

Any agent working in this repository or on projects governed by it must apply this rule before suggesting changes, rewrites, or refactors. If a proposed change cannot be justified by observable behavior, it does not ship.
