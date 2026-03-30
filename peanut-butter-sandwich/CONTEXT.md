# Peanut Butter Sandwich — Task Router
## Layer 1: Stage Routing

| If the task involves... | Go to stage |
|---|---|
| Checking what ingredients and tools are available | `stages/01_gather/` |
| Spreading, layering, or physically constructing the sandwich | `stages/02_assemble/` |
| Inspecting the finished sandwich before serving | `stages/03_quality-check/` |
| Plating and presenting the sandwich | `stages/04_serve/` |

Read the identified stage's `CONTEXT.md` (Layer 2) for exact inputs and process.
Do not skip stages. A sandwich assembled without a gather check risks missing ingredients.
Do not proceed to serve without passing quality check.
