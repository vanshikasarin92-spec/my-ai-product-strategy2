# Three-Axis Vulnerability Diagnostic

## Product
<!-- Name the product you're diagnosing. Real product at your company — not a hypothetical. -->

**Product:**
Readyfix (working name). An AI maintenance coordinator for self-managing Ontario landlords with 1–10 units. It sorts tenant repair requests by urgency, books vetted vendors within the owner's spending rules, pays them once completion photos check out, keeps a history for every appliance and building system, and files warranty and insurance claims from the job record.
**Your Role:**
Founder / CEO

---

## Scores

### Contextual Moat — 3/5
*Workflow depth × switching cost. Would users leave in a weekend if a competitor showed up?*

**Score rationale:**
Holding vendor payments, keeping each property's appliance history, and working with a trusted local vendor network all build up value over time. A landlord who has two years of furnace, roof and water-heater records, plus vendors who know the units, gives that up by switching. The cap is frequency: a 3-unit landlord has few repair tickets a year, so the habit forms slowly and switching costs build slowly.
**Named attacker (from partner challenge):**

Propvera. It's Ontario-native and already handles rent, leases and LTB workflows. If it bundles "good enough" maintenance for free, landlords stop paying for a standalone tool.

---

### Data Advantage — 3/5
*Proprietary signal that compounds with usage. What do you see that OpenAI doesn't?*

**Score rationale:**
The proprietary loop is issue → diagnosis → vendor → actual cost → outcome → whether it came back, per appliance and per postal code. OpenAI can guess what's wrong from a photo. It can't see what the job really cost in Mississauga, which plumber gets it right the first time, or that a particular water heater fails around year 11. That data compounds into better triage, fairer cost benchmarks and better vendor ranking. It isn't a 4 or 5 because the data only becomes valuable with density in each city, and small landlords produce volume slowly.

**Named attacker (from partner challenge):**

Enercare / Reliance Home Comfort. They already hold install and service records for a huge share of Ontario's rented water heaters and furnaces, plus their own technician fleets. They could add an AI front-end and own the asset data from day one.

---

### Platform Exposure — 3/5
*Encroachment risk × pivot speed. If Apple/Google/OpenAI ships your hero feature native — then what?*


**Score rationale:**

The hero demo (photo in, diagnosis and drafted tenant reply out) is already commodity: ChatGPT or Gemini does a decent version today. If that were the product, this would be a 1. What platforms are unlikely to ship is the accountable part: holding money, guaranteeing vendors, and carrying the liability when a "try resetting the breaker" call goes wrong. Pivot speed is good because the AI layer can be swapped out. The business sits in the payments, the records and the vendor network.

**Named attacker (from partner challenge):**

Google. Gemini can handle the triage, Local Services Ads (Google Guaranteed) already provides vetted, bookable vendors, and Nest/Google Home supplies leak and HVAC sensor data. It's the one player that could connect triage → dispatch → payment natively.


---

## Top Vulnerability
<!-- One line: what's the single biggest strategic risk? -->

Small landlords create few, scattered repair tickets, so it's hard to offer enough jobs to keep good vendors in each city responsive. Without them, dispatch is slow and the product's main promise breaks. Second risk: liability when the AI suggests a tenant self-fix on anything involving gas, electrical or vital services, given the landlord's repair obligations under the Residential Tenancies Act.

## Confidence Level
<!-- H / M / L — how confident are you in this bet after the diagnostic? -->
low
The structural reasoning holds, but three inputs are untested: (1) tickets per unit per year in this segment, (2) whether Ontario trades will accept payments held until photos are approved, and (3) what landlords will pay per unit when bad months are rare. Ten landlord interviews and five vendor interviews would move this to medium.
