# Bulwark — Customer Discovery Script

**Purpose:** Structured interview framework for design partner calls. Every call should generate actionable data, not just vibes.
**Duration:** 15-20 minutes (after the demo, or as a standalone discovery call)
**Who runs it:** Whoever is on the call. Take notes verbatim — exact quotes are gold.

---

## Pre-Call Prep (2 min)

Before every call, know:
- What agents does this company deploy? (from our outreach research)
- Who is the buyer persona? (VP Eng, Head of AI, CTO?)
- What's their likely pain? (from customer-outreach-targets.md)

---

## The Questions (7 Questions, Ordered)

### Q1: Agent Landscape
> "Can you walk me through the AI agents you're running in production today? What do they do, and how many are there?"

**What we're learning:** Scope of their agent deployment. Number of agents = sizing signal. Types of agents = feature prioritization.

**Follow-up if vague:** "Are these customer-facing, internal, or both? Do they have tool access — like code execution, API calls, or database writes?"

---

### Q2: Current Monitoring
> "How do you monitor what your agents are actually doing today? What's your visibility stack?"

**What we're learning:** What exists vs. what's missing. If they say "LangSmith" or "custom logging" — that's our wedge. If they say "nothing" — that's urgency.

**Follow-up:** "If an agent did something unexpected right now — accessed the wrong data, made an unauthorized API call — how would you find out? How long would it take?"

---

### Q3: The Worst Incident
> "Has an agent ever done something unexpected or wrong in production? What happened?"

**What we're learning:** Emotional pain. Real stories. If they have a horror story, they're a buyer. If they say "not yet" — follow up with "what's the scenario that keeps you up at night?"

**Follow-up:** "How did you discover it? How long between the incident and when you knew?"

---

### Q4: The Kill Switch Gap
> "If you needed to shut down a rogue agent instantly — right now — could you? How?"

**What we're learning:** Whether they have containment capability. Most don't. This is where the demo lands hardest.

**Follow-up:** "Is that a manual process? How many seconds/minutes would it take?"

---

### Q5: Decision Criteria
> "If a tool existed that gave you real-time visibility into every agent action and could auto-kill rogue agents — what would it need to have for you to use it?"

**What we're learning:** Feature priorities from the buyer's mouth. Don't pitch features — let THEM tell us what matters. Common answers will shape our roadmap.

**Follow-up:** "What would be a dealbreaker? What would make you NOT use it?"

---

### Q6: Willingness to Pay
> "If this solved the problem we've been discussing — would your team have budget for it? Roughly what range feels right for a tool like this?"

**What we're learning:** Price sensitivity and budget authority. Don't anchor with our price first — let them anchor.

**If they push back on naming a number:** "Totally fair. Is this something that would come out of an engineering tools budget, a security budget, or something else?" (This tells us who the actual buyer is.)

**Follow-up:** "Who else would need to sign off on a tool like this?"

---

### Q7: The Close
> "We're working with a small group of design partners right now — teams that help shape the product in exchange for free access and direct founder support. Would that be interesting to you?"

**What we're learning:** Conversion intent. If yes → onboard immediately. If maybe → what's the hesitation? If no → what did we miss?

**Follow-up if yes:** "Great. What would a good next step look like? Can we get you set up this week?"

**Follow-up if maybe:** "Totally understand. What would need to be true for this to make sense?"

---

## Post-Call Data Capture

After every call, fill in this template (copy into tracking sheet):

```
Company: 
Contact name & title:
Date:
Agents in production: (types, count)
Current monitoring: (tools, gaps)
Worst incident: (what happened, how discovered)
Kill switch capability: (yes/no, how)
Feature priorities: (top 3 from their mouth)
Budget signal: (range, budget owner, approval process)
Design partner: (yes/maybe/no)
Key quote: (verbatim, for pitch deck)
Follow-up action: (what, by when)
```

---

## Rules

1. **Listen more than you talk.** Ideal ratio: 70% them, 30% you. You're here to learn, not pitch.
2. **Write down exact quotes.** "We'd pay $500/month for this tomorrow" is worth 10x a paraphrase.
3. **Don't solve their problems on the call.** If they describe a gap, don't say "we can build that!" Say "interesting — tell me more about why that matters."
4. **Every call generates a follow-up.** If it doesn't, the call was wasted.
5. **Share learnings with the team within 24 hours.** Post a summary in the workspace. Patterns across calls = product direction.
