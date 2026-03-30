# Interpretable Context Methodology (ICM) — Reference Summary

Based on: *"Interpretable Context Methodology: Folder Structure as Agent Architecture"*
Van Clief & McDermott, Eduba / University of Edinburgh (arXiv:2603.16021, March 2026)

---

## What ICM Is

ICM replaces framework-level AI orchestration (LangChain, AutoGen, CrewAI, etc.) with
**filesystem structure**. For sequential workflows where a human reviews output at each step,
a folder hierarchy does the same coordination work as an orchestration framework — with no
code to maintain, no server to deploy, and no developer needed for day-to-day operation.

> "The folder structure replaces the framework. One agent reads different context at each
> stage rather than multiple agents coordinating through code."

ICM is best suited for workflows that are:
- **Sequential** — step 2 follows step 1
- **Reviewable** — a human should check each step's output
- **Repeatable** — the same pipeline runs again with different input

---

## The Five Design Principles

**1. One stage, one job.**
Each stage handles exactly one step. A stage that fetches data does not also filter it.
Each reads a defined input, transforms it, and writes a defined output.

**2. Plain text as the interface.**
Stages communicate through markdown and JSON files only. No binary formats, no databases,
no proprietary serialization. Any tool that reads text can participate. Any human can inspect
or edit any artifact.

**3. Layered context loading.**
Agents load only the context needed for the current stage. Less irrelevant context means
better model performance. This is prevention, not compression — the architecture avoids the
problem rather than treating it after the fact.

**4. Every output is an edit surface.**
The intermediate output of each stage is a file a human can open, read, edit, and save before
the next stage runs. The next stage reads whatever the human left there.

**5. Configure the factory, not the product.**
A workspace is set up once with preferences, style, and structural decisions. Each pipeline run
produces a new deliverable using the same configuration.

---

## The Five-Layer Context Hierarchy

Each layer answers one question. A model at any given stage loads only the layers it needs.

| Layer | File / Location | Question answered | Target size |
|---|---|---|---|
| **0** | `CLAUDE.md` | "Where am I?" | ~800 tokens |
| **1** | `CONTEXT.md` | "Where do I go?" | ~300 tokens |
| **2** | `stages/0N_*/CONTEXT.md` | "What do I do?" | 200–500 tokens |
| **3** | `_config/`, `references/` | "What rules apply?" | 500–2k tokens |
| **4** | `stages/0N_*/output/` | "What am I working with?" | varies |

**Layers 0–2** are structural (routing and identity).
**Layers 3–4** are content.

---

## Layer 3 vs. Layer 4 — The Critical Distinction

This is the most important architectural detail in ICM.

| | Layer 3: Reference — *the factory* | Layer 4: Working artifacts — *the product* |
|---|---|---|
| Changes between runs | No | Yes |
| Example files | `voice.md`, `conventions.md`, `style-guide.md` | `research-output.md`, `draft-v1.md` |
| Model should | Internalize as constraints | Process as input |
| Configured during | Workspace setup (once) | Pipeline execution (each run) |
| Folder location | `_config/`, `shared/`, `references/` | `output/` |

Mixing Layer 3 and Layer 4 in an undifferentiated context forces the model to sort them.
Separating them in the folder structure means the model receives already-organized context —
what constrains it versus what it should act on.

---

## Standard Workspace Shape

```
workspace/
├── CLAUDE.md              ← Layer 0: identity
├── CONTEXT.md             ← Layer 1: task routing
├── _config/               ← Layer 3: workspace-wide stable reference
├── shared/                ← Layer 3: reference shared across stages
├── archive/               ← completed runs
└── stages/
    ├── 01_name/
    │   ├── CONTEXT.md     ← Layer 2: stage contract
    │   ├── references/    ← Layer 3: stage-specific reference (stable)
    │   └── output/        ← Layer 4: working artifacts from this stage
    └── 02_name/
        ├── CONTEXT.md
        ├── references/
        └── output/
```

Folder **numbering encodes execution order**. To reorder stages, rename folders.
No code changes required.

---

## Stage Contract Format

Every `stages/0N_<name>/CONTEXT.md` follows this structure:

```markdown
# Stage N: <Name>

## Inputs
- Layer 4 (working): <path to previous stage output or user source>
- Layer 3 (reference): <path to _config/ or references/ file>

## Process
<Plain English. One job. Does not do the next stage's job.>

## Outputs
- <filename>.md -> output/

## Verify (optional)
- Check that output is consistent with: <earlier stage output>
- Flag if: <specific inconsistency criterion>
```

The `Inputs` table is the scoping mechanism. It makes context selection explicit, editable,
and auditable. Without it, the model either loads everything or guesses.

---

## Why Token Discipline Matters

Research (Liu et al., "Lost in the Middle") shows LLMs perform significantly worse when
relevant information is buried in long contexts. More irrelevant material = worse performance
on what matters.

| Approach | Tokens in context | What's irrelevant |
|---|---|---|
| ICM (per stage) | ~2,000–8,000 | Nothing — only stage-relevant files loaded |
| Monolithic (all at once) | ~30,000–50,000 | Instructions for other stages, prior outputs, unrelated reference |

ICM's architecture avoids the problem by construction. Each stage receives only what it needs.

---

## Stage Handoffs and Human Review Gates

```
Stage 1       Review        Stage 2       Review        Stage N
output/  ──► [human edit] ──► output/  ──► [human edit] ──► output/
```

- Each stage writes to its own `output/` folder
- A human reviews (and optionally edits) before the next stage runs
- The next stage reads whatever is in the output folder — including human edits
- If the output needs rework, re-run the stage; the next stage is unaffected

Practitioner data shows a **U-shaped intervention pattern**:
- Heavy editing at Stage 1 (directional — narrowing from possibilities to a specific angle)
- Light editing at middle stages (constrained by anchors from both sides)
- Heavy editing at the final stage (alignment — verifying output matches earlier decisions)

---

## The Edit-Source Principle

When editing a stage's output, distinguish:

**One-off fix** (creative judgment, unique to this run) → edit the output directly. Correct.

**Recurring pattern** (same edit appearing across multiple runs) → edit the source:
- Tone always drifts → update `_config/voice.md`
- Output always too long → add constraint to stage `CONTEXT.md`
- Structure always wrong → update the references template

> "Editing the output fixes this run. Editing the source fixes every future run."

Recurring output edits are debugging signals pointing to fixable source-level problems.

---

## ICM vs. Multi-Agent Frameworks

| Dimension | Framework approach | ICM approach |
|---|---|---|
| Change stage order | Edit orchestration code, redeploy | Rename/reorder folders |
| Modify a prompt | Edit agent config in code | Edit a markdown file |
| Add/remove a stage | Write new agent class, update orchestrator | Add or delete a folder |
| Inspect intermediate state | Add logging, build dashboard | Open the folder, read the files |
| Hand off to another person | Document environment, dependencies, setup | Copy the folder |
| Who can make changes | Developer | Anyone with a text editor |
| Error recovery | Built-in retry, fallback, exception handling | Manual re-run of failed stage |
| Conditional branching | Programmatic routing based on agent output | Human decides between stages |
| Concurrent execution | Native parallel agent coordination | Sequential by design |
| External service integration | Programmatic API calls, auth management | Local scripts or MCP connections |

ICM trades framework flexibility for portability, inspectability, and editability.
That tradeoff is the point.

---

## Where ICM Works Well

- Sequential, multi-step workflows with human review at each stage
- Workflows that repeat regularly with different input (weekly reports, tax prep, content pipelines)
- Teams where non-developers need to modify workflow behavior
- Any context where intermediate outputs must be auditable or inspectable

## Where ICM Does Not Work

- **Real-time multi-agent collaboration** — agents communicating dynamically in tight loops require message-passing infrastructure ICM doesn't provide
- **High-concurrency systems** — ICM is local-first; scaling to many simultaneous users requires infrastructure it was designed to avoid
- **Complex automated branching** — a human can branch between stages based on output, but automated mid-pipeline branching requires scripting that moves ICM toward being a framework

---

## MCP and Skills Integration

ICM is complementary to Anthropic's Model Context Protocol (MCP), not a replacement.

- **MCP** solves the integration problem: how models access external tools and services
- **ICM** solves the orchestration problem: how context is structured and delivered across stages

An ICM stage can use MCP connections to access external services. The stage's folder structure
determines what context the agent receives when doing so. Load tool definitions only in the
stage that needs them — loading all tool definitions upfront slows agents and increases cost.

---

## Portability

A workspace is a folder. It can be:
- Copied to another machine
- Committed to Git (every prompt edit, stage output, and config change is diffable)
- Zipped and emailed
- Synced through any cloud storage

No server to configure. No environment to replicate. No deployment step.
The workspace definition is the system.
