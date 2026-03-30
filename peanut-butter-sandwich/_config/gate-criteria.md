# Gate Criteria
## Layer 3 Reference — Stable Across Runs

Defines the explicit GO / NO-GO conditions at each stage boundary.
These are the authoritative pass/fail rules. Stage contracts reference this file;
they do not redefine these criteria inline.

---

## Gate 1: Gather → Assemble

**GO** requires ALL of the following:
- [ ] Bread: at least 2 intact slices present, not stale, not moldy
- [ ] Peanut butter: jar present, not empty, lid openable
- [ ] Knife or spreader: present and clean
- [ ] Plate: present and clean

**NO-GO** if ANY of the following:
- Any required item is absent
- Bread is stale, moldy, or fewer than 2 intact slices available
- Peanut butter jar is empty or cannot be opened
- No spreading tool is available

**On NO-GO:** Halt. Log the blocking item(s) in gather-output.md. Do not proceed to stage 2.
Do not substitute unlisted items. Alert the operator.

---

## Gate 2: Assemble → Quality Check

**GO** requires ALL of the following:
- [ ] All 8 assembly steps in stage 2 are logged as completed
- [ ] No unapproved ingredients were added
- [ ] Peanut butter was applied to one slice only
- [ ] Sandwich is closed (both slices together, interior faces in)
- [ ] Sandwich is cut per preference in sandwich-spec.md

**NO-GO** if ANY of the following:
- Any assembly step was skipped or logged as failed
- An ingredient not in ingredients.md was used
- Peanut butter was applied to both slices
- Sandwich was not closed before this gate was checked
- Cut was not performed (unless "no cut" is the configured preference)

**On NO-GO:** Log the deviation in assemble-output.md. Return to stage 2 for rework
if the defect is correctable (e.g., wrong cut). Return to stage 1 if ingredients are
now compromised.

---

## Gate 3: Quality Check → Serve

**GO** requires ALL of the following:
- [ ] Every criterion in the quality-check checklist is marked PASS
- [ ] No failure conditions from sandwich-spec.md are present
- [ ] No deviations from assemble-output.md were left unresolved

**NO-GO** if ANY of the following:
- Any quality-check criterion is marked FAIL
- Any failure condition from sandwich-spec.md is present
- A deviation logged in assemble-output.md was not explicitly evaluated

**On NO-GO:** Issue a rejection report in quality-check-output.md identifying the specific
failed criterion and its likely cause. Do not proceed to stage 4. Determine if rework
(return to stage 2) or restart (return to stage 1) is appropriate based on defect type.

---

## Gate Decision Reference

| Defect type | Recovery action |
|---|---|
| Missing ingredient | Halt at stage 1, alert operator |
| Assembly deviation (correctable) | Rework in stage 2 |
| Assembly deviation (ingredient compromised) | Restart from stage 1 |
| Quality check failure (structural) | Rework in stage 2 |
| Quality check failure (ingredient) | Restart from stage 1 |
