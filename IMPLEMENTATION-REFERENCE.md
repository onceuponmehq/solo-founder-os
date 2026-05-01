# Implementation Reference

A worked example of how to bind [FRAMEWORK.md](FRAMEWORK.md) to a real small company. **This is illustrative.** Real adopters write their own `IMPLEMENTATION.md` (or whatever they want to call it) inside their private repo. The framework specifies *that* these bindings exist; this file is one example of *what* they look like.

The example imagines "Acme Co," a sub-five-person consumer e-commerce company with one human reviewer ("the founder"), an AI cofounder, and a handful of domain executors. Acme runs paid acquisition, customer support, fulfillment, accounting, and product work. This is the smallest realistic shape; bigger teams will want more cycles, more categories, more personas.

Read [FRAMEWORK.md](FRAMEWORK.md) first.

---

## People

- **Founder.** Sole human reviewer. Runs all briefings. Any task that needs human judgment, sign-off, or review goes to the founder.
- **Off-loop reviewer.** Optional. A subject-matter expert (e.g., a co-founder in a specialized role) who reviews specific creative output (e.g., regulatory copy, child-safety creative) outside the briefing cadence. **No tasks are assigned to this role.** Their framework lives in the wiki and is applied by agents during creation. The founder absorbs human-review responsibility for anything the off-loop reviewer would have nodded.

When the framework says "the human," it means the founder.

---

## Cycles

3 cycles per day.

| Index | Briefing time | Folder name |
|---|---|---|
| `cycle-1` | 08:30 local | `cycle/YYYY-MM-DD-cycle-1/` |
| `cycle-2` | 14:00 local | `cycle/YYYY-MM-DD-cycle-2/` |
| `cycle-3` | 19:00 local | `cycle/YYYY-MM-DD-cycle-3/` |

Pick times that match the founder's actual schedule and the data-source cadence. If a key data source updates around 14:00 local, schedule cycle-2 to follow it.

---

## Categories

A coarse list used as the `category:` field on every task. The work-doc slugs (in `work/INDEX.md`) are the finer-grained vocabulary.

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

Extend deliberately, not casually.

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
| `<quarter>` | Tied to a specific quarter (e.g., `q2-fy26`) |
| `experiment` | Part of a running test |

---

## Data buckets

### Daily (heavy, once-a-day truth)

| Bucket | Source (example) | File |
|---|---|---|
| `ads` | Paid-ads platform day-close | `ads.md` |
| `accounting` | Books / tax portal | `accounting.md` |
| `analytics` | Funnel/cohort analytics | `analytics.md` |
| `shipping` | Shipping platform | `shipping.md` |
| `orders` | Backend order summary | `orders.md` |
| `product` | Production pipeline metrics | `product.md` |

### Cycle (live deltas since last cycle)

| Bucket | Source (example) | File |
|---|---|---|
| `customers` | Inbound conversations (chat / email / IG DM) | `customers.md` |
| `orders` | New orders since last cycle | `orders.md` |
| `payments` | New payments since last cycle | `payments.md` |
| `escalations` | Agent-raised escalations | `escalations.md` |
| `ad-signals` | Mid-cycle ad anomalies | `ad-signals.md` |

---

## Knowledge layer

- **Durable knowledge / decisions:** `wiki/<company>/` (a separate repo or directory dedicated to durable knowledge).
- **Decision log target:** `wiki/<company>/decisions/`.
- **Behavioral preferences and short-lived context:** Claude Code project memory or equivalent.

---

## Off-loop reviewer (no tasks assigned)

If your team has a specialist who reviews specific creative output but isn't in the operational loop:

- **No tasks are assigned to them, ever.** They are not part of the OS.
- Their framework lives in the wiki under `wiki/<company>/<area>/<framework>/`.
- Agents read this framework when generating or reviewing relevant creative.
- The founder holds final human-review responsibility for anything the off-loop reviewer would have nodded.

If their framework needs an update, the founder updates the wiki directly or files the update task to themselves.

---

## Voice and style rules

Every agent producing text on the founder's behalf follows:

- **No em dashes anywhere.** Use commas, periods, parens, colons.
- No AI slop, no hedging, no marketing fluff.
- Plain, specific, concrete.
- Reasoning before recommendation when context warrants; otherwise direct.

Replace this list with whatever house rules your company runs on. The framework requires *some* voice rules; the contents are yours.

---

## Founder's daily ritual

- 08:30: `/briefing` (cycle-1)
- 14:00: `/briefing` (cycle-2)
- 19:00: `/briefing` (cycle-3)
- During the day: respond to escalations as they arrive (Telegram, push, email; your choice); `/capture <text>` for ideas.

No other scheduled synchronous time.

---

## Council personas (fixed core)

Acme's fixed five for every council. Stable system prompts under `council/personas/`. See [council/personas/](council/personas/) for the prompts.

1. `customer-advocate`: represents the end user. Optimizes for trust and experience.
2. `operator`: represents day-to-day execution. Optimizes for speed, cost, feasibility.
3. `risk`: represents downside, irreversibility, failure modes.
4. `strategist`: represents long-term positioning and priority.
5. `brand`: represents voice, consistency, identity.

The orchestrator may add up to 2 task-specific personas per council (e.g., a `tax` persona on a tax question; a `compliance` persona on a regulatory question).

These five are not sacred, they are an opinionated default that has held up across many domains. Adopters may swap one out (e.g., replace `brand` with `community` if you're an open-source project, not a consumer brand). Don't drop below four; you lose triangulation. Don't go above seven; debates stop converging.

---

## Open-source posture

For a real adopter, this section answers: which of your work is published, which is private?

For Acme: the framework, templates, generic personas, and reference workflow shapes are public. Live tasks, real numbers, customer data, vendor specifics, agent personalities, and credentials stay private.

---

## Ship order

A reasonable build sequence for a new adopter:

1. ✅ `FRAMEWORK.md` and your `IMPLEMENTATION.md`.
2. ✅ Folder skeleton.
3. ✅ Task md template.
4. Five fixed council personas.
5. Council orchestrator.
6. Daily data fetcher + cycle data fetcher (skeletons; one bucket each first).
7. Task generator + pre-filter.
8. Briefer + `/briefing` slash command.
9. One executor wired end-to-end (start with a low-stakes category; e.g., a templated customer reply).
10. Then expand executors per category.

Plan to spend 20-40 hours on the foundational build before the first cycle runs cleanly.
