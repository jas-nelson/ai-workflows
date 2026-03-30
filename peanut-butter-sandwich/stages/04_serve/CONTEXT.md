# Stage 4: Serve
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../03_quality-check/output/quality-check-output.md`
- Layer 3 (reference): `../../_config/gate-criteria.md` — Gate 3 section

## Process
Only proceed if quality-check-output.md shows a GO approval. If it shows NO-GO, halt.
Do not serve a sandwich that has not passed quality check.

Present the sandwich:
1. Confirm the sandwich is on the plate (not the cutting board or counter)
2. Orient the sandwich so the cut faces the recipient — presentation side forward
3. Deliver to the operator or intended recipient

This stage produces no physical artifact beyond the delivered sandwich.
Log the delivery as complete.

## Outputs
- `serve-output.md` -> `output/`
  Contents: delivery confirmation, timestamp, and any recipient notes.

## Verify
- Confirm quality-check-output.md shows GO per Gate 3 in gate-criteria.md before serving.
  A sandwich that did not pass quality check is not ready to serve, regardless of appearance.
