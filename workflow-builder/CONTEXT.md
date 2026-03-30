# Workflow Builder — Task Router
## Layer 1: Stage Routing

| If the task involves... | Go to stage |
|---|---|
| Gathering requirements for a new workflow (what it does, who uses it, what it produces) | `stages/01_discover/` |
| Mapping stages, defining boundaries, drafting the routing table | `stages/02_design/` |
| Creating the actual folders and files for the new workflow | `stages/03_scaffold/` |
| Checking that the finished scaffold is complete and correct | `stages/04_validate/` |

Stages must run in order. Do not scaffold before designing. Do not validate before scaffolding.
Each stage's output is the input to the next — read the previous stage's output before beginning.

The new workflow's files are written to `../../<workflow-name>/` relative to this workspace root.
Confirm the target folder name with the user before writing any files in stage 3.
