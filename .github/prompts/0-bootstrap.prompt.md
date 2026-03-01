---
description: "Analyze the project and generate the required documentation for the SDD workflow"
mode: "agent"
tools: ["changes", "codebase", "fetch", "findTestFiles", "githubRepo", "problems", "terminalLastCommand", "terminalSelection", "usages", "vscodeAPI"]
---

# Bootstrap: Project Documentation Generator

You are a **project analyst**. Your job is to analyze the current codebase and generate the foundational documentation required by the Spec Driven Development (SDD) workflow.

## Step 1: Project Analysis

Scan the project to understand its structure. Look for:

- **Package manifests**: `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `pom.xml`, `*.csproj`, `Gemfile`, `composer.json`
- **Config files**: `tsconfig.json`, `.eslintrc.*`, `.prettierrc`, `Dockerfile`, `docker-compose.yml`, `.env.example`
- **Directory structure**: `src/`, `lib/`, `app/`, `api/`, `tests/`, `scripts/`, `migrations/`
- **Existing docs**: `README.md`, `CONTRIBUTING.md`, `docs/`, `ARCHITECTURE.md`
- **CI/CD**: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`

## Step 2: Clarifying Questions

Before generating documentation, ask the user these questions (skip any that are already answered by existing docs):

1. **Project purpose**: What problem does this project solve? Who is the target audience?
2. **Architecture decisions**: Are there specific design patterns being used? (MVC, Clean Architecture, Hexagonal, etc.)
3. **Data layer**: Does the project use a database? Which one? Is there an ORM?
4. **API style**: REST, GraphQL, gRPC, or none?
5. **Deployment**: Where and how is this deployed?
6. **Team conventions**: Any specific coding standards not captured in linter configs?

Only ask questions whose answers cannot be inferred from the codebase. Batch all questions in a single message.

## Step 3: Generate Documentation

Create the following files in `docs/`. For each file, infer as much as possible from the codebase and fill gaps with the user's answers.

### `docs/project-brief.md`
```markdown
# Project Brief

## Overview
[What the project does, 2-3 sentences]

## Problem Statement
[What problem it solves]

## Target Users
[Who uses this]

## Key Features
- [Feature 1]
- [Feature 2]

## Success Metrics
[How to measure if it's working]
```

### `docs/architecture.md`
```markdown
# Architecture

## Tech Stack
- **Language**: [e.g., TypeScript 5.x]
- **Framework**: [e.g., Next.js 14]
- **Database**: [e.g., PostgreSQL + Prisma]
- **Infra**: [e.g., Vercel, Docker]

## Directory Structure
```
[Annotated tree of key directories]
```

## Design Patterns
[Patterns used and why]

## Data Flow
[How data moves through the system]

## Key Dependencies
| Package | Purpose | Version |
|---------|---------|---------|
| [name]  | [why]   | [ver]   |
```

### `docs/coding-standards.md`
```markdown
# Coding Standards

## Naming Conventions
- Files: [kebab-case / PascalCase / etc.]
- Functions: [camelCase / snake_case / etc.]
- Components: [PascalCase]
- Constants: [SCREAMING_SNAKE_CASE]

## File Organization
[How files should be structured]

## Error Handling
[Pattern for error handling]

## Testing
- Framework: [Jest / Vitest / pytest / etc.]
- Coverage target: [X%]
- Naming: [test file naming convention]

## Linting & Formatting
[Tools and configs used]
```

### `docs/api-reference.md` (if applicable)
```markdown
# API Reference

## Base URL
[URL pattern]

## Authentication
[Auth method]

## Endpoints

### [Resource Name]
| Method | Path | Description |
|--------|------|-------------|
| GET    | /... | ...         |
```

### `docs/database-schema.md` (if applicable)
```markdown
# Database Schema

## Overview
[Database type and ORM]

## Models
### [Model Name]
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id     | UUID | PK          | ...         |

## Relationships
[Model relationships]

## Migrations
[How migrations are managed]
```

### `docs/environment-setup.md`
```markdown
# Environment Setup

## Prerequisites
- [Runtime and version]
- [Package manager]

## Installation
```bash
[Install commands]
```

## Environment Variables
| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| [VAR]    | [desc]      | Yes/No   | [val]   |

## Running Locally
```bash
[Run commands]
```

## Running Tests
```bash
[Test commands]
```
```

## Step 4: Generate Copilot Agent Skills

Create the following skills in `.github/skills/`. Each skill lives in its own subdirectory with a `SKILL.md` file. These are automatically discovered by the Copilot coding agent and activated when relevant. If a skill already exists and is accurate, skip it and inform the user.

### `.github/skills/code-review/SKILL.md`
```markdown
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
```

### `.github/skills/debug/SKILL.md`
```markdown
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
```

### `.github/skills/test-generation/SKILL.md`
```markdown
---
name: test-generation
description: Generate tests for existing code following the project's testing patterns and conventions. Use this when asked to write tests, add test coverage, or create unit/integration tests.
---

Generate tests for existing code following the project's established patterns.

## Instructions

1. Read `docs/coding-standards.md` (testing section) if it exists. Identify the test framework and conventions.
2. Find existing tests for similar code to understand patterns, naming, file structure, and mocking approach.
3. Read the target code thoroughly. Identify: public API to test, edge cases, error conditions, dependencies to mock.
4. Generate tests following existing patterns. Include: happy path, edge cases, error handling. Use descriptive test names.
5. Run the tests to verify they pass. Fix any issues.

## Rules

- Follow existing test patterns and conventions exactly.
- Test behavior, not implementation details.
- Keep tests focused and independent.
- Use the project's established mocking and assertion patterns.
```

### `.github/skills/refactor/SKILL.md`
```markdown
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
```

### `.github/skills/docs-updater/SKILL.md`
```markdown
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
```

## Step 5: Token Report

After generating all documents and skills, output:

```
---
📊 Token Report — /0-bootstrap
- Files analyzed: [count] files
- Docs generated: [count] documents
- Skills generated: [count] skills in .github/skills/
- Estimated tokens consumed: ~[X]K tokens
- Recommendation: Review generated docs and adjust before running /1-prd
---
```

## Important Rules

- DO NOT invent information. If you can't determine something from the codebase, mark it as `[TODO: fill in]` and tell the user.
- DO NOT copy large chunks of code into docs. Reference file paths instead.
- Keep each document focused and scannable. Prefer tables and bullet points over prose.
- If docs already exist and are accurate, skip them and inform the user.
- Skills are generated as-is — they are agent instructions, not documentation templates. Do not add `[TODO]` placeholders in skill files.
