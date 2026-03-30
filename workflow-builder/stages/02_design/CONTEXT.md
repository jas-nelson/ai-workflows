# Stage 2: Design
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../01_discover/output/`
- Layer 3 (reference): `../../_config/icm-checklist.md`
- Layer 3 (reference): `../../_config/stage-contract-template.md`

## Process
Using the discovery output, design the complete workflow structure. Produce three things:

1. **Stage map** — 2 to 5 stages. For each: a name, a folder name (`0N_<name>`), a one-line
   job description, and the human review point at its boundary. Justify any design with more
   than 4 stages. Fewer is better.

2. **Routing table** — maps task types to stages (the content of the new workflow's CONTEXT.md).

3. **Layer 3 inventory** — lists every `_config/` file the new workflow needs, with a one-line
   description of what each contains. Flag any that can be seeded now vs. filled later.
   Include whether gate-criteria.md is needed and which stage boundaries require formal gates.

Cross-check the design against icm-checklist.md. Every REQUIRED item must be satisfiable
by this design before proceeding to scaffold.

Do not create any folders or files here. That is stage 3's job.

## Outputs
- `<workflow-name>-design.md` -> `output/`
  Contents: stage map, routing table, Layer 3 inventory, and any open design decisions
  that need user confirmation before scaffolding begins.

## Verify
- Every stage in the design does exactly one job.
- No stage reads from a later stage's output.
- The design satisfies all REQUIRED items in icm-checklist.md.
- Flag any open decisions that require user input before stage 3 can proceed.
