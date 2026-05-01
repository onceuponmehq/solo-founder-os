---
function: <function-slug>
workflow: <workflow-slug>
title: <one-line title>
typical_verdict: <execute-now | park-for-review | spec-then-park | backlog>
typical_executor: <teammate>
last_reviewed: YYYY-MM-DD
---

# <Function title>: <Workflow title>

<One paragraph: when this workflow fires, what success looks like, why it exists.>

---

## Triggers

What kicks tasks into this workflow.

| Trigger | Cadence | Notes |
|---|---|---|
| <event> | <when> | <one-line> |

---

## Inputs

What this workflow needs to do its job.

- **Daily data:** `<path>` (or "n/a")
- **Cycle data:** `<path>` (or "n/a")
- **MCPs:** `<list>`
- **Wiki:** `<paths>`
- **Prior tasks:** `<filter>` (e.g., "last 30 days, same workflow")

---

## Steps

The runbook for the executor. Numbered, concrete, idempotent where possible.

1. <step>
2. <step>
3. <step>
4. Log every action to the task md `## Execution log` with timestamp.

---

## Typical verdict

`<verdict>`

**Reasoning:** <one paragraph on why this verdict is the default for this workflow, and what conditions push it to a different verdict.>

---

## Council requirements

When tasks under this workflow need a council vs go straight to execute.

- **Spawn council** when: <condition>
- **Skip council** when: <condition>
- **Dynamic personas to add:** `<persona>` (on `<condition>`)

---

## Preauths

Standing approvals specific to this workflow. Lock with concrete numbers; never use placeholders past first lock.

- May `<action>` when `<condition>`.
- May `<action>` up to `<limit>`.
- May NOT `<action>` without Tushar approval.

---

## Escalation criteria

What triggers escalation to Tushar (via cofounder → team-lead → Telegram if urgent) when running this workflow.

- <condition>
- <condition>

---

## Edge cases / known failure modes

Failure modes specific to this workflow.

- **<failure mode>.** <how to handle, or where the runbook lives>
- **<failure mode>.** <handling>

---

## Closure

What gets written when a task in this workflow closes.

- **Task md `## Closure`:** <one-paragraph shape>
- **Decision log entry:** `wiki/onceuponme/decisions/<area>/<workflow>/<date>-<task-id>-<slug>.md` (or function-level path if low volume)
- **Wiki artifacts produced:** `<path>` (briefs, experiment writeups, etc.)
