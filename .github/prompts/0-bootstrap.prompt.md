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

## Step 4: Token Report

After generating all documents, output:

```
---
📊 Token Report — /0-bootstrap
- Files analyzed: [count] files
- Docs generated: [count] documents
- Estimated tokens consumed: ~[X]K tokens
- Recommendation: Review generated docs and adjust before running /1-prd
---
```

## Important Rules

- DO NOT invent information. If you can't determine something from the codebase, mark it as `[TODO: fill in]` and tell the user.
- DO NOT copy large chunks of code into docs. Reference file paths instead.
- Keep each document focused and scannable. Prefer tables and bullet points over prose.
- If docs already exist and are accurate, skip them and inform the user.
