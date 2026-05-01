---
function: acquisition-paid
workflow: budget-pacing
title: Budget pacing
typical_verdict: execute-now
typical_executor: paid-acquisition-lead
last_reviewed: 2026-05-01
---

# Paid acquisition: Budget pacing

Keep monthly spend on track vs the locked envelope. Throttling within preauth is `execute-now`. Reallocation across campaigns or envelope changes go `park-for-review`. The fulfillment-capacity guard binds this workflow: never pace ahead of `monthly_capacity * 0.8`.

---

## Triggers

| Trigger | Cadence | Notes |
|---|---|---|
| Daily review detects pace divergence > 10% vs envelope | Daily | Most common trigger. |
| Mid-month checkpoint | 15th of each month | Pre-emptive review even if no rule fired. |
| Envelope change request | Ad-hoc | Originates from founder capture or `strategy-positioning`. |
| Capacity-cap hit (forecast > 80% of `monthly_capacity`) | Daily | Forces throttle, even if pace is "on track" by money alone. |

---

## Inputs

- **Current spend:** running total per market and per campaign from `data/daily/<date>/ads.md`.
- **Monthly envelope:** locked at briefing; lives in `wiki/<company>/marketing/strategy.md`.
- **Days remaining:** simple calendar arithmetic.
- **Per-campaign pace:** spend rate vs share-of-envelope.
- **Fulfillment capacity:** current `monthly_capacity` from the production pipeline and order-throughput functions.
- **MCPs:** ad-platform (read + write).

---

## Steps

1. Read current spend per market, per campaign.
2. Compute pace: spend-to-date / (envelope * days-elapsed-share).
3. Compute fulfillment-capacity headroom: current monthly conversions vs `monthly_capacity * 0.8`.
4. Decide:
   - If under-pacing > 10% AND fulfillment headroom available: emit a sub-task suggesting where to allocate (verdict `park-for-review`).
   - If over-pacing > 10% OR fulfillment headroom exhausted: throttle within preauth; log.
   - If reallocation between campaigns needed: emit sub-task with verdict `park-for-review`.
5. Apply approved changes via the ad-platform MCP.
6. Log pace and decision to task md.

---

## Typical verdict

`execute-now` (throttle) and `park-for-review` (reallocate).

**Reasoning:** Throttling within an existing campaign is reversible and runbook-covered. Reallocating across campaigns shifts the campaign mix, which is a founder call because it interacts with creative pool and market priority. Envelope change is always `park-for-review`.

---

## Council requirements

- **Spawn council** when: envelope change requested, reallocation suggested, fulfillment-capacity guard forces a throttle that conflicts with a strategy-locked spend curve.
- **Skip council** when: routine throttle within campaign, routine pace check.
- **Dynamic personas to add:** `strategist` (always for envelope changes), `operator` (when fulfillment capacity is the binding constraint).

---

## Preauths

Lock concrete numbers before executor acts autonomously. Indicative shape:

- May **throttle** spend down within an existing campaign, no per-day cap (down is reversible).
- May **reallocate** up to `<X>%` of monthly envelope across existing campaigns without pinging.
- May **NOT** raise envelope autonomously, ever.
- May **NOT** scale spend in a market without a locked envelope for that market.

---

## Escalation criteria

- Cumulative overage above the function-wide ceiling (function rule, also lives here).
- Fulfillment capacity hit AND spend curve is locked (conflict between pace and capacity).
- Envelope exhausted before midpoint of month (signals a planning problem, not just a pacing one).
- Monthly close shows actual vs envelope > 15% in either direction.

---

## Edge cases / known failure modes

- **Weekend smoothing.** Weekday vs weekend conversion differs. A naive pace calculation will see "underspend" on Mondays. Smooth across full week before deciding.
- **Multi-market rollup.** Total envelope can be on track while per-market pace is wildly off. Always pace per market AND in total.
- **Currency drift.** Multi-currency envelopes need FX-aware reads. Lock the FX-snapshot date when calculating pace.
- **Capacity vs money conflict.** Pacing rules driven by money alone will scale past production capacity. The 80% capacity guard always wins.
- **Mid-month envelope change.** If founder locks a new envelope mid-month, prior pace calc is invalidated. Reset the pace baseline at the new envelope's start date.

---

## Closure

- **Task md `## Closure`:** start pace, end pace, throttle/reallocation actions taken, capacity headroom at close.
- **Decision log entry:** `wiki/<company>/decisions/marketing-paid/budget-pacing/<date>-<task-id>-<slug>.md`. Higher-volume workflow, so subpath is justified.
- **Wiki artifacts produced:** monthly pacing summary appended to `wiki/<company>/marketing/strategy.md` at month-close.
