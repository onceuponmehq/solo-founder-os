# Architecture

The mental model in one diagram, then the component map.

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
| Council personas (core + dynamic) | The debate participants | `council/personas/*.md` (this repo, generic) |
| Briefer | Run per-cycle review session with the human | `agents/briefer.md` |
| **Team-lead** | Orchestrator: schedule, dispatch, watch active batch, surface stuck tasks | `agents/team-lead.md` |
| **Cofounder** | Question-answerer: spawned per batch, answers executor questions using answer-vs-escalate contract | `agents/cofounder.md` (this repo, generic) |
| Executor router | Reads `tasks/active/`, dispatches to the right domain teammate | `agents/executor-router.md` |
| Domain executors | Do the actual work; update task md as they go | `agents/<domain>.md` per category |
| Decision logger | Append-only writes to `wiki/<company>/decisions/` from briefing outcomes and closed tasks | `agents/decision-logger.md` |
| Capture skill | Quick idea capture, routes to task or knowledge base | `skills/capture-route` |
| Monitor | Watches for blocked / stale tasks, nudges human | `agents/monitor.md` |

The framework specifies *that* these components exist and *how they interact*. Your implementation specifies *what each one does in your environment* (which data sources, which executor agents, which personas, etc).

## Two-clock data layer

```
data/
├── daily/YYYY-MM-DD/
│   ├── <bucket>.md         ← one file per source
│   └── ...
└── cycle/YYYY-MM-DD-cycle-N/
    ├── <bucket>.md         ← one file per source
    └── ...
```

**Why per-bucket files instead of one merged file:** if one source breaks, only its file is missing. The rest are still usable. Merged files mean a single source failure brings down the whole cycle.

## Three-tier work taxonomy

```
function → workflow → task
```

- **Function:** a category of recurring work. Lives at `work/<function>/README.md`. Owns OS bindings, cross-category seams, function-wide rules.
- **Workflow:** one specific runbook within a function. Lives at `work/<function>/workflows/<workflow>.md`. Owns triggers, inputs, steps, typical verdict, workflow-specific preauths.
- **Task:** one concrete instance. Lives at `tasks/<status>/<id>-<slug>.md`. Frontmatter references both `function:` and `workflow:` so the executor can locate the runbook mechanically.

The split scales. A function with 15 workflows has 15 small files instead of one 800-line file. Adding a workflow is one new file, not a bloat-edit on the function doc.

## Cycle = review window, not work-day

Cycles are scheduled times when the human pulls in to review parked work. Outside cycles, agents run within preauthorized limits, they don't wait for a cycle to act, they wait for a cycle when the action needs human judgment.

Default cadence: 3 cycles/day. Common alternatives: 1, 2, or N. Pick what matches your real schedule and the cadence of your data sources.

## Verdicts (the four)

| Verdict | Meaning | Next stop |
|---|---|---|
| `execute-now` | Not critical, does not need human, ready to act | `tasks/active/` → executor |
| `park-for-review` | Critical or needs human, drafts ready | `tasks/review/` → briefing |
| `spec-then-park` | Specification needed first; council drafts it | `tasks/review/` → briefing |
| `backlog` | Human explicitly marked as backlog | `tasks/backlog/` |

Council does not push live. Push happens only after either an `execute-now` verdict or human approval at briefing.
