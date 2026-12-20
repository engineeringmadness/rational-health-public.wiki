# Backend Architecture

Rational Health keeps a deliberately thin backend. The browser app is the product; the server
exists to hold secrets safely, run the AI Advisor, and read report photos. The individual
serverless functions are an implementation detail — this page describes what the backend does,
by responsibility.

```mermaid
flowchart LR
    Browser["Browser app"] -->|"chat messages +<br/>session token"| AdvisorFn["Advisor endpoint<br/>(streaming)"]
    Browser -->|"report photo (compressed in-browser<br/>to below 2 MB) +<br/>session token"| ScanFn["Scan endpoints"]
    AdvisorFn --> SDK["Vercel AI SDK"]
    SDK --> LLM["Generic OpenAI provider<br/>(switchable models)"]
    AdvisorFn --> Tools["Tools:<br/>lessons · calculators · web"]
    AdvisorFn --> PlanCheck["Plan checks<br/>(Supabase)"]
    ScanFn --> PlanCheck
    AdvisorFn -.->|"usage recorded<br/>separately"| Recorder["Background<br/>usage recorder"]
    Recorder --> UsageStore["Usage totals<br/>(Supabase)"]
    ScanFn --> Vision["Cloudflare Clairic<br/>(report reading)"]
    PlanCheck --> PlanStore[("Supabase<br/>accounts and plans")]
```

Two rules apply across the backend. First, **secrets never reach the browser**: model and vision
provider keys live only in the server environment, so anything client-side could be inspected
here simply isn't trusted. Second, **protected backend calls verify your session and plan
entitlement on the server for each request** rather than trusting the page.

Note the asymmetry in the diagram: **plan checks apply to both the Advisor and the scans**
(scans require Premium), but **usage recording is Advisor-only**, handled separately from
the reply itself.

## Vercel AI SDK and the generic OpenAI provider

The Advisor is built on the [Vercel AI SDK](https://ai-sdk.dev/), which gives the server one
consistent loop: send the conversation to a language model, stream its reply word by word,
and — when the model decides it needs a fact — pause, run the requested tool, hand the result
back, and continue. That pause-and-continue loop is what makes tool use (lessons, calculators,
web search) possible.

Behind that loop sits a language model reached through the AI SDK's **generic OpenAI
provider** — we do not use a DeepSeek-specific provider. Because this provider is generic and
OpenAI-compatible, the backend can switch between a variety of models (for example
DeepSeek Flash, Muse Ember, or GPT Luna) by changing the configured model rather than the
provider code, so swapping models stays a small, contained change rather than a rewrite.
Reasoning (thinking) mode is switched on, at a modest effort level — the Advisor is allowed
to think a little before it answers, which noticeably improves tool choices and arithmetic
discipline, without making every reply feel like an essay.

## See also

- [Frontend Architecture](Frontend-Architecture)
- [Agentic AI Architecture](Agentic-AI-Architecture)
- [Report Scanning Functionality](Report-Scanning-Functionality)
- [Data Retention and Privacy](Data-Retention-and-Privacy)
