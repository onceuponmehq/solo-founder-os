# solo-founder-os

An operating system for running a one-person company on AI agents.

Built and used at [OnceUponMe](https://github.com/onceuponmehq) to run real operations: paid acquisition, customer conversations, fulfillment, accounting, and the rest of what a one-person consumer company does in a day. The human reviews and approves; agents execute.

This repo is the framework, a reference implementation (paid acquisition), and the decision log explaining how the shape evolved. It is intended for adoption by other solo operators building agent-run companies.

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

- `FRAMEWORK.md` — the contract.
- `implementation-oum.md` — OnceUponMe's worked binding of the framework. One example.
- `docs/architecture.md` — the loop diagram and component map.
- `docs/why.md` — the reasoning behind the load-bearing decisions.
- `council/orchestrator.md` + `council/personas/*.md` — the council spec and five fixed-core personas.
- `agents/cofounder.md` — the cofounder agent contract.
- `work/INDEX.md` + `work/_template-*.md` — the function catalog and templates.
- `work/acquisition-paid/` — reference workflow set, fully worked.
- `tasks/_template.md`, `data/daily/`, `data/cycle/` — task schema and data layout conventions.
- `decisions/` — decisions about the OS itself, with reasoning.

## Quickstart

If you're skimming, read in this order:
1. [FRAMEWORK.md](FRAMEWORK.md) — the contract.
2. [docs/why.md](docs/why.md) — why the shape is what it is.
3. [work/acquisition-paid/README.md](work/acquisition-paid/README.md) — the worked example.
4. [agents/cofounder.md](agents/cofounder.md) — the most opinionated agent.

To adopt: don't fork-clone. Read this repo, then start your own private repo and copy in the templates, the framework, the cofounder contract, and the personas. Write your own implementation file (use [implementation-oum.md](implementation-oum.md) as a reference shape). Your repo will diverge fast; merging upstream will be painful.

## Status

Experimental. Running at OnceUponMe. Breaking changes likely until the OS has run a clean month. The `decisions/` folder records every shape change with reasoning, so a fork done today can replay history later.

## Open-source posture

Framework, templates, generic personas, the cofounder contract, and the reference implementation are MIT-licensed. Live tasks, real numbers, customer data, vendor specifics, agent personalities, and credentials stay private. This is the published shape, not the live runtime.

## License

MIT. See [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues welcome. PRs that propose changes to FRAMEWORK.md should include a decision-log entry under decisions/.
