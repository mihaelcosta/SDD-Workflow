---
name: refactor
description: Refactor code to improve structure, readability, or maintainability without changing behavior. Use this when asked to refactor, clean up, simplify, or restructure code.
---

Refactor code to improve its internal structure without changing external behavior.

## Instructions

1. Read `docs/coding-standards.md` and `docs/architecture.md` to understand project conventions and patterns.
2. Read the target code and its existing tests. Understand current behavior and test coverage.
3. Identify the refactoring goal: reduce duplication, improve naming, simplify logic, extract modules, apply a design pattern, etc.
4. Plan the refactoring in steps. Present the plan to the user before making changes.
5. Apply changes incrementally. Run existing tests after each step to ensure behavior is preserved.
6. If tests don't exist for the affected code, write them BEFORE refactoring to lock in current behavior.

## Rules

- Never change behavior during refactoring. If a bug is found, note it separately.
- Run tests after each change to catch regressions immediately.
- Keep the same coding style as the rest of the project.
- Prefer small, focused commits over large sweeping changes.
