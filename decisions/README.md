# Decisions

Append-only log of decisions about the OS itself. Every load-bearing change to `FRAMEWORK.md`, the templates, the persona prompts, the cofounder contract, or any other published artifact lands here with reasoning.

## Why this folder

Three reasons:

1. **Forks know why.** A team adopting this OS in 18 months can read the decisions and understand why each piece is shaped the way it is. Without this, every fork starts from zero. With it, forks start from informed.
2. **Reversibility has a record.** When a future change reverses a current decision, the prior entry is still there. No silent overwrites. The new entry references the old.
3. **Contributors land cleanly.** PRs that touch load-bearing artifacts come with a decision-log entry. The entry IS the rationale; reviewers don't have to reverse-engineer it.

Decisions specific to a private company implementation (e.g., "we locked our paid-acquisition budget at X") do NOT live here. Those go in the company's private wiki under `wiki/<company>/decisions/`. This folder is only for decisions about the published OS itself.

## Entry format

Filename: `YYYY-MM-DD-<short-slug>.md`.

```yaml
---
date: YYYY-MM-DD
category: framework | template | persona | cofounder | data-layer | misc
status: locked | revised | superseded
revises: <prior-decision-filename>     # if applicable
revised_by: <newer-decision-filename>  # if applicable
---

# Decision: <short title>

## Context
<what triggered this decision; what was the prior state>

## Decision
<what was decided, in concrete terms>

## Why this shape
<reasoning; alternatives considered; what trade-offs were accepted>

## Sources / source-of-truth
<which files now reflect this decision>

## Implications
<what this change means for forks, for adopters, for future decisions>

## Follow-ups
<any open work that this decision triggers>
```

## Reading the log

To understand the current shape of any artifact, read the latest decision affecting it.

To understand how the shape evolved, read the entries chronologically. The decisions tell a story, each one explains why one thing changed and what that closed off or opened up.
