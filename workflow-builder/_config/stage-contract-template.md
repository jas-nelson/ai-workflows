# Stage Contract Template
## Layer 3 Reference — Stable Across Runs

Copy this template for each stage contract. Fill in every section.
Delete the guidance notes (lines in parentheses) before saving the final file.
Target: 200–500 tokens per completed contract.

---

```markdown
# Stage N: <Name>
## Layer 2: Stage Contract

## Inputs
- Layer 4 (working): <relative path to previous stage output/ or user-provided file>
- Layer 3 (reference): <relative path to _config/ or references/ file>
- Layer 3 (reference): <additional reference file — add as many lines as needed>

(Label every input as either Layer 3 or Layer 4. This is not optional.
 Layer 3 = stable reference material that doesn't change between runs.
 Layer 4 = working artifacts specific to this run.
 If a stage has no Layer 4 input, it is the first stage — it reads from the user directly.)

## Process
<Plain English. One job only. Two to five sentences is usually enough.>
<State what the stage reads, what it does, and what it must not do.>
<Explicitly name anything this stage must defer to the next stage.>

(Checklist for a good Process section:
 - Does exactly one thing
 - Names what it reads
 - Names what it must not do / defer
 - Contains no ambiguous imperatives like "handle appropriately")

## Outputs
- `<filename-per-naming-conventions>.md` -> `output/`

(Name the output file explicitly. It must match the workflow's naming conventions.
 If the stage produces multiple files, list each on its own line.)

## Verify (include only if this stage must cross-check earlier outputs)
- Check that output is consistent with: <path to earlier stage output>
- Flag if: <specific, testable inconsistency criterion>

(Verify is optional but strongly recommended for any stage where drift from
 an earlier decision would cause failures downstream. Be specific — "verify
 tone is consistent" is not testable. "Flag if word count exceeds 500" is.)
```
