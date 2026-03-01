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
