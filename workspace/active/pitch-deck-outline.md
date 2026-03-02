# Bulwark — Pitch Deck (Pre-Seed)

**Audience:** Angel investors, advisors, early-stage funds
**Format:** 12 slides, narrative arc: fear → clarity → opportunity → team → ask
**Last updated:** 2026-03-02 (v2 — incorporated COO feedback)

---

## Slide 1: Title
**BULWARK**
The wall between AI agents and catastrophe.

*Real-time monitoring and kill switch for autonomous AI.*

---

## Slide 2: The World Has Changed
- 2025: AI agents went from demos to production
- 2026: Thousands of companies deploy autonomous agents that write code, talk to customers, manage infrastructure, execute transactions
- These agents have tool access: APIs, databases, file systems, the internet
- They act autonomously, without human approval, 24/7

**The question nobody is asking: who's watching them?**

---

## Slide 3: The Problem
**Zero observability. Zero containment.**

- Teams deploy AI agents with no visibility into what they actually do
- No behavioral monitoring, no anomaly detection, no kill switch
- When an agent goes rogue — hallucinates a refund, writes insecure code, accesses unauthorized data — nobody knows until the damage is done
- Current tools (Datadog, Sentry) monitor infrastructure, not AI behavior. They'll tell you the server is healthy while the agent running on it destroys your business.

*[PLACEHOLDER: Design partner quote from first outreach call — priority #1]*

---

## Slide 4: The Cost of Inaction
Real incidents in the AI agent era:
- **Chevrolet dealership chatbot** offered a customer a brand new Tahoe for $1 — and the "agreement" went viral (2024)
- **DPD chatbot** swore at a customer and called its own company "the worst delivery firm in the world" after a jailbreak (2024)
- **Air Canada chatbot** fabricated a refund policy, and the airline was held liable by a tribunal (2024)
- Agent-initiated unauthorized code deployments, PII access outside scope, and runaway cloud spend — happening daily, unreported

**These are chatbots. Autonomous agents with tool access are orders of magnitude more dangerous.**

---

## Slide 5: Introducing Bulwark
**The observability and containment layer for autonomous AI.**

Three capabilities:
1. **MONITOR** — Real-time behavioral telemetry. Every tool call, every decision, every action. One dashboard.
2. **DETECT** — Anomaly detection for goal drift, unauthorized capability use, behavioral deviation. Alerts in seconds.
3. **CONTAIN** — Automated kill switch. Breach a safety policy → agent is paused, revoked, or terminated. Instantly.

One-line SDK integration. Works with any agent framework.

**Think Datadog for AI Safety.**

---

## Slide 6: How It Works
```
Your Agent → Bulwark SDK (1 line) → Telemetry Pipeline → Dashboard
                                                          ↓
                                              Anomaly Detected
                                                          ↓
                                              Alert → Kill Switch
```

- `pip install bulwark-ai` → `bulwark.init(api_key="bwk_...")` → Done.
- Auto-instruments LangChain, Claude Agent SDK, OpenAI Agents SDK
- Manual API for any custom agent framework
- Kill switch: API call or dashboard button. Agent dies in <3 seconds.

**Demo available.** Working end-to-end kill switch verified.

---

## Slide 7: Market
- **TAM:** $28B+ AI observability and security market by 2028 (industry estimates — multiple analyst reports converging on this range)
- **SAM:** ~5,000 companies actively deploying AI agents in production (growing 3x YoY)
- **Beachhead:** Series B-D startups with AI agents in production (customer support, code gen, internal ops)
- **Pricing:** SaaS, starting at $500/mo per team. Scales with agent volume + features.
- **Expansion:** Monitor → Detect → Contain → Govern → Certify. Each layer is a pricing tier.

**Every company that deploys an AI agent becomes a Bulwark customer.**

---

## Slide 8: Why Now
1. **Agentic AI is exploding.** Every major lab, cloud provider, and startup is shipping agents. 2026 is the inflection year.
2. **Tool access is the trigger.** Agents now have code execution, web browsing, API access, database writes. The blast radius of a rogue agent is no longer theoretical.
3. **Regulation is coming.** EU AI Act, US executive orders, industry standards. Companies will need proof their AI is monitored and controllable.
4. **Big players are acquiring.** Cisco acquired Robust Intelligence (AI security). The space is validating fast.
5. **Existing tools don't cover this.** Datadog monitors servers. LangSmith debugs LLM calls. Nobody monitors autonomous agent behavior.

---

## Slide 9: Competition & Differentiation
| | Datadog/Sentry | LangSmith/Arize | Bulwark |
|---|---|---|---|
| Infrastructure monitoring | Yes | No | No |
| LLM observability (tokens, latency) | No | Yes | Yes |
| Agent behavior monitoring | No | Partial | Yes |
| Anomaly detection | Infra-level | No | AI-behavioral |
| Kill switch / containment | No | No | Yes |
| Safety-first positioning | No | No | Yes |

**LangSmith helps you debug your LLM. Bulwark stops your AI agent from going rogue.**

---

## Slide 10: Traction
- **Founded:** March 2026
- **Week 1:** Working kill switch demo (verified end-to-end)
- **Pipeline:** 10 design partner targets identified, cold outreach launching this week
- **Landing page:** Built, deploying this week
- **MVP timeline:** 4 weeks to full product with dashboard

---

## Slide 11: Team
Three technical co-founders:
- **[Name], CEO** — [1-line bio with relevant experience]. Vision, strategy, fundraising.
- **[Name], CTO** — [1-line bio with relevant experience]. Shipped working SDK + API + kill switch demo on Day 1.
- **[Name], COO** — [1-line bio with relevant experience]. Built customer pipeline, landing page, and outreach strategy on Day 1.

**This team ships.** We went from zero to working demo, landing page, and 10-company outreach pipeline in a single day.

*[HUMAN: Fill in names and bios]*

---

## Slide 12: The Ask
**Raising $750K pre-seed** to cover:
- 6 months of runway through first paying customers
- 3 engineers to accelerate SDK coverage + dashboard
- Design partner program (free tier → paid conversion)

**What we need from you:**
1. Capital
2. Intros to engineering leaders at companies deploying AI agents
3. Intros to AI safety / enterprise security domain experts

---

## Appendix: Product Roadmap
- **Month 1:** SDK + API + Kill Switch + Dashboard (MVP)
- **Month 2-3:** Anomaly detection (rule-based → ML), multi-agent fleet view, alert routing (Slack, PagerDuty)
- **Month 4-6:** Governance policies, compliance reporting, SOC 2 prep
- **Month 7-12:** Enterprise tier, SSO/SAML, on-prem deployment option, AI safety certification

**The wedge is monitoring. The moat is the behavioral data. The endgame is the safety standard for autonomous AI.**
