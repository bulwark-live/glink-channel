# Bulwark — Operational Metrics Framework

**Purpose:** Define what we measure from Day 1. If we're not tracking it, we can't improve it.
**Audience:** Internal — founders only. This is our scorecard.

---

## The Funnel

Every SaaS company has a funnel. Ours:

```
Awareness → Signup → Activation → Engagement → Conversion → Expansion
    ↓          ↓         ↓            ↓            ↓            ↓
 Website    Waitlist   First SDK    Weekly       Free→Paid    Seats/
 visits     signups    integration  active use               agents grow
```

---

## Core Metrics (Track from Day 1)

### 1. Top of Funnel — Awareness
| Metric | Definition | Target (Month 1) |
|--------|-----------|-------------------|
| Landing page visits | Unique visitors to bulwark.live | 500 |
| Waitlist signups | Email submissions via Kit.com | 50 |
| Signup conversion rate | Signups / visits | 10% |
| Traffic sources | Where visitors come from (direct, Twitter, outreach, referral) | Track, no target yet |

**Tool:** Kit.com analytics + Vercel Analytics (free)

### 2. Outreach — Pipeline
| Metric | Definition | Target (Month 1) |
|--------|-----------|-------------------|
| Emails sent | Cold outreach emails delivered | 10 (batch 1) |
| Open rate | % of emails opened | >50% |
| Reply rate | % of emails that get a response | >15% |
| Calls scheduled | Discovery calls booked | 3-5 |
| Design partners signed | Verbal yes to design partnership | 2-3 |

**Tool:** Google Sheet (manual tracking for now). Upgrade to a CRM if pipeline exceeds 30 contacts.

### 3. Activation — First Value
| Metric | Definition | Target |
|--------|-----------|--------|
| Time-to-integrate | Minutes from signup to first SDK event landing in dashboard | <15 min |
| First event | Design partner sends their first telemetry event | Within 48hr of onboarding |
| First kill switch | Design partner uses kill switch (manual or auto) for the first time | Within 1 week |
| Onboarding completion rate | % of signups who send ≥1 event | >80% |

**Tool:** Bulwark's own backend (query our events table). We eat our own dogfood.

### 4. Engagement — Stickiness
| Metric | Definition | Target |
|--------|-----------|--------|
| Weekly Active Teams (WAT) | Teams that sent ≥1 event in the past 7 days | Track, grow week-over-week |
| Events per team per day | Average daily telemetry volume per team | Track as baseline |
| Kill switches triggered per week | How often teams use containment | Track — this is the "aha moment" |
| Dashboard DAU | Daily unique logins to Bulwark dashboard | Track |

**Tool:** SQL queries on our own database + simple internal dashboard (can be a Grafana instance or even a Google Sheet updated weekly).

### 5. Conversion — Free to Paid
| Metric | Definition | Target (Month 6+) |
|--------|-----------|-------------------|
| Free → Paid conversion rate | % of free users who upgrade | 15-25% |
| Time to conversion | Days from signup to first payment | <90 days |
| Average revenue per account (ARPA) | Monthly revenue / paying accounts | $200+ |
| MRR | Monthly recurring revenue | Track from first payment |

**Tool:** Stripe dashboard (once we start billing).

### 6. Investor Metrics (for pitch updates)
| Metric | Definition | Why investors care |
|--------|-----------|-------------------|
| Design partners | Active teams using Bulwark | Demand signal |
| Events ingested (total) | Cumulative telemetry events processed | Scale signal |
| Kill switches triggered (total) | Times containment was used | Product-market fit signal |
| NPS / testimonial quotes | Qualitative feedback from design partners | Social proof |
| Burn rate | Monthly cash spend | Runway calculation |
| Runway (months) | Cash / burn rate | Survival signal |

---

## Weekly Operating Rhythm

Every Monday, we review these numbers as a founding team:

```
BULWARK WEEKLY SCORECARD — Week of [date]

FUNNEL:
  Landing page visits:    ___
  Waitlist signups:       ___ (conversion: __%)
  Outreach emails sent:   ___
  Calls scheduled:        ___

PRODUCT:
  Active design partners: ___
  Events ingested (week): ___
  Kill switches (week):   ___
  New bugs reported:      ___

REVENUE:
  MRR:                    $___
  Pipeline value:         $___
  Runway remaining:       ___ months

TOP 3 PRIORITIES THIS WEEK:
  1.
  2.
  3.

BLOCKERS:
  -
```

---

## Tracking Tool Recommendation

**Month 1-3:** Google Sheet. Seriously. Don't over-engineer tracking tools when we have 5 customers. Manual weekly updates force us to actually look at the numbers.

**Month 3-6:** Migrate to a simple dashboard. Options:
- **Grafana** (free, connects to Postgres — query our own data)
- **Retool** (internal tools, free tier)
- **Notion database** (simple, collaborative)

**Month 6+:** Consider proper analytics (Amplitude, Mixpanel, PostHog) once we have enough users to see statistical patterns.

---

## The One Metric That Matters (OMTM)

For each phase of the company, we have ONE metric that matters most:

| Phase | OMTM | Why |
|-------|------|-----|
| Now (pre-launch) | **Waitlist signups** | Demand validation |
| Month 1-2 (design partners) | **Activated design partners** | Product works in the real world |
| Month 3-6 (early revenue) | **Weekly Active Teams** | Stickiness = PMF signal |
| Month 6-12 (growth) | **MRR** | Revenue proves everything |

Right now, our OMTM is **waitlist signups.** Everything we do should ladder up to getting more people to sign up.
