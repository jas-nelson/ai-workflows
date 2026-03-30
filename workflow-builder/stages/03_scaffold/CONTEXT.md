# Stage 3: Scaffold
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../02_design/output/`
- Layer 3 (reference): `../../_config/stage-contract-template.md`
- Layer 3 (reference): `../../_config/gate-criteria-template.md`
- Layer 3 (reference): `../../_config/icm-checklist.md`

## Process
Create the new workflow folder and all its files using the design output as the specification.
Confirm the target folder name with the user before writing anything.

Create files in this order:
1. `<workflow>/CLAUDE.md` — Layer 0 identity file
2. `<workflow>/CONTEXT.md` — Layer 1 routing table
3. `<workflow>/stages/0N_<name>/CONTEXT.md` — one Layer 2 contract per stage
4. `<workflow>/_config/<file>.md` — one Layer 3 reference file per item in the Layer 3 inventory
5. `<workflow>/_config/gate-criteria.md` — if gates were identified in the design
6. All `output/`, `references/`, `shared/`, `archive/` folders (empty)

Use the stage-contract-template.md for every stage contract. Remove guidance notes from
the final files. Use gate-criteria-template.md for gate-criteria.md if needed.

Seed `_config/` files with real content where the discovery output provides enough detail.
Mark sections that need user input as `<!-- TODO: fill in before first run -->`.

After all files are created, update the master workspace:
- Add the new workflow to `../../CLAUDE.md` Available Workflows table
- Add the new workflow to `../../CONTEXT.md` routing table

## Outputs
- `<workflow-name>-scaffold-log.md` -> `output/`
  Contents: list of every file and folder created, with path and a one-line description.
