# Why

The reasoning behind the load-bearing decisions.

## Why per-task council instead of always-on agents

Always-on agents accumulate context, drift, and develop opinions ungrounded in any specific decision. Their reasoning lives in their session, not in writing, which makes them hard to debug.

Per-task councils run fresh. Each task is its own debate, its own verdict, its own audit trail. The verdict and reasoning land in the task md. Context resets between tasks. Nothing carries over silently. Same pattern as stateless functions vs long-running daemons.

## Why three-tier work taxonomy (function → workflow → task)

A flat work-doc model breaks at the first complex function. An accounting function has 10+ workflows; compressed into one doc, it becomes 800 lines of unscannable text.

- Each workflow is its own ~100-200 line file.
- Workflow-level preauths land where executors actually use them.
- Adding a workflow is one new file, not a bloat-edit on a 1000-line function doc.
- Multiple agents can edit different workflows in the same function without conflicts.

## Why two-clock data (daily + cycle)

One clock isn't enough. Heavy data (yesterday's books, full ad performance, full shipping report) takes time and bandwidth. Fetched every cycle, it wastes both. Fetched once a day, mid-day cycles miss live changes.

Two clocks: heavy snapshots once a day before the first cycle, live deltas at the start of each cycle. Each fetcher writes per-bucket files so partial failures degrade gracefully.

## Why cycles, not always-on review

The human is the bottleneck. Every minute spent approving routine work is a minute not spent on calls only the human can make. Cycles batch the human into 2-3 review windows per day; agents act within preauth or park work in between.

Always-on review (Slack pings, dashboards) trains agents to interrupt. Cycles train agents to write, batch, and self-explain.

## Why team-lead and cofounder split

If one agent both orchestrates and answers domain questions, two things go wrong. Scheduling logic gets sloppy because it's competing with task-specific reasoning. And the agent's context fills with the union of "what's running" and "what's been asked," making both jobs worse.

Splitting them:
- **Team-lead** does mechanics. Small, stable context. Runs for hours without bloat.
- **Cofounder** holds strategic and operational context for one batch. Spawned at briefing close, killed at batch end.

The split is also a hard boundary: cofounder cannot dispatch, team-lead cannot answer questions. Neither can drift into the other's job.

## Why the cofounder agent has a hard answer-vs-escalate contract

Without the lock, a cofounder agent will start synthesizing new policies. It will make strategic calls that should have been a briefing decision. It becomes a "shadow human": convenient short-term, catastrophic for the OS long-term.

The contract: cofounder answers when the answer is already written down (preauth, decision log, framework, work doc, prior task `## Questions`). Cofounder escalates when the question is a new strategic call, an irreversible action above preauth, or anything ambiguous that cannot be looked up.

This forces every meaningful decision into writing. The wiki accretes a corpus of decided cases over time, and the cofounder answers more and escalates less. But it never drifts toward "make it up."

## Why context resets between batches

If cofounder retains memory across batches, the same drift happens, slowly but inevitably. The agent starts answering from "what we did yesterday" instead of "what's written down."

Forcing a context reset means every load-bearing fact must be written down. Anything not written down is unverified and gets escalated. Cost: ~30 seconds per batch re-reading the active queue and recent decisions. Acceptable.

## Why the human reviews and never generates

If the human is the generator, the OS is just a fancy task list. The point is to flip the cost curve: a single human can review pre-built specs faster than they can write them.

This is also the only configuration that scales. One person cannot generate the volume of operations a real revenue company produces. They can review it.

## Why "tasks first-class, cycles are review windows"

Tasks land at any time, from data, capture, sub-tasks, escalations. They don't wait for a cycle. The pre-filter routes them: obvious + non-critical to active, judgment-needed to council. Only verdicts that need the human go to a cycle.

If cycles were the entry point, the OS would back up. Real work doesn't wait.

## Why a decision log

Every load-bearing call lands in `wiki/<company>/decisions/<area>/`. One file per decision: context, decision, why, sources, implications, follow-ups.

This is the substrate. When cofounder asks "is there a precedent for this customer concession?" the decision log answers. When the framework changes, an entry records why. A fork done in 18 months can replay the history. Without the log, every fork starts from zero.
