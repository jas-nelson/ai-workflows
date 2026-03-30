# Peanut Butter Sandwich Workflow
## Layer 0: Workflow Identity

Produces a single peanut butter sandwich. This workflow exists as a canonical trivial example
of ICM structure — simple enough to understand completely, complex enough to demonstrate every
layer of the methodology.

**Read next:** `CONTEXT.md` (Layer 1) — routes the current task to the correct stage.

---

## Stages

| # | Folder | Job |
|---|---|---|
| 1 | `stages/01_gather/` | Confirm all ingredients and tools are present |
| 2 | `stages/02_assemble/` | Build the sandwich |
| 3 | `stages/03_quality-check/` | Verify the sandwich meets spec before serving |
| 4 | `stages/04_serve/` | Plate and present the finished sandwich |

## Layer 3 Reference (Stable Across Runs)

| File | Contents |
|---|---|
| `_config/sandwich-spec.md` | Sandwich quality standards and preferences |
| `_config/ingredients.md` | Canonical ingredient list with acceptable substitutions |

## Naming Conventions

| File type | Pattern | Example |
|---|---|---|
| Stage output | `<stage>-output.md` | `gather-output.md` |
| Sandwich variant | `<variant>-spec.md` | `crunchy-spec.md` |

## Out of Scope

- Jelly — that is a different workflow entirely
- Toasting the bread — see `toasted-variant` branch in archive
- Cleaning up — outside the sandwich production pipeline
