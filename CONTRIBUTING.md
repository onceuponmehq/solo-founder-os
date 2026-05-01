# Contributing

This OS is published as a working artifact, not a polished open-source project. Contributions are welcome, but please read this short guide first.

## Issues

Open an issue for:
- Genuine ambiguity in the framework spec.
- A pattern your adoption surfaced that should be promoted to a framework rule.
- A reference-implementation gap (e.g., a workflow shape that is common across small teams and missing here).
- Bugs or contradictions in the docs.

Don't open issues for:
- "Add support for X tool." This OS is tool-agnostic on purpose. Bind your own tooling in your private implementation.
- "Why don't you do Y?" Read [docs/why.md](docs/why.md) first.

## Pull requests

PRs land more reliably when they:

1. **Touch a small surface.** Edit one file or one tightly-related cluster. Big sweeping rewrites are unlikely to be accepted.
2. **Include a decision-log entry under `decisions/`** if the change touches `FRAMEWORK.md`, the templates, the cofounder contract, or any other load-bearing artifact. The entry explains *why* the change is correct, what alternatives were considered, and what the implications are. Format: see existing entries.
3. **Preserve the shape.** This OS is opinionated. New sections, new tiers, new verdicts, those need decision-log justification. Wording cleanups, typo fixes, broken-link repairs land easily.
4. **Avoid OnceUponMe specifics.** This is the published framework. Do not bind it to OUM's particular tooling, vendors, or numbers. The reference implementation is illustrative, not authoritative.
5. **Match the voice.** Plain, specific, concrete. No marketing fluff. No em dashes; restructure with commas, periods, parens, colons. House rule.

## Forking for your own company

You don't need to ask permission. The MIT license covers it. The fork pattern we suggest is in [examples/adoption-guide.md](examples/adoption-guide.md). If you'd like to upstream a generic improvement that came from your fork, follow the PR rules above.

## What lives where

- **Framework changes:** PR to `FRAMEWORK.md` + entry in `decisions/`.
- **Template changes:** PR to `work/_template-*.md` or `tasks/_template.md` + entry in `decisions/`.
- **Reference-implementation changes:** PR to `work/acquisition-paid/`. No decision-log entry needed unless the change reflects a framework-level pattern.
- **Doc improvements:** PR to `docs/` or `README.md`. No decision-log entry needed.
- **Persona prompt changes:** PR to `council/personas/`. Decision-log entry needed if mandate changes.
- **Cofounder agent changes:** PR to `agents/cofounder.md` + entry in `decisions/`. The cofounder contract is load-bearing.

## Reviewer

PRs are reviewed by the OS architect at OnceUponMe. Expect a few days of latency.
