---
function: acquisition-paid
workflow: creative-refresh
title: Creative refresh
typical_verdict: spec-then-park
typical_executor: paid-acquisition-lead
last_reviewed: 2026-05-01
---

# Paid acquisition: Creative refresh

When ad fatigue fires (CTR decay or frequency cap breached), council drafts new creative briefs. Founder approves direction at briefing. Approved brief becomes a content-production task. Finished assets come back to the paid-acquisition lead for upload as a test ad set within preauth.

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| Fatigue rule fires (CTR decay + frequency above threshold) | Continuous (detected during daily-review) | Most common trigger. |
| Daily-review flags creative pool depletion (< 4-6 fresh concepts) | Daily | Pre-emptive: refresh before fatigue hits. |
| Founder capture: "test this angle" | Ad-hoc | Direct entry, skips fatigue detection. |

---

## Inputs

- **Fatigued ad context:** ad set ID, run history, CTR/frequency curve, audience targeting.
- **Prior creative pool:** `wiki/<company>/marketing/briefs/`, `wiki/<company>/marketing/strategy.md`.
- **Brand rules:** house voice rules, sensitive-content rules.
- **Competitor reads:** latest `wiki/<company>/marketing/competitor-snapshot.md`.
- **Customer testimonials:** if available, from `post-delivery` (#10) closures.
- **MCPs:** web-scrape (competitor reads); ad-platform (only for status, not for upload at this stage).

---

## Steps

1. Council pulls fatigued-ad context, competitor snapshot, customer testimonial pool, brand voice rules.
2. Council drafts 3 brief options (concept, hook, audience, format). Each brief explicitly notes whether it touches sensitive policy categories.
3. Verdict emitted: `spec-then-park`. Brief options attached to task md.
4. Founder reviews at next briefing. Approves one (or asks for revision). Decision logged.
5. Approved brief filed at `wiki/<company>/marketing/briefs/<date>-<slug>.md`.
6. Paid-acquisition lead emits a sub-task with `function=content-production`, brief attached inline, `executor=<production teammate>`.
7. Content-production produces the asset. Returns to paid-acquisition lead.
8. Paid-acquisition lead uploads the new creative as a test ad set within preauth.
9. Performance read at 7-day mark archived to decision log.

---

## Typical verdict

`spec-then-park`

**Reasoning:** Creative direction is a founder judgment call (positioning, voice, sensitive-category gates). Council drafts, founder approves. The verdict only shifts to `execute-now` when a brief is a near-clone of a previously approved one (same concept, swap a single dimension like color or hook variant) and falls inside the "may run brief variants without re-approval" preauth, which doesn't exist by default and won't until precedent is established.

---

## Council requirements

- **Spawn council** when: any new creative direction, any creative including sensitive-policy categories, any creative for a new market, any creative against a new audience segment.
- **Skip council** when: pure variant of approved brief (same concept, single-dimension swap).
- **Dynamic personas to add:** `creative-director` (always for brief drafting), `compliance` (when sensitive policy is in scope), `competitor` (when refresh is repositioning-driven).

---

## Preauths

- May **NOT** approve briefs autonomously. All briefs go to founder at next briefing.
- May **upload** approved-brief variants to test ad sets within experiment workflow's test budget preauth.
- May **NOT** scale approved briefs beyond test-ad-set budget without daily-review thresholds being met.

---

## Escalation criteria

- Brief includes child likeness / face / personalization claim that doesn't pass brand check.
- Brief includes psychological claim or sensitive identity content.
- Brief is for a market without a locked envelope (e.g., new country).
- Council deadlocks on creative direction (3 briefs all flagged risky by `risk` persona).

---

## Edge cases / known failure modes

- **Pool depletion stealth-kills performance.** Without 4-6 fresh concepts in queue, the next fatigue event has no fallback. Always trigger refresh proactively when the pool drops below 4.
- **Brief drift from brand voice.** AI-generated briefs can sound too generic. Brand persona must check every option.
- **Sensitive-policy false-pass.** A draft can still trip platform policy even when it looks safe. When in doubt, escalate for a specialist read.
- **Production lag.** If content-production turnaround > SLA, the test ad set launches stale. Paid-acquisition lead should monitor production status and re-prioritize if stuck.

---

## Closure

- **Task md `## Closure`:** brief slug, file path, content-production task ID emitted, test ad set ID once uploaded.
- **Decision log entry:** `wiki/<company>/decisions/marketing-paid/creative-refresh/<date>-<task-id>-<slug>.md` with the approved direction, the 7-day performance read, and what to remember (e.g., "this hook only works for market A, not market B").
- **Wiki artifacts produced:** the brief itself at `wiki/<company>/marketing/briefs/<date>-<slug>.md`. The 7-day read appended to that file.
