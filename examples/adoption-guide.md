# Adoption Guide

How to fork this OS for your own company. ~30 minutes to a working skeleton; weeks to fill it in.

## Decide first whether this fits

This OS is designed for:

- Sub-five-person teams with one human reviewer.
- A heavy AI-agent layer doing the doing.
- Recurring operational work across multiple domains (acquisition, support, fulfillment, finance, etc).
- Tools that have agent-callable APIs or MCPs (because executors need to actually do things).

It does NOT fit:

- Solo creative work without recurring ops.
- Pure consulting / pure services without ongoing ops.
- Big teams where humans do the doing and agents just assist.
- Domains where every action requires expert human review (e.g., medicine, law), the council/cofounder model assumes most work IS preauth-able.

If you're not sure, read [docs/why.md](../docs/why.md). The reasoning will tell you whether the model fits.

## Fork pattern

Two repos:

1. **Public framework repo** (this one). Read it. Don't fork-clone unless you intend to upstream improvements. Just reference it.
2. **Your private OS repo.** Where your live tasks, real numbers, customer data, and agent personalities live. Created from scratch using this repo as a guide.

Don't try to make your private repo a fork of this one. Your private repo will diverge fast (your domain, your tools, your house rules), and merging upstream changes will be painful. Just copy the files you need.

## Step-by-step (first day)

```bash
mkdir -p my-company-os/{work,tasks/{inbox,review,active,done,backlog},data/{daily,cycle},council/personas,agents,decisions}
cd my-company-os
git init
```

Copy these files verbatim from this repo:
- `FRAMEWORK.md` (the contract; never modify your local copy unless you intend to upstream)
- `tasks/_template.md`
- `data/daily/README.md`
- `data/cycle/README.md`
- `work/_template-function.md`
- `work/_template-workflow.md`
- `council/orchestrator.md`
- `council/personas/*.md` (all 5)

Write these files yourself, using this repo's versions as references:
- `IMPLEMENTATION.md` (your bindings: who's the founder, what cycles, what categories, what data buckets, what voice rules). Use [IMPLEMENTATION-REFERENCE.md](../IMPLEMENTATION-REFERENCE.md) as a template.
- `agents/cofounder.md` (start from this repo's version; bind the team roster, house rules, and escalation channel to your specifics).
- `work/INDEX.md` (the catalog of your functions; rename and adapt from this repo's INDEX).

Don't write yet:
- The 24 other functions and their workflows. Write them as you encounter them. Premature drafting wastes effort on shapes you'll change.
- The actual `team-lead` agent. It depends on your dispatch logic.
- Live tasks. Those land naturally as work shows up.

## Step-by-step (first week)

1. **Pick one function to start with.** The cheapest, lowest-stakes one. Often it's customer support (templated replies) or an analytics digest. Avoid starting with anything money-touching.
2. **Write the function README and 1-2 workflow files** for that function, using the templates.
3. **Wire one executor end-to-end.** Pick the domain teammate who owns that function. Define their agent (`agents/<role>.md`). Hook them up to whatever MCP they need.
4. **Run cycle-1 manually.** No briefer agent yet; you, the founder, read `tasks/review/` and approve / edit / kill / defer by hand. Move files between folders manually. Get a feel for the loop before automating it.
5. **Build skills incrementally.** First `task-create`, `task-update-status`, `task-list`. Then `briefing-load`. Then `decision-log-append`. Then `escalate-to-founder`.
6. **Build meta-agents incrementally.** `task-generator` first (it's the entry point). Then `pre-filter`. Then `council-orchestrator`. Then `briefer`. Then `team-lead`. Then `cofounder`.

You'll want to run the first real cycle within 2-3 weeks of starting, even if half the agents are still manual. The OS gets better fast once the loop is running and feeding back into itself.

## Step-by-step (first month)

- Add a second function. The shape from function 1 transfers; you'll write function 2 in half the time.
- Build the daily and cycle data fetchers for the buckets that matter most. Skip ones that don't (e.g., if you don't run paid ads yet, no `ads.md` bucket).
- Build the launchd / cron / scheduler that runs daily fetch + cycle prep before each briefing.
- Build the SessionStart hook that prints OS health when you open a session.
- Build the irreversible-action PreToolUse hook to force confirms.
- Set up the notification channel for escalations (Telegram, push, email, your choice).

By end of month one, you should have:
- 3-5 functions documented with at least one workflow each.
- Daily fetcher running.
- Cycle preparation running.
- One real cycle running per day (probably cycle-1 or cycle-2 of the eventual three).
- One executor pushing live within preauth.
- Decision log accreting at least a few entries per week.

## Common mistakes

- **Trying to write all 25 function docs upfront.** You don't know the shape yet. Write them as work shows up. The catalog is a roadmap, not a contract.
- **Skipping the manual phase.** "Let's build the briefer first" sounds efficient but you don't know what briefing should do until you've run a few manually. Manual cycles teach you the shape.
- **Building executors before preauths are locked.** Without preauth, every executor action requires the cofounder, which means either constant escalation or shadow-founder drift. Lock preauths before letting an executor run autonomously.
- **One agent doing everything.** The split between team-lead, cofounder, and executors is load-bearing. Resist the temptation to consolidate; you'll regret it.
- **Letting cofounder retain memory across batches.** This breaks the "everything in writing" invariant. Don't do it, no matter how convenient it seems.
- **Skipping the decision log.** "I'll write it later." You won't. Write the decision when you make it; the entry takes 5 minutes and saves hours of "wait, why did we...?" later.

## What to fork without modification

- The framework. Don't change `FRAMEWORK.md` in your private repo. If you need it to behave differently, it's probably not the right fit (or you should propose a PR upstream).
- The five fixed personas. Generic enough for most companies. Swap one if you genuinely need to (e.g., `community` instead of `brand` for an open-source project), but don't mutate them lightly.

## What to fork and customize

- IMPLEMENTATION (always; it's yours).
- The cofounder agent (start from generic, add your team roster + house rules).
- The work catalog (rename, drop, add as needed).
- The reference workflow files (they're a starting point; your shape will diverge).

## When to upstream

If you make a change that:
- Adds a section to a template that other adopters would benefit from.
- Surfaces a clarification or correction in `FRAMEWORK.md`.
- Generalizes a persona prompt.
- Adds a useful pattern to the cofounder's contract that doesn't bind to your specifics.

Then open a PR. See [CONTRIBUTING.md](../CONTRIBUTING.md). Include a decision-log entry with reasoning.

## Costs to budget

- **Architect time:** ~30-40 hours upfront, then ~5 hours/week ongoing for the first quarter as the OS evolves.
- **Tooling:** depends on your stack. If you're already in Claude Code, the marginal cost is small. If you're building MCPs from scratch for new platforms, budget per-MCP work.
- **Founder time:** ~3 cycles/day × 30-60 min/cycle = 1.5-3 hours/day. Should drop as preauths mature.

## Status check after 90 days

You're succeeding if:
- 5+ functions are documented and at least 2 are running on autopilot within preauth.
- The decision log has 30+ entries and you reference it during briefings.
- You spend less time generating, more time approving.
- The cofounder is escalating fewer than 5 questions per week to you (not because it's drifting, but because precedents accumulated).

You're struggling if:
- Tasks pile up in `tasks/review/` and never close.
- Cofounder escalates everything because preauths weren't locked.
- Domain executors keep going around the OS to ping you directly.
- The decision log is empty or stale.

If you're struggling, the fix is almost always: lock more preauths, write more decisions, trust the cofounder to apply them.
