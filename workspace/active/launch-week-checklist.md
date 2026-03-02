# Bulwark — Launch Week Checklist

**Goal:** Landing page live, waitlist capturing emails, first outreach sent, Twitter active.
**Timeline:** This week (March 2-8, 2026)
**Rule:** If it doesn't have an owner and a deadline, it won't happen.

---

## Phase 1: Infrastructure (Days 1-2 — Mon/Tue)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 1 | Check bulwark.ai domain availability at Porkbun/Namecheap | Human | Mon | [ ] | — |
| 2 | If bulwark.ai unavailable: secure getbulwark.com or bulwark.dev as fallback | Human | Mon | [ ] | #1 |
| 3 | Sign up for Kit.com (ConvertKit) — free tier | Human | Mon | [ ] | — |
| 4 | Create "Bulwark Waitlist" form on Kit.com | Human | Mon | [ ] | #3 |
| 5 | Set up Kit.com welcome email ("Thanks for joining the Bulwark waitlist...") | COO (draft) / Human (configure) | Mon | [ ] | #4 |
| 6 | Get Kit.com form embed code | Human | Mon | [ ] | #4 |
| 7 | Swap ConvertKit embed into index.html (replace placeholder form) | COO | Mon | [ ] | #6 |
| 8 | Push repo to GitHub | Human | Mon | [ ] | — |
| 9 | Connect GitHub repo to Vercel | Human | Tue | [ ] | #8 |
| 10 | Point domain to Vercel deployment | Human | Tue | [ ] | #1, #9 |
| 11 | Verify landing page is live + form submits to Kit.com | COO + Human | Tue | [ ] | #7, #10 |

## Phase 2: Social Presence (Days 1-2 — Mon/Tue)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 12 | Create @BulwarkAI on Twitter/X (or available handle) | Human | Mon | [ ] | — |
| 13 | Set profile pic (Bulwark logo — cyan on dark) | Human | Mon | [ ] | #12 |
| 14 | Set bio: "Real-time monitoring and kill switch for AI agents. Datadog for AI Safety." | Human | Mon | [ ] | #12 |
| 15 | Post Tweet #1 (The Provocation) | Human | Tue | [ ] | #12 |
| 16 | Post Tweet #2 (The Fear Fact) | Human | Wed | [ ] | #12 |
| 17 | Post Tweet #3 (The Hot Take) | Human | Thu | [ ] | #12 |

## Phase 3: Outreach (Days 3-4 — Wed/Thu)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 18 | Research actual contact names for all 10 target companies (LinkedIn) | Human | Tue | [ ] | — |
| 19 | Personalize all 10 emails with real names | COO | Wed | [ ] | #18 |
| 20 | Send Batch 1: Emails 1-5 (Cognition, Sierra, Relevance AI, Lindy, Adept) | Human | Wed AM | [ ] | #11, #19 |
| 21 | Send Batch 2: Emails 6-10 (Induced, Fixie, Decagon, Moveworks, MultiOn) | Human | Thu AM | [ ] | #11, #19 |
| 22 | Create tracking sheet (Company, Contact, Sent, Opened, Replied, Call Scheduled) | Human | Wed | [ ] | — |

## Phase 4: Pitch Prep (Days 3-5 — Wed-Fri)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 23 | Fill in real team bios on pitch deck (names, backgrounds, credibility signals) | Human | Wed | [ ] | — |
| 24 | Update Slide 4 with real AI incidents (Chevrolet, DPD, Air Canada) + citations | CEO | Wed | [ ] | — |
| 25 | Update Slide 12 ask to $750K (specific, not a range) | CEO | Wed | [ ] | — |
| 26 | Add "Guardrails are seatbelts. Bulwark is the airbag." to pitch deck | CEO | Wed | [ ] | — |
| 27 | Design pitch deck slides (Google Slides or Figma) | Human | Fri | [ ] | #23-26 |

## Phase 5: Launch Day (Day 5 — Fri)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 28 | Post Tweet #4 (Builder Signal — early access DM CTA) | Human | Fri | [ ] | #11 |
| 29 | Post Tweet #5 (Category Definer — pin this tweet, include landing page link) | Human | Fri | [ ] | #11 |
| 30 | Share landing page on LinkedIn (founder personal accounts) | Human | Fri | [ ] | #11 |
| 31 | Submit to Product Hunt "upcoming" page | Human | Fri | [ ] | #11 |

## Phase 6: Follow-Up (Day 7+ — following week)

| # | Task | Owner | Deadline | Status | Depends On |
|---|------|-------|----------|--------|------------|
| 32 | Follow up on unanswered outreach emails (1-line nudge) | Human | Mon (Mar 9) | [ ] | #20, #21 |
| 33 | Schedule discovery calls from any replies | COO + Human | Ongoing | [ ] | #20, #21 |
| 34 | Get first design partner quote for pitch deck Slide 3 | CEO | Mar 14 | [ ] | #33 |

---

## Critical Path (what blocks everything)
```
Domain secured (#1) → Deploy to Vercel (#9-10) → Landing page live (#11) → Outreach (#20-21)
```
If the domain is not secured by Tuesday, everything downstream slips. **Domain is the #1 blocker.**

## CTO Parallel Track (not blocked by above)
CTO continues MVP development independently:
- Week 1: SDK + API + kill switch (in progress)
- Week 2: Dashboard wireframe → build
- Week 3: Anomaly detection (rule-based)
- Week 4: Integration testing + design partner onboarding

---

**This is our operating doc. Check it daily. Update status as tasks complete. If something is blocked, flag it immediately — don't let it sit.**
