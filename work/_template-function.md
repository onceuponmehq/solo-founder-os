---
function: <slug-matching-INDEX>
title: <one-line title>
catalog_index: <01-25>
last_reviewed: YYYY-MM-DD
workflows:
  - <workflow-slug>
  - <workflow-slug>
---

# Function NN: <title>

<One paragraph: what this function is, why it exists at OUM, what success looks like.>

---

## OS bindings

How this function binds to the OUM operating system. Read by task-generator, pre-filter, council-orchestrator, briefer, team-lead, cofounder, executor-router.

### Categories owned

Which IMPLEMENTATION.md categories appear on tasks under this function. Usually one; occasionally a primary plus a secondary.

- `<category-slug>`

### Labels routinely applied

Which labels (from the IMPLEMENTATION.md taxonomy, max 3 per task) typically show up on tasks here.

- `<label>`, when applied

### Cycle buckets feeding it

Which `data/daily/` and `data/cycle/` buckets are this function's inputs.

- daily: `<bucket>.md`
- cycle: `<bucket>.md`

### Executor agents

Which domain teammate(s) execute tasks under this function. Primary plus any peers used for cross-domain steps.

- Primary: `<teammate>`
- Peers: `<teammate>` for `<sub-area>`

### Default council shape

Default fixed-five mix for this function. Workflows can override.

- Dominant fixed: `<persona>`, `<persona>`
- Dynamic adds: `<persona>` (when `<condition>`)

---

## Workflows

One-line index of every workflow under this function. Each links to its file. Order: most-frequent first.

| # | Workflow | File | Typical verdict | Primary executor |
|---|---|---|---|---|
| 1 | <name> | `workflows/<slug>.md` | `<verdict>` | `<teammate>` |
| 2 | <name> | `workflows/<slug>.md` | `<verdict>` | `<teammate>` |

---

## Cross-category seams

Which other functions this binds to. Where handoffs happen. Without this, two functions claim the same task or leave a gap.

- **Emits to `<other-function>`** when `<condition>`. Example: "Emits a `function=content-production` task with the brief attached."
- **Reads from `<other-function>`** for `<input>`. Example: "Reads CAC truth from `analytics`."
- **Escalates to `<other-function>`** on `<trigger>`. Example: "Any child-likeness disapproval escalates to `risk-crisis`."
- **Hands off to `<other-function>`** on `<cadence>`. Example: "Quarterly retro emits a task with `function=strategy-positioning`."

---

## Function-wide preauths

Standing approvals that apply across all workflows in this function. Most preauths live on individual workflows; only put it here if it's truly function-wide.

- May `<action>` when `<condition>`.
- May NOT `<action>` without Tushar approval.

---

## Function-wide escalation criteria

Triggers that escalate to Tushar regardless of which workflow surfaced the issue. Most escalations live on individual workflows; only put it here if it's truly function-wide.

- <condition>

---

## Cross-workflow edge cases

Failure modes that span multiple workflows in this function. Workflow-specific edge cases live in the workflow file.

- **<failure mode>.** <how to handle>

---

## Closure / decision-log path

Where closed tasks under this function archive their summary.

- **Decision-log root:** `wiki/onceuponme/decisions/<area>/`
- **Per-workflow subpaths:** `wiki/onceuponme/decisions/<area>/<workflow>/` (optional; use when one workflow has high volume).
- **Filename pattern:** `YYYY-MM-DD-<task-id>-<slug>.md`
- **What gets archived:** for each closed task, one paragraph: what shipped, what changed, what to remember.
