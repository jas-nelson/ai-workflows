# Stage 3: Organize
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): `../01_gather/output/`
- Layer 4 (working): `../02_research/output/`
- Layer 3 (reference): `../../_config/deduction-rules.md`

## Process
Build a structured financial summary for the tax year. Organize into sections:
1. Income — list each income source and amount from the document log
2. Deductions — list each deduction with supporting document reference and amount
3. Credits — list any applicable credits identified in research
4. Open questions — consolidate all CPA flags from prior stages

Use actual figures from documents. Do not estimate. If a figure is unavailable,
mark it as [PENDING] and note what document it comes from.

Do not produce the final summary document here — that is stage 5.
This stage produces a structured data file that stage 4 will review.

## Outputs
- `<YYYY>-organized.md` -> `output/`
