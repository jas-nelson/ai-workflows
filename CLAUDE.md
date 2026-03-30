# Claude Workflows — Master Workspace
## Layer 0: Workspace Identity

This is the top-level workspace for all of Jason's AI-assisted workflows, structured using
Interpretable Context Methodology (ICM). Each sub-folder is a self-contained ICM workspace
with its own five-layer context hierarchy.

**Read next:** `CONTEXT.md` (Layer 1) — tells you which workflow handles the current task.

---

## The Five-Layer Context Hierarchy

Every workspace and sub-workflow in this system follows the same five-layer structure.
Each layer answers one question. Load only the layers needed for the current stage.

| Layer | File / Location | Question answered | Target size |
|---|---|---|---|
| **0 — Identity** | `CLAUDE.md` (this file, or a workflow's `CLAUDE.md`) | "Where am I?" | ~800 tokens |
| **1 — Routing** | `CONTEXT.md` | "Where do I go?" | ~300 tokens |
| **2 — Stage contract** | `stages/0N_<name>/CONTEXT.md` | "What do I do?" | 200–500 tokens |
| **3 — Reference** | `_config/`, `shared/`, `stages/0N_<name>/references/` | "What rules apply?" | 500–2k tokens |
| **4 — Working artifacts** | `stages/0N_<name>/output/` | "What am I working with?" | varies |

### Layer 3 vs. Layer 4 — The Critical Distinction

| | Layer 3: Reference (the factory) | Layer 4: Working artifacts (the product) |
|---|---|---|
| Changes between runs | No | Yes |
| Examples | `voice.md`, `conventions.md`, `style-guide.md` | `research-output.md`, `draft-v1.md` |
| Model should | Internalize as constraints | Process as input |
| Configured during | Workspace setup (once) | Pipeline execution (each run) |

**Rule:** Never mix Layer 3 and Layer 4 in the same folder. A stable rule is not the same as
a working artifact. Mixing them forces the model to sort them out; separating them provides
already-organized context.

**Token discipline:** Each stage should deliver 2,000–8,000 total tokens to the model.
A monolithic approach loading everything can exceed 40,000 tokens — most of it irrelevant to
the current task, actively degrading output quality. Stage-specific loading prevents this
by construction.

---

## Available Workflows

| Folder | Purpose | Status |
|---|---|---|
| `taxes/` | Annual tax prep, document tracking, deduction research | Active |
| `workflow-builder/` | Bootstraps new ICM-compliant workflow folders | Active |
| `peanut-butter-sandwich/` | Canonical trivial ICM example — making a peanut butter sandwich | Active (reference only) |
| `software/` | Software project planning, architecture, implementation | _Not yet created_ |
| `writing/` | Writing, idea generation, drafts, content strategy | _Not yet created_ |
| `business/` | Business idea generation, planning, research, validation | _Not yet created_ |

> To add a workflow, follow the **Bootstrap Protocol** below.

---

## Standard ICM Workspace Shape

Every workflow under this master workspace uses this folder shape. Adapt stage names and
count to the workflow — do not add folders speculatively.

```
<workflow>/
  CLAUDE.md              ← Layer 0: workflow identity ("Where am I?")
  CONTEXT.md             ← Layer 1: task routing ("Where do I go?")
  stages/
    01_<stage-name>/
      CONTEXT.md         ← Layer 2: stage contract ("What do I do?")
      references/        ← Layer 3: stage-specific reference material (stable)
      output/            ← Layer 4: working artifacts produced by this stage
    02_<stage-name>/
      CONTEXT.md
      references/
      output/
    ...
  _config/               ← Layer 3: workflow-wide stable reference (voice, conventions)
  shared/                ← Layer 3: reference shared across multiple stages
  archive/               ← completed runs (do not read unless asked)
```

**Folder numbering encodes execution order.** The number is the sequence, not a priority.
Renaming or reordering stages means renaming folders — no code to change.

---

## Stage Contract Format

Every `stages/0N_<name>/CONTEXT.md` (Layer 2) must follow this structure:

```markdown
# Stage N: <Name>

## Inputs
- Layer 4 (working): <path to previous stage output or user-provided source>
- Layer 3 (reference): <path to relevant _config/ or references/ file>
- Layer 3 (reference): <additional reference file if needed>

## Process
<Plain English description of what this stage does.>
<One job per stage. This stage does not also do the next stage's job.>

## Outputs
- <filename>.md -> output/

## Verify (optional)
- Check that output is consistent with: <earlier stage output path>
- Flag if: <specific inconsistency criterion>
```

The `Inputs` section is the scoping mechanism. It makes context selection explicit,
editable, and auditable. Without it, the model either loads everything or guesses.

---

## Bootstrap Protocol — Creating a New Workflow

When asked to create a new workflow, follow these steps in order. Do not write files until
Step 3 is confirmed.

### Step 1 — Clarify the workflow
Determine (ask if not clear):
- What is the primary job-to-be-done?
- What are the natural stage boundaries where human review makes sense?
- What Layer 3 reference material will be stable across runs? (voice, rules, standards)
- What will Layer 4 look like — what does each run consume and produce?
- Are there any MCP connections or skills needed at specific stages?
- What does this workflow explicitly NOT handle? (prevents scope drift)

### Step 2 — Map the stages
Identify 2–5 stages. Each stage must:
- Do exactly one job
- Read a defined input
- Write a defined output to its `output/` folder
- Have a human review point at its boundary

Fewer stages is better. Add stages only when a natural human review point exists.

### Step 3 — Scaffold the structure
Create the folder shape above. At minimum:
- `CLAUDE.md` (Layer 0) — workflow identity and out-of-scope declaration
- `CONTEXT.md` (Layer 1) — routing table mapping task type → stage
- `stages/0N_*/CONTEXT.md` for each stage (Layer 2) — inputs/process/outputs
- Seed files in `_config/` for any Layer 3 reference material that exists at setup time

### Step 4 — Write Layer 3 reference files
These are the factory configuration. They should be:
- Short (under 150 lines each)
- Written in plain English
- Specific enough to constrain model behavior without requiring constant updates
- Stored in `_config/` (workflow-wide) or `stages/0N_<name>/references/` (stage-specific)

### Step 5 — Register and verify
Add the workflow to the **Available Workflows** table in this file.
Confirm the scaffold is complete before beginning any actual work in the workflow.

---

## The Edit-Source Principle

When you edit a stage's output, ask: is this a one-off fix, or a recurring pattern?

- **One-off fix** (creative judgment, unique to this run): edit the output directly. This is correct.
- **Recurring pattern** (same kind of edit appearing across multiple runs): edit the source.
  - Tone consistently drifts → update `_config/voice.md`
  - Output is always too long → add a length constraint to the stage's `CONTEXT.md`
  - Structure is always wrong → update the references template

Editing output fixes this run. Editing the source fixes every future run.
Treat recurring output edits as debugging signals, not just corrections.

---

## Global Naming Conventions

These apply across all workflows unless a workflow's `CLAUDE.md` overrides them.

| File type | Pattern | Example |
|---|---|---|
| Stage output | `<stage>-output.md` | `research-output.md` |
| Draft | `<slug>-draft.md` | `q1-deductions-draft.md` |
| Versioned artifact | `<slug>-v<N>.md` | `business-plan-v2.md` |
| Dated output | `<YYYY>-<MM>-<slug>.md` | `2026-03-tax-summary.md` |
| Layer 3 reference | `<topic>.md` | `voice.md`, `conventions.md` |

**Consistent naming is the substitute for a database.** The model can locate files by name
without any query infrastructure. Inconsistent naming breaks this.

---

## General Rules

- **One stage, one job.** A stage that fetches data does not also filter it.
- **Plain text as the interface.** All stage communication happens through markdown files.
  No binary formats, no database connections between stages.
- **Every output is an edit surface.** Review and optionally edit each stage's `output/`
  before the next stage runs. The next stage reads whatever is there.
- **Load only what the current stage needs.** The stage's `Inputs` table in its `CONTEXT.md`
  is authoritative. Do not load files not listed there.
- **One workflow at a time.** Cross-workflow handoffs are explicit file references, not
  implicit reads across workflow folders.
- **Ask before creating a new workflow.** Confirm name, stages, and scope before writing files.
- **Leave `archive/` alone** unless the user asks to retrieve something.
- **Do not create files outside the designated workflow folder** unless explicitly asked.
