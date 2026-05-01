# Glossary

Words that mean specific things in this OS. Use them precisely.

## Architectural primitives

**Per-task council.** A small debate spawned for a specific task that requires judgment. Composed of fixed-core personas plus up to 2 task-specific dynamic ones. Emits a verdict. Output appended to the task md under `## Council`.

**Cycle.** A scheduled review window where the human reviews parked tasks and approves, edits, kills, or defers them. Most adopters run 3 cycles/day; the framework does not prescribe a count.

**Briefing.** The actual review session at a cycle. Driven by the briefer agent + the human. Produces decisions, which the briefer writes into task md frontmatter and moves files accordingly.

**Verdict.** One of `execute-now`, `park-for-review`, `spec-then-park`, `backlog`. Emitted by a council to indicate the next routing.

**Two-clock data.** Two independent fetchers: a daily fetcher (heavy snapshots once a day, before first cycle) and a cycle fetcher (live deltas at the start of each cycle). Each writes per-bucket files.

## Work taxonomy

**Function.** A category of recurring work. Top-level unit. Lives at `work/<function>/README.md`. Owns OS bindings, cross-category seams, function-wide preauths and escalations.

**Workflow.** One specific runbook within a function. Lives at `work/<function>/workflows/<workflow>.md`. Owns triggers, inputs, steps, typical verdict, workflow-specific preauths and escalations.

**Task.** One concrete instance of work. Lives at `tasks/<status>/<id>-<slug>.md`. References both `function:` and `workflow:` in frontmatter. Goes through the lifecycle: inbox → review/active → done/killed/backlog.

**Category.** A coarse `category:` field on every task md, drawn from a small enum defined in the implementation. Cross-cuts functions; useful for filtering. (Some adopters fold category into function 1:1; others keep them separate.)

**Label.** A cross-cutting tag (zero to three per task) drawn from a controlled taxonomy in the implementation. Examples: `urgent`, `blocking`, `experiment`, `vendor-x`.

## Components

**Task generator.** An agent that reads daily + cycle data + open tasks + captures and emits new task files into `tasks/inbox/`.

**Pre-filter.** An agent that decides whether a new task goes to `tasks/active/` directly or spawns a council.

**Council orchestrator.** An agent that spawns the council personas, runs the debate, emits a verdict, and writes the `## Council` section.

**Council persona.** A stable system prompt representing one perspective in the council. Five fixed personas in the default lineup: `customer-advocate`, `operator`, `risk`, `strategist`, `brand`. Plus up to 2 dynamic personas per task.

**Briefer.** An agent that drives the per-cycle review session: loads `tasks/review/`, walks the human through, captures decisions, moves files.

**Team-lead.** An orchestrator agent that runs after briefing closes. Schedules and dispatches active tasks, watches the batch, surfaces stuck items. Does NOT answer domain questions.

**Cofounder.** A question-answering agent spawned per active batch by team-lead. Answers executor questions in real time using a hard answer-vs-escalate contract. Logs Q+A to task md `## Questions`. Context resets between batches.

**Executor.** A domain agent that does the actual work for a task. Reads the task md, the function README, the workflow file, and the relevant data. Updates the task md `## Execution log` with every action.

**Executor router.** An agent that reads `tasks/active/` and dispatches each task to the right executor based on the `executor:` field.

**Decision logger.** An agent that writes durable summaries to `wiki/<company>/decisions/<area>/` from briefing outcomes and closed tasks.

**Monitor.** An agent that watches for stale tasks (e.g., review > 48h, active > 7d) and nudges the human via the configured notification channel.

## Lifecycle states (task status)

- `inbox`: newly created, awaiting pre-filter.
- `review`: parked for human review at next briefing.
- `active`: approved or auto-routed; executor is working on it.
- `done`: closed successfully. `## Closure` written.
- `killed`: explicitly killed by the human. `## Closure` written with reason.
- `backlog`: explicitly marked backlog by the human; not in current rotation.

## Contract terms

**Preauth.** A standing approval the executor has without pinging the cofounder or human. Lives at the workflow level (most often) or function level (rarely). Always specific: "may pause an ad set whose ROAS < X for N days."

**Escalation.** A trigger that pulls the human in via the cofounder → team-lead → notification channel path. Specific: "spend > 50% of daily budget within < 6 hours."

**Answer-vs-escalate contract.** The cofounder agent's load-bearing rule. Answer when the question is already written down. Escalate when the question is a new strategic call, an irreversible action above preauth, ambiguous, or in conflict with existing decisions.

**Cross-category seam.** A handoff point between two functions. Documented in the function README. Example: paid-acquisition emits content-production tasks for creative briefs.

## Storage

**Wiki.** Durable knowledge base. Decisions, frameworks, customer history, vendor terms, anything that compounds across sessions. Lives outside `oum-os/` (in your private knowledge repo).

**Decision log.** A subtree of the wiki at `wiki/<company>/decisions/<area>/`. Append-only. Each file: context, decision, why, sources, implications, follow-ups.

**Run-state.** A file like `oum-os/.state.json` (gitignored) tracking last-run timestamps, current cycle index, in-flight task IDs.

**Memory.** Claude Code's persistent project memory. Used for behavioral preferences and short-lived context. NOT for load-bearing decisions (those go to the decision log).

## Phrases worth precision

**"Tushar specifies and approves; agents execute."** The human is never the generator. They are the reviewer and decider. (Originating phrasing from OnceUponMe; the concept generalizes to any "founder" or "human reviewer" in the OS.)

**"Workflow definitions in oum-os/. Durable artifacts in wiki/."** A hard rule. Workflows are the runbook of how work happens. Artifacts (briefs, experiment writeups, decision logs) are the durable output. Don't mix them.

**"Context resets between batches."** Cofounder agent design choice. Forces every load-bearing fact into writing. If it's not in the task md, decision log, or framework, it doesn't exist.

**"Critical work needs the human; non-critical does not."** Where critical = irreversible OR high-impact OR novel-without-runbook.
