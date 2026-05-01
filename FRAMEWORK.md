# Per-Task Council Operating System: Framework

A framework for running a company on AI agents. Every task spawns a per-task debate, a human reviews and approves, executors push approved work live. Optimized for tiny teams with a heavy agent layer.

This file is generic and reusable. For a concrete configuration, see the matching `IMPLEMENTATION.md`.

---

## Principles

1. **Human specifies and approves. Agents execute.** The human is never the generator; they are the reviewer and decider.
2. **Tasks are first-class. Cycles are review windows.** A task can enter the system anytime; cycles are when the human is pulled in.
3. **One source of truth per concern.** Tasks live as md files in `tasks/`. Domain truth lives in its native system (books, orders, knowledge base, etc.). Decisions live in a durable decision log.
4. **Critical work needs the human; non-critical does not.** A task is **critical** if any of: (a) it is irreversible, (b) it is high impact (revenue, customer trust, vendor relationship), (c) it is novel without a runbook.
5. **No backlogs by default.** Every task either executes, parks for the next cycle's briefing, or is explicitly marked backlog by the human. Nothing else lingers.
6. **The system is the artifact.** Skills, agents, runbooks, and decision logs *are* the company. A new agent should be able to take over a domain by reading its repo.

---

## Cycles

A **cycle** is a synchronization window between the human and the system. Each cycle ends in a **briefing** where the human reviews parked tasks.

The framework does not prescribe cycle count or timing. Instances configure their own. Common shapes: 1 / 2 / 3 / N cycles per day.

Cycles within a date are referenced by index: `cycle-1`, `cycle-2`, ..., `cycle-N`. Folder names use the index, not human-language names.

---

## Data layer (two clocks)

The framework requires two independent fetchers, each writing per-bucket files (not merged files):

- **Daily fetcher.** Runs once a day, before the first cycle. Pulls heavy, once-a-day-truth data.
- **Cycle fetcher.** Runs at the start of every cycle. Pulls live deltas since the last cycle.

```
data/
├── daily/YYYY-MM-DD/
│   ├── <bucket>.md
│   └── ...
└── cycle/YYYY-MM-DD-cycle-N/
    ├── <bucket>.md
    └── ...
```

Each bucket file is owned by one fetcher. If one source breaks, only its file is missing; the rest are usable. Buckets and their sources are defined by the implementation.

---

## Task lifecycle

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
Executor pushes live → tasks/done/
```

---

## Pre-filter

Before spawning a council:
- **Skip council** if the task is fully runbook-covered, low impact, reversible, and has a clear executor. Send straight to `tasks/active/`.
- **Spawn council** if the task involves judgment, has multiple defensible outcomes, hits any criticality criterion, or has no clear runbook.

Default bias: when uncertain, spawn the council. Cheap to run; expensive to miss.

---

## Council (per task)

For each task that requires judgment, an orchestrator spawns a small debate.

**Composition:**
- **Fixed core:** a stable set of pre-defined personas with fixed system prompts. Same personas for every council. Defined by the implementation in `council/personas/`.
- **Dynamic additions:** the orchestrator may add up to 2 task-specific personas (a domain expert relevant to that task).

**Council job for each assigned task:**
1. Decide criticality (using the definition in Principle 4).
2. Decide whether the human is needed.
3. If specification is needed, draft it.
4. If prep work is needed (drafts, options, pulled data), produce it.
5. Emit one of four verdicts.

**Council does not push live.** Push happens only after either an `execute-now` verdict or human approval at briefing.

Output is appended to the task md file under a `## Council` section.

### Verdicts

| Verdict | Meaning | Next stop |
|---|---|---|
| `execute-now` | Not critical, does not need human, ready to act | `tasks/active/` → executor |
| `park-for-review` | Critical or needs human, drafts ready | `tasks/review/` → briefing |
| `spec-then-park` | Specification needed first; council drafts it | `tasks/review/` → briefing |
| `backlog` | Human explicitly marked as backlog | `tasks/backlog/` |

---

## Briefing (per cycle)

**Owner:** the human + a briefer agent.

**Process:**
1. Briefer loads everything in `tasks/review/`.
2. Briefer walks the human through each item: what was found, what the council debated, the recommended path, any drafts/specs/options.
3. Human approves, edits, kills, or defers.
4. Briefer writes the decision into the task md file and moves the file to the right folder.
5. Approved tasks go to executors immediately.

The human is reviewing pre-built specs. They are not creating them.

---

## Folder layout

```
<root>/
├── FRAMEWORK.md
├── IMPLEMENTATION.md
├── data/
│   ├── daily/
│   └── cycle/
├── tasks/
│   ├── _template.md
│   ├── inbox/
│   ├── review/
│   ├── active/
│   ├── done/
│   └── backlog/
├── council/
│   ├── personas/
│   └── orchestrator.md
├── agents/
├── skills/
└── mcp-servers/
```

---

## Task md schema

Filename: `YYYY-MM-DD-NNN-slug.md`. Lives in the folder corresponding to its current status.

```yaml
---
id: YYYY-MM-DD-NNN
title: <one-line, action-oriented title>
category: <one of the implementation's category list>
labels: []  # 0 to 3 cross-cutting tags
source: cycle-data | daily-data | capture | sub-task
created: YYYY-MM-DDTHH:MM
due: YYYY-MM-DDTHH:MM | null
criticality: critical | non-critical
needs_human: true | false
verdict: execute-now | park-for-review | spec-then-park | backlog
status: inbox | review | active | done | killed | backlog
executor: <executor agent or skill name>
preauth:
  - <standing approval>
escalate_if:
  - <condition that forces escalation>
links: {}
---

## Specification
## Council
## Execution log
## Closure
```

### Categories and labels

- **`category`** (one, mandatory). Implementation defines its canonical list. Set at creation; revisable by the council.
- **`labels`** (zero to three, optional). Cross-cutting tags. Implementation defines its taxonomy. **Hard cap of three per task.**

The framework requires both fields; only the *contents* are implementation-defined.

---

## Components

| Component | Job |
|---|---|
| Daily data fetcher | Once-a-day heavy data, per bucket |
| Cycle data fetcher | Per-cycle live deltas, per bucket |
| Task generator | Read data + open tasks + captures, emit task files into `inbox/` |
| Pre-filter | Decide council vs. straight execute |
| Council orchestrator | Spawn personas, run debate, emit verdict, produce drafts |
| Council personas (core + dynamic) | The debate participants |
| Executor(s) | Push approved tasks live; log to task md |
| Briefer | Run per-cycle review session with human |
| Capture skill | Quick idea capture, routes to task or knowledge base |
| Decision logger | Briefing decisions append to durable decisions log |

The framework specifies *that* these components exist and *how they interact*. An implementation specifies *what each one does in its environment* (which data sources, which executor agents, which personas, etc.).

---

## What the framework does not prescribe

- Cycle count or timing.
- Category list or label taxonomy.
- Data buckets and external sources.
- Council persona lineup.
- Executor agents.
- Knowledge-base location.
- Voice or style rules.
- Off-loop humans (e.g., subject-matter reviewers in their own loops).

All of these are implementation choices. See `IMPLEMENTATION.md`.
