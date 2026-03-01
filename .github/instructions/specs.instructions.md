---
applyTo: "specs/**"
---

# Spec Files Instructions

When working with files in the `specs/` directory, follow these rules:

## Structure
- Each feature has its own folder: `specs/<feature-name>/`
- Feature folders contain exactly 3 files: `prd.md`, `tech-spec.md`, `tasks.md`
- Feature names use kebab-case: `user-auth`, `payment-flow`, `dark-mode`

## Editing Rules
- **prd.md**: Only modified by `/1-prd`. Once approved, treat as read-only.
- **tech-spec.md**: Only modified by `/2-tech-spec`. Once approved, treat as read-only.
- **tasks.md**: Updated by `/3-tasks` (creation) and `/4-execute` (progress updates only).

## Format
- Use Markdown tables for structured data (requirements, progress, context files).
- Keep descriptions concise: 1-2 sentences per item.
- Always include token estimates in reports.
- Use the status emoji convention: ⬜ Pending | 🔄 In Progress | ✅ Done | ❌ Blocked

## Token Efficiency
- Never duplicate content between spec files. Reference by section: "See PRD section 3" not copy-paste.
- Context Files sections must list only the minimum files needed.
- Task descriptions must be self-contained without requiring the full tech spec.
