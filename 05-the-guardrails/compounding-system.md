# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| | | | Y/N | active / broken / missing |
| | | | Y/N | active / broken / missing |
| | | | Y/N | active / broken / missing |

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

## Governance Policy

**Scope:**
**Autonomy boundaries:**
**Escalation triggers:**
**Audit cadence:**
**Regulatory exposure (EU AI Act / other):**

## Agent Topology
<!-- If using agents: what can each agent do? What can't it do? Who approves what? -->

## Shadow AI Audit

| Tool | Owner | Risk Level | Decision |
|------|-------|-----------|----------|
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |

**Total tools found:**
**Tools after triage:**
**Estimated hidden spend:**
