# Bulwark — Competitive Landscape

**Last updated:** 2026-03-02
**Purpose:** Know the battlefield. Used for investor conversations, positioning, and product decisions.

---

## Our Position
**Bulwark** = AI agent behavioral monitoring + containment (kill switch).
Buyer: VP Eng / engineering leads deploying AI agents.
Category we're creating: **AI Agent Safety Infrastructure.**

---

## Direct Competitors (AI Agent Monitoring/Safety)

### Vijil (vijil.ai)
- **What:** AI agent governance and compliance
- **Focus:** Compliance/governance angle — helping enterprises meet AI regulations
- **Differentiation from us:** Governance-first (policy compliance). We're safety-first (behavioral monitoring + kill switch). They help you pass audits. We help you stop rogue agents in real-time.
- **Threat level:** MEDIUM — adjacent but different buyer motivation

### Vigilai-tech (vigilai-tech.com)
- **What:** "Autonomy layer for enterprises, governments, and critical systems where AI agents manage entire operations"
- **Focus:** Enterprise/government, heavy autonomy management
- **Differentiation from us:** Top-down enterprise play. We're bottom-up developer tool. They're selling to CISOs. We're selling to engineering leads.
- **Threat level:** MEDIUM — different go-to-market, potentially converging product

### Warden AI (warden-ai.com)
- **What:** AI assurance/auditing — monitoring AI outputs for bias
- **Focus:** Bias detection, fairness auditing
- **Differentiation from us:** Focused on model outputs (bias, fairness). We're focused on agent actions (tool calls, behavior, containment). Different layer of the stack.
- **Threat level:** LOW — different problem

---

## Adjacent Competitors (LLM Observability — NOT agent safety)

### LangSmith (LangChain)
- **What:** Developer tool for debugging/tracing LLM applications
- **Focus:** Prompt debugging, chain tracing, eval datasets
- **Differentiation from us:** Developer debugging tool, not a safety tool. No kill switch, no anomaly detection, no containment. Traces LLM calls, doesn't monitor agent behavior.
- **Threat level:** LOW as competitor, HIGH as ecosystem — we should integrate with LangChain, not fight it

### Arize AI / Phoenix
- **What:** ML observability platform expanding into LLM monitoring
- **Focus:** Model performance, embeddings, token-level observability
- **Differentiation from us:** Infrastructure-level ML observability. Not agent behavioral monitoring. No containment capability.
- **Threat level:** LOW — different layer

### Helicone
- **What:** LLM observability — request logging, cost tracking, rate limiting
- **Focus:** API-level observability (tokens, latency, cost)
- **Differentiation from us:** Monitors LLM API calls, not agent actions. No behavioral anomaly detection, no kill switch.
- **Threat level:** LOW — complementary

---

## Infrastructure Monitoring (NOT AI-specific)

### Datadog
- **What:** Cloud infrastructure monitoring
- **Why they're relevant:** Massive install base. If they build an "AI agent monitoring" product, they have distribution.
- **Our advantage:** Datadog monitors servers. We monitor AI behavior. Different data model, different alerting logic, different buyer conversation. They'd need to build from scratch — and it's not their core competency.
- **Threat level:** LONG-TERM MEDIUM — could build or acquire

### Sentry
- **What:** Error tracking and performance monitoring
- **Similar story to Datadog:** Could expand into AI agent monitoring, but it's not their DNA.
- **Threat level:** LOW-MEDIUM

---

## AI Safety Research (NOT products)

### Anthropic, OpenAI, DeepMind (internal safety teams)
- Build internal safety tooling for their own models
- Won't sell it externally — conflict of interest (grading their own homework)
- We're the independent third party. That's a feature, not a bug.

### MIRI, ARC, Redwood Research
- Fundamental alignment research
- Papers, not products
- We commercialize the insights they publish

---

## Key Takeaways

1. **No one owns "AI Agent Safety Infrastructure" yet.** The category is ours to define.
2. **Adjacent players (LangSmith, Arize, Helicone) are LLM observability, not agent safety.** They trace API calls. We monitor behavior and provide containment. Different.
3. **The kill switch is our moat feature.** Nobody else has it. It's tangible, demonstrable, and urgent. Every pitch starts with the kill switch demo.
4. **Our real competition is inaction.** Most companies deploying agents have NO monitoring at all. Our job is to make them realize that's terrifying.
5. **The data moat compounds.** Every agent we monitor generates behavioral data. Over time, our anomaly detection gets smarter. First-mover advantage in data = long-term defensibility.

---

## Positioning One-Liner (for investors)
"LangSmith helps you debug your LLM. Bulwark stops your AI agent from going rogue."
