---
function: <slug-matching-INDEX>
title: <one-line title>
catalog_index: <01-25>
last_reviewed: YYYY-MM-DD
workflows:
  - <workflow-slug>
---

# Function NN: <title>

<One paragraph: what this function is, why it exists, what success looks like.>

---

## OS bindings

### Categories owned

- `<category-slug>`

### Labels routinely applied

- `<label>` when `<condition>`

### Cycle buckets feeding it

- daily: `<bucket>.md`
- cycle: `<bucket>.md`

### Executor agents

- Primary: `<teammate>`
- Peers: `<teammate>` for `<sub-area>`

### Default council shape

- Dominant fixed: `<persona>`, `<persona>`
- Dynamic adds: `<persona>` (when `<condition>`)

---

## Workflows

| # | Workflow | File | Typical verdict | Primary executor |
|---|---|---|---|---|
| 1 | <name> | `workflows/<slug>.md` | `<verdict>` | `<teammate>` |

---

## Cross-category seams

Where this function hands off to others. Without this, two functions claim the same task or leave a gap.

- **Emits to `<other-function>`** when `<condition>`.
- **Reads from `<other-function>`** for `<input>`.
- **Escalates to `<other-function>`** on `<trigger>`.

---

## Function-wide preauths

Standing approvals across all workflows. Most preauths live on individual workflows; only put it here if it's truly function-wide.

- May `<action>` when `<condition>`.

---

## Function-wide escalation criteria

Triggers that escalate regardless of workflow.

- <condition>

---

## Cross-workflow edge cases

Failure modes spanning multiple workflows.

- **<failure mode>.** <handling>

---

## Closure / decision-log path

- **Decision-log root:** `wiki/<company>/decisions/<area>/`
- **Per-workflow subpaths:** `wiki/<company>/decisions/<area>/<workflow>/` (use when one workflow's volume justifies it).
- **Filename pattern:** `YYYY-MM-DD-<task-id>-<slug>.md`
- **What gets archived:** for each closed task, one paragraph: what shipped, what changed, what to remember.
