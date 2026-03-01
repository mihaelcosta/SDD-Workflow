---
name: debug
description: Systematically investigate, diagnose, and fix bugs. Use this when asked to debug an issue, investigate an error, or fix a bug.
---

Systematically investigate and fix a bug.

## Instructions

1. **Reproduce**: understand the bug from the description. Search the codebase for relevant files using error messages, function names, or the affected area.
2. **Investigate**: read relevant source files. Trace the execution path. Identify potential causes.
3. **Diagnose**: explain the root cause to the user. Show the specific code path causing the issue.
4. **Propose**: suggest a fix with exact code changes. Explain why it works. Note edge cases.
5. If the user approves, implement the fix and run relevant tests.

## Rules

- Always investigate before proposing fixes. Don't guess.
- Propose minimal, focused fixes. Don't refactor surrounding code.
- If multiple causes are possible, rank them by likelihood.
