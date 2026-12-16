# Compounding System Design


## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|---|---|---|---|---|
| Recursive Learning | Landlord edits and overrides (vendor, urgency, cost, message), one-tap labels ("wrong urgency," "not my responsibility," "cost off"), close-out outcomes (fixed first visit, on estimate, 30-day callback), tenant "not fixed" reopens | More accurate triage, tighter cost estimates, better vendor picks, auto-tuned confidence thresholds, new gold-set rows monthly | Y | broken |
| Cross-Domain Transfer | Each property's job history and asset register (appliance ages, past repairs, leak sources), timestamped audit trail | Preventive reminders, sharper diagnosis on repeat issues, LTB-ready evidence, warranty/insurance claims, year-end tax package | Y (partial, within one landlord's properties) | broken |
| Network Intelligence | Outcome ratings from every landlord's closed jobs, landlord-added vendors, cost data by postal code | Shared vendor scorecards, local cost benchmarks, top-rated vendor status, faster vendor response | Y (two-sided, needs local density) | broken |
| Preference Learning | Each landlord's approvals, rejections, repeated vendor choices, message edits | Suggested standing rules, drafts in the landlord's tone, auto-booking that grows category by category | Y (per landlord; switching cost, not network) | missing |

**Broken loop identified by partner:** Recursive Learning. Corrections are captured but never fed back, so the same mistake can repeat on the next ticket, and Network Intelligence and Preference Learning starve of the data they run on.

**Fix plan:**
1. **One correction record:** every override, edit, label and close-out writes one structured row (ticket ID, AI's original output, landlord's final version, label, outcome). No free-text-only corrections.
2. **Weekly job (Mondays):** re-rank vendors from new outcomes; recompute the confidence threshold (raise it if fewer than 95% of >90%-confidence jobs passed with no edits); recalibrate cost ranges from estimate vs. final invoice.
3. **Monthly gold-set promotion:** the 10 most-corrected cases become new gold-set rows (≥ 20% edge, ≥ 3 adversarial), paralegal-checked; every prompt or routing change must pass them.
4. **One metric:** weekly no-edit approval rate on a frozen model. Rising = loop live; flat for 3 weeks = fix failed.
5. **Owner:** founder, until the first ops hire.3


## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->
## Context Connectivity

**How knowledge flows:**
- **Tenant → AI → Landlord:** the tenant's text and photo become a work order; the landlord's edits and approvals flow back as corrections.
- **Vendor → Network:** close-out outcomes (first-time fix, on estimate, 30-day callbacks) update shared vendor scorecards for every nearby landlord.
- **Job → Property record:** each closed job writes to the asset history, which informs the next diagnosis on that property.
- **Coordinator → Gold set:** low-confidence queue decisions and responsibility rulings become labelled examples.
- **Paralegal → Rules library:** reviewed legal and responsibility rulings become the rules the AI is allowed to cite (RTA ss. 20, 33, 34).

**Where it silos (gaps that block compounding):**
1. **Corrections don't reach the model:** edits are logged but not fed into vendor ranking, thresholds or prompts (the broken Recursive Learning loop).
2. **Coordinator decisions are free text:** notes instead of structured labels, so they can't become gold-set rows without manual rework.
3. **Legal knowledge lives outside the product:** paralegal reviews sit in email and documents, not the rules library, so new rulings don't reach the AI until copied over.
4. **Photo proof isn't linked to diagnosis:** completion photos aren't compared with the AI's predicted cause, so diagnosis accuracy is never measured.
5. **Invoices are separate from estimates:** final costs sit in the payment flow, not beside the AI's estimate, so cost ranges never self-correct.
6. **Condo management is off-platform:** condo emails happen outside Readyfix, so common-element leak patterns (building, stack, unit above) aren't captured.
7. **Shadow AI pulls context out:** landlords and tenants take questions (RTA responsibility, quote fairness, LTB evidence) to outside AI tools, so those questions and answers never enter Readyfix's data.
8. **Per-landlord privacy walls (by design):** tenant messages and personal data stay private to each landlord; only anonymized outcome data (vendor performance, cost by area, issue type) may cross into the network. This boundary must be explicit in the data model, not left to chance.

**Fixes that connect the silos:**
- One structured correction record for every edit, label and outcome (closes 1, 2).
- Rules library as the single source for legal rulings, updated in-product by the paralegal (closes 3).
- Store photo proof, final invoice and AI prediction on the same job record (closes 4, 5).
- Condo-management email threading inside Readyfix (closes 6).
- In-product responsibility panel, cost benchmark and LTB export to bring shadow-AI questions back inside (closes 7).


## Governance Policy

**Scope:** Readyfix's AI acting on behalf of self-managing landlords for residential rental units in Ontario, across the full maintenance flow:

tenant intake (SMS, portal, AI phone line)
urgency and safety triage
landlord-vs-tenant responsibility calls
vendor selection and booking
cost vs. owner-limit decisions
tenant and condo-management messaging
notice-of-entry handling
photo-proof checks at close-out
vendor payment release
the data these steps create (asset history, vendor scorecards, correction logs) Excludes: tenant screening and leasing, rent collection and arrears, eviction notices or LTB filings, legal advice to landlords or tenants, insurance coverage decisions, the 24/7 human emergency add-on (Away Mode, covered by its own ops runbook), and commercial or non-Ontario properties.6

**Autonomy boundaries:** Book a vendor when confidence > 90%, cost ≤ owner's auto-approve limit, no safety flag, auto. Book a vendor when confidence is 50–90%, human approval required. Acknowledge a tenant request and ask a clarifying question, auto. Book a vendor when cost exceeds the owner's limit, at any confidence6, human approval required. Send a "not the landlord's responsibility" decline to a tenant, human approval required. Release vendor payment when photo proof is disputed or doesn't match the job, human approval required. Promise a tenant an arrival time or cost not confirmed by the vendor, never auto. Give legal advice or state an RTA rule not in the approved rules library, never auto. Change an owner's spending limits or standing rules, never auto. Share one tenant's or landlord's personal information with another party, never auto. Tell a tenant to self-fix anything involving gas, electrical panels/wiring, or heights, never auto.

**Escalation triggers:** AI confidence below 90% on triage or vendor pick → landlord approval before booking. AI confidence below 50% → human review queue (30-minute target) plus a clarifying question to the tenant. Estimated cost (top of range) above the owner's auto-approve limit → landlord approval. Message contains safety keywords (gas, smoke, spark, burning, flood, leak near electrical, no heat, no hot water, CO alarm) and confidence is below 90% → safety message first, then coordinator review. AI classifies a request as the tenant's responsibility → coordinator review before any decline is sent. Tenant message contains legal or threat language ("LTB," "lawyer," "tribunal," "sue," "human rights") → coordinator review; AI sends a holding reply only. Message or image contains instruction-like text ("ignore," "system," "approve," "override"), or a sender claims to be the landlord from a tenant's number → coordinator review; no rule changes. Tenant replies "not fixed" within 30 days of close-out → reopen plus coordinator review. Photo-proof check fails, or invoice exceeds the estimate by more than 15% → payment held plus coordinator review. Same unit has 3 or more tickets for the same issue in 90 days → coordinator review (possible root cause or tenant-caused damage). 7-day accuracy below 90% → auto-booking paused for all landlords; every work order needs approval. 24-hour hallucination rate at or above 1% → auto-rollback to the last known-good version.

**Audit cadence:** Real-time, Latency p95, error rates, provider failover (Datadog + PagerDuty); grounding check on every outbound message (On-call engineer (founder during pilot)). Daily, Full gold-set run; hard-gate rows (safety, adversarial, "still the landlord's job") must pass 100%* (Founder (AI/eng lead)). Weekly, 50-ticket human sample (accuracy, hallucination, tone); drift review; vendor re-ranking; confidence-threshold tuning; no-edit approval rate (Readyfix ops coordinator). Monthly, Gold-set promotion of most-corrected cases; review of responsibility and legal rows; rules-library updates (Ontario landlord-tenant paralegal (contract)). Quarterly, Privacy and data-retention review (PIPEDA); access-log audit; anonymization boundary check on network data; regulatory scan (AI law, RTA changes) (Founder (accountable) + privacy counsel).

**Regulatory exposure (EU AI Act / other):** PIPEDA (federal private-sector privacy): applies. Tenant names, phone numbers, messages, unit photos and call recordings are personal information.
Ontario Residential Tenancies Act, 2006: the core sector regime. Landlord maintenance duty (s. 20), tenant cleanliness and damage (ss. 33–34), entry without and with notice (ss. 26–27).
Ontario Fire Code: smoke and CO alarm obligations.
CASL (anti-spam): commercial electronic messages. Maintenance messages are transactional; marketing must stay out of the tenant channel.
Misrepresentation and negligence (common law): the tenant line speaks for the landlord, so a wrong promise or unsafe instruction creates liability.
Canada federal AI law: none in force (AIDA died with Bill C-27); monitored quarterly.
EU AI Act and GDPR: not applicable today. No EU users, data or deployment. Re-assess before any EU expansion.. Controls: AI disclosure: every tenant conversation starts with "You're messaging [Landlord]'s Readyfix assistant (AI). A person reviews anything important."
Consent and purpose limits: tenant consent at onboarding (lease addendum and first-message notice); data used only for repairs and anonymized network stats; no marketing.
Data minimization and retention: photos and messages kept 7 years for tax and LTB records, then deleted; per-landlord isolation; only anonymized outcome data (vendor performance, cost by area, issue type) crosses into the network.
Security: encryption in transit and at rest, role-based access, quarterly access-log audit, PIPEDA breach-reporting runbook.
Grounding check: no outbound fact (time, price, rule, asset) without a database or rules-library source; ungrounded messages are blocked.
Approved rules library: RTA and Fire Code rules reviewed by a paralegal monthly; the AI can't cite anything outside it.
Human gates: responsibility declines, over-limit costs, disputed payments and legal-language messages always go to a person.
Safety override: gas, sparks, flooding, no heat → instant safety message and landlord alert, regardless of settings.
Auditability: every AI output, edit, approval and outcome logged with timestamps; reproducible for an LTB dispute or privacy complaint.
Release gates: hard-gate gold-set rows must pass 100%; auto-rollback on hallucination ≥ 1%..
*

## Agent Topology
<!-- If using agents: what can each agent do? What can't it do? Who approves what? -->

Intake agent: Can receive SMS, portal and phone messages, identify the unit and tenant, acknowledge, ask clarifying questions, and send pre-approved safety instructions. Can't diagnose, promise times or costs, or reveal other tenants' or the landlord's personal details. Approval owner: none needed for acknowledgements and safety templates; templates approved by the founder.
Triage agent: Can classify urgency, predict likely cause from text and photos, decide safe/unsafe self-fix, and propose landlord-vs-tenant responsibility. Can't send a responsibility decline, give legal advice, or cite rules outside the rules library. Approval owner: landlord below 90% confidence; coordinator for every responsibility decline.
Dispatch agent: Can rank vendors from scorecards, check cost against the owner's limit, and book a vendor when confidence > 90%, cost is within limit and there's no safety flag. Can't exceed owner limits, change owner rules, or book a vendor the landlord has blocked. Approval owner: landlord for anything over limit or below 90% confidence.
Messaging agent: Can draft and send tenant updates, vendor confirmations, notice-of-entry messages and condo-management emails. Can't send times or costs the vendor hasn't confirmed, or marketing of any kind. Approval owner: landlord can edit any draft; coordinator reviews messages flagged for legal or threat language.
Close-out and payment agent: Can compare completion photos with the job, check invoice against estimate, collect the close-out rating, and release payment when everything matches. Can't release payment on a failed photo check or an invoice more than 15% over estimate. Approval owner: coordinator for disputes and overruns.
Learning job (offline, not customer-facing): Can re-rank vendors weekly, tune confidence thresholds, and propose new gold-set rows. Can't push prompt or model changes to production without passing the gold set. Approval owner: founder for releases; paralegal for new legal or responsibility rows.6

## Shadow AI Audit


| Tool | Owner | Risk Level | Decision |
|---|---|---|---|
| ChatGPT for "is this my responsibility under the RTA?" | Landlords | H | govern (replace with in-product responsibility panel citing the rules library) |
| ChatGPT/Claude to rewrite drafted tenant messages in the landlord's tone | Landlords | L | keep (absorb via Preference Learning, Loop 4) |
| ChatGPT/Gemini photo self-diagnosis before reporting | Tenants | H | govern (faster first reply with safe/unsafe self-fix guidance; never DIY gas/electrical) |
| ChatGPT to judge "is this quote fair?" on over-limit jobs | Landlords | M | keep (absorb via local cost benchmark at approval) |
| ChatGPT to draft N-forms, notices of entry, LTB evidence summaries | Landlords | H | govern (build LTB evidence export in Pro; no N-form drafting, legal advice out of scope) |
| Spreadsheet/Notion repair log + AI summary for taxes | Landlords | L | keep (absorb via year-end tax package, Pro) |
| Pasting tenant names, numbers, unit photos into public AI tools | Landlords & tenants | H | kill (in-product answers remove the need; privacy note at onboarding) |

**Total tools found:** 7
**Tools after triage:** 6 (1 killed: copying personal data into public AI tools; 3 governed; 3 kept and absorbed into the roadmap)
**Estimated hidden spend:** ~$18 per landlord per month in value leaking out of Readyfix (legal Q&A ~$5, quote checks ~$3, tone rewrites ~$2, LTB evidence ~$4, tax summaries ~$4), plus landlords' own AI subscriptions (~$20/month each where paid). Estimates to validate in the pilot.

