---
function: <function-slug>
workflow: <workflow-slug>
title: <one-line title>
typical_verdict: <execute-now | park-for-review | spec-then-park | backlog>
typical_executor: <teammate>
last_reviewed: YYYY-MM-DD
---

# <Function title>: <Workflow title>

<One paragraph: when this workflow fires, what success looks like.>

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| <event> | <when> | <one-line> |

---

## Inputs

- **Daily data:** `<path>` (or n/a)
- **Cycle data:** `<path>` (or n/a)
- **MCPs:** `<list>`
- **Wiki:** `<paths>`
- **Prior tasks:** `<filter>`

---

## Steps

The runbook for the executor. Concrete, idempotent where possible.

1. <step>
2. Log every action to the task md `## Execution log` with timestamp.

---

## Typical verdict

`<verdict>`

**Reasoning:** <one paragraph: why this is the default, what conditions push it elsewhere.>

---

## Council requirements

- **Spawn council** when: <condition>
- **Skip council** when: <condition>
- **Dynamic personas to add:** `<persona>` (on `<condition>`)

---

## Preauths

Lock concrete numbers; never use placeholders past first lock.

- May `<action>` when `<condition>`.
- May `<action>` up to `<limit>`.
- May NOT `<action>` without human approval.

---

## Escalation criteria

What triggers escalation when running this workflow.

- <condition>

---

## Edge cases / known failure modes

- **<failure mode>.** <handling>

---

## Closure

- **Task md `## Closure`:** <one-paragraph shape>
- **Decision log entry:** `wiki/<company>/decisions/<area>/<workflow>/<date>-<task-id>-<slug>.md`
- **Wiki artifacts produced:** `<path>` (briefs, experiment writeups, etc.)
