# Claude Workflows

A master workspace for AI-assisted workflows, structured using **Interpretable Context
Methodology (ICM)** — a approach to AI orchestration that replaces framework-level
complexity with filesystem structure.

Each workflow is a self-contained folder. No servers, no deployment, no code required
to run or modify a workflow. Everything is plain markdown files.

---

## How It Works

ICM organizes context into five layers that answer one question each:

| Layer | File | Question |
|---|---|---|
| 0 — Identity | `CLAUDE.md` | Where am I? |
| 1 — Routing | `CONTEXT.md` | Where do I go? |
| 2 — Stage contract | `stages/0N_*/CONTEXT.md` | What do I do? |
| 3 — Reference | `_config/`, `references/` | What rules apply? |
| 4 — Working artifacts | `stages/0N_*/output/` | What am I working with? |

At any given stage, the AI loads only what that stage needs — keeping context focused
and output quality high.

---

## Workflows

| Folder | Purpose |
|---|---|
| [`taxes/`](taxes/) | Annual tax prep — document tracking, deduction research, CPA-ready summary |
| [`workflow-builder/`](workflow-builder/) | Bootstraps new ICM-compliant workflow folders |
| [`peanut-butter-sandwich/`](peanut-butter-sandwich/) | Canonical trivial ICM example — for understanding structure |

---

## Creating a New Workflow

Navigate to the `workflow-builder/` workflow and say:

> "I want to build a new workflow for [purpose]."

The builder runs four stages — discover, design, scaffold, validate — and produces a
complete, ready-to-use ICM workspace.

Alternatively, refer to the Bootstrap Protocol in [`CLAUDE.md`](CLAUDE.md) to scaffold
manually.

---

## Reference

- [`CLAUDE.md`](CLAUDE.md) — master workspace identity, bootstrap protocol, global naming conventions
- [`CONTEXT.md`](CONTEXT.md) — top-level workflow routing table
- [`ICM-REFERENCE.md`](ICM-REFERENCE.md) — full summary of ICM principles, layer definitions, and design patterns

ICM is based on *"Interpretable Context Methodology: Folder Structure as Agent Architecture"*
by Van Clief & McDermott (arXiv:2603.16021, 2026).

---

## Repository Structure

```
claude-workflows/
├── CLAUDE.md                    ← Layer 0: identity
├── CONTEXT.md                   ← Layer 1: routing
├── ICM-REFERENCE.md             ← methodology reference
├── README.md
├── taxes/                       ← tax prep workflow
├── workflow-builder/            ← scaffolding tool
└── peanut-butter-sandwich/      ← reference example
```

Each workflow follows the same internal shape:

```
workflow/
├── CLAUDE.md                    ← identity & stage map (L0)
├── CONTEXT.md                   ← stage routing (L1)
├── _config/                     ← stable reference (L3)
├── archive/                     ← completed runs
└── stages/
    └── 01_name/
        ├── CONTEXT.md           ← stage contract (L2)
        ├── references/          ← stage reference (L3)
        └── output/              ← working artifacts (L4)
```
