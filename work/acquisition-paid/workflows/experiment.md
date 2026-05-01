---
function: acquisition-paid
workflow: experiment
title: Paid acquisition experiment
typical_verdict: park-for-review
typical_executor: paid-acquisition-lead
last_reviewed: 2026-05-01
---

# Paid acquisition: Experiment

A/B tests on creative, audience, hook, format, market. Each experiment is a hypothesis with a defined control, variant, sample size, decision criteria, and kill switch. Setup is `park-for-review` (founder nods to spending the test budget). Once running, daily reads are `execute-now` within the locked preauth.

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| Founder capture: "test this" | Ad-hoc | Direct trigger. |
| Council surfaces a novel angle during creative refresh | Per refresh | Becomes an experiment if council proposes A/B'ing the new brief vs control. |
| Quarterly strategic review identifies a hypothesis | Quarterly | Originates from `strategy-positioning`. |

---

## Inputs

- **Hypothesis:** what we're testing, why we believe it, what we expect.
- **Control:** existing campaign / creative / audience as baseline.
- **Variant:** the change being tested. One variable at a time when possible.
- **Sample size:** min impressions / conversions before reading the result.
- **Decision criteria:** what makes the variant "win," "lose," or "no signal."
- **Kill switch:** condition that stops the experiment early (cost overrun, account risk).
- **MCPs:** ad-platform (setup + reads), funnel-analytics, payments-platform.
- **Prior tasks:** `wiki/<company>/marketing/experiments/` for past experiment writeups.

---

## Steps

### Setup phase (`park-for-review`)

1. Council reviews the hypothesis. Validates that the variable isolates a single dimension where possible.
2. Council defines control / variant / sample size / decision criteria / kill switch.
3. Verdict emitted: `park-for-review`. Founder approves at next briefing.
4. Approved experiment design filed at `wiki/<company>/marketing/experiments/<date>-<slug>.md` (initial version with hypothesis + design only).

### Running phase (`execute-now`)

5. Paid-acquisition lead creates the variant ad set in the ad platform, within test-budget preauth, max concurrent experiments respected.
6. Daily reads append to the experiment writeup. Each read: control vs variant on key metrics, current sample size vs target, kill-switch status.
7. If kill switch fires, pause variant immediately and log.
8. Once sample size hits target OR kill switch fires OR decision criteria are unambiguously met: stop the experiment.

### Closure phase

9. Council writes the verdict (variant won / lost / no signal). One paragraph with reasoning.
10. If variant won: emit a follow-up task to scale (verdict depends on scale ceiling vs preauth).
11. If variant lost: emit a learning entry to `wiki/<company>/marketing/strategy.md`.
12. Experiment writeup finalized.

---

## Typical verdict

`park-for-review` (setup) and `execute-now` (running).

**Reasoning:** Setup is a founder judgment call about whether the hypothesis is worth the test budget. Once approved, daily operation is mechanical and stays within locked preauth. The verdict shifts to `park-for-review` mid-experiment only if (a) the variant breaks an unrelated rule (e.g., trips a sensitive-policy category), (b) cost is running ahead of plan, or (c) signal is unexpectedly extreme and warrants re-thinking the criteria.

---

## Council requirements

- **Spawn council** for: every setup, every closure verdict, any mid-experiment design change.
- **Skip council** for: routine daily reads while running, mechanical kill-switch firing.
- **Dynamic personas to add:** `competitor` (when hypothesis involves repositioning vs a competitor), `creative-director` (when variant is creative-led), `compliance` (always for variants touching sensitive-policy categories).

---

## Preauths

Lock concrete numbers before executor acts autonomously. Indicative shape:

- May **launch** a test ad set at < `<X>` per day per running experiment, max `<N>` concurrent across all markets.
- May **read** experiment metrics daily (no preauth needed; routine).
- May **kill** an experiment when kill switch fires, regardless of sample size.
- May **NOT** declare a "winner" autonomously without council closure verdict.
- May **NOT** scale a winning variant beyond test budget without separate scale approval.

---

## Escalation criteria

- Cost overrun > 25% of test-budget envelope before sample size target hit.
- Variant trips disapproval / policy strike (defer to disapproval-handling workflow + escalate).
- Variant signal contradicts a recent strategy lock (e.g., a 90-day plan).
- Three concurrent experiments running and all show negative signal, surfaces an account-level problem, not a creative one.

---

## Edge cases / known failure modes

- **Multiple variables changed at once.** Defeats the experiment. Council should reject during setup.
- **Sample size too small for purchase optimization.** Ad platforms typically need ~50 conversions for purchase optimization to read; experiments at low budget produce CTR/CPM signal but not purchase signal. Decide which signal you want before locking sample size.
- **Variant leaks into control's audience.** Overlapping targeting confounds results. Use audience exclusions deliberately.
- **iOS / privacy attribution noise.** Use funnel analytics + payments platform truth to backstop ad-platform-reported numbers; lock the multiplier in writeup.
- **Premature scaling.** "Variant looks promising at day 3" doesn't survive day 7. Don't scale before sample size target.

---

## Closure

- **Task md `## Closure`:** verdict (won/lost/no signal), final metric deltas, scale follow-up task ID if variant won.
- **Decision log entry:** `wiki/<company>/decisions/marketing-paid/experiment/<date>-<task-id>-<slug>.md`.
- **Wiki artifacts produced:** the experiment writeup at `wiki/<company>/marketing/experiments/<date>-<slug>.md`, finalized with verdict + reasoning + follow-ups.
