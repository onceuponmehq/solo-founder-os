# OS

A per-task council operating system for running a small company on AI agents.

Built and used at [OnceUponMe](https://github.com/onceuponmehq) to run real operations: paid acquisition, customer conversations, fulfillment, accounting, and the rest of what a sub-five-person company does in a day. The human reviews and approves; agents execute.

This repo is the framework, a reference implementation (paid acquisition), and the decision log explaining how the shape evolved. It is intended for adoption by other small teams building agent-run operations.

---

## What this is

Three architectural primitives:

1. **Per-task council.** Every task that needs judgment spawns a small debate of fixed personas plus task-specific ones. The council emits a verdict. The human reviews and approves at scheduled cycles.
2. **Two-clock data layer.** A daily fetcher pulls heavy snapshots once a day. A cycle fetcher pulls live deltas before each briefing. Per-bucket files, not merged. Source breakage is contained.
3. **N-cycle rhythm.** Cycles are scheduled review windows where the human approves parked work. Outside cycles, agents run within preauthorized limits.

A three-tier work taxonomy organizes everything: **function → workflow → task**. A function is a category of recurring work (paid acquisition, accounting, customer conversations, etc). A workflow is one specific runbook within a function (daily ad review, vendor bill ingestion, refund processing). A task is one concrete instance with a spec, council debate, execution log, and closure.

After briefing closes, two distinct meta-agents run the loop. A **team-lead** orchestrator schedules and dispatches active tasks. A **cofounder** answers domain questions from executors using a hard answer-vs-escalate contract. Domain executors do the work. Context resets between batches by design, durable state lives in writing.

## Why this exists

Generic startup operations advice assumes humans do the doing. We needed an OS that assumes agents do the doing and humans review and approve.

The framework is opinionated about three things and only three:
- Critical work needs the human; non-critical does not.
- Tasks are first-class. Cycles are review windows.
- The system is the artifact. Skills, agents, runbooks, and decision logs *are* the company. A new agent should be able to take over a domain by reading its repo.

Everything else is implementation choice.

## What's here

```
.
├── FRAMEWORK.md              The generic OS spec. The contract.
├── IMPLEMENTATION-REFERENCE.md  How a small company binds the framework. Worked example.
├── docs/
│   ├── architecture.md       Diagrams, mental model, component map.
│   ├── why.md                Reasoning behind the load-bearing decisions.
│   └── glossary.md           Function, workflow, task, council, verdict, briefing.
├── work/
│   ├── INDEX.md              Catalog of work functions for a typical small company.
│   ├── _template-function.md Function README template (8 sections).
│   ├── _template-workflow.md Workflow file template (9 sections).
│   └── acquisition-paid/     Reference implementation: paid customer acquisition.
│       ├── README.md
│       └── workflows/        5 workflows: daily review, creative refresh, experiment, budget pacing, disapproval.
├── tasks/
│   └── _template.md          Task md schema with frontmatter and 5 sections.
├── data/
│   ├── daily/README.md       Daily data layout convention.
│   └── cycle/README.md       Cycle data layout convention.
├── council/
│   ├── orchestrator.md       Generic spec for the council orchestrator.
│   └── personas/             Five fixed-core persona prompts.
├── agents/
│   └── cofounder.md          The cofounder agent: contract-bound question-answerer.
├── decisions/                Decisions about the OS itself. How the shape evolved.
└── examples/
    └── adoption-guide.md     How to fork this for your own company.
```

## Quickstart

If you're skimming:
- Read [FRAMEWORK.md](FRAMEWORK.md). It's the contract.
- Read [work/acquisition-paid/README.md](work/acquisition-paid/README.md). It's the most worked-out example.
- Read [agents/cofounder.md](agents/cofounder.md). It's the most opinionated agent.

If you're considering adopting this for your own company:
- Read [examples/adoption-guide.md](examples/adoption-guide.md).
- Fork the repo. Strip the reference implementation. Bind the framework to your team and tooling.

## Status

Experimental. Used in production at OnceUponMe. Breaking changes are likely until the OS has run for the first month without surprises. The decisions/ folder records every shape change with reasoning, so a fork done today can replay history later.

## Open-source posture

The framework, templates, generic personas, the cofounder agent prompt, and this reference implementation are MIT-licensed.

The private layer, live tasks, real numbers, customer data, vendor specifics, agent personalities, MCP tokens, stays in private repos. This is the published shape, not the live runtime.

## Why we publish this

Two reasons.

First, OnceUponMe runs almost entirely on AI agents. The OS is the artifact behind that. Publishing it is honest about how the company works.

Second, small teams building agent-run operations face the same shape of problem regardless of domain. Locking the load-bearing primitives once and sharing them is cheaper than every team rediscovering them.

## License

MIT. See [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues welcome. PRs that propose changes to FRAMEWORK.md should include a decision-log entry under decisions/.
