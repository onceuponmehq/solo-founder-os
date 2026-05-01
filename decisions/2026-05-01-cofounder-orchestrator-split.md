---
date: 2026-05-01
category: cofounder
status: locked
---

# Decision: Orchestrator/cofounder split (post-briefing execution model)

## Context

After the briefing closes, there is a window where the system runs without the human. Tasks are marked `active`; executors begin work; some get stuck and need answers. The original sketch had a single agent handling both orchestration (scheduling, dispatching, watching) and answering domain questions from executors.

When pressure-tested, two failures appeared:

1. The agent's context filled up with the union of "what's running" and "what's been asked," which made both jobs worse. Scheduling logic got sloppy because it was competing with reasoning about specific tasks.
2. There was no boundary preventing the agent from drifting into a "shadow founder", making strategic calls because executors needed answers and the human wasn't around. Convenient short-term, catastrophic long-term.

## Decision

Split the post-briefing model into two distinct meta-agents:

- **`team-lead`** (orchestrator): mechanics only. Schedules, dispatches, watches batch progress, surfaces stuck tasks, marks tasks done as executors close them. Does NOT answer domain questions.
- **`cofounder`** (question-answerer): spawned per active batch by team-lead. Reads active queue + recent decisions + IMPLEMENTATION at startup. Answers executor questions in real time using a hard answer-vs-escalate contract. Logs Q+A to task md `## Questions`. Escalates to the founder via the configured notification channel only when the contract requires. Context resets between batches by design.

Domain executors do the actual work and update task md as they go. They ask cofounder, not the founder, when stuck.

## Why this shape

- **Cleaner concerns.** Team-lead is mechanical; its context is small and stable. Cofounder is judgment-bound; its context is larger but resets per batch.
- **Hard boundary.** Cofounder cannot dispatch (only team-lead can), team-lead cannot answer questions (only cofounder can). Neither can drift into the other's job.
- **Forces decisions into writing.** Cofounder's context resets between batches, so anything load-bearing must live in task md `## Questions`, the decision log, or the work doc. The cofounder cannot "just remember" what was decided yesterday.
- **Pre-empts shadow-founder drift.** Cofounder operates against a hard answer-vs-escalate contract. Anything not already written down gets escalated, never improvised.

## Sources / source-of-truth

- `agents/cofounder.md`, the agent definition and contract.
- `docs/architecture.md`, the loop diagram and component map.
- `docs/why.md`, the reasoning behind the split.

## Implications

- Adopters need both a `team-lead` agent and a `cofounder` agent. The cofounder definition is published in this repo as the reference; team-lead is implementation-specific (it depends on the company's task structure and dispatch logic).
- The `## Questions` section on task md is the cofounder's append-only output target.
- A `wiki/<company>/decisions/_cofounder-batch-log.md` file is the cofounder's per-batch summary trail.

## Follow-ups

- Build the team-lead agent in your private repo. Bind it to your company's executor-router, monitor, and notification channel.
- Build the `escalate-to-founder` skill (or equivalent) that cofounder uses for time-critical escalations.
- Lock the answer-vs-escalate contract for your domain. The published version is generic; your IMPLEMENTATION should reference any company-specific escalation triggers (regulated content, named sensitive categories, etc.).
