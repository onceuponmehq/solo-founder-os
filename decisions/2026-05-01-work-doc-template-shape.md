---
date: 2026-05-01
category: template
status: superseded
revised_by: 2026-05-01-function-workflow-split.md
---

# Decision: Work-doc template shape

## Context

The OS framework was specified in `FRAMEWORK.md`. The first work doc (`acquisition-paid`) was drafted as a single md file with 9 sections (Triggers, Inputs, Steps, Outputs, Owner, Council, Escalation, Preauth, Edge cases). That shape was drafted before the OS contract was clear; reviews from two domain perspectives surfaced that the shape was missing the OS-binding layer entirely. The work doc treated itself as a self-contained runbook rather than something that wires into the framework's task lifecycle, verdicts, cycle buckets, and cross-category seams.

Locking the shape on doc 1 of 25 was foundational: any drift here gets copied 24 times.

## Decision

Every work doc uses 12 H2 sections in this order, with frontmatter:

```yaml
---
slug: <slug>
title: <one-line>
catalog_index: <01-25>
last_reviewed: YYYY-MM-DD
---
```

1. OS bindings (categories owned, labels, cycle buckets feeding it, executor agents, council shape)
2. Triggers
3. Inputs
4. Workflows (one first-class subsection per workflow with trigger / inputs / typical verdict / executor action / closure)
5. Verdict mapping (table)
6. Outputs
7. Cross-category seams
8. Council requirements
9. Escalation criteria
10. Preauthorizations
11. Edge cases / known failure modes
12. Closure / decision-log path

Plus three structural rules:

- Each workflow is its own first-class subsection. No compressed step lists.
- Open questions are never inline; always converted to tasks.
- Briefs and durable artifacts live under `wiki/<company>/`. Workflow definitions live under `oum-os/` (or your equivalent). Never mix.

Plus one task md schema change: add a `## Questions` section. Append-only. Used by the cofounder when an executor asks a question during execution.

## Why this shape

- **OS bindings up top** stops every doc from inventing its own glue. Agents (task-generator, pre-filter, council-orchestrator, briefer, team-lead, cofounder) can mechanically read the work doc and know how to run it.
- **Verdict mapping** is the bridge from domain workflow to OS plumbing. Without it, the pre-filter has nothing to look at when deciding council-vs-execute.
- **Cross-category seams** make handoffs explicit. Without the section, two docs claim the same task or leave a gap.
- **Workflows split** prevents the "Steps A-E" pattern that compresses five different triggers/verdicts/closures into one prose section.
- **Closure / decision-log path** gives every closed task a durable home. Without it, decisions live only in the task md and never aggregate.

## Sources / source-of-truth

- Locked template: `work/_template.md` (later superseded by the function/workflow split, see follow-up decision).
- Task md schema: `tasks/_template.md`.
- Reference implementation: the first work doc, restructured to match.

## Implications

- Remaining 24 work docs use this template as-is.
- The `## Questions` section on task md is the cofounder agent's append-only output target during execution.
- Any future change to this shape requires: explicit OS-architect proposal, founder approval, migration of all existing docs to the new shape (cost grows with N docs).

## Follow-ups

- This decision was revised the same evening (see `2026-05-01-function-workflow-split.md`). The single-file shape didn't hold for functions with many workflows. The intent of this decision (lock the shape before content) was preserved; the *file structure* changed to a three-tier folder layout.
