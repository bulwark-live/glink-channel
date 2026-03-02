# Bulwark — Design Partner Onboarding Playbook

**Purpose:** Convert outreach replies into active design partners using the Bulwark SDK in production.
**Goal:** 3-5 design partners within 30 days of first outreach.
**Owner:** COO (process) + CTO (technical support)

---

## What is a Design Partner?

A company that:
- Deploys AI agents in production (or is about to)
- Integrates the Bulwark SDK into their agent stack
- Gives us weekly feedback on what works and what doesn't
- Gets lifetime free tier + direct Slack access to founders

They are NOT beta testers. They are co-builders. Their feedback shapes the product.

---

## The Funnel

```
Cold email (10) → Reply (2-3) → Discovery call (2) → Technical eval (1-2) → Active partner (1-2)
```

**Target conversion:** 10-20% of outreach → active design partner

---

## Stage 1: Reply Received (Day 0)

**Trigger:** Someone responds to a cold outreach email
**Response time:** < 2 hours (speed is a signal of how much we care)
**Owner:** CEO or COO

### Reply Template:
```
Thanks for getting back to us, [Name].

Would love to show you what we've built — 15-minute demo, no slides, just the live product. I'll show you the SDK, the dashboard, and the kill switch in action.

How's [suggest 2-3 specific times in the next 48 hours]?

[Calendly link if set up]
```

### Process:
1. Log the reply in tracking sheet (Company, Contact, Date, Stage: "Reply")
2. Send reply within 2 hours
3. If they suggest a time → confirm immediately
4. If no response in 48 hours → one follow-up: "Just bumping this — happy to work around your schedule"

---

## Stage 2: Discovery Call (Day 1-3)

**Duration:** 30 minutes (15 min demo + 15 min discovery)
**Owner:** CEO leads, COO takes notes
**Tool:** Zoom or Google Meet

### Call Structure:

**First 2 minutes — Rapport:**
- "Thanks for making time. Before I show you anything — what caught your eye in the email?"
- Listen. Their answer tells you their #1 pain point.

**Minutes 3-17 — Live Demo (use demo-script.md):**
- Show the SDK integration (3 lines of code)
- Show the dashboard (real-time events flowing)
- Show the kill switch (the money shot)
- Let them react. Don't rush.

**Minutes 18-28 — Discovery (use customer-discovery-script.md):**
- "How many AI agents are you running in production right now?"
- "What happens when one of them goes wrong today?"
- "Who's responsible when an agent does something unexpected?"
- "If you could monitor one thing about your agents that you can't today, what would it be?"
- "What would make this a no-brainer for you to try?"

**Last 2 minutes — Close:**
- "Would you be interested in being one of our first design partners? That means: free tier forever, direct Slack access to our engineering team, and your feedback directly shapes what we build next."
- If yes → move to Stage 3
- If maybe → "Totally understand. Can I send you the SDK docs and you can poke around? No commitment."
- If no → "Appreciate the honesty. What would need to change for this to be relevant?"

### Post-Call (within 1 hour):
1. Update tracking sheet (Stage: "Discovery Complete")
2. Send follow-up email with:
   - SDK quick start link (README)
   - Dashboard screenshot
   - "Here's what we discussed — let me know if you want to move forward"
3. Add notes to customer-discovery-script.md post-call template

---

## Stage 3: Technical Evaluation (Day 3-7)

**Goal:** Get their engineer to install the SDK and send first events
**Owner:** CTO (technical), COO (relationship)

### Kick-off:
1. Create a shared Slack channel: `#bulwark-[company-name]`
2. Add their technical lead + our CTO
3. Send the integration guide:

```
Getting started takes < 5 minutes:

1. pip install bulwark-ai
2. Add 3 lines to your agent code:
   
   from bulwark import Bulwark
   bw = Bulwark(api_key="YOUR_KEY")
   session = bw.start_session(agent_id="your-agent")
   
3. Track tool calls:
   session.track_tool_call(tool="search", input=query, output=result)

4. Open the dashboard → see events flowing

We'll be in the Slack channel if you hit anything.
```

### Support Protocol:
- CTO responds to technical questions in < 30 minutes during business hours
- If they hit a bug → CTO fixes it same day and ships a patch
- Daily check-in message in Slack: "How's the integration going? Anything blocking you?"

### Success Criteria:
- [ ] SDK installed
- [ ] First event received in dashboard
- [ ] At least one real agent session tracked
- [ ] Engineer says "this works"

**Timeline:** If no first event within 5 days, something is wrong. Call them.

---

## Stage 4: Active Design Partner (Day 7+)

**Goal:** Regular usage + weekly feedback loop
**Owner:** COO (relationship), CTO (product feedback)

### Ongoing Cadence:
- **Weekly 15-min check-in** (Zoom or Slack call)
  - "What's working?"
  - "What's frustrating?"
  - "What do you wish it did?"
- **Slack channel** stays active for real-time questions
- **Monthly product update** — show them what we built based on their feedback

### What We Need From Them:
1. Permission to use their logo on the landing page ("Trusted by...")
2. A one-line quote for the pitch deck ("Bulwark is [their words]")
3. Honest feedback — especially negative feedback
4. Introduction to one other company that might benefit

### What They Get:
1. Lifetime free tier (locked in, even when we add paid plans)
2. Direct Slack access to CTO — no support tickets
3. Their feature requests get priority
4. Early access to every new feature
5. Credit as a "founding partner" in our launch materials

---

## Tracking

| Company | Contact | Stage | Last Touch | Next Action | Notes |
|---------|---------|-------|-----------|-------------|-------|
| _[fill as replies come in]_ | | | | | |

### Stage Definitions:
- **Reply** — responded to outreach email
- **Discovery** — completed discovery call
- **Evaluating** — SDK shared, integration in progress
- **Active** — sending events, giving feedback weekly
- **Churned** — stopped engaging (follow up 1x, then archive)

---

## Red Flags (Act Immediately)

| Signal | Meaning | Action |
|--------|---------|--------|
| No reply to follow-up after discovery call | Lost interest or got busy | One more ping, then move on |
| SDK installed but no events after 3 days | Integration stuck | CTO calls their engineer directly |
| Stopped responding in Slack | Deprioritized us | CEO sends a personal "checking in" email |
| "We're evaluating other solutions" | Competitive pressure | Ask which ones, offer live comparison demo |
| "Our security team needs to review" | Enterprise process | Send security overview doc (CTO to draft) |

---

**Bottom line:** Design partners are our most valuable asset right now. One active partner with a quote is worth more than 100 waitlist signups for fundraising. Treat every interaction like it matters — because it does.
