# Packaging Decisions
Leader: the feature they come for
AI triage → booked vendor, within your spending limits. Tenants text the Readyfix number, the AI sorts urgency (Ontario RTA-aware), checks a safe self-fix, picks a rated local vendor, and books it automatically under the landlord's limits. It's the whole "stop being on call" promise, so it leads the pitch and the per-unit price.

Filler: nice add, bumps ARPU

Asset history + preventive reminders: furnace service, smoke/CO alarm replacement dates, water-heater age, condo leak history.
Warranty and insurance claim filing from the job record.
LTB-ready evidence export: every repair request, notice of entry and response time, timestamped.
Year-end tax package: repairs vs. capital costs sorted for the T776.

These go in a higher tier, e.g. "Pro." Each adds value and increases switching cost, but nobody signs up for them alone.

Killer: sell separately or die
24/7 human emergency backup (an "Away Mode" with real people). A live coordinator who handles the 2 am flood while the landlord is on a flight. Only some landlords want it, and the staffing cost is high. Bundled in, it would push the base price past what a 2-unit landlord will pay. Sell it as a separate add-on (per month or per trip) or charge per emergency.

Killer usage %
About 10–15% of landlords (my estimate, to validate in the pilot). The ones who'd use 24/7 human emergency backup are mostly landlords who travel often, live out of province or abroad, or own older buildings with frequent emergencies. Actual usage events are rarer still: true after-hours emergencies are a small share of tickets, and the AI line handles most of them.

Bundle or add-on
Add-on. With roughly 85–90% of landlords never using it, bundling it would raise the base price for everyone and slow conversion on the Leader. Sell it as an optional monthly add-on, or a per-trip "Away Mode" pass for landlords going on vacation. Charge a per-incident fee on top so high-use landlords don't wipe out the margin.

# Margin Calculator

Readyfix — Unit Economics Inputs

"User" = one self-managing landlord with ~4 units. Figures are estimates; revenue is anchored on competitor pricing.

| Field | Enter | Basis |
|---|---|---|
| Avg AI requests / user / month | 40 | ~0.5 repair requests per unit per month × 4 units = ~2 requests. Each takes ~15 AI calls (intake triage, tenant SMS back-and-forth, vendor pick, drafting, photo check, close-out) = ~30. Add ~10 for routine tenant questions and reminders. |
| Blended cost per request | $0.03 | A few thousand tokens per call, with routine calls sent to a cheaper model and emergencies to a stronger one, plus SMS and hosting overhead. |
| Revenue per user / month | $48 | $12/unit/month × 4 units. Leader tier only; the emergency add-on and take rate on vendor jobs are excluded. |
| Non-AI COGS / user / month | $7 | Roughly $2 for the SMS number and messages, $1 hosting/database, $3 support, $1 for vendor vetting and payment ops. |

# Cost Curve & Pricing Strategy

## Cost Model
| Feature | Complexity | Tier | Cost/req | Volume | Weighted |
|---|---|---|---|---|---|
| Tenant SMS replies & drafting | Simple | Small | $0.004 | 75% | $0.003 |
| Vendor pick & work order | Medium | Mid | $0.02 | 10% | $0.002 |
| Photo diagnosis & safety triage | Complex | Frontier | $0.07 | 15% | $0.0105 |
| **Blended** | | | | 100% | **~$0.016/req** |

Per landlord (4 units, ~40 req/mo): ~$0.62/mo inference. Estimates, not measured.

## Cost Model

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) |$0.50 |Stronger model for the jobs that need judgment: urgency and safety calls, diagnosis from photos, vendor pick, photo proof check. About 4 calls per ticket × 2 tickets = 8 calls × ~$0.06 (includes image input). |
| Inference (cascading/triage) |$0.16 | Cheap, fast model for everything else: classifying incoming texts, tenant SMS replies, message drafts, reminders, close-out summaries. About 32 calls × ~$0.005. Anything uncertain or safety-related goes up to the primary model.|
| Infrastructure |$0.30 |Backend functions and job queues, model routing and provider fallback, logging and monitoring, weekly eval runs against the 50-case safety test set. Shared costs spread over users. |
| Data/storage | $0.10| Tenant photos and videos, asset history, vendor scorecards, timestamped audit trail for LTB evidence. About 0.5–1 GB per landlord per year, kept 7 years for tax and tribunal records.|
| Human-in-the-loop |$0.50 |Human review of low-confidence triage (~10% of tickets) and photo-proof disputes. About 0.2 reviewed tickets × 5 min at ~$30/hr ≈ $0.50. Excludes 24/7 human emergency backup, which is the paid add-on. |
| **Total AI COGS** | $1.56|About 3.3% of $48 revenue. Add the $7 non-AI COGS (SMS line, support, vendor ops) and total COGS is ~$8.56, for ~82% gross margin. |

| Feature | Complexity | Model Tier | Cost/Req | Volume % | Weighted |
|---|---|---|---|---|---|
| Tenant SMS replies & message drafting | Simple | Small | $0.004 | 75% | $0.003 |
| Vendor pick & work order | Medium | Mid | $0.02 | 10% | $0.002 |
| Photo diagnosis & safety triage | Complex | Frontier | $0.07 | 15% | $0.0105 |
| **Blended** | | | | **100%** | **~$0.016/req** |

## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->
**Triage model:** small (e.g. Claude Haiku) sees every inbound message
**Frontier model:** e.g. Claude Opus for safety + vision; mid (e.g. Claude Sonnet) for work orders
**Routing rule:** escalate to frontier on photo/video, safety keywords, emergency/vital-service class, or triage confidence < 0.8; work orders to mid; never route down on a safety flag
**Expected cascade ratio:** 75% / 25% (10% mid, 15% frontier). Watch: frontier share. If it climbs past ~25%, review the safety keyword list for false positives.

## Pricing Model

**Current pricing:**
Current pricing: None yet (pre-launch). For comparison, traditional landlord software charges about $1–5/unit/month, and full-service property managers take 8–12% of rent.
**Proposed AI pricing:**
Proposed AI pricing:

Core: $12/unit/month, covering AI triage, booking, payment held until photo proof, vendor scorecards, and up to 2 repair requests per unit per month.
Pro (filler): +$4/unit/month for asset history and preventive reminders, warranty/insurance claims, LTB evidence export and the year-end tax package.
Overage: $3 per repair request beyond 2 per unit per month, to protect margin on high-maintenance buildings.
Away Mode (killer add-on): $29/month or a per-trip pass, plus $49 per human-handled emergency.

**Model:** seat-based / usage-based / outcome-based / hybrid
Model: Hybrid. A per-unit subscription (seat-like) with included usage, usage-based overage, and a per-incident component for the human add-on.
## Stress Tests
Baseline: 4-unit landlord, $48 revenue, $1.56 AI COGS ($0.66 of it inference) + $7 non-AI COGS = $8.56 → 82.2% gross margin.
| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x |Inference $0.66 → $1.98, so COGS rises to $9.88. GM 79.4% (−2.8 pts). | No price change. Tighten routing (keep frontier share ≤15%), cache repeat answers, move message drafting fully to the small model.|
| Heaviest segment doubles |AI COGS $1.56 → $3.12 and support $3 → $6, so COGS is $13.12. GM 72.7% (−9.5 pts) for that segment. | Overage at $3 per request beyond 2/unit/month brings it back above 78%. Push preventive maintenance to cut repeat tickets. Keep human review only for low-confidence tickets.|
| Model provider raises prices 50% |Inference $0.66 → $0.99, so COGS is $8.89. GM 81.5% (−0.7 pt). |Absorb it in the short term. Use the model abstraction and the 50-case eval set to move routine traffic to a second provider within days. |

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):**
Before (traditional SaaS): Landlord software at about $3/unit, so $12 per 4-unit landlord, at ~90% gross margin. That's ~$10.80 gross profit per landlord per month. It records maintenance; the landlord still does all the coordination.
**After (AI-enabled):**
After (AI-enabled): Readyfix at $12/unit, so $48 per landlord, at ~82% gross margin. That's ~$39.40 gross profit per landlord per month. It does the coordination itself: triage, booking, payment and compliance.
**Net margin shift:**
Net margin shift: Gross margin drops about 8 points (90% → 82%) because of AI and human-review costs. Gross profit per landlord rises about 3.6× ($10.80 → $39.40). Even the worst stress case (heavy users without overage) stays above 72%. The biggest margin risk is support and human-review cost, not model pricing.
