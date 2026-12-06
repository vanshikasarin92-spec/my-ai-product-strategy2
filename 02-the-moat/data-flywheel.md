# Data Flywheel Map

> Score each loop 1-5. Your weakest loop is where competitors attack first.
> The four loops below are the M2 starting point - adapt if your product has 2 or 6 loops instead of 4.

## Flywheel Loops

| Loop | What It Measures | Score 1 | Score 5 | Score |
|------|------------------|---------|---------|-------|
| **Correction** | Do users fix AI outputs? Is that signal captured and reused? | No capture | Automated retraining | 2/5 |
| **Preference** | Does the product learn individual / team preferences over time? | Stateless | Deep personalization | 3/5 |
| **Domain Context** | Does usage in one area improve quality in adjacent areas? | Siloed | Cross-domain transfer | 3/5 |
| **Network** | Does each new user / team make the product better for everyone? | Isolated | Strong network effects | 2/5 |

### Correction Loop - 2/5
**What you capture today:**

What you capture today: The landlord can edit every drafted message, and edits are saved on the work order. Approving or rejecting a recommendation is an implicit signal. Nothing is captured yet when the landlord overrides urgency, vendor or cost, and none of it feeds back into the next triage.
**How it compounds:**
Every edit becomes a labelled example: the AI's draft versus what the landlord sent, and the AI's urgency, vendor and cost versus the actual outcome (final invoice, whether the job came back within 30 days). That trains triage and cost estimates, and the "approved without edits" rate rises. That rate is also kill criterion #1, so the same metric is both your health measure and your flywheel speed.
### Preference Loop - 3/5
**What you capture today:**
What you capture today: Explicit rules: spending limits for routine and emergency jobs, try-self-fix-first, use rental or warranty coverage first, pay only after photo proof. They change the decision live, as the limit slider shows.
**How it compounds:**
The product learns the implicit rules from behaviour. For example: "always approves Credit River even when it's $40 more," "never wants handymen for plumbing," "edits every message to be more formal." Once those predictions hold, Readyfix raises how much it does on its own, from "asks" to "books and tells you." The more it learns, the less the landlord does, and that is the switching cost.

### Domain Context Loop - 3/5
**What you capture today:**
What you capture today: An asset register per property, which feeds triage (the rental water-heater routing, the 2023 leak from the unit above). Closing a job writes back to the asset history.

**How it compounds:**
Knowledge from one job improves the next one. A recurring drain clog flags the stack for a camera inspection. A 2015 furnace sets the replace-or-repair advice. Condo leak history speeds up common-element claims. Next, extend it to other workflows: maintenance records strengthen LTB evidence files, insurance claims and year-end tax categories (CCA vs. repairs). Each adjacent area reuses the same job record.
### Network Loop - 2/5
**What you capture today:**

What you capture today: Vendor first-time-fix rates appear, but they're seeded data. Nothing yet flows from one landlord's jobs into another's recommendations.

**How it compounds:**
very completed job updates shared vendor scorecards by postal code: first-time fix, cost against estimate, response time, callbacks, tenant rating. More landlords in Mississauga means better vendor ranking and tighter cost estimates. It also means more jobs for good vendors, so they prioritise Readyfix. That's a two-sided effect, but only with density in each city.
**Total Flywheel Score: 10/20**
**Weakest Loop:**

Network (tied with Correction at 2, but this is where competitors attack first). Latchel, Guardian Landlord and HomeStars/Angi already have vendor relationships, and a landlord tool with a thin vendor bench loses on "did the plumber show up."
**Fix for weakest loop:**

Concentrate on one city. Launch only in Mississauga (one or two neighbourhoods first) until each trade has enough job volume to rank vendors on real data.
Bring your own vendor. Each landlord adds their trusted plumber or handyman during onboarding. Those vendors join the shared network, rated by outcomes, so every new landlord adds supply as well as demand.
Every job writes back. Make post-job outcome capture mandatory (photo proof, final cost, tenant confirmation, a 30-day callback check). The photo-before-payment rule makes this free, because the vendor has to submit proof to get paid.
Reward vendors for being rated. Top-rated vendors get faster payment and first pick of jobs. That gives them a reason to stay on Readyfix instead of being contacted directly.

The quick win in parallel is Correction. Logging overrides of urgency, vendor and cost is a small engineering change and takes it from 2 to 3 within the pilot.

---

## Encroachment Threat Assessment

### 1. Platform Encroachment
**Attacker:**
**Vector:**
**Time-to-threat:**
**% of value at risk:**

### 2. Vertical Competitor
**Attacker:**
**Vector:**
**Time-to-threat:**
**% of value at risk:**

### 3. Adjacent Expansion
**Attacker:**
**Vector:**
**Time-to-threat:**
**% of value at risk:**

---

## 90-Day Encroachment Plan

*Your partner played the Big Tech attacker. What was their plan to kill you?*

**Attacker:**
**Attack vector (target the weakest loop):**
**Weeks 1-4 - what they ship:**
**Weeks 5-8 - how they poach users:**
**Weeks 9-12 - why users don't come back:**
**Your defense:**
