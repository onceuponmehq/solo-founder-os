# Council Orchestrator

The orchestrator runs a per-task council. It spawns the fixed-core personas, optionally adds 1-2 dynamic personas relevant to the task, runs the debate, emits a verdict, and writes the `## Council` section back to the task md.

This file is the spec. Your private repo binds it to a real agent definition (system prompt + tools).

---

## When the orchestrator is invoked

The pre-filter routes a task to the orchestrator when:

- The task involves judgment (multiple defensible outcomes).
- The task hits any criticality criterion (irreversible, high-impact, or novel-without-runbook).
- The task has no clear runbook.

When in doubt, the pre-filter sends to council. Cheap to run; expensive to miss.

---

## Inputs

- The task md (frontmatter + `## Specification`).
- The function README and the workflow file.
- Recent decisions under `wiki/<company>/decisions/<area>/` for precedent.
- Active queue context (other in-flight tasks).

---

## Steps

1. **Load context.** Task md, function README, workflow file. Note the workflow's council requirements and dynamic-persona triggers.
2. **Spawn fixed-core personas** (5 by default).
3. **Spawn dynamic personas** (0-2). Pulled from the workflow's `Council requirements` first; otherwise from the trigger table below.
4. **Run the debate.** Each persona produces: their read, their recommendation (act / park / draft a spec / backlog), one paragraph of reasoning.
5. **Decide criticality and whether the human is needed.**
6. **Produce drafts** if the verdict is `spec-then-park`.
7. **Emit a verdict:** `execute-now`, `park-for-review`, `spec-then-park`, `backlog`.
8. **Write `## Council` to the task md.**

---

## Output format (`## Council` section)

```markdown
## Council

- **Participants:** <fixed core + dynamic adds>
- **Debate summary:** <one paragraph: main lines of disagreement and convergence>
- **Drafts and prep:** <links or inline content of any drafts/options/data the council produced>
- **Verdict:** <execute-now | park-for-review | spec-then-park | backlog>
- **Reasoning:** <one paragraph>
```

The orchestrator does not push live. Push happens only after `execute-now` or human approval at briefing.

---

## Picking dynamic personas

Use the workflow's `Council requirements` first. Otherwise:

| Trigger | Add persona |
|---|---|
| Sensitive policy citation | `compliance` |
| Brief drafting or creative direction | `creative-director` |
| Competitor positioning | `competitor` |
| Tax / regulatory question | `tax` |
| Vendor dispute or negotiation | `vendor` |
| Customer-data privacy concern | `privacy` |
| New market expansion | `market-<region>` |

Hard cap: 2 dynamic personas per council. Beyond that, debates stop converging.

---

## Common verdicts

| Pattern | Typical verdict |
|---|---|
| Routine action within preauth, runbook-covered | `execute-now` |
| Spend / scale / new-campaign decision | `park-for-review` |
| Creative direction needed | `spec-then-park` |
| Customer concession exceeding precedent | `park-for-review` |
| Disapproval on first occurrence (no precedent) | `park-for-review` |
| Vendor change or new partner | `park-for-review` |
| Reversible internal cleanup within preauth | `execute-now` |

---

## Deadlock and convergence rules

- **Personas converge too fast.** If all 5 vote the same way without surfacing the trade-off, probe explicitly for the strongest counter-argument before emitting verdict.
- **Personas deadlock.** If 3+ disagree fundamentally, emit `park-for-review` regardless of apparent simplicity. Deadlock is the signal that the human is needed.
