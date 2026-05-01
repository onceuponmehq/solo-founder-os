---
function: acquisition-paid
workflow: disapproval-handling
title: Ad-platform disapproval handling
typical_verdict: park-for-review
typical_executor: paid-acquisition-lead
last_reviewed: 2026-05-01
---

# Paid acquisition: Disapproval handling

When the ad platform flags an ad with a policy strike, pause the affected ads immediately, then decide: known-false-positive auto-appeal, or human review. Default is human review for the first 90 days because there is no logged precedent yet. Any sensitive-policy citation (child likeness, psychological claim, sensitive personal data) escalates to `risk-crisis` immediately, regardless of how few ads it touches.

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| Ad-platform event poll detects disapproval | Continuous (event-driven) | Primary trigger. |
| Daily review surfaces a paused ad whose disapproval reason wasn't yet caught by the poller | Daily | Backup trigger. |
| Account-level warning from ad platform | Event-driven | Always escalates regardless of % affected. |

---

## Inputs

- **Disapproval notice:** ad ID, policy citation, snapshot of the creative.
- **Prior disapproval history:** all closed disapproval-handling tasks; the count of "false positive after appeal" outcomes for the same policy citation.
- **Brand rules:** house voice, sensitive-policy rules.
- **Specialist framework:** `wiki/<company>/<area>/<framework>/` for sensitive-policy reads.
- **MCPs:** ad-platform (pause + appeal).

---

## Steps

1. On disapproval event, immediately pause the affected ad(s) via ad-platform MCP. Log timestamp.
2. Read the policy citation. Check whether it's a sensitive-policy category (child likeness, psychological claim, sensitive personal data, deceptive practice).
3. **If yes (any of those):** escalate to `risk-crisis` (#22) immediately, regardless of # of ads affected. Log escalation in task md, mark task `status: blocked`, move to `tasks/review/` with label `escalation`. Stop here for this workflow.
4. **If no:** check prior disapproval history for the same policy citation:
   - If we have ≥ 3 successful appeals on this citation AND we're past day-90 of the OS running: `verdict=execute-now`, auto-appeal via ad-platform MCP.
   - Otherwise: `verdict=park-for-review`. Cofounder reviews; founder approves at next briefing.
5. If approved appeal succeeds: re-enable the ad, log re-enable.
6. If appeal fails: archive the creative, add to "do not run" blocklist, log learning.
7. Pattern check: if disapprovals on this citation are rising (>3 in 7 days), escalate even if individual cases are clear.

---

## Typical verdict

`park-for-review`

**Reasoning:** Disapprovals are irreversible at the account-reputation level (each disapproval damages account standing). They're high-impact (revenue + brand). Until logged precedent exists, every disapproval is novel by definition. Default `needs_human: true` for the first 90 days; revisit only after 30 disapprovals are logged. The verdict shifts to `execute-now` only for clear false-positive patterns with documented precedent.

---

## Council requirements

- **Spawn council** for: every disapproval in first 90 days (no exceptions); any disapproval citing sensitive-policy categories (council runs alongside risk-crisis escalation, not instead of); any disapproval pattern (>3 same-citation in 7 days).
- **Skip council** for: known-false-positive auto-appeal after 3+ successful precedents AND past day-90.
- **Dynamic personas to add:** `compliance` (always), `risk` (heavier weight than usual fixed-five), `creative-director` (when the disapproval suggests the creative itself needs revision).

---

## Preauths

Lock concrete autonomy levels before any auto-appeal is allowed. Indicative shape post-lock:

- May **pause** affected ads immediately on disapproval detection (no preauth needed; safety reflex).
- May **NOT** auto-appeal in first 90 days. After 90 days: may auto-appeal only when the policy citation has ≥ 3 successful prior appeals on file.
- May **archive** creatives that fail appeals to a "do not run" blocklist.
- May **NOT** unilaterally re-enable an ad post-disapproval without an approved appeal verdict.

---

## Escalation criteria

- **Always escalate (no threshold):** disapproval citing child likeness, psychological claim, sensitive-personal-data, identity claim, deceptive practice on a child-targeted product.
- Disapproval affecting > 25% of running ads (account-pattern signal).
- Account-level warning from ad platform.
- Disapproval pattern: >3 same-citation in 7 days.
- Repeat disapproval on the same creative after a successful appeal (suggests platform is re-flagging; account-reputation risk).

---

## Edge cases / known failure modes

- **Cascade disapproval.** One disapproved creative can trigger a sweep of similar creatives. Always check whether the disapproval is isolated or pattern.
- **Stale disapproval data.** Some platforms' UIs show "approved" while the ad is actually disabled at delivery. Trust delivery status, not approval status.
- **Appeal fatigue.** Repeated appeals on the same account hurt standing. Don't appeal everything; archive low-value creatives instead.
- **Sensitive-category false-pass.** A draft can still trigger platform policy even when it looks safe. Whenever in doubt, treat as sensitive and escalate.
- **Account suspension risk.** Multiple disapprovals in short succession can trigger a full account review. The 25% threshold is too generous; in practice, escalate at any account-pattern signal.

---

## Closure

- **Task md `## Closure`:** disapproval citation, action taken (paused / appealed / archived), outcome (approved / rejected / archived), pattern status (isolated / pattern), follow-ups.
- **Decision log entry:** `wiki/<company>/decisions/marketing-paid/disapproval-handling/<date>-<task-id>-<slug>.md`. Subpath used because each entry is high-signal precedent for future auto-appeal logic.
- **Wiki artifacts produced:** "do not run" blocklist at `wiki/<company>/marketing/blocklist.md`; appeal-precedent log at `wiki/<company>/marketing/appeal-precedents.md` (used by future auto-appeal preauth).
