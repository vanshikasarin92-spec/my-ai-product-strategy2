# Data Flywheel Map

> Score each loop 1-5. Your weakest loop is where competitors attack first.
> The four loops below are the M2 starting point - adapt if your product has 2 or 6 loops instead of 4.

## Flywheel Loops

| Loop | What It Measures | Score 1 | Score 5 | Score |
|------|------------------|---------|---------|-------|
| **Correction** | Do users fix AI outputs? Is that signal captured and reused? | No capture | Automated retraining | 3/5 |
| **Preference** | Does the product learn individual / team preferences over time? | Stateless | Deep personalization | 3/5 |
| **Domain Context** | Does usage in one area improve quality in adjacent areas? | Siloed | Cross-domain transfer | 3/5 |
| **Network** | Does each new user / team make the product better for everyone? | Isolated | Strong network effects | 3/5 |

### Correction Loop - 3/5
**What you capture today:**

Vendor overrides (recommended vs. chosen), edits to drafted messages, and close-out outcomes (fixed on first visit, on estimate) showing whether the AI's diagnosis and estimate held up.
**How it compounds:**
Each job leaves a labelled record (AI recommendation → landlord's change → real outcome) that sharpens vendor picks, cost estimates and diagnosis. As more work orders get approved without edits, landlords raise their limits and Readyfix acts on its own more often.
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
### Network Loop - 3/5
**What you capture today:**

Shared vendor scorecards pooled across nearby landlords, a required close-out rating before payment, a 30-day callback check, landlords' own vendors joining the network, and a top-rated badge for the best vendors.

**How it compounds:**
Every new landlord adds jobs, ratings and their own vendors, so every landlord nearby gets better vendor picks. Top-rated vendors get more work and prioritise Readyfix, which speeds up response times and attracts more landlords.
**Total Flywheel Score: 12/20**
**Weakest Loop:**

All four loops now score 3, but Preference is the only one that doesn't learn anything. It holds only the rules the landlord sets by hand (spending limits, self-fix first, rental/warranty coverage first), and any competitor could copy those in a weekend. Correction and Network now have mechanisms that improve with use; Network still needs real landlords in one area, which comes from the pilot rather than more features.
**Fix for weakest loop:**

turn the corrections the product already logs into preferences it learns on its own.

Suggested rules: spot patterns in overrides and offer them as one-tap rules. For example: "You've picked Credit River over cheaper options 3 times. Always prefer them for plumbing?"
Your writing style: learn from how the landlord edits drafted messages (tone, sign-off, how formal) so future drafts need no edits.
More autonomy per job type: once a landlord approves a type of job (drains, alarms, appliances) several times with no edits, offer to auto-book that type without asking. Autonomy grows job type by job type, not as one global limit.
Switching cost: after a few months, Readyfix knows how this landlord runs their rentals. A competitor would start from zero.

This moves Preference to 4/5 and the total to 13/20. Network then becomes the weakest loop again, and its fix is building local density in the pilot.

---

## Encroachment Threat Assessment

### 1. Platform Encroachment
**Attacker:**

Google (Gemini + Local Services Ads / Google Guaranteed + Nest)
**Vector:**
Gemini already diagnoses a problem from a photo and drafts messages. Google could connect that to its vetted, bookable local trades and Nest leak and thermostat alerts, creating a "fix it for me" agent for any homeowner, landlords included.
**Time-to-threat:**
12–24 months for a general homeowner agent. A landlord-specific product (tenants, RTA rules, spending limits per owner) is unlikely from Google.
**% of value at risk:**
30%. AI triage and message drafting become free. What stays safe: tenant-facing SMS line, owner spending limits, payment held until photo proof, Ontario RTA compliance, per-property asset history.
### 2. Vertical Competitor
**Attacker:**
Guardian Landlord (also RentOS, Domara)
**Vector:**
Same buyer, same promise. Guardian already offers AI triage of tenant requests and a human-backed "Away Mode" for self-managing landlords. Adding vendor dispatch, payments and a Canadian launch would make it a direct substitute.
**Time-to-threat:**
6–12 months. These are well-funded, fast-moving startups, and expanding into Canada is a roadmap decision, not new technology.
**% of value at risk:**
50–60%. They compete for the same monthly per-unit spend. Readyfix's defense is Ontario depth (RTA/LTB-aware workflows, rental-equipment routing, condo handoffs) and local vendor density they won't have early.
### 3. Adjacent Expansion
**Attacker:** 
HomeStars (Angi's Canadian home-services marketplace)
**Vector:**
It already has rated GTA trades and homeowner demand. It could add AI intake and a "landlord mode" (multiple properties, a tenant SMS line, owner approval) and become a landlord product overnight, with a vendor network on day one.

**Time-to-threat:**
12–18 months. It would need product work for the landlord workflow, but no supply-side buildout.
**% of value at risk:**

40%. It hits the Network loop directly: vendor ratings and supply are exactly what HomeStars already has at scale. Readyfix's edge is outcome-based ratings (first-time fix, callbacks, cost vs. estimate, verified by photo proof before payment) rather than review stars.


---

## 90-Day Encroachment Plan

*Your partner played the Big Tech attacker. What was their plan to kill you?*

**Attacker:**

Google (Gemini + Local Services Ads / Google Guaranteed + Nest + Google Home)
**Attack vector (target the weakest loop):**

Readyfix's vendor ratings are thin: about 38 landlords in one city. Google already has thousands of vetted GTA trades with reviews, booking and payment built in. It doesn't need to win on AI. It wins on supply.
**Weeks 1-4 - what they ship:**

"Fix it with Gemini" in Google Home and the Gemini app: snap a photo, get a diagnosis and safety advice, then one tap to book a Google Guaranteed pro, often same day.
"Manage multiple homes" in Google Home, so landlords can add rental properties and Nest leak and thermostat sensors.
Free for anyone, with Google earning per lead from vendors.
**Weeks 5-8 - how they poach users:**

Nest sends a leak alert straight to the landlord's phone with "Book a plumber now." The tenant never texts, so Readyfix never sees the job.
Gemini shows up in Gmail and Android when a landlord gets a tenant complaint email: "Want me to handle this?"
Google Guaranteed's money-back promise matches Readyfix's pay-on-proof safety, at zero subscription cost. Landlords with 1–3 units start asking why they're paying per unit.
**Weeks 9-12 - why users don't come back:**
Habit moves to tools landlords already use daily (phone, email, smart home), so Readyfix becomes the app they forget to open.
Readyfix's vendor ratings stall without new jobs, and the best vendors follow Google's lead volume.
Landlords who leave lose little: Readyfix hasn't yet built up enough learned preferences or history to make them stay.
**Your defense:**
Own the tenant channel, not the landlord's attention. Tenants text the Readyfix number, which is written into the lease and move-in package. Google can see the landlord's phone but not the tenant relationship, and every repair still starts with the tenant.
Do what Google won't. Ontario RTA notice-of-entry and vital-service deadlines, an LTB-ready evidence trail for every repair, condo handoffs, and rental-equipment routing. These carry legal liability and are too local for Google to build.
Make Google a supplier. Treat Google Guaranteed pros as one more vendor source inside Readyfix, rated by real outcomes. Google brings supply; Readyfix keeps the owner's rules, the tenant relationship and the job record.
Lock in density before the attack. Win one or two Mississauga neighbourhoods in the pilot, so Readyfix's outcome ratings (first-time fix, callbacks, cost vs. estimate) beat Google's star reviews where landlords actually own property.
Make leaving expensive. Ship the Preference fix early (learned vendor choices, message style, auto-booking that grows by job type) and keep a full asset and repair history per property. After 6 months, switching to Google means starting from scratch.
