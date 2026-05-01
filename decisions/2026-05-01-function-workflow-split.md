---
date: 2026-05-01
category: template
status: locked
---

# Decision: Function/workflow split: three-tier work taxonomy

## Context

A prior single-file-per-function shape (one md per work category, ~12 sections) was locked earlier the same day and superseded within hours. It failed when pressure-tested against functions with many workflows: accounting (~10), tech-platform (~10), tax-compliance (15+). One file per function would have run 800+ lines and stopped being scannable. Migration cost was low while only one function existed; deferring meant rewriting later.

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

- Adopters use `_template-function.md` + per-workflow `_template-workflow.md`.
- Future agents (briefer, team-lead, executor-router) read both function README and workflow file at dispatch time, mechanically from the task's `function:` + `workflow:` frontmatter.
- Future changes to this shape require migration of all existing functions; cost grows with N.
