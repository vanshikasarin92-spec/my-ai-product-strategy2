# Three-Horizon Roadmap & Board Pitch

## Roadmap

### Horizon 1 — Now (0-3 months)
*Quick wins. Ship with existing capabilities.*

| Initiative | Metric | Confidence |
|---|---|---|
| Paid smoke test with refundable deposit | ≥30% of 20+ qualified landlords commit by Jan 29 | M |
| Tenant interviews | ≥70%\* of 5–8 tenants would text the number | H |
| Concierge pilot: SMS intake | ≥80% of repair requests arrive through Readyfix | M |
| Vendor bench | 3 vetted vendors in each of 5 trades by Feb 5 | M |
| Correction record | 100%\* of landlord edits logged | H |
| Correction gating | 100% of responsibility, urgency and safety corrections reviewed before use | H |
| Model-agnostic interface and fallback | Fallback provider passes 100% of hard gates | M |
| Change control | 100% of prompt or model changes pass hard gates before release | H |
| Escalation timeouts and emergency paging | 100%\* of emergencies page the coordinator | H |
| Acquisition channel test | Acquisition cost ≤$210 per landlord | M |
| Per-job pricing or $20 minimum | 1-unit gross margin ≥50% | M |

### Horizon 2 — Next (3-9 months)
*Bets. Requires new capabilities or integrations.*

| Initiative | Metric | Confidence |
|---|---|---|
| Weekly learning job | ≥70% of work orders approved without edits | L |
| Paralegal-reviewed RTA rules library | 100% pass on the 10 RTA negative cases | M |
| Golden set expansion | 300+ labelled rows, real tickets reported separately | M |
| Confidence calibration before auto-booking | ≥90%\* accuracy above the 90% confidence tier, on 200+ tickets | L |
| Pay-on-proof vendor payments | 100%\* of payments released only after photo proof | M |
| Preference learning: suggested rules | ≥50%\* of suggested rules accepted | L |
| Pro tier: asset history | ≥20%\* of Core landlords upgrade | L |
| Away Mode | Add-on revenue covers 24/7 coverage cost before moving in-house | L |
| Canadian landlord app partnerships | ≥1\* signed distribution partner | L |

### Horizon 3 — Bet (9-18 months)
*Moonshots. High uncertainty, high potential.*

| Initiative | Metric | Confidence |
|---|---|---|
| Shared vendor scorecards and cost benchmarks | ≥50% vendor job acceptance by area | L |
| Expansion to other Ontario cities | 25 landlords in the first area before expanding | L |

## Board Pitch

**Thesis (1 sentence):**
Readyfix can take self-managing Ontario landlords off repair duty by running the job from tenant text to paid vendor, within rules the owner sets, and we will prove they'll pay before we automate it.

**The case:**
1. Why now: AI can now triage a repair text and photo for cents, while the landlord tools we compare against mostly record repairs and leave the coordination to the owner. Guardian Landlord already offers AI triage, so the window to build Ontario depth and local vendor supply is narrow.
2. What's defensible: Not the model. It's the tenant text line, RTA-aware workflows, owner spending limits, pay-on-proof, per-property repair history and outcome-based vendor ratings. This is still a plan: the flywheel scores 12/20 and depends on local density.
3. The economics: $12/unit/month, or $48 for a 4-unit landlord, at an estimated 82% gross margin ($8.56 cost to serve). Gross profit is about $39 per landlord per month, versus about $11 for record-keeping software. These are pre-pilot estimates, exclude acquisition cost, and do not hold for 1-unit landlords without per-job pricing or a minimum.

**The risks:**
1. Trust / failure modes: Unsafe self-fix advice or a wrong responsibility call. Controls: no self-fix for gas, electrical or heights; safety flags never auto-book; responsibility declines are human-reviewed; safety and adversarial tests must pass 100%.
2. Scale / governance: Coordinator time may grow with volume, and corrections don't yet feed back into the product. Controls: track minutes per work order, keep one structured correction record, review sensitive corrections before use, and pause auto-booking if accuracy falls below 90%.
3. Competitive: Guardian Landlord could enter Ontario, HomeStars could add a landlord mode, and Google could connect Gemini triage to its local vendors. Response: own the tenant channel and win vendor density in one area first.

**The ask:**
$15,000 for a capped 12-week concierge pilot in one GTA area (80–100 units). We continue only if all five pass: ≥30% paid conversion, ≥70% of work orders approved without edits, ≥3 vetted vendors per trade, ≥1 repair per unit per quarter, and zero unsafe advice. We will also report landlord time per repair and cost to serve. Passing unlocks the pay-on-proof and auto-booking build (Horizon 2).

## M1 Baseline vs. Now
*Your 3-sentence AI strategy from Module 1 vs. what you'd say now:*

**M1 baseline:**
Ontario landlords with 1–10 units will pay a per-unit subscription for an AI that handles maintenance from tenant text to paid vendor within their spending rules. The AI acts as a delegated agent, and a person steps in only when something crosses a limit. The advantage comes from held payments, property history and a trusted local vendor network.

**Now:**
We start with a paid concierge pilot in one GTA area, where AI drafts and people check, to test demand, vendor supply and safety before automating. Autonomy is earned through confidence thresholds, human gates and release tests. The moat is local vendor density and Ontario-specific workflow, not the model.

