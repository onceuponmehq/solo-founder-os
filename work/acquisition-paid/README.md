---
function: acquisition-paid
title: Paid customer acquisition
catalog_index: 01
last_reviewed: 2026-05-01
workflows:
  - daily-review
  - creative-refresh
  - experiment
  - budget-pacing
  - disapproval-handling
---

# Function 01: Paid customer acquisition

Paid customer acquisition through ad platforms (e.g., Meta Ads). Daily ad performance review, creative refresh, A/B testing, budget pacing, CAC vs LTV tracking. Goal: move 80% of this work to autonomous + reviewed-at-briefing, pull the founder in only for creative direction and strategic budget calls.

This is the reference implementation. Numbers below are placeholders; real adopters lock concrete values for their domain.

---

## OS bindings

### Categories owned

- `acquisition-paid`

### Labels routinely applied

- `vendor-<ad-platform>`: any task touching the ad platform
- `experiment`: A/B test setup or readout
- `urgent`: disapprovals, account-level risk, budget anomaly
- `high-value`: campaign launches, scale decisions
- `<market>`: market scope (e.g., domestic, international)
- `<quarter>`: when tied to a specific quarter

### Cycle buckets feeding it

- daily: `ads.md` (ad-platform day-close), `analytics.md` (funnel diagnostic)
- cycle: `ad-signals.md` (mid-cycle anomalies)

### Executor agents

- Primary: `paid-acquisition-lead`
- Peers: `analytics-lead` for attribution / funnel handshake; `tech-lead` for pixel / CAPI / MCP issues

### Default council shape

- Dominant fixed: `operator`, `risk` for routine; `strategist`, `brand` for creative direction; `customer-advocate` when scaling
- Dynamic adds: `compliance` (on disapproval / policy work), `creative-director` (on brief drafting), `competitor` (on repositioning)

---

## Workflows

| # | Workflow | File | Typical verdict | Primary executor |
|---|---|---|---|---|
| 1 | Daily review | `workflows/daily-review.md` | `execute-now` (within preauth) | paid-acquisition-lead |
| 2 | Creative refresh | `workflows/creative-refresh.md` | `spec-then-park` | paid-acquisition-lead → content-production |
| 3 | Experiment | `workflows/experiment.md` | `park-for-review` (setup), `execute-now` (running) | paid-acquisition-lead |
| 4 | Budget pacing | `workflows/budget-pacing.md` | `execute-now` (throttle), `park-for-review` (reallocate) | paid-acquisition-lead |
| 5 | Disapproval handling | `workflows/disapproval-handling.md` | `park-for-review` (default 90 days) | paid-acquisition-lead |

---

## Cross-category seams

- **Emits to `content-production` (#24)** when a creative refresh approves a brief. Task carries the approved brief inline; content-production team produces; finished assets return to the paid-acquisition lead for upload.
- **Reads from `analytics` (#15)** for revenue truth (payments platform), funnel diagnostic (analytics platform), blended CAC, repeat-rate-adjusted LTV. Ad platform is signal only.
- **Reads from `tech-platform` (#16)** for pixel / CAPI / event-quality health. Tech-lead owns the daily auto-check.
- **Escalates to `risk-crisis` (#22)** on any disapproval citing sensitive policy categories (child likeness, psychological claims, deceptive practice); on account suspension risk; on cumulative spend overage above operating ceiling.
- **Hands off to `strategy-positioning` (#17)** quarterly: emits a task with `function=strategy-positioning`, label `<quarter>`, parked for cycle-1 of the first day of the next quarter.
- **Reads from `post-delivery` (#10) and `product-feedback-loop` (#11)** for testimonial-driven creative angles.
- **Capacity-bound by `order-processing` (#05) and the production pipeline (#09)**: pacing rule must not exceed `monthly_capacity * 0.8` projected conversions. If forecast > capacity, throttle pacing instead of scale.

---

## Function-wide preauths

(Most preauths are workflow-specific; see workflow files. These apply across all workflows.)

- May **NOT** launch new campaigns above any rupee/dollar threshold without founder approval at briefing.
- May **NOT** change brand voice, claim new product attributes, or change targeting countries without founder approval.
- May **NOT** override `risk-crisis` escalation criteria, regardless of workflow context.

---

## Function-wide escalation criteria

- Spend anomaly > 50% of daily budget within < 6 hours (cuts across all workflows).
- Account-level platform warning, ad-account restriction, or pixel deauthorization.
- Blended CAC > 1.5x operating ceiling for 2 consecutive days OR cumulative overage above the locked threshold.
- Any disapproval citing sensitive policy categories (regardless of which workflow surfaced it).

---

## Cross-workflow edge cases

- **Attribution drift across workflows.** Ad-platform attribution often disagrees with funnel analytics and payment-platform truth. Trust payments platform for revenue, funnel analytics for funnel diagnostic, ad platform only for upstream signals. Lock an iOS / privacy multiplier for ad-platform-reported numbers.
- **Capacity guard.** No workflow may scale (daily-review, experiment, budget-pacing) past `monthly_capacity * 0.8`. Throttle instead.
- **Localization.** Different markets need different creative; reusing one market's creative in another tanks performance across all workflows.

---

## Closure / decision-log path

- **Decision-log root:** `wiki/<company>/decisions/marketing-paid/`
- **Per-workflow subpaths:** `wiki/<company>/decisions/marketing-paid/<workflow>/` once any workflow exceeds ~20 entries.
- **Filename pattern:** `YYYY-MM-DD-<task-id>-<slug>.md`
- **What gets archived:** for each closed task, one paragraph: what shipped (which ad sets paused/scaled/launched, which creatives went live, which experiment closed), what changed in the world (CAC delta, ROAS shift, account state), what to remember (which precedent the answer set, which preauth got exercised).
