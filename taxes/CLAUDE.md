# Taxes Workflow
## Layer 0: Workflow Identity

Annual tax preparation for Jason — tracking documents, researching deductions,
organizing financials, and producing a clean summary ready for filing or a CPA handoff.

**Read next:** `CONTEXT.md` (Layer 1) — routes the current task to the correct stage.

---

## Stages

| # | Folder | Job |
|---|---|---|
| 1 | `stages/01_gather/` | Collect and log all relevant tax documents |
| 2 | `stages/02_research/` | Research deductions, credits, and filing requirements |
| 3 | `stages/03_organize/` | Categorize income and expenses into a structured summary |
| 4 | `stages/04_review/` | Verify completeness, flag gaps, prepare CPA notes |
| 5 | `stages/05_output/` | Produce final tax summary document |

## Layer 3 Reference (Stable Across Runs)

| File | Contents |
|---|---|
| `_config/document-checklist.md` | Master list of expected tax documents |
| `_config/deduction-rules.md` | Deduction categories being tracked and their rules |

## Naming Conventions

| File type | Pattern | Example |
|---|---|---|
| Year summary | `<YYYY>-tax-summary.md` | `2025-tax-summary.md` |
| Document log | `<YYYY>-documents.md` | `2025-documents.md` |
| Research note | `<topic>-research.md` | `home-office-research.md` |
| Stage output | `<stage>-output.md` | `gather-output.md` |

## Out of Scope

- Actual tax filing — this workflow prepares for filing, it does not file
- Legal tax advice — flag questions for a CPA, do not resolve them here
- General financial planning — use the `business/` workflow for that
