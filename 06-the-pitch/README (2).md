# My AI Product Strategy

> A living strategy built across 6 sessions. Each module adds one component. By Module 6, this repo IS your strategy — version-controlled, board-ready, portable.

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [x] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** Readyfix, an AI maintenance coordinator for self-managing Ontario landlords with 1–10 units. Tenants text a Readyfix number; the AI sorts urgency against Ontario RTA rules, checks whether a self-fix is safe, books a rated local vendor within the landlord's spending limits, pays the vendor only after photo proof, and keeps each property's repair history. Landlords stop being on call without paying a property manager 8–10% of rent.
- **AI Value Archetype:** Delegated agent with guardrails. The AI does the property manager's work inside limits the owner sets (dollar caps, safety rules, RTA notice rules); a person steps in only when something crosses a limit.
- **Vulnerability Scores:** Moat 3/5 · Data 3/5 · Platform 3/5
- **Top Risk:** Too few, scattered repair tickets from small landlords to keep good vendors responsive in each city, plus liability if the AI suggests an unsafe tenant self-fix (gas, electrical, vital services).
- **Confidence:** L. Untested: tickets per unit per year, whether trades accept pay-on-proof, and willingness to pay per unit.
- **Prototype:** https://claude.ai/artifact/ELLtN8JcQZwUg5pnc98iNf
- **Kill Criteria:** Over the concierge pilot in one GTA area: under 70% of work orders approved without material edits; any unsafe self-fix advice reaching a tenant (stops the pilot); fewer than 3 vetted vendors per core trade in 30 days; median message-to-booked-vendor time not under 2 hours; under 1 ticket per unit per quarter; under 30% conversion at $10–15/unit/month.

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:** 12/20 (Correction 3, Preference 3, Domain Context 3, Network 3)
- **Weakest Loop:** Preference. It only holds rules the landlord sets by hand, which a competitor could copy in a weekend. Fix: turn logged corrections into learned preferences (one-tap suggested rules, drafts in the landlord's tone, auto-booking that grows by job type), moving it to 4/5 and the total to 13/20.
- **Competitive Position:** Axes are workflow depth (records repairs → coordinates them end to end) and Ontario specificity (generic North American → RTA-native). Readyfix sits at deep workflow + Ontario-native. Propvera is Ontario-native but records rather than coordinates; Guardian Landlord and RentOS are deep but not Ontario-specific; HomeStars has vendor supply but a shallow landlord workflow; Google is generic and shallow today but has supply and distribution.
- **Encroachment Defense:** Own the tenant channel (the Readyfix number goes in the lease and move-in package); do what platforms won't (RTA notice and vital-service deadlines, LTB-ready evidence, condo handoffs, rental-equipment routing); treat Google Guaranteed pros as one more vendor source rated by real outcomes; win local density in one or two Mississauga neighbourhoods first; ship the Preference fix early so leaving means starting from zero.
- **Vendor Portability:** Partial (1/5 today → 3/5 after moving triage behind one model-agnostic interface, adding a second provider as fallback, routing by difficulty, and building a 50-case eval set)

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):** ~90% for traditional landlord software at ~$3/unit (~$10.80 gross profit per 4-unit landlord per month)
- **Gross Margin (AI-adjusted):** ~82% at $12/unit: $48 revenue, $1.56 AI COGS ($0.66 inference + infrastructure, storage and human review) + $7 non-AI COGS = $8.56 cost to serve → ~$39 gross profit per landlord per month (3.6× traditional). Stress tests: inference 3× → 79.4%; heaviest segment doubles → 72.7% before overage; provider +50% → 81.5%. Pre-pilot estimates; exclude acquisition cost; 1-unit landlords need per-job pricing or a minimum.
- **Pricing Model:** Hybrid. Core $12/unit/month (includes 2 repair requests per unit per month); Pro +$4/unit/month (asset history, claims, LTB evidence, tax package); overage $3 per extra request; Away Mode add-on $29/month + $49 per human-handled emergency. Testing per-job pricing or a $20 per-landlord minimum for 1-unit landlords.
- **Cascading Strategy:** Small model (Haiku) sees every inbound message (75%); mid model (Sonnet) drafts work orders (10%); frontier model (Opus) handles photos, safety and emergencies (15%). Escalate on photo/video, safety keywords, emergency class or confidence < 0.8; never route down on a safety flag. Blended ~$0.016 per request.
- **Break-even at:** Positive contribution from the first landlord (~$39 gross profit each). Company break-even = monthly fixed costs ÷ ~$39; e.g. $5,000/month in fixed costs → ~127 landlords. Acquisition cost target ≤ $210 per landlord.

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 92% accuracy (urgency, responsibility and trade match the gold label; < 90% pauses auto-booking); hallucination < 1% (auto-rollback at ≥ 1%); p95 latency < 2s first acknowledgement, < 10s full work order; drift < 0.5% per 4 weeks.
- **Golden Dataset:** 19 rows, 5 adversarial (14 edge cases; 74% rule-judged / 26% LLM-judged). Hard gates (safety, adversarial, "still the landlord's job") must pass 100%. Target: 300+ rows, with real tickets reported separately.
- **Confidence UX:** Tiered confidence on every work order with a "Why this?" evidence panel. > 90%: full work order, can auto-book within limits. 50–90%: draft only, one-tap landlord approval, tenant gets a holding message. < 50%: no diagnosis, clarifying question to the tenant, human queue. Safety flags override every tier.
- **HITL Architecture:** Landlord approves below 90% confidence or above their cost limit; Readyfix coordinator handles the < 50% queue, responsibility declines and photo-proof disputes; an Ontario landlord-tenant paralegal reviews legal rows and the rules library monthly. Corrections feed back on every edit, weekly (vendor re-ranking, threshold tuning) and monthly (new gold-set rows).
- **Failure Mode Coverage:** Gas and electrical emergencies, vital services (no heat or hot water), condo leaks, prompt injection by text and image, landlord impersonation from a tenant's phone, false urgency and threats, tenant-caused damage, lockouts that aren't the landlord's job, and multi-issue messages.

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales — and what compounds.**

- **Compounding System:** Four loops. Recursive Learning (corrections → better triage, costs and vendor picks) is broken and fixed first; Cross-Domain Transfer and Network Intelligence are broken; Preference Learning is missing. Fix: one structured correction record per edit, a weekly re-ranking job, monthly gold-set promotion, and one metric: the weekly no-edit approval rate.
- **Governance Posture:** Maintenance only (no screening, rent, evictions or legal advice). Auto: acknowledge, safety instructions, book at > 90% confidence within limits with no safety flag. Human approval: 50–90% confidence, over-limit costs, responsibility declines, disputed payments. Never auto: unconfirmed promises, legal advice, changing owner rules, sharing personal data, gas/electrical/height self-fixes. 12 escalation triggers; audits real-time, daily, weekly, monthly and quarterly, each with a named owner.
- **Shadow AI Status:** 7 tools found, 7 triaged (1 killed, 3 governed, 3 kept and absorbed); ~$18 per landlord per month of value leaking out (estimate)
- **Agent Boundaries:** Six agents with defined permissions and approval owners: intake, triage, dispatch, messaging, close-out/payment, and an offline learning job that can't push changes without passing the gold set.
- **Regulatory Exposure:** PIPEDA, Ontario RTA (ss. 20, 26–27, 33–34), Ontario Fire Code, CASL, misrepresentation/negligence. No federal AI law in force in Canada (AIDA died with Bill C-27). EU AI Act and GDPR not applicable today.

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

- **Horizon 1 (Now):** Prove demand and run the concierge pilot safely: paid smoke test, tenant interviews, SMS intake, a vendor bench of 3 vetted vendors in each of 5 trades, the correction record and correction gating, a model-agnostic interface with fallback, change control, escalation timeouts and emergency paging, an acquisition channel test, and per-job pricing or a $20 minimum for 1-unit landlords.
- **Horizon 2 (Next):** Earn autonomy and expand revenue: the weekly learning job, a paralegal-reviewed RTA rules library, a 300+ row golden set, confidence calibration before auto-booking, pay-on-proof vendor payments, preference learning, the Pro tier, Away Mode, and distribution partnerships with Canadian landlord apps.
- **Horizon 3 (Bet):** Build the network and scale: shared vendor scorecards and local cost benchmarks, then expansion to other Ontario cities once the first area reaches 25 landlords.
- **Board Narrative:** Readyfix can take self-managing Ontario landlords off repair duty by running the job from tenant text to paid vendor, within rules the owner sets, and we will prove they'll pay before we automate it.
- **Key Metric:** Share of work orders approved without edits (target ≥70% in the pilot)

→ Details: [`06-the-pitch/`](06-the-pitch/)
