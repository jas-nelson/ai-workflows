# Taxes Workflow — Task Router
## Layer 1: Stage Routing

| If the task involves... | Go to stage |
|---|---|
| Listing, finding, or logging tax documents | `stages/01_gather/` |
| Looking up deductions, credits, or tax rules | `stages/02_research/` |
| Categorizing income/expenses, building a summary | `stages/03_organize/` |
| Checking completeness, flagging gaps, CPA prep | `stages/04_review/` |
| Producing the final tax summary document | `stages/05_output/` |

Read the identified stage's `CONTEXT.md` (Layer 2) to get the exact inputs and process.
Do not load files not listed in that stage's Inputs section.
