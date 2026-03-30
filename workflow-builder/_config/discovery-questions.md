# Discovery Questions
## Layer 3 Reference — Stable Across Runs

These are the standard questions to work through in stage 1 (discover).
Every question must have a documented answer in the discovery output before moving to stage 2.
Mark any question as N/A with a brief reason if it genuinely does not apply.

---

## 1. Job-to-be-Done

- What is the primary goal of this workflow? (one sentence)
- What problem does it solve, or what outcome does it reliably produce?
- How often will it run? (one-off, daily, weekly, per-project, ad hoc)

## 2. Inputs

- What does this workflow consume at the start of a run?
  (user-provided text, uploaded files, data from another workflow, a URL, etc.)
- Where do those inputs come from?
- Are inputs consistent run-to-run (same shape every time) or variable?

## 3. Outputs

- What does this workflow produce at the end of a run?
  (a document, a folder of files, a plan, a summary, code, etc.)
- Who consumes the output? (the user, another workflow, an external system)
- What format should the output be in?

## 4. Stage Boundaries

- Where does human review naturally fit? (after research? after a draft? before publishing?)
- Are there points where the work fundamentally changes character?
  (e.g., gathering facts vs. synthesizing them vs. formatting them)
- Are there points where a wrong decision would make everything downstream wrong?
  (these are the strongest candidates for stage boundaries)

## 5. Layer 3 Reference Material

- What stable rules, preferences, or standards should apply across every run?
  (voice/tone, formatting standards, domain rules, quality criteria)
- Does any of this already exist as a file? If so, where?
- What would need to be written from scratch?

## 6. Skills and MCPs

- Does any stage need to access the web, external APIs, or external services?
- Are there existing Claude Code skills that apply? (e.g., humanizer, PDF, web search)
- Does anything need to run a local script rather than AI?

## 7. Scope Boundaries

- What does this workflow explicitly NOT handle?
  (be specific — vague scope leads to drift)
- Are there adjacent tasks that belong in a different existing workflow?
- Are there tasks that seem related but should be a separate new workflow?

## 8. Constraints

- Are there any hard rules the output must follow? (length, format, tone, compliance)
- Are there things the AI must never do within this workflow?
- Are there ordering dependencies that cannot be violated?
