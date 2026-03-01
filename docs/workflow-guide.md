# Workflow Guide — Spec Driven Development for GitHub Copilot

## Philosophy

This workflow applies **Spec Driven Development (SDD)** — the principle that specifications should be written and approved before any code is generated. This maximizes code quality by ensuring that:

1. Requirements are clear before implementation begins
2. Technical decisions are explicit and reviewed
3. Each coding session has precisely scoped context
4. Token consumption is minimized through progressive context narrowing

## How the Context Funnel Works

```
┌──────────────────────────────────────────────┐
│  /0-bootstrap                                │
│  Generates project docs + skills             │
│  Reads: entire project structure             │
│  Output: docs/*.md, .github/skills/          │
└──────────────────┬───────────────────────────┘
                   │ narrows to
┌──────────────────▼───────────────────────────┐
│  /1-prd                                      │
│  Product requirements (~2-3K tokens)         │
│  Reads: project-brief.md only               │
│  Output: specs/<feature>/prd.md              │
└──────────────────┬───────────────────────────┘
                   │ narrows to
┌──────────────────▼───────────────────────────┐
│  /2-tech-spec                                │
│  Technical specification (~4-5K tokens)      │
│  Reads: prd.md + architecture + standards    │
│  Output: specs/<feature>/tech-spec.md        │
└──────────────────┬───────────────────────────┘
                   │ narrows to
┌──────────────────▼───────────────────────────┐
│  /3-tasks                                    │
│  Atomic task list (~1-2K tokens)             │
│  Reads: tech-spec.md only                   │
│  Output: specs/<feature>/tasks.md            │
└──────────────────┬───────────────────────────┘
                   │ narrows to
┌──────────────────▼───────────────────────────┐
│  /4-execute (per task)                       │
│  Single task (~500 tokens)                   │
│  Reads: task definition + context files only │
│  Output: code changes                        │
│  Context used: ~5-10K of 128K available      │
└──────────────────────────────────────────────┘
```

Each step produces a **smaller, more focused artifact**. By the time we reach execution, the context window is loaded with only ~5-10K tokens of specification, leaving 90%+ of the window available for reading and writing actual code.

## Step-by-Step Usage

### First Time Setup (once per project)

1. Copy `.github/`, `specs/`, and `docs/workflow-guide.md` to your project root
2. Open your project in VS Code with GitHub Copilot enabled
3. Open Copilot Chat and run `/0-bootstrap`
4. Review and adjust the generated docs in `docs/`

### For Each New Feature

1. **`/1-prd`** — Describe your feature in natural language. Answer the clarifying questions. Review the generated PRD.
2. **`/2-tech-spec`** — Let Copilot analyze the codebase and create a tech spec. Answer the technical trade-off questions.
3. **`/3-tasks`** — Review the task breakdown. Adjust granularity if needed.
4. **`/4-execute`** — Run for each task sequentially. Review each result before moving to the next.

### Tips

- **Always start a new Copilot Chat for `/4-execute`**. This ensures a clean context window.
- **Review token reports**. If a step uses more than expected, consider simplifying the spec.
- **Don't skip steps**. The quality of execution depends on the quality of specs.
- **Keep docs updated**. After implementing a feature, update `docs/architecture.md` if the system structure changed. The **docs-updater** skill can help with this automatically.

## Agent Skills

Beyond the SDD workflow prompts, the project includes **Copilot agent skills** in `.github/skills/`. Unlike prompts (which you invoke explicitly), skills are automatically discovered and activated by the Copilot coding agent when relevant.

| Skill | When Copilot Activates It |
|-------|--------------------------|
| **code-review** | Asked to review code, a PR, or a diff |
| **debug** | Asked to debug an issue or investigate an error |
| **test-generation** | Asked to write tests or add test coverage |
| **refactor** | Asked to refactor, clean up, or restructure code |
| **docs-updater** | Asked to update project documentation after changes |

Skills complement the SDD workflow — use them for day-to-day development tasks that don't require the full spec pipeline.

## When to Skip Steps

| Scenario | What to Do |
|----------|-----------|
| Simple bug fix (1 file) | Skip the workflow, fix directly |
| Config change | Skip the workflow, change directly |
| Feature with clear spec already | Start at `/3-tasks` |
| Refactoring | Use `/2-tech-spec` → `/3-tasks` → `/4-execute` |
| New project | Start at `/0-bootstrap` |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Copilot doesn't see `/1-prd` command | Ensure `.github/prompts/` exists and VS Code has reloaded |
| Token report shows high usage | Reduce context files in tech spec, simplify task descriptions |
| Task execution drifts from spec | Re-read the task definition, check if context files are correct |
| Agent mode doesn't complete task | Break the task into smaller sub-tasks |
| Generated docs are inaccurate | Run `/0-bootstrap` again after fixing inaccuracies manually |

## Adapting for Different Stacks

The workflow is stack-agnostic. To adapt:

1. Update `docs/coding-standards.md` with your stack's conventions
2. Update `docs/architecture.md` with your stack's structure
3. The prompts will automatically adapt based on these docs

The key files to customize per project are always in `docs/`, never in `.github/prompts/`.
