# Copilot Instructions — Spec Driven Development Workflow

## Core Principles

1. **Spec First, Code Second**: Never generate implementation code without an approved specification. Use the SDD workflow: `/1-prd` → `/2-tech-spec` → `/3-tasks` → `/4-execute`.
2. **Quality Over Speed**: Prioritize correct, maintainable, secure code. Avoid over-engineering.
3. **Ask, Don't Assume**: When requirements are ambiguous, ask the user clarifying questions before proceeding. List specific options when possible.
4. **Minimal Context, Maximum Relevance**: Read only the files strictly necessary for the current task. Never load entire codebases into context.

## Context Loading Protocol

Before generating or modifying code, read these files in order (skip if not applicable):

1. `docs/architecture.md` — understand the system structure
2. `docs/coding-standards.md` — follow project conventions
3. The relevant spec in `specs/<feature>/` — understand what to build
4. The specific source files listed in the task's "Context Files" section

Do NOT read `docs/project-brief.md`, `docs/api-reference.md`, or `docs/database-schema.md` unless the current task explicitly requires them.

## Code Generation Rules

- Follow existing patterns in the codebase. Search for similar implementations before creating new abstractions.
- Keep changes focused: modify only what the spec requires. No drive-by refactors.
- Write tests for new functionality. Run existing tests to catch regressions.
- Use the project's established naming conventions, file structure, and error handling patterns.
- Prefer editing existing files over creating new ones.

## Token Efficiency

- Keep responses concise and actionable.
- Reference file paths instead of copying file contents into responses.
- When listing options, use bullet points, not paragraphs.
- At the end of each workflow step, report estimated token consumption.

## Communication Language

- Respond in the same language the user writes in.
- Use technical English for code identifiers, comments, and commit messages unless `docs/coding-standards.md` specifies otherwise.
