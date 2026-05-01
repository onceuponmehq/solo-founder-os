---
id: YYYY-MM-DD-NNN
title: <one-line, action-oriented title>
function: <function-slug, matches a folder under oum-os/work/>
workflow: <workflow-slug, matches a file under oum-os/work/<function>/workflows/>
category: <one of the implementation's category list>
labels: []  # 0 to 3 cross-cutting tags, defined by the implementation
source: cycle-data | daily-data | capture | sub-task
created: YYYY-MM-DDTHH:MM
due: YYYY-MM-DDTHH:MM  # blank if no hard deadline
criticality: critical | non-critical
needs_human: true | false
verdict: execute-now | park-for-review | spec-then-park | backlog
status: inbox | review | active | done | killed | backlog
executor: <executor agent or skill name>
preauth:
  - <standing approval, e.g., "may offer expedited shipping at OUM cost up to Rs 200">
escalate_if:
  - <condition that forces escalation, e.g., "customer mentions legal action">
links:
  order: <oum-backend://orders/...>
  conversation: <whatsapp://chat/... | email://...>
  related_task: <YYYY-MM-DD-NNN>
---

## Specification

<What needs to happen, in plain language. Set by the task generator; refined by the council; finalized by Tushar at briefing.>

## Council

<Filled by the council orchestrator. Includes:>

- **Participants:** <fixed core + dynamic additions>
- **Debate summary:** <one paragraph capturing the main lines of disagreement and convergence>
- **Drafts and prep:** <links or inline content of any drafts/options/data the council produced>
- **Verdict:** <execute-now | park-for-review | spec-then-park | backlog>
- **Reasoning:** <one paragraph on why this verdict>

## Execution log

<Timestamped, append-only. Written by the executor.>

- `YYYY-MM-DDTHH:MM`, <action taken, outcome>

## Questions

<Append-only. Written by cofounder when an executor SendMessages a question during execution. Each entry uses this exact shape:>

### YYYY-MM-DDTHH:MM, <executor name>
Q: <verbatim question>
A: <cofounder's answer, or "ESCALATED" if escalated to Tushar>
Source: <where the answer is locked: preauth, wiki path, decision log entry, IMPLEMENTATION section, prior task md>

## Closure

<Filled when status moves to done or killed. One paragraph: what shipped, what changed in the world, what to remember next time.>
