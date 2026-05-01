# Why

The reasoning behind the load-bearing decisions.

## Why per-task council instead of always-on agents

Always-on agents accumulate context. They start to drift. They develop opinions that aren't grounded in any specific decision the human made. They become hard to debug because their reasoning is in their session, not in writing.

Per-task councils run fresh. Each task is its own debate, its own verdict, its own audit trail. The verdict and reasoning land in the task md. Context resets between tasks. Nothing carries over silently.

This is the same pattern as stateless functions vs long-running daemons. Stateless is easier to reason about, easier to scale, easier to recover when something breaks.

## Why three-tier work taxonomy (function → workflow → task)

A flat work-doc model breaks at the first complex function. A function like "accounting" has 10+ workflows (daily reconciliation, vendor bills, invoices, refunds, monthly close, GST filing, etc). Compressing them into one doc produces 800 lines of unscannable text.

The three-tier split:
- Each workflow is its own file (~100-200 lines). Scannable.
- Workflow-level preauths land where executors actually use them. The executor running "daily ad review" doesn't need to read all of paid-acquisition's preauths; they need this workflow's preauths.
- Adding a workflow is one new file, not a bloat-edit on a 1000-line function doc.
- Multiple agents can edit different workflows in the same function without merge conflicts.

## Why two-clock data (daily + cycle)

One clock isn't enough. Heavy data (yesterday's books, full ad performance, full shipping report) takes time and bandwidth to fetch. If you fetch it on every cycle, you waste both. If you fetch it once a day, mid-day cycles miss live changes.

Two clocks: one fetcher pulls heavy snapshots once a day, before the first cycle. Another fetcher pulls live deltas at the start of each cycle. Each fetcher writes per-bucket files, not merged ones, so partial failures degrade gracefully.

## Why cycles, not always-on

The human is the bottleneck. Every minute the human spends approving routine work is a minute not spent on the calls only the human can make. Cycles batch the human into 2-3 review windows per day; the rest of the day, agents act within preauth or park work for the next cycle.

Always-on review (Slack pings, dashboards) trains agents to interrupt. Cycles train agents to write, batch, and self-explain.

## Why team-lead and cofounder split

If one agent both orchestrates (schedules, dispatches, watches) and answers domain questions, two things go wrong. First, scheduling logic gets sloppy because it's competing with reasoning about specific tasks. Second, the agent's context fills up with the union of "what's running" and "what's been asked," which makes both jobs worse.

Splitting them:
- **team-lead** does pure mechanics. Its context is small and stable. It can run for hours without bloat.
- **cofounder** holds the strategic and operational context for one batch. Spawned at briefing close, killed at batch end. Context resets.

This also enforces a clean boundary: cofounder cannot dispatch (only team-lead can), team-lead cannot answer questions (only cofounder can). Neither can drift into the other's job.

## Why the cofounder agent has a hard answer-vs-escalate contract

If you don't lock this contract, the cofounder agent will start synthesizing new policies. It will make strategic calls that should have been a briefing decision. It will become a "shadow human", convenient in the short term, catastrophic for the OS in the long term.

The contract: cofounder answers when the answer is already written down (preauth, decision log, framework, work doc, prior task `## Questions`). Cofounder escalates when the question is a new strategic call, an irreversible action above preauth, or anything ambiguous that cannot be looked up.

This forces every meaningful decision into writing. Over time, the wiki accretes a corpus of decided cases, and the cofounder answers more and escalates less. But it never drifts toward "make it up."

## Why context resets between batches

If cofounder retains memory across batches, the same drift happens, slowly, but inevitably. The agent starts answering questions from "what we did yesterday" instead of "what's written down." When asked to justify, it can't, because the basis is in its own session, not in writing.

Forcing a context reset means every load-bearing fact must be written down (in task md `## Questions`, in the decision log, or in the work doc). Anything not written down is unverified and gets escalated. This is by design.

The cost: cofounder spends ~30 seconds at startup re-reading the active batch and recent decisions. Acceptable.

## Why the human reviews and never generates

If the human is the generator, the OS is just a fancy task list. The whole point is to flip the cost curve: a small human team can review pre-built specs faster than they can write them. Agents draft; humans approve.

This is also the only configuration that scales. A two-person team cannot generate the volume of operations a real revenue company produces. They can review it.

## Why "tasks first-class, cycles are review windows"

Tasks can land at any time, from data, from capture, from sub-tasks, from agent escalations. They don't wait for a cycle. The pre-filter routes them: obvious + non-critical to active, judgment-needed to council. The council emits a verdict. Only the verdicts that need a human go to a cycle.

If cycles were the entry point ("only file tasks at briefing"), the OS would back up. Real work doesn't wait.

## Why a decision log

Every load-bearing call lands in `wiki/<company>/decisions/<area>/`. One file per decision. Context, decision, why, sources, implications, follow-ups.

This is the substrate. When cofounder asks "is there a precedent for this customer concession?" the decision log answers. When the framework changes, a decision-log entry records why. When someone forks the OS in 18 months, they can replay the history of why each piece is shaped the way it is.

Without the decision log, every fork starts from zero. With it, forks start from informed.

## Why publishing this

Two reasons.

First, transparency about how a real revenue company runs on agents is the strongest version of the "agent-run operations" claim. The artifact backs the positioning.

Second, every small team building agent-run operations faces the same shape of problem. The load-bearing primitives (per-task council, two-clock data, function/workflow/task taxonomy, answer-vs-escalate contract) generalize across domains. Sharing them once is cheaper than every team rediscovering them.

## What the framework deliberately does NOT specify

- Cycle count or timing (1, 2, 3, N, your call).
- Category list or label taxonomy (your domain).
- Data buckets and external sources (your stack).
- Council persona lineup (5 is opinionated; you can swap).
- Executor agent count or shape (your team).
- Knowledge-base location (wiki, Notion, Obsidian, your call).
- Voice or style rules (your house style).
- Off-loop humans (your specialists).

All implementation choices. The framework provides the contract; the implementation provides the contents.
