# Kill Switch Audit

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | One model provider: Claude, called through the claude.ai artifact's built-in AI. The prototype is also hosted on claude.ai, so hosting and model share one vendor.| H  | Move the triage call to a small backend (e.g. a Supabase edge function) that calls the Claude API directly, and add a second provider (OpenAI or Gemini) as a fallback key.|
| **Abstraction** |The prompt and the JSON output format are written into the page's JavaScript and call the AI directly. The output is already checked and cleaned (urgency, vendor ID and costs are validated), which helps. | H  |Pull out one triage(request, context) → WorkOrder interface with the prompt and JSON schema in a versioned file. The app calls only that interface, never a model directly. |
| **Routing** |Every request goes to one model tier ("default"), no matter how hard it is. If that call fails, live triage fails. |  M /  | Add simple routing: a cheap model for routine and drafting work, a stronger model for emergencies and safety calls, and fallback to the second provider on error or timeout.|
| **Eval** | None. The 4 seeded tickets are hand-written demos, not tests. There's no automatic check of urgency, safety advice or cost accuracy.| H  |Build a 50-case test set from realistic Ontario tenant messages, labelled with the right urgency, safe/unsafe self-fix and vendor trade. Run it against every model or prompt change. Hard gate: zero unsafe self-fix advice. |

## Portability Score
<!-- Ready / Partial / Locked -->
3/5 after the 48-hour actions. Today, switching models means rewriting the page. After the fixes, it's a config change tested against the eval set. What really moves to 4–5 is the eval set: without it, you can't safely switch providers even with the abstraction in place.
## If [Anthropic] doubles pricing tomorrow:
<!-- What's your 48-hour response? -->
Small impact on unit economics. One triage is a single call of a few thousand tokens, roughly cents per ticket, and a unit generates only a few tickets a year. Against a $10–15/unit/month subscription (a pricing assumption), even 2× model costs stays a rounding error. The real risk is being unable to switch quickly. With the abstraction and eval in place, Readyfix routes routine tickets to a cheaper model or another provider within a day, and the eval set proves quality didn't drop.
## If [Anthropic] ships a competing product:
<!-- What's defensible that they can't replicate? -->
Claude (or any assistant) handling "diagnose this and draft a reply" is already table stakes. That's the ~30% of value flagged in the platform threat. What a model provider won't ship: the tenant SMS line, owner spending limits, payment held until photo proof, rated local vendors, Ontario RTA/LTB compliance and the per-property asset history. Readyfix's value sits in that workflow and data, not the model. Defense: keep the model swappable (above) and keep every learning loop in Readyfix's own database (corrections, preferences, vendor outcomes). Then a competing launch costs Readyfix a feature, not the business.
