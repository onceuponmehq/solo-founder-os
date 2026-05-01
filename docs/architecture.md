# Architecture

## The loop

```
Source (data, capture, sub-task)
   ↓
Task generator → emits task md into tasks/inbox/
   ↓
Pre-filter
   ├─ Obvious & non-critical → tasks/active/, executor pushes
   └─ Needs judgment → spawn council
                          ↓
                       Verdict:
                         execute-now      → tasks/active/, executor pushes
                         park-for-review  → tasks/review/, awaits briefing
                         spec-then-park   → council drafts spec, then tasks/review/
                         backlog          → tasks/backlog/ (only if human marks)
   ↓
Briefing (per cycle)
   ├─ Approve  → tasks/active/, executor pushes
   ├─ Edit     → tasks/review/ updated, executor pushes after edit
   ├─ Kill     → tasks/done/ with status: killed
   └─ Defer    → tasks/review/ stays for next cycle
   ↓
After briefing closes
   ├─ team-lead orchestrator dispatches active queue
   ├─ cofounder agent answers executor questions during the batch
   └─ executors push live, log to task md, write closure
   ↓
Executor pushes live → tasks/done/
   ↓
decision-logger archives durable summary to wiki/<company>/decisions/
```

## Component map

| Component | Job | Where it lives |
|---|---|---|
| Daily data fetcher | Once-a-day heavy data, per bucket | `agents/daily-data-fetcher.md` (your private repo) |
| Cycle data fetcher | Per-cycle live deltas, per bucket | `agents/cycle-data-fetcher.md` |
| Task generator | Read data + open tasks + captures, emit task files into `tasks/inbox/` | `agents/task-generator.md` |
| Pre-filter | Decide council vs straight-execute | `agents/pre-filter.md` |
| Council orchestrator | Spawn personas, run debate, emit verdict, produce drafts | `council/orchestrator.md` (this repo, generic) |
| Council personas | Debate participants (5 fixed core + up to 2 dynamic) | `council/personas/*.md` (this repo, generic) |
| Briefer | Run per-cycle review session with the human | `agents/briefer.md` |
| Team-lead | Schedule, dispatch, watch active batch, surface stuck tasks | `agents/team-lead.md` |
| Cofounder | Answer executor questions during a batch using answer-vs-escalate contract | `agents/cofounder.md` (this repo, generic) |
| Executor router | Read `tasks/active/`, dispatch to the right domain teammate | `agents/executor-router.md` |
| Domain executors | Do the work; update task md as they go | `agents/<domain>.md` per category |
| Decision logger | Append-only writes to `wiki/<company>/decisions/` from briefings and closures | `agents/decision-logger.md` |
| Capture skill | Quick idea capture, routes to task or knowledge base | `skills/capture-route` |
| Monitor | Watches for blocked / stale tasks, nudges the human | `agents/monitor.md` |

The framework specifies *that* these components exist and *how they interact*. The implementation specifies *what each does in your environment*.
