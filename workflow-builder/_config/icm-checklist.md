# ICM Completeness Checklist
## Layer 3 Reference — Stable Across Runs

A complete, valid ICM workflow must satisfy every item marked REQUIRED.
Items marked RECOMMENDED are expected for most workflows; document the reason if omitted.

Used by stage 4 (validate) to assess the scaffold produced in stage 3.

---

## Layer 0 — Workflow Identity (CLAUDE.md)

- [ ] REQUIRED: File exists at `<workflow>/CLAUDE.md`
- [ ] REQUIRED: Includes a one-paragraph purpose statement
- [ ] REQUIRED: Includes a stages table (number, folder, one-line job description)
- [ ] REQUIRED: Includes a Layer 3 reference table listing all `_config/` files
- [ ] REQUIRED: Includes naming conventions for this workflow's output files
- [ ] REQUIRED: Includes an explicit out-of-scope section
- [ ] REQUIRED: Token target: ~800 tokens or fewer

## Layer 1 — Task Routing (CONTEXT.md)

- [ ] REQUIRED: File exists at `<workflow>/CONTEXT.md`
- [ ] REQUIRED: Contains a routing table mapping task types to stage folders
- [ ] REQUIRED: States the rule for stage ordering (do not skip stages)
- [ ] REQUIRED: Token target: ~300 tokens or fewer

## Layer 2 — Stage Contracts (stages/0N_*/CONTEXT.md)

For each stage:
- [ ] REQUIRED: File exists at `stages/0N_<name>/CONTEXT.md`
- [ ] REQUIRED: Inputs section lists every file the stage reads, labeled Layer 3 or Layer 4
- [ ] REQUIRED: Process section describes exactly one job in plain English
- [ ] REQUIRED: Outputs section names the output file(s) and their destination (`output/`)
- [ ] RECOMMENDED: Verify section cross-references earlier stage outputs where alignment matters
- [ ] REQUIRED: Stage does not describe work belonging to another stage
- [ ] REQUIRED: Token target: 200–500 tokens per contract

## Layer 3 — Reference Material (_config/, references/)

- [ ] REQUIRED: `_config/` folder exists
- [ ] REQUIRED: Every file listed in CLAUDE.md's Layer 3 table actually exists
- [ ] REQUIRED: No Layer 4 working artifacts (drafts, outputs) are stored in `_config/`
- [ ] REQUIRED: Each file is under 150 lines
- [ ] REQUIRED: Each file is written in plain English (no code, no binary formats)
- [ ] RECOMMENDED: Gate criteria defined in `_config/gate-criteria.md` if stages have GO/NO-GO decisions

## Layer 4 — Working Artifacts (stages/0N_*/output/)

- [ ] REQUIRED: `output/` folder exists inside each stage folder
- [ ] REQUIRED: `output/` is empty at scaffold time (populated during actual runs)
- [ ] REQUIRED: No Layer 3 reference material (stable rules) is stored in `output/`

## Folder Structure

- [ ] REQUIRED: Stage folders are numbered with zero-padded prefix (`01_`, `02_`, etc.)
- [ ] REQUIRED: Stage folder names use underscores, not hyphens (`01_gather` not `01-gather`)
- [ ] REQUIRED: `archive/` folder exists
- [ ] RECOMMENDED: `shared/` folder exists if any Layer 3 material spans multiple stages
- [ ] REQUIRED: Workflow is registered in the master `CLAUDE.md` Available Workflows table
- [ ] REQUIRED: Workflow is registered in the master `CONTEXT.md` routing table

## Internal Consistency

- [ ] REQUIRED: Every file referenced in any Inputs section actually exists
- [ ] REQUIRED: Every output file named in Outputs sections matches the workflow's naming conventions
- [ ] REQUIRED: No stage reads from a later stage's output folder
- [ ] REQUIRED: The stage count in CLAUDE.md matches the number of stage folders created
