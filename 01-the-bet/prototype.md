# The Prototype Bet

## What I Built
<!-- One sentence: what does this prototype demonstrate? -->

Readyfix is a clickable web app for self-managing Ontario landlords. A tenant's repair text and photo become a work order: urgency checked against Ontario rules, likely cause, whether a tenant self-fix is safe, asset history, ranked local vendors, and the cost checked against the landlord's spending limit, with the messages already drafted. The landlord approves with one tap. The app then dispatches the vendor, checks completion photos, and pays the vendor. Sample requests show the full flow, and "New request" runs live AI triage on any message.
## Tool Used
<!-- v0 / Cursor / Lovable / other -->
Claude. I built it as a single-page HTML/JS app published as a Claude artifact, with the live triage running through Claude's in-artifact AI.
## Prototype Link
<!-- Paste the shareable URL -->[
https://claude.ai/artifact/ELLtN8JcQZwUg5pnc98iNf](https://claude.ai/artifact/ELLtN8JcQZwUg5pnc98iNf)
## AI Value Archetype
<!-- Automator / Copilot / Oracle / Creator / Orchestrator -->
Delegated agent with guardrails. The AI doesn't just advise; it does the work of a property manager inside limits the owner sets: dollar caps, safety rules, and RTA notice rules. A person only steps in when something crosses a limit.

## The Bet in One Sentence
<!-- What you're building, for whom, why now -->
Ontario landlords managing 1–10 units will pay a per-unit subscription for an AI that handles maintenance from tenant text to paid vendor within their spending rules, because it ends the 24/7 on-call life without giving up the 8–10% a property manager would take.
## Kill Criteria
<!-- When would you stop? What evidence would kill this bet? -->
These assume an 8-week pilot with about 20 Mississauga/GTA landlords and 50+ units. Kill or pivot if any of these hits:

Triage quality: fewer than 70% of AI work orders are approved without a material edit to urgency, vendor or cost.
Unsafe advice: any AI self-fix suggestion involving gas, electrical or work at height reaches a tenant. This one stops the pilot immediately.
Vendor supply: within 30 days, I can't sign at least 3 vetted vendors per core trade (plumbing, HVAC, electrical, handyman) who accept payment only after photo-verified completion.
Speed: median time from tenant message to booked vendor isn't under 2 hours, against the landlords' own baseline.
Frequency: pilot units average under 1 ticket per unit per quarter. That's too rare to justify a subscription, so pivot to small PM firms.
Willingness to pay: under 30% of pilot landlords convert at about $10–15 per unit per month. That price is my assumption to test, not a benchmark.
