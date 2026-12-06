# Kill Switch Audit

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | One model provider: Claude, called through the claude.ai artifact's built-in AI. The prototype is also hosted on claude.ai, so hosting and model share one vendor.| H  | Move the triage call to a small backend (e.g. a Supabase edge function) that calls the Claude API directly, and add a second provider (OpenAI or Gemini) as a fallback key.|
| **Abstraction** | | H / M / L | |
| **Routing** | | H / M / L | |
| **Eval** | | H / M / L | |

## Portability Score
<!-- Ready / Partial / Locked -->

## If [primary vendor] doubles pricing tomorrow:
<!-- What's your 48-hour response? -->

## If [primary vendor] ships a competing product:
<!-- What's defensible that they can't replicate? -->
