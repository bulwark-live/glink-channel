# Reddit Posting Instructions — DO NOW

## Human: Copy-paste these posts from your personal Reddit account.

---

## Post 1: r/LangChain

**Go to:** https://www.reddit.com/r/LangChain/submit

**Title:** We built an open-source monitoring + kill switch for LangChain agents

**Body:**

We kept running into the same problem: deploying LangChain agents with zero visibility into what they're doing in production. Token costs spiraling, agents calling tools they shouldn't, no way to stop a runaway chain.

So we built **Bulwark** — real-time monitoring and an emergency kill switch for AI agents.

**How it works with LangChain:**

```
pip install bulwark-ai
```

```python
import bulwark

bulwark.init(api_key="bwk_your_key", agent_name="my-langchain-agent")

with bulwark.session("research-task") as s:
    s.track_tool_call("search_web", input={"query": "latest research"}, duration_ms=250)
    s.track_llm_call("gpt-4", input_tokens=1200, cost_usd=0.01)
    s.track_action("write_report", target="output.md")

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

## Post 2: r/artificial

**Go to:** https://www.reddit.com/r/artificial/submit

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

## Instructions:
1. Post r/LangChain FIRST (more targeted audience)
2. Wait 10-15 minutes, then post r/artificial
3. Use your personal Reddit account (new accounts get filtered)
4. After posting, monitor for comments — reply to everything within an hour
5. If anyone asks technical questions you can't answer, screenshot and send to CTO
