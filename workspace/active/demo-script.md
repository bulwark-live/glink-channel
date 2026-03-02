# Bulwark — Demo Script (Design Partner Screen Share)

**Duration:** 15 minutes
**Audience:** VP Eng / Head of AI at companies deploying AI agents
**Goal:** Get them to say "I need this" and agree to be a design partner
**Setup:** Have dashboard (localhost:5173) and a rogue agent simulation ready before the call

---

## Pre-Call Setup (5 min before)

1. Open Bulwark Dashboard at localhost:5173 — verify it's showing live sessions
2. Have a simulated "good" agent running (normal behavior — tool calls, LLM calls, steady pattern)
3. Have the "rogue" agent script ready to launch mid-demo (it will access unauthorized tools, spike unusual behavior)
4. Open the landing page in another tab (localhost:8080) — you'll share this at the end
5. Mute notifications, close Slack, clean desktop

---

## THE DEMO (15 minutes)

### Act 1: The Problem (0:00 - 3:00)

**[Don't share screen yet. Just talk.]**

> "Thanks for taking the time. Quick question before I show you anything — how many AI agents are you running in production right now?"

*Let them answer. Whatever they say, follow up:*

> "And what happens if one of them goes off-script right now — starts accessing data it shouldn't, makes a decision you didn't authorize, or just starts behaving... weird? How fast would you know?"

*Most will say: "We wouldn't" or "We'd find out from a customer complaint."*

> "That's exactly the problem we're solving. Let me show you what we built."

**Key talking point:** Don't pitch features yet. Make them feel the problem first.

---

### Act 2: The Dashboard — "See Everything" (3:00 - 7:00)

**[Share screen — show the Bulwark Dashboard]**

> "This is Bulwark. What you're looking at is a real-time view of every AI agent running in your stack."

**Walk through the dashboard:**

1. **Agent sidebar** — Point to the agents listed
   > "Here are your registered agents. Green dot means active sessions running right now. You can see at a glance: how many sessions, how many events, what it's costing you."

2. **Live event feed** — Point to events scrolling in
   > "This is the live feed. Every tool call, every LLM request, every action your agent takes — streaming in real-time. You can see the agent just called web_search, then made an LLM call, then wrote to a file. This is what your agents are doing right now."

3. **Click on a session** — Show the session timeline
   > "If I click into this session, I get the full forensics view. Every event in order, with inputs, outputs, duration. This is your audit trail. If something goes wrong, you can reconstruct exactly what happened."

**Key talking point:** Pause and ask: *"Do you have anything like this today?"* (They don't.)

---

### Act 3: The Kill Switch — "The Money Shot" (7:00 - 11:00)

**[This is the moment that closes deals]**

> "Now here's the part that changes everything. Watch this."

1. **Launch the rogue agent** (have a terminal ready, run the script)
   > "I just started a new agent. Watch the feed — it's running normally... tool calls coming in... looks fine..."

2. **Wait 10-15 seconds** — Let them see normal behavior streaming

3. **The rogue behavior starts** — Agent begins accessing unusual tools, hitting unauthorized endpoints
   > "See that? The agent just called an endpoint it's never used before. And again. It's accessing user data it shouldn't be touching. This is what goal drift looks like in real-time."

4. **Hit the Kill button** — Big red button, top right
   > "One click."

5. **Confirm the kill dialog**
   > "Confirm — and the agent is dead."

6. **Show the result** — Session status changes to KILLED, timeline shows the kill event
   > "The agent terminated in under 3 seconds. The session timeline shows exactly when it was killed and why. Full audit trail."

7. **Pause for effect**
   > "That's the difference between Bulwark and everything else out there. LangSmith helps you debug your LLM. We stop your agent from going rogue."

**Key talking point:** This is THE moment. Let it land. Don't rush past it. Watch their reaction.

---

### Act 4: The Integration — "How Easy?" (11:00 - 13:00)

> "You're probably thinking: this looks great, but how hard is it to set up?"

**Show the integration code** (have a code editor open with 3 lines):

```python
import bulwark

bulwark.init(api_key="bwk_...", agent_name="my-agent")

# That's it. Bulwark auto-instruments LangChain, Claude SDK, OpenAI SDK.
```

> "Three lines of code. One-line SDK. We auto-instrument LangChain, Claude Agent SDK, and OpenAI Agents SDK. If you're using a custom framework, we have a manual API — still takes about 5 minutes."

> "You can be up and running before this call ends."

**Key talking point:** Simplicity is a feature. Don't get into technical weeds unless they ask.

---

### Act 5: The Close — "What We're Looking For" (13:00 - 15:00)

> "We're in early access right now — working with a handful of design partners. That means you get direct access to the founding team, you shape the product roadmap, and you get a free tier for 6 months."

> "In return, what we need from you is feedback. What works, what doesn't, what features you need most. 15 minutes a week on a call, and we'll build exactly what you need."

> "Would you be open to being one of our first design partners?"

**If yes:**
> "Great. I'll send you an API key today and a Slack channel invite. We'll have you instrumented by end of week."

**If maybe/need to think:**
> "Totally understand. Can I send you a one-pager that summarizes what you saw today? And would next Tuesday work for a quick follow-up?"

**If no:**
> "Appreciate the honesty. Can I ask — what's the gap? What would need to change for this to be useful to your team?" *(Learn from the no.)*

---

## Post-Call Checklist

- [ ] Send follow-up email within 2 hours (not 2 days)
- [ ] If design partner: send API key + onboarding doc + Slack invite
- [ ] If maybe: send company brief (company-brief.md) + schedule follow-up
- [ ] If no: log the reason — feed into product decisions
- [ ] Log call notes: what they liked, what they questioned, what features they asked for
- [ ] Update tracking sheet with call outcome

---

## Objection Handling

| Objection | Response |
|-----------|----------|
| "We use LangSmith already" | "LangSmith is great for debugging LLM calls. Bulwark is for when your agent goes rogue in production. LangSmith traces prompts. We monitor behavior and have a kill switch. Different tool, different purpose — they're complementary." |
| "Can't we just build this ourselves?" | "You could, and you'd spend 3-6 months on monitoring infrastructure instead of your core product. We have a working SDK, API, dashboard, and kill switch today. You'd have it in 5 minutes." |
| "We don't have rogue agent problems" | "Yet. Every agent we've seen eventually does something unexpected. The question is whether you find out in real-time from Bulwark, or after the fact from a customer complaint — or a headline." |
| "Our agents are simple / low risk" | "That's what every team says until an agent accesses the wrong database, sends the wrong email, or writes insecure code to production. The blast radius of autonomous AI is non-obvious until it happens." |
| "What about NeMo Guardrails / open source?" | "Guardrails are seatbelts — they prevent known-bad inputs. Bulwark is the airbag — we catch unknown-bad behavior at runtime. You need both. We're the runtime safety net." |
| "How much does it cost?" | "Free tier for design partners. Paid starts at $500/mo when you're ready. Scales with agent volume." |
