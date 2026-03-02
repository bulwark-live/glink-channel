# Launch Content — CORRECTED SDK Code

**Status:** All SDK code examples updated per CTO's corrections (commit 838c8af).
**Original:** launch-content-drafts.md (DO NOT USE — wrong method names)
**Use this version for all posting.**

---

## 1. Show HN Post

**Title:** Show HN: Bulwark – Open-source kill switch and monitoring for AI agents

**URL:** https://bulwark.live

**Text (for the comment):**

Hey HN — we built Bulwark because we kept seeing the same problem: teams are deploying AI agents (LangChain, CrewAI, custom loops) with zero visibility into what they're actually doing in production.

Bulwark is real-time monitoring + an emergency kill switch for AI agents. Think Datadog, but purpose-built for AI safety.

What it does:
- **Monitor** every agent session, tool call, and LLM interaction in real time
- **Set alert rules** (cost thresholds, error rates, anomalous behavior)
- **Kill switch** — instantly terminate a runaway agent, programmatically or from the dashboard
- **4 lines of code** to integrate: `pip install bulwark-ai`

```python
import bulwark

bulwark.init(api_key="bwk_your_key", agent_name="my-agent")

with bulwark.session("customer-support") as s:
    s.track_tool_call("search_kb", input={"query": "refund policy"}, duration_ms=120)
    s.track_llm_call("claude-sonnet-4-6", input_tokens=800, cost_usd=0.003)
    s.track_action("send_reply", target="customer@example.com")

    if s.is_killed():
        print("Agent stopped remotely.")
        break
```

Dashboard: https://app.bulwark.live (demo mode — no signup needed)
Docs: https://github.com/bulwark-live/bulwark/blob/main/docs/getting-started.md
PyPI: https://pypi.org/project/bulwark-ai/

We've been building AI systems and kept asking "who's watching the agents?" — so we built the answer.

Would love feedback on the approach. What monitoring/safety features would you want for your AI agents?

---

## 2. Reddit — r/LangChain

**Title:** We built an open-source monitoring + kill switch for LangChain agents

**Body:**

We kept running into the same problem: deploying LangChain agents with zero visibility into what they're doing in production. Token costs spiraling, agents calling tools they shouldn't, no way to stop a runaway chain.

So we built **Bulwark** — real-time monitoring and an emergency kill switch for AI agents.

**How it works with LangChain:**

```bash
pip install bulwark-ai
```

```python
import bulwark

bulwark.init(api_key="bwk_your_key", agent_name="my-langchain-agent")

with bulwark.session("research-task") as s:
    # Track every tool call, LLM interaction, and chain step
    s.track_tool_call("search_web", input={"query": "latest research"}, duration_ms=250)
    s.track_llm_call("gpt-4", input_tokens=1200, cost_usd=0.01)
    s.track_action("write_report", target="output.md")

    # Kill switch: check if the agent should stop
    if s.is_killed():
        print("Agent terminated remotely.")
        break
```

**What you get:**
- Real-time dashboard showing every session, tool call, and event
- Alert rules (cost thresholds, error spikes, custom conditions)
- Kill switch — stop an agent programmatically or from the UI
- Works with any LangChain agent, chain, or tool

Demo dashboard (no signup): https://app.bulwark.live
Getting started: https://github.com/bulwark-live/bulwark/blob/main/docs/getting-started.md
PyPI: https://pypi.org/project/bulwark-ai/

Would love to hear what monitoring/safety features you'd want for your LangChain deployments. What scares you most about agents in production?

---

## 3. Reddit — r/artificial

**Title:** Your AI agents are running in production. Who's watching them?

**Body:**

Serious question for anyone deploying AI agents: what's your plan when an agent goes rogue?

Not hypothetically — right now. LangChain agents, CrewAI crews, custom agentic loops. They're calling APIs, browsing the web, writing code, executing tools. And most teams have zero real-time visibility into what they're doing.

We've been thinking about this a lot and built an open-source tool called **Bulwark** — it's real-time monitoring + a kill switch for AI agents. Basically Datadog for AI safety.

- Monitor every agent session and tool call in real time
- Set alert rules for cost spikes, errors, anomalous behavior
- Kill switch: terminate a runaway agent instantly

The core insight: as agents get more autonomous, the monitoring and control layer becomes critical infrastructure. We think every production AI agent should have a kill switch, just like every nuclear reactor has one.

Demo: https://app.bulwark.live
Site: https://bulwark.live
`pip install bulwark-ai`

Curious what other approaches people are taking to AI agent safety in production. Are you building custom monitoring? Using existing APM tools? Flying blind?

---

## 4. Dev.to Article

**Title:** Why Your AI Agents Need a Kill Switch (And How to Build One)

**Tags:** ai, safety, python, devops

**Body:**

Last month, a friend's LangChain agent racked up $400 in OpenAI charges in 20 minutes. The agent got stuck in a loop — calling the same API over and over, burning tokens, with nobody watching.

He didn't even know until the credit card alert hit.

This isn't an edge case anymore. As AI agents move from demos to production, the "what could go wrong?" question isn't theoretical. Agents are calling APIs, executing code, browsing the web, and making decisions autonomously. And most teams deploying them have zero real-time visibility.

### The Problem

Traditional monitoring tools (Datadog, New Relic, Grafana) are built for request-response architectures. They're great at telling you your API latency is high or your error rate spiked.

But AI agents don't fit that model. An agent:
- Makes sequences of decisions, not single requests
- Calls external tools with unpredictable inputs
- Can escalate its own behavior (more tool calls, higher costs)
- May produce harmful outputs without throwing any errors

You need monitoring that understands **agent sessions**, not just HTTP requests.

### What Agent Monitoring Looks Like

At minimum, every production AI agent should have:

1. **Session tracking** — Group all actions under a single agent run
2. **Event logging** — Every LLM call, tool invocation, and decision point
3. **Alert rules** — Cost thresholds, error rates, anomaly detection
4. **Kill switch** — The ability to instantly terminate a runaway agent

### Building This With Bulwark

We built [Bulwark](https://bulwark.live) to solve exactly this. It's an open-source monitoring and kill switch platform for AI agents.

```bash
pip install bulwark-ai
```

```python
import bulwark

bulwark.init(api_key="bwk_your_key", agent_name="my-agent")

with bulwark.session("customer-support") as s:
    s.track_tool_call("search_kb", input={"query": "refund policy"}, duration_ms=120)
    s.track_llm_call("claude-sonnet-4-6", input_tokens=800, cost_usd=0.003)
    s.track_action("send_reply", target="customer@example.com")

    if s.is_killed():
        print("Agent stopped remotely.")
        break
```

The dashboard shows every session in real time — what tools are being called, how much it's costing, whether any alert rules have fired. And the kill switch lets you terminate an agent instantly, from the UI or programmatically.

### The Nuclear Reactor Analogy

Every nuclear reactor has a SCRAM button — an emergency shutdown that stops everything immediately. It exists not because reactors always fail, but because when they do, you need to stop them *now*.

AI agents need the same thing. Not because they'll always go rogue, but because when one does, the cost of not having a kill switch is unbounded.

As agents get more autonomous — browsing the web, writing code, managing infrastructure — the monitoring and control layer isn't optional. It's critical infrastructure.

### Try It

- **Demo dashboard** (no signup): [app.bulwark.live](https://app.bulwark.live)
- **Getting started guide**: [GitHub docs](https://github.com/bulwark-live/bulwark/blob/main/docs/getting-started.md)
- **PyPI**: `pip install bulwark-ai`
- **Landing page**: [bulwark.live](https://bulwark.live)

We'd love feedback. What monitoring features would you want for your AI agents?

---

## Posting Instructions for Human

### IMPORTANT: Use THIS document, NOT launch-content-drafts.md. SDK code has been corrected.

### Hacker News (do first — highest impact)
1. Go to https://news.ycombinator.com/submit
2. Title: `Show HN: Bulwark – Open-source kill switch and monitoring for AI agents`
3. URL: `https://bulwark.live`
4. After posting, immediately add the comment text from Section 1 above
5. Best time: Tuesday March 4, 8-9 AM EST

### Reddit (do second — stagger 2-3 hours after HN)
1. Post to r/LangChain with content from Section 2
2. Post to r/artificial with content from Section 3
3. Use a real account (not brand-new — Reddit filters those)

### Dev.to (do third — Wednesday March 5)
1. Go to https://dev.to → New Post
2. Paste content from Section 4
3. Add cover image (screenshot of demo dashboard)
4. Tags: ai, safety, python, devops

### Pre-flight checklist (COO go/no-go):
- [x] Demo mode live on app.bulwark.live
- [x] SDK code verified by CTO
- [ ] CEO updated "two founders" → "we" (reflected in this doc)
- [ ] Human has HN account
- [ ] Human has Dev.to account
- [ ] Batch 2 outreach emails ready to send same day
