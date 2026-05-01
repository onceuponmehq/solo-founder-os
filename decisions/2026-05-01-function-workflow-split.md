---
date: 2026-05-01
category: template
status: locked
revises: 2026-05-01-work-doc-template-shape.md
---

# Decision: Function/workflow split: three-tier work taxonomy

## Context

Earlier the same evening, a prior decision locked a single-file-per-function shape (12 H2 sections, one big md per work category). When pressure-tested against real functions, the shape didn't hold:

- A simple paid-acquisition function has ~5 workflows. Fits in one file at ~250 lines. Borderline OK.
- An accounting function has ~10 workflows (daily reconciliation, vendor bill ingestion, customer invoice issue, bank statement import, monthly recon, year-end audit, vendor payment runs, refund processing, tax input claim, TDS deduction). One file would be 800+ lines and unscannable.
- A tech-platform function has ~10 workflows (bug triage, deploy, MCP build, dependency upgrade, infra incident, perf regression, security audit, feature build, internal tooling, observability). Same problem.
- A tax-compliance function breaks into 15+ workflows (per-return shapes, recon, amendments, year-end, regulatory calendars). Impossible as one file.

The scaling concern surfaced within an hour of the prior lock. The migration cost while only one function was written was low; deferring would mean rewriting 25 functions later.

## Decision

Switch to a three-tier taxonomy: **function → workflow → task**.

### Filesystem

```
work/
├── INDEX.md
├── _template-function.md
├── _template-workflow.md
├── <function>/
│   ├── README.md
│   └── workflows/
│       ├── <workflow-1>.md
│       ├── <workflow-2>.md
│       └── ...
```

### Function README (8 sections)

1. OS bindings (categories owned, labels, cycle buckets, executor agents, default council shape)
2. Workflows index (table linking each workflow file)
3. Cross-category seams (function ↔ function)
4. Function-wide preauths (rare; most preauths live on workflows)
5. Function-wide escalation criteria (rare; most live on workflows)
6. Cross-workflow edge cases (failure modes spanning multiple workflows)
7. Closure / decision-log path

### Workflow file (9 sections)

1. Triggers
2. Inputs
3. Steps (the runbook)
4. Typical verdict + reasoning
5. Council requirements
6. Preauths (workflow-specific)
7. Escalation criteria (workflow-specific)
8. Edge cases (workflow-specific)
9. Closure (task md closure shape, decision log path, wiki artifacts)

### Task md additions

Tasks now reference both tiers:
```yaml
function: <function-slug>
workflow: <workflow-slug>
```

These let executor-router, briefer, and cofounder mechanically locate the relevant function README and workflow file at runtime.

## Why this shape (vs the single-file version)

- **Scalability.** Functions with 10-15 workflows fit cleanly. Adding a workflow = adding a file. Doesn't bloat the function README.
- **Workflow-level preauths.** Single-file preauths were function-wide, which is too coarse. "May pause an ad set within preauth" is daily-review-specific. "May launch a test ad set up to X per day" is experiment-specific. Workflow-level preauth blocks are what the executor actually needs at the moment of action.
- **Workflow-level decision logs.** Decisions accrete per-workflow, enabling pattern recognition per workflow without grep-pollution.
- **Mergeable.** Multiple agents touching different workflows in the same function don't collide.
- **Readable.** Every artifact stays small enough to read in 2 minutes.
- **Cheap migration.** Done while only one function existed. Migration cost grows linearly with N.

## Sources / source-of-truth

- Function template: `work/_template-function.md`
- Workflow template: `work/_template-workflow.md`
- Task md schema: `tasks/_template.md` (now with `function:` and `workflow:` fields)
- Reference function: `work/acquisition-paid/README.md` + `acquisition-paid/workflows/*.md`

## Implications

- The prior decision (single-file shape) is superseded by this one. The intent of that decision (lock the shape before content) still holds.
- Adopters use `_template-function.md` + per-workflow `_template-workflow.md`. The single-file template is removed.
- Cofounder agent already reads tasks and workflow files; no agent definition change needed (task md frontmatter changes are additive).
- Future agents (briefer, team-lead, executor-router) read both function README and workflow file at task dispatch time. The lookup is mechanical from the task's `function:` + `workflow:` frontmatter.
- Any future change to this shape requires: explicit OS-architect proposal, founder approval, migration of all existing functions (cost grows with N functions).

## Follow-ups

- The 24 remaining functions can be drafted in parallel by domain teammates. Each teammate copies the two templates and fills in their function + workflows.
- For high-volume workflows (e.g., daily reviews), per-workflow decision-log subpaths are introduced once a workflow exceeds ~20 entries.
