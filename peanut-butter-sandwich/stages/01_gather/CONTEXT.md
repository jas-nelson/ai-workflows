# Stage 1: Gather
## Layer 2: Stage Contract

## Inputs
- Layer 3 (reference): `../../_config/ingredients.md`
- Layer 3 (reference): `../../_config/gate-criteria.md` — Gate 1 section

## Process
Verify every required ingredient and tool from the ingredients list is present and in
acceptable condition. Check each item:
- Bread: present, not stale, not moldy, at least 2 intact slices
- Peanut butter: jar present, not empty, lid can be opened
- Knife/spreader: present and clean
- Plate: present and clean

If any required item is missing or unacceptable: halt. Log the missing item and do not
proceed to stage 2. Do not improvise substitutions not listed in ingredients.md.

If all items pass: log the confirmed inventory and proceed.

Do not open any jars or touch any ingredients here. This stage only verifies presence.
Assembly happens in stage 2.

## Outputs
- `gather-output.md` -> `output/`
  Contents: checklist of each item with status (READY / MISSING / UNACCEPTABLE) and a
  GO / NO-GO determination per the Gate 1 criteria in gate-criteria.md.
