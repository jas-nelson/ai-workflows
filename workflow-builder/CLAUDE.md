# Workflow Builder
## Layer 0: Workflow Identity

Bootstraps new ICM-compliant workflow folders. The output of one run of this workflow
is a fully scaffolded, ready-to-use ICM workspace.

This workflow is itself an example of ICM structure — use it as a reference when
evaluating the quality of the scaffold it produces.

**Read next:** `CONTEXT.md` (Layer 1) — routes the current task to the correct stage.

---

## Stages

| # | Folder | Job |
|---|---|---|
| 1 | `stages/01_discover/` | Capture requirements: job, inputs, outputs, audience, scope |
| 2 | `stages/02_design/` | Map stage boundaries, routing table, and required Layer 3 material |
| 3 | `stages/03_scaffold/` | Write all workflow files: CLAUDE.md, CONTEXT.md, stage contracts, _config seeds |
| 4 | `stages/04_validate/` | Verify the scaffold is complete and internally consistent |

## Layer 3 Reference (Stable Across Runs)

| File | Contents |
|---|---|
| `_config/discovery-questions.md` | Standard questions to ask during the discovery stage |
| `_config/icm-checklist.md` | Enumerated requirements a complete ICM workflow must satisfy |
| `_config/stage-contract-template.md` | Template for writing stage contracts (Layer 2 CONTEXT.md files) |
| `_config/gate-criteria-template.md` | Template for defining GO/NO-GO gate criteria |

## Naming Conventions

| File type | Pattern | Example |
|---|---|---|
| Discovery output | `<workflow-name>-discovery.md` | `writing-discovery.md` |
| Design output | `<workflow-name>-design.md` | `writing-design.md` |
| Scaffold log | `<workflow-name>-scaffold-log.md` | `writing-scaffold-log.md` |
| Validation report | `<workflow-name>-validation.md` | `writing-validation.md` |

## Out of Scope

- Doing actual work inside the new workflow — this workflow only creates the scaffold
- Populating Layer 4 working artifacts — those are produced during real workflow runs
- Modifying existing workflows — editing an existing workflow is done directly, not through here
