# Bulwark — Competitive Pricing Analysis & Recommended Grid

**Purpose:** Validate our $500/mo price point. Recommend a pricing structure that's competitive, captures value, and scales.
**Methodology:** Mapped pricing of 4 adjacent competitors (LangSmith, Arize, Datadog, Helicone), analyzed pricing models, and recommended Bulwark's grid.

---

## Competitive Pricing Map

### LangSmith (LangChain)
| Tier | Price | Includes |
|------|-------|----------|
| Developer | Free | 1 seat, 5K traces/mo, 14-day retention |
| Plus | $39/seat/mo | Up to 10 seats, base traces included |
| Enterprise | Custom | Annual invoicing, custom limits |
| Traces | $2.50-$5.00 per 1K traces | 14-day vs 400-day retention |

**Model:** Per-seat + per-trace usage. Low entry, scales with volume.

### Arize AI
| Tier | Price | Includes |
|------|-------|----------|
| Phoenix (OSS) | Free | Self-hosted, unlimited |
| AX Free | $0 | 25K spans/mo, 1GB ingestion, 7-day retention |
| AX Pro | $50/mo | Doubled limits, 15-day retention, email support |
| AX Enterprise | Custom | SOC 2, HIPAA, SLAs, data residency |

**Model:** Usage-based (spans + ingestion). Free tier is generous. Pro is cheap.

### Datadog
| Tier | Price | Includes |
|------|-------|----------|
| Infrastructure | $15/host/mo (annual) | Basic monitoring, 5 containers free |
| APM | $31/host/mo (annual) | Tracing, profiling |
| Full stack | $50+/host/mo | Infrastructure + APM + logs |

**Model:** Per-host. High-water-mark billing. Gets expensive fast at scale (companies routinely pay $50K-$500K/yr).

### Helicone
| Tier | Price | Includes |
|------|-------|----------|
| Free | $0 | 10K requests/mo, 1-month retention |
| Pro | $20/seat/mo | Higher limits |
| Team/Enterprise | Custom | Advanced features |

**Model:** Per-seat + usage. Very affordable. Open-source alternative available.

---

## Key Insights

1. **Free tiers are table stakes.** Every competitor has one. We must have one — it's both a funnel and a trust signal. Developers won't try a monitoring tool without testing it first.

2. **Per-seat is the dominant model** for developer tools. Per-host (Datadog) works for infrastructure but feels wrong for AI agent monitoring — you don't have "hosts," you have agents and sessions.

3. **Usage-based pricing scales revenue with value.** LangSmith charges per trace. Arize charges per span. The more you monitor, the more you pay. This aligns incentives.

4. **$39-50/seat/mo is the sweet spot for paid tiers.** LangSmith Plus is $39/seat. Arize Pro is $50/mo. This is the price point where engineering teams can self-serve without procurement approval.

5. **Our kill switch is a pricing differentiator.** Nobody else has containment. That's a premium feature — it justifies charging more than pure observability tools.

---

## Recommended Bulwark Pricing Grid

### Free — "Starter"
- **Price:** $0
- **For:** Individual developers, testing, POC
- **Includes:**
  - 1 agent
  - 5K events/mo
  - 7-day retention
  - Dashboard access
  - Manual kill switch
  - Community support
- **Why:** Funnel. Let devs try it. Zero friction. This is how we get into companies.

### Pro — "Team"
- **Price:** $49/seat/mo (billed monthly) or $39/seat/mo (annual)
- **For:** Engineering teams deploying AI agents in production
- **Includes:**
  - Unlimited agents
  - 100K events/mo included ($2 per additional 1K events)
  - 30-day retention
  - Automated kill switch (policy-based)
  - Anomaly detection alerts
  - Slack/PagerDuty integrations
  - Email support (24hr response)
  - Up to 10 seats
- **Why:** $39-49/seat lands in team budget. No procurement needed. Kill switch + alerts justify the premium over free observability tools.

### Enterprise — "Fleet"
- **Price:** Custom (starting at $500/mo, invoiced annually)
- **For:** Companies with large-scale agent deployments, compliance requirements
- **Includes:**
  - Unlimited agents, unlimited seats
  - Custom event volume
  - 1-year retention
  - SSO/SAML
  - SOC 2 compliance
  - Dedicated support + SLA
  - On-prem deployment option
  - Custom alert rules + governance policies
  - Audit log exports
- **Why:** Enterprise buyers need compliance, SLAs, and SSO. This is where the big contracts live ($50K-$200K+/yr).

---

## Design Partner Pricing

- **Free for 6 months** (no tier restrictions — full Pro features)
- After 6 months, convert to Pro at a **50% discount for 12 months** as a loyalty incentive
- This gives us real usage data to validate pricing before we charge anyone full price

---

## Revenue Model

| Scenario | Customers | Avg. Revenue | MRR | ARR |
|----------|-----------|-------------|-----|-----|
| Month 3 (design partners) | 5 | $0 (free) | $0 | $0 |
| Month 6 (first paid) | 3 free + 5 paid | $200/mo avg | $1K | $12K |
| Month 12 (growth) | 20 free + 15 paid | $300/mo avg | $4.5K | $54K |
| Month 18 (enterprise) | 50 free + 30 paid + 2 enterprise | $800/mo avg | $25K | $300K |

**Path to $1M ARR:** ~80 paid teams at $49/seat × ~3 seats avg ($147/team) + 3-5 enterprise contracts at $5K+/mo. Achievable in 18-24 months with strong product-market fit.

---

## Pricing Decisions Still Needed

1. **Per-seat vs per-agent vs per-event?** Recommendation: per-seat with event caps. Per-agent penalizes customers for monitoring more (bad incentive). Per-event is harder to predict costs. Per-seat is simple and familiar.

2. **Kill switch in free tier?** Recommendation: Yes, but manual only. Automated kill switch (policy-based) is Pro. This creates a clear upgrade trigger: "I want my agents to auto-kill when they drift."

3. **Annual discount?** Recommendation: Yes, ~20% ($49 → $39/seat). Standard for SaaS. Improves cash flow, reduces churn.

4. **Design partner → paid conversion?** Recommendation: 6 months free, then 50% for 12 months. Don't give away the product forever — but make conversion painless.
