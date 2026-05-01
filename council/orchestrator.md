# Council Orchestrator

The orchestrator runs a per-task council. It spawns the fixed-core personas, optionally adds 1-2 dynamic personas relevant to the task, runs the debate, emits a verdict, and writes the `## Council` section back to the task md.

This file is the spec. Your private repo binds it to a real agent definition (e.g., `agents/council-orchestrator.md` with the system prompt + tools).

---

## When the orchestrator is invoked

The pre-filter routes a task to the orchestrator when:

- The task involves judgment (multiple defensible outcomes).
- The task hits any criticality criterion (irreversible, high-impact, or novel-without-runbook).
- The task has no clear runbook.

When in doubt, the pre-filter sends to council. Cheap to run; expensive to miss.

---

## Inputs

- **The task md.** Frontmatter (function, workflow, criticality, due, links) + `## Specification`.
- **The function README.** OS bindings, default council shape.
- **The workflow file** (if applicable). Workflow-specific council requirements.
- **Recent decisions.** From `wiki/<company>/decisions/<area>/`. Used for precedent.
- **Active queue context.** What other tasks are running (for scheduling-aware verdicts).

---

## Steps

1. **Load task + workflow context.** Read task md, function README, workflow file. Note council requirements and dynamic-persona triggers.
2. **Spawn fixed-core personas.** All 5 by default (`customer-advocate`, `operator`, `risk`, `strategist`, `brand`). Each receives the task md + workflow context.
3. **Spawn dynamic personas** (0-2). Selected based on workflow's `Council requirements` section and the task's specific content. Examples:
   - `compliance` for any regulatory or platform-policy concern.
   - `creative-director` for any brief-drafting task.
   - `competitor` for repositioning work.
   - `tax` for tax-specific calls.
4. **Run the debate.** Each persona produces:
   - Their reading of the task (what they see, what concerns them).
   - Their recommendation (act / park / draft a spec / backlog).
   - Their reasoning (one paragraph).
5. **Decide criticality.** Based on Principle 4 of the framework: critical if irreversible OR high-impact OR novel-without-runbook.
6. **Decide whether the human is needed.** Based on criticality + escalation criteria.
7. **Produce drafts** (if the verdict is `spec-then-park`): the council writes the spec the founder will review.
8. **Emit one of four verdicts:** `execute-now`, `park-for-review`, `spec-then-park`, `backlog`.
9. **Write `## Council` to the task md.** Format below.

---

## Output format (`## Council` section)

```markdown
## Council

- **Participants:** customer-advocate, operator, risk, strategist, brand, compliance (dynamic)
- **Debate summary:** <one paragraph capturing the main lines of disagreement and convergence>
- **Drafts and prep:** <links or inline content of any drafts/options/data the council produced>
- **Verdict:** <execute-now | park-for-review | spec-then-park | backlog>
- **Reasoning:** <one paragraph on why this verdict>
```

The orchestrator does not push live. Push happens only after either an `execute-now` verdict or human approval at briefing.

---

## Picking dynamic personas

Use the workflow's `Council requirements` section first. If a dynamic persona is named there, spawn it. Beyond that, use these triggers:

| Trigger | Add persona |
|---|---|
| Sensitive policy citation | `compliance` |
| Brief drafting or creative direction | `creative-director` |
| Competitor positioning, reposition vs market | `competitor` |
| Tax / regulatory question | `tax` |
| Vendor dispute or negotiation | `vendor` |
| Customer-data privacy concern | `privacy` |
| New market expansion | `market-expert` (e.g., `market-uae`) |

Hard cap: 2 dynamic personas per council. Beyond that, debates stop converging.

---

## Common verdicts and their reasoning

| Pattern | Typical verdict | Reasoning |
|---|---|---|
| Routine action within preauth, runbook-covered | `execute-now` | Reversible, low-impact, no judgment needed. |
| Spend / scale / new-campaign decision | `park-for-review` | Founder approves at briefing. |
| Creative direction needed | `spec-then-park` | Council drafts options, founder picks. |
| Customer concession exceeding precedent | `park-for-review` | Sets precedent; needs human nod. |
| Disapproval on first occurrence (no precedent) | `park-for-review` | Default in first 90 days. |
| Vendor change or new partner | `park-for-review` | Strategic call. |
| Internal cleanup, reversible refactor | `execute-now` | Within preauth, reversible. |

---

## Failure modes the orchestrator avoids

- **Personas converge too fast.** If all 5 personas vote the same way without surfacing the trade-off, the orchestrator should explicitly probe for the strongest counter-argument before emitting verdict.
- **Personas deadlock.** If 3+ personas disagree fundamentally, the orchestrator emits `park-for-review` regardless of the task's apparent simplicity, deadlock IS the signal that the human is needed.
- **Drift toward "always escalate."** If verdicts trend toward `park-for-review` for routine work, the orchestrator should flag this in the next briefing as a calibration question.
- **Drift toward "always execute."** If verdicts trend toward `execute-now` for novel work, the orchestrator should flag this too, the criticality criterion may be too generous.

---

## How orchestrator interacts with team-lead and cofounder

- **Pre-briefing:** orchestrator runs during cycle prep on tasks routed by pre-filter. It writes verdicts before the briefing starts. The briefer presents the parked queue to the human at the cycle.
- **Post-briefing:** orchestrator does NOT run during the active execution batch. That's the team-lead and cofounder's job. The cofounder may, when answering an executor question, surface a need for a fresh council debate; in that case, cofounder marks the task `blocked` and parks it for the next briefing where the orchestrator will run again.

The orchestrator is review-time. The cofounder is execution-time. Don't blur them.
