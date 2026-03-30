# Stage 2: Assemble
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../01_gather/output/gather-output.md`
- Layer 3 (reference): `../../_config/sandwich-spec.md`
- Layer 3 (reference): `../../_config/ingredients.md`
- Layer 3 (reference): `../../_config/gate-criteria.md` — Gate 1 (entry) and Gate 2 (exit) sections

## Process
Only proceed if gather-output.md shows a GO recommendation. If it shows NO-GO, halt and
return the operator to stage 1.

Assemble in this order — do not reorder steps:
1. Place both bread slices on the plate, interior faces up
2. Open the peanut butter jar; stir if oil has separated
3. Scoop approximately 2 tablespoons of peanut butter onto one slice
4. Spread to edge-to-edge coverage per the spec (3mm border, 3–4mm depth, no bare patches)
5. Apply peanut butter to one slice only — not both
6. Close the sandwich: place the bare slice on top, faces together
7. Cut per the preference defined in sandwich-spec.md

Do not add any ingredient not listed in ingredients.md.
Do not proceed to stage 3 until the sandwich is fully closed and cut.

## Outputs
- `assemble-output.md` -> `output/`
  Contents: log of each assembly step with confirmation it was completed, and any
  deviations from spec noted (e.g., peanut butter was low, required two scoops).

## Verify
- Confirm gather-output.md shows GO per Gate 1 in gate-criteria.md before beginning.
- Confirm all Gate 2 exit conditions are met before writing assemble-output.md.
