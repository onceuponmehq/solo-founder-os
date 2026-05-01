# Implementation: OnceUponMe

OnceUponMe's binding of [FRAMEWORK.md](FRAMEWORK.md) to a real company. **One example, not a prescription.** The framework specifies *that* these bindings exist; this file shows *what* one set looks like for a one-person consumer e-commerce company.

Read [FRAMEWORK.md](FRAMEWORK.md) first.

---

## People

- **Founder.** Sole human reviewer. Runs all briefings.

When the framework says "the human," it means the founder.

---

## Cycles

3 cycles per day, indexed `cycle-1`, `cycle-2`, `cycle-3`. Times match the founder's actual schedule and the data-source cadence. If a key data source updates around 14:00 local, schedule cycle-2 to follow it.

Folder name: `cycle/YYYY-MM-DD-cycle-N/`.

---

## Categories

Coarse list used as the `category:` field on every task. The work-doc slugs in `work/INDEX.md` are the finer-grained vocabulary.

| Category | Covers |
|---|---|
| `sales` | Leads, qualification, conversions |
| `acquisition-paid` | Paid ads, paid creative, CAC, budget pacing, paid experiments |
| `acquisition-organic` | Social, influencers, PR, community, SEO, referrals |
| `brand-content` | Photography, video assets, brand guidelines, founder personal brand |
| `content-production` | Brief → image / video / voice / copy → QA → archive (shared pipeline) |
| `ops` | Orders, shipping, vendor coordination, fulfillment |
| `finance` | Accounting, tax, reconciliation, vendor payments, books |
| `product` | Core product creation pipelines |
| `support` | Customer issues, refunds, complaints, follow-ups |
| `analytics` | Data pulls, dashboards, reporting, funnel analysis |
| `tech` | MCPs, infra, codebase, deploys, internal tooling |
| `strategy` | Decisions, planning, market reads, priority calls |
| `legal` | Compliance, contracts, IP, regulatory |
| `admin` | Vendor onboarding, internal docs, founder logistics |

---

## Labels

Cap of 3 per task. Reuse exact strings to avoid drift.

| Label | Meaning |
|---|---|
| `urgent` | Time-sensitive, hours not days |
| `blocking` | Blocks other tasks downstream |
| `repeat-customer` | Customer has ordered before |
| `high-value` | Revenue / brand impact above threshold |
| `vendor-<name>` | Touches a specific vendor workflow |
| `regenerate` | Output of a previous task that needs another pass |
| `escalation` | Came in as an agent escalation |
| `<market>` | Market scope (e.g., `india`, `intl`) |
| `<quarter>` | Tied to a specific quarter |
| `experiment` | Part of a running test |

---

## Data buckets

### Daily (heavy, once-a-day truth)

| Bucket | File |
|---|---|
| `ads` (paid-ads platform day-close) | `ads.md` |
| `accounting` (books / tax portal) | `accounting.md` |
| `analytics` (funnel/cohort) | `analytics.md` |
| `shipping` (shipping platform) | `shipping.md` |
| `orders` (backend order summary) | `orders.md` |
| `product` (production pipeline metrics) | `product.md` |

### Cycle (live deltas since last cycle)

| Bucket | File |
|---|---|
| `customers` (chat / email / DM inbound) | `customers.md` |
| `orders` (new since last cycle) | `orders.md` |
| `payments` (new since last cycle) | `payments.md` |
| `escalations` (agent-raised) | `escalations.md` |
| `ad-signals` (mid-cycle ad anomalies) | `ad-signals.md` |

---

## Knowledge layer

- **Durable knowledge and decisions:** `wiki/onceuponme/`.
- **Decision log:** `wiki/onceuponme/decisions/`.
- **Behavioral preferences and short-lived context:** Claude Code project memory.

---

## Voice and style rules

- No em dashes. Use commas, periods, parens, colons.
- No AI slop, no hedging, no marketing fluff.
- Plain, specific, concrete.
- Reasoning before recommendation when context warrants; otherwise direct.

---

## Council personas (fixed core)

The published [council/personas/](council/personas/) lineup, used unmodified:

1. `customer-advocate` — represents the end user.
2. `operator` — represents day-to-day execution.
3. `risk` — represents downside, irreversibility, failure modes.
4. `strategist` — represents long-term positioning and priority.
5. `brand` — represents voice, consistency, identity.

The orchestrator may add up to 2 task-specific personas (e.g., `tax`, `compliance`).

---

## Open-source posture

The framework, templates, generic personas, and the reference workflow shapes under `work/acquisition-paid/` are public. Live tasks, real numbers, customer data, vendor specifics, agent personalities, and credentials are private.
