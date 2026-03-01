---
name: code-review
description: Review code changes for quality, correctness, security, and standards compliance. Use this when asked to review code, a PR, a diff, or recent changes.
---

Review code changes for quality, correctness, and standards compliance.

## Instructions

1. Read `docs/coding-standards.md` if it exists.
2. Get the diff to review (PR changes, staged, unstaged, or specific files/commits as requested).
3. Analyze for: bugs and logic errors, security vulnerabilities, performance issues, naming/style consistency, missing error handling, missing tests, unnecessary complexity.
4. Provide a structured review:
   - **Summary** (1-2 sentences)
   - **Issues** (severity: critical / warning / suggestion — include file, line, description, and proposed fix)
   - **Positive highlights** (only if noteworthy)

## Rules

- Be specific: reference exact lines and propose concrete fixes.
- Don't nitpick style if a linter handles it — focus on logic and correctness.
- Prioritize issues by severity. If no issues found, say so clearly.
