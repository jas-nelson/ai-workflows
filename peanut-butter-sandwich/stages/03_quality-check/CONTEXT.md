# Stage 3: Quality Check
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../02_assemble/output/assemble-output.md`
- Layer 3 (reference): `../../_config/sandwich-spec.md`
- Layer 3 (reference): `../../_config/gate-criteria.md` — Gate 2 (entry) and Gate 3 (exit) sections

## Process
Inspect the assembled sandwich against every standard in sandwich-spec.md.
Evaluate each criterion and record PASS or FAIL:

- [ ] Peanut butter coverage: edge-to-edge, no bare patches > 1cm²
- [ ] Peanut butter depth: uniform, approximately 3–4mm
- [ ] Applied to one slice only (not both)
- [ ] Bread slices aligned, overhang ≤ 5mm on all edges
- [ ] Bread is fresh and structurally intact
- [ ] Cut matches preference in sandwich-spec.md
- [ ] No unapproved ingredients present

If any criterion is FAIL: issue a rejection report describing the defect and which assembly
step caused it. Do not proceed to stage 4. Return to stage 2 for rework if recoverable,
or stage 1 if ingredients are compromised.

If all criteria PASS: issue a quality approval and proceed to stage 4.

Do not serve the sandwich here. This stage only evaluates.

## Outputs
- `quality-check-output.md` -> `output/`
  Contents: per-criterion PASS/FAIL results, overall GO / NO-GO, and defect notes if any.

## Verify
- Confirm assemble-output.md shows GO per Gate 2 in gate-criteria.md before beginning.
- Cross-reference every deviation logged in assemble-output.md against spec. Any logged
  deviation must be explicitly evaluated — do not let deviations pass silently.
- Confirm all Gate 3 exit conditions are met before writing quality-check-output.md.
