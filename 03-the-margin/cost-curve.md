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

# Cost Curve & Pricing Strategy

## Cost Model

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | | |
| Inference (cascading/triage) | | |
| Infrastructure | | |
| Data/storage | | |
| Human-in-the-loop | | |
| **Total AI COGS** | | |

## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->

**Triage model:**
**Frontier model:**
**Routing rule:**
**Expected cascade ratio:**

## Pricing Model

**Current pricing:**
**Proposed AI pricing:**
**Model:** seat-based / usage-based / outcome-based / hybrid

## Stress Tests

| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x | | |
| Heaviest segment doubles | | |
| Model provider raises prices 50% | | |

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):**
**After (AI-enabled):**
**Net margin shift:**
