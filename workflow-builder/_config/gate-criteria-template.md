# Gate Criteria Template
## Layer 3 Reference — Stable Across Runs

Copy this template to create `_config/gate-criteria.md` in the new workflow.
Define one gate section per stage boundary. Remove unused gates and guidance notes.

Gates are Layer 3 material — they live in `_config/`, not in stage contracts.
Stage contracts reference specific gate sections from this file in their Inputs.

---

```markdown
# Gate Criteria
## Layer 3 Reference — Stable Across Runs

---

## Gate 1: <Stage 1 Name> → <Stage 2 Name>

**GO** requires ALL of the following:
- [ ] <Specific, testable condition>
- [ ] <Specific, testable condition>

**NO-GO** if ANY of the following:
- <Specific, testable failure condition>
- <Specific, testable failure condition>

**On NO-GO:** <What to do — halt, alert operator, return to which stage, etc.>

---

## Gate 2: <Stage 2 Name> → <Stage 3 Name>

**GO** requires ALL of the following:
- [ ] <Specific, testable condition>

**NO-GO** if ANY of the following:
- <Specific, testable failure condition>

**On NO-GO:** <Recovery action>

---

## Gate N: <Stage N Name> → <Stage N+1 Name>

(Add one section per stage boundary that requires a formal GO/NO-GO decision.
 Not every boundary needs a gate — only add one where a failure to check
 would cause wasted work or bad output downstream.)

---

## Gate Decision Reference

| Defect type | Recovery action |
|---|---|
| <Defect category> | <Return to stage N / Halt / Alert operator> |
| <Defect category> | <Recovery action> |
```

---

## Writing Good Gate Criteria

**Make conditions testable.** A gate criterion must be something that can be checked
with a yes/no answer. Avoid:
- "Output is good quality" — not testable
- "Research is thorough" — not testable

Prefer:
- "All 8 required fields are populated in the output file" — testable
- "No [PENDING] items remain in required fields" — testable

**GO conditions are conjunctive — ALL must pass.**
**NO-GO conditions are disjunctive — ANY one triggers rejection.**

**Reference this file from stage contracts.** Each stage that checks a gate should
list this file in its Inputs section, specifying which gate section it reads.
Example:
```
- Layer 3 (reference): `../../_config/gate-criteria.md` — Gate 1 (entry) and Gate 2 (exit)
```
