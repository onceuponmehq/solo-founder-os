# Work Catalog

Master list of every function (category of recurring work) at a small consumer-facing company. Used by the reference implementation. Real adopters fork it and rename, add, drop, merge to fit their domain.

Each function gets its own folder at `work/<function>/` with:

- `README.md` (uses `_template-function.md`): OS bindings, workflows index, cross-category seams, function-wide preauths, function-wide escalation, cross-workflow edge cases, decision-log path.
- `workflows/<workflow>.md` (uses `_template-workflow.md`), one per workflow.

The three-tier model is `function → workflow → task`. Tasks live under `tasks/` and reference both `function:` and `workflow:` in frontmatter.

Status legend: `[ ]` not yet documented · `[~]` in progress · `[x]` function + all workflows complete · `[ref]` reference implementation, fully worked.

---

## The list (illustrative; fork and adapt)

| #   | Slug                     | Status  | One-liner                                                                                                |
| --- | ------------------------ | ------- | -------------------------------------------------------------------------------------------------------- |
| 01  | `acquisition-paid`       | [ref]   | Paid customer acquisition: ads, creative, CAC, pacing, experiments                                       |
| 02  | `acquisition-organic`    | [ ]     | Organic + earned acquisition: social, influencers, PR, community, SEO, referrals                         |
| 03  | `conversations-inbound`  | [ ]     | Inbound customer conversations: chat / email / DM inquiries, order questions, refunds                    |
| 04  | `conversations-outbound` | [ ]     | Outbound conversations: post-purchase nudges, re-engagement, lead nurturing                              |
| 05  | `order-processing`       | [ ]     | Order intake, edits, personalization validation, vendor handoff                                          |
| 06  | `shipping-fulfillment`   | [ ]     | Shipping platform, tracking, in-transit issues, RTO, returns, refunds, monthly recon                     |
| 07  | `vendor-coordination`    | [ ]     | Print, shipping, illustration, voice, music, app store vendors: bills, payments, escalations             |
| 08  | `creative-review`        | [ ]     | Specialist creative sign-offs (e.g., child-likeness, regulated copy)                                     |
| 09  | `video-creation`         | [ ]     | Video pipeline runs, quality check, regeneration, final delivery                                         |
| 10  | `post-delivery`          | [ ]     | Arrival confirmation, review / photo requests, defect handling, replacement / refund                     |
| 11  | `product-feedback-loop`  | [ ]     | Review reading, social mention reading, pattern extraction, feature ideas, runbook updates               |
| 12  | `accounting-books`       | [ ]     | Daily reconciliation, vendor bills, invoices, refunds, bank statements, petty cash                       |
| 13  | `tax-compliance`         | [ ]     | Quarterly tax filing, returns, recon, year-end audit, regulatory calendar                                |
| 14  | `legal`                  | [ ]     | TOS / privacy / refund docs, vendor contracts, IP / trademark, regulatory questions                      |
| 15  | `analytics`              | [ ]     | Funnel / cohort / retention, daily and weekly digests, custom queries, dashboards, taxonomy              |
| 16  | `tech-platform`          | [ ]     | Backend, frontend, app, MCPs, bug fixes, releases, performance, internal tooling                         |
| 17  | `strategy-positioning`   | [ ]     | Pricing, new SKU, market expansion, positioning, partnerships, roadmap, quarterly reviews                |
| 18  | `fundraising`            | [ ]     | Pitch deck, accelerator applications, investor outreach, DD prep, update letters                         |
| 19  | `hiring-resourcing`      | [ ]     | Freelancers, advisors, future hiring, intern role                                                        |
| 20  | `founder-admin`          | [ ]     | Domains, subscriptions, accounts, internal docs, the OS itself                                           |
| 21  | `brand-content`          | [ ]     | Photography, video assets, brand guidelines, B2B collateral, founder personal brand                      |
| 22  | `risk-crisis`            | [ ]     | Viral bad reviews, vendor failures at scale, regulatory letters, legal threats, account compromise      |
| 23  | `founder-support`        | [ ]     | Calendar, travel, learning, time management, energy management                                           |
| 24  | `content-production`     | [ ]     | Brief → image / video / voice / copy / illustration → QA → archive. Shared pipeline.                     |
| 25  | `knowledge-os-hygiene`   | [ ]     | Wiki, memory, decision log, agent definitions, skills: audits, pruning, drift detection, OS evolution    |

The count and shape are illustrative. A B2B SaaS drops `shipping-fulfillment` and adds `customer-onboarding`. An agency drops `order-processing` and adds `client-engagement`. The framework is invariant; the catalog is yours.
