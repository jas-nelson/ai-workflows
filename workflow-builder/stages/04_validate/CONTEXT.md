# Stage 4: Validate
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../03_scaffold/output/`
- Layer 3 (reference): `../../_config/icm-checklist.md`

## Process
Walk through every item in icm-checklist.md against the scaffold that was created.
For each checklist item, read the actual file it refers to and confirm the condition is met.
Do not evaluate from memory or from the scaffold log — read the files directly.

Record each item as PASS, FAIL, or N/A (with reason). For every FAIL:
- Identify the specific file and section that is missing or incorrect
- State what needs to be added or changed
- Classify as blocking (must fix before the workflow can be used) or non-blocking

Produce a go/no-go recommendation:
- GO: all REQUIRED items pass
- NO-GO: one or more REQUIRED items fail — list blocking items explicitly

If NO-GO: do not ask the user to fix issues manually. Return to stage 3 with a specific
remediation list and re-run scaffold for the failing items only.

## Outputs
- `<workflow-name>-validation.md` -> `output/`
  Contents: per-item checklist results, FAIL details with remediation steps,
  and a final GO / NO-GO recommendation.

## Verify
- Confirm every file listed in the scaffold log actually exists on disk.
- Confirm every Inputs path in every stage contract resolves to a real file.
- Confirm the new workflow appears in both the master CLAUDE.md and CONTEXT.md.
