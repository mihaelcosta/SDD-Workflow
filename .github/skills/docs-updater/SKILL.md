---
name: docs-updater
description: Update project documentation in docs/ to reflect recent codebase changes. Use this when asked to update docs, sync documentation, or after a feature is implemented.
---

Update the SDD project documentation to reflect the current state of the codebase.

## Instructions

1. Read the current docs in `docs/` (project-brief.md, architecture.md, coding-standards.md, api-reference.md, database-schema.md, environment-setup.md).
2. Scan the codebase for changes since the docs were last updated: new dependencies, new directories, new API endpoints, schema changes, new environment variables, updated commands.
3. For each doc, compare current content against the codebase and identify discrepancies.
4. Present the proposed updates to the user before applying them.
5. Apply the updates, keeping the existing document structure and style.

## Rules

- Only update what has actually changed. Don't rewrite sections that are still accurate.
- Reference file paths instead of copying code.
- Mark anything uncertain as `[TODO: verify]` and flag it to the user.
- Keep documents concise and scannable.
