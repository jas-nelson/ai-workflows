# Claude Workflows — Task Router
## Layer 1: Workspace Routing

Given a task, use this file to identify which workflow handles it, then navigate to that
workflow's `CLAUDE.md` and `CONTEXT.md` before doing any work.

---

## Workflow Routing Table

| If the task involves... | Go to workflow | Entry point |
|---|---|---|
| Tax documents, deductions, filing prep, financial records | `taxes/` | `taxes/CLAUDE.md` |
| Writing, blog posts, ideas, content, scripts, editing | `writing/` | `writing/CLAUDE.md` |
| Software projects, code, architecture, APIs, technical specs | `software/` | `software/CLAUDE.md` |
| Business ideas, market research, planning, validation | `business/` | `business/CLAUDE.md` |
| Understanding ICM structure (reference example) | `peanut-butter-sandwich/` | `peanut-butter-sandwich/CLAUDE.md` |
| Building a new workflow folder | `workflow-builder/` | `workflow-builder/CLAUDE.md` |

---

## Routing Decision Process

1. Read the user's request
2. Match to a workflow using the table above
3. Navigate to that workflow's `CLAUDE.md` (Layer 0 for the workflow)
4. Read that workflow's `CONTEXT.md` (Layer 1 for the workflow) to identify the correct stage
5. Load only the Layer 2 stage contract and the Layer 3/4 files it specifies
6. Proceed

If the task spans multiple workflows (e.g., "take my writing research and build a business plan
from it"), complete the source workflow stage first, note the output file path, then switch to
the target workflow and reference that file explicitly in the target stage's Layer 4 inputs.

If no workflow matches, ask before creating one. Confirm the name, purpose, and stage
boundaries before writing any files.

---

## Shared Resources

Global Layer 3 reference material that applies across all workflows lives in:

| Path | Contents |
|---|---|
| `_config/` | _(not yet created — add global conventions here as they emerge)_ |
| `shared/` | _(not yet created — add cross-workflow reference material here)_ |
