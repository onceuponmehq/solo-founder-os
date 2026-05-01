---
function: acquisition-paid
workflow: daily-review
title: Daily ad review
typical_verdict: execute-now
typical_executor: paid-acquisition-lead
last_reviewed: 2026-05-01
---

# Paid acquisition: Daily ad review

Read yesterday's ad-platform performance, compute deltas vs 7-day rolling average, apply pause/kill/scale rules, and update ads. Runs in cycle-2 (not cycle-1) when intra-day data isn't fully reliable until later in the day. Most actions fall inside preauth; only escalations or scale-beyond-preauth go to council.

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| Daily fetcher completes (`ads.md` ready) | Daily | Doesn't fire the workflow directly; cycle prep does. |
| Cycle-2 prep | Cycle-2 daily | Generates the daily-review task. |
| Mid-cycle anomaly in `ad-signals.md` | Per cycle | Can promote to immediate review if spend/CTR anomaly >50%. |

---

## Inputs

- **Daily data:** `data/daily/<date>/ads.md`
- **Cycle data:** `data/cycle/<date>-cycle-N/ad-signals.md`
- **MCPs:** ad-platform, funnel-analytics, payments-platform
- **Wiki:** `wiki/<company>/marketing/strategy.md`, `wiki/<company>/decisions/marketing-paid/daily-review/`
- **Prior tasks:** last 7 days of closed daily-review tasks for trend continuity

---

## Steps

1. Read `data/daily/<date>/ads.md` for yesterday's per-ad-set spend, CTR, CPC, CPM, ROAS, conversions.
2. Compute 7-day rolling average per ad set; flag any deviation > threshold per the rule set.
3. Apply rules in order:
   - **Pause** any ad set whose ROAS < `<threshold>` x target for `<N>` consecutive days, only if past learning phase.
   - **Kill** any ad whose CTR < `<threshold>` after `<N>` impressions, only after a paused-state cooldown with no founder override.
   - **Scale up** ad sets with ROAS > `<threshold>` for `<N>` days, capped at `<X>%` per `<period>`, only if frequency < `<Z>` and inside learning-exit window.
   - **Throttle** if budget pacing diverges > 10% from envelope (defer to budget-pacing workflow if reallocation needed).
4. For each flagged item, decide: act within preauth, or emit a sub-task with `verdict=park-for-review`.
5. Apply approved changes via the ad-platform MCP.
6. Log every action to task md `## Execution log` with timestamp, ad set ID, action, before-and-after metric.
7. Write `## Closure` summarizing the day's actions.

---

## Typical verdict

`execute-now`

**Reasoning:** Daily review actions are reversible (pauses) or tightly preauthed (scale ceilings). Routine actions don't need council. The verdict shifts to `park-for-review` when (a) the suggested action is scale beyond preauth, (b) signal is unusual enough to question the rule itself, or (c) creative fatigue triggers a creative-refresh sub-task that needs human review.

---

## Council requirements

- **Spawn council** when: scale-up exceeds preauth, multiple ad sets are flagged simultaneously suggesting account-level signal, attribution data conflicts strongly between sources.
- **Skip council** when: routine pause/kill within preauth, single-ad-set throttle within preauth, learning-phase respected.
- **Dynamic personas to add:** `competitor` (when CTR drop is account-wide and a competitor launch is suspected).

---

## Preauths

Lock concrete numbers here before executor acts autonomously. Indicative shape:

- May **pause** any ad set whose ROAS < `<X>x` target for `<N>` consecutive days, post-learning-phase.
- May **kill** any ad whose CTR < `<X>` after `<N>` impressions, post-cooldown.
- May **scale** an ad set up by max `<X>%` every `<N>h` while ROAS > `<Y>` and frequency < `<Z>`.
- May **reallocate** up to `<X>%` of monthly budget across existing campaigns (defer cross-campaign cases to budget-pacing workflow).
- May **NOT** launch new campaigns or new ad sets above test-budget threshold (see experiment workflow).

---

## Escalation criteria

- Spend > 50% of daily budget within < 6 hours.
- Multi-ad-set ROAS collapse (>3 ad sets simultaneously below threshold).
- Pixel / CAPI deauthorization detected.
- Any disapproval surfaced during review (defer to disapproval-handling workflow but escalate immediately if sensitive-policy citation).

---

## Edge cases / known failure modes

- **Learning phase ignored.** Ad platforms typically require ~50 conversions in 7 days to exit learning. Pausing during learning burns budget without signal. Always check learning-phase state before pausing.
- **Weekend pacing.** Conversion rates vary by day-of-week. Don't auto-scale based on weekday ROAS into weekend.
- **Day-close lag.** Account-TZ day-close isn't fully reliable until mid-day local time. Cycle-1 review is unreliable; cycle-2 is the right place.
- **Impression floor.** CTR rules ignoring impression floor produce false flags on new ads. Default floor: 5,000 impressions in 7 days before any CTR-based action.

---

## Closure

- **Task md `## Closure`:** one paragraph listing ads paused/killed/scaled, total spend reviewed, blended CAC delta vs 7-day average, any flagged escalations.
- **Decision log entry:** `wiki/<company>/decisions/marketing-paid/daily-review/<date>-<task-id>-daily-review.md` (subpath used because daily volume justifies it).
- **Wiki artifacts produced:** none routine; trend notes go to `wiki/<company>/marketing/strategy.md` weekly via a separate task.
