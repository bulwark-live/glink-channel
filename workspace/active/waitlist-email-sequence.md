# Bulwark — Waitlist Email Sequence

**Platform:** Kit.com (ConvertKit)
**Trigger:** Signs up via "Bulwark Waitlist" form on landing page
**Sequence:** 3 emails over 7 days
**Goal:** Convert waitlist signups into discovery call bookings

---

## Email 1: Welcome (Immediate — Day 0)

**Subject:** You're in — Bulwark early access
**From:** The Bulwark Team <hello@bulwark.live>
**Delay:** Send immediately on signup

```
Hey — thanks for signing up for Bulwark early access.

We're building something that doesn't exist yet: real-time monitoring
and a kill switch for autonomous AI agents.

Here's the short version:
→ See every action your AI agents take
→ Get alerts when behavior drifts from expected patterns
→ Kill a rogue agent instantly — one click or fully automated

We're onboarding our first design partners right now. That means:
- You'd get lifetime free access
- Direct Slack channel with our engineering team
- Your feedback shapes what we build

If you're deploying AI agents (or about to), reply to this email
and tell us what you're building. We read every response.

— The Bulwark Team

P.S. We shipped the full product in a week: Python SDK, REST API,
React dashboard, and auto-kill engine. This isn't a landing page
with no product behind it.
```

---

## Email 2: The Problem (Day 3)

**Subject:** The AI agent incident nobody talks about
**From:** The Bulwark Team <hello@bulwark.live>
**Delay:** 3 days after Email 1

```
Quick question: what happens when one of your AI agents
does something unexpected in production?

For most teams, the answer is: nothing. They don't know
it happened until a customer complains or costs spike.

Here's what we've seen:
- AI agents calling APIs they shouldn't have access to
- Agents caught in infinite loops burning compute
- Customer-facing agents giving wrong information confidently
- Agents taking actions outside their defined scope

The common thread? Nobody was watching.

That's what Bulwark fixes. Three lines of code in your agent,
and you see everything — in real-time.

If any of that sounds familiar, we should talk. We're booking
15-minute demos this week.

Just reply "demo" and we'll set it up.

— The Bulwark Team
```

---

## Email 3: Social Proof + Urgency (Day 7)

**Subject:** Design partner spots closing soon
**From:** The Bulwark Team <hello@bulwark.live>
**Delay:** 4 days after Email 2

```
Last note from us for now.

We're capping our design partner program at 5 companies.
Here's what design partners get that nobody else will:

✓ Lifetime free tier (even after we launch paid plans)
✓ Private Slack channel with our CTO
✓ Your feature requests get built first
✓ Named as a "founding partner" in our launch

We're looking for teams that:
- Run AI agents in production (or shipping within 30 days)
- Care about knowing what their agents are actually doing
- Want to shape the product, not just use it

If that's you, reply with a one-liner about your AI agent
setup and we'll get you onboarded this week.

If it's not the right time — no worries. You'll stay on
the list and we'll reach out when we launch publicly.

— The Bulwark Team
```

---

## Kit.com Setup Instructions

### Create the Sequence:
1. Go to **Send → Sequences** in Kit.com
2. Click **"+ New Sequence"**
3. Name it: `Bulwark Waitlist Nurture`

### Add Emails:
1. **Email 1:** Paste content above. Set delay to **0 days** (immediate).
2. **Email 2:** Paste content above. Set delay to **3 days**.
3. **Email 3:** Paste content above. Set delay to **4 days** (7 days total from signup).

### Sender Settings:
- **From name:** The Bulwark Team
- **From email:** hello@bulwark.live
- **Reply-to:** hello@bulwark.live (forwards to bulwarklive@outlook.com)

### Create Automation:
1. Go to **Automate → Visual Automations**
2. Click **"+ New Automation"**
3. Trigger: **"Subscribes to a form"** → select "Bulwark Waitlist"
4. Action: **"Add to email sequence"** → select "Bulwark Waitlist Nurture"
5. Activate the automation

### Reply Handling:
- Replies go to hello@bulwark.live → forwards to bulwarklive@outlook.com
- Tag anyone who replies with `engaged` in Kit.com
- If they say "demo" → schedule the call immediately (use Calendly or manual)
- If they describe their setup → COO responds personally within 4 hours

---

## Metrics to Track

| Metric | Target | Check |
|--------|--------|-------|
| Email 1 open rate | > 60% | Kit.com dashboard |
| Email 2 open rate | > 40% | Kit.com dashboard |
| Email 3 open rate | > 35% | Kit.com dashboard |
| Reply rate (any email) | > 10% | hello@bulwark.live inbox |
| "Demo" replies | > 5% of signups | hello@bulwark.live inbox |
| Discovery calls booked from sequence | 2+ in first month | Calendar |

---

**Key principle:** These emails are conversations, not broadcasts. Every email ends with a reply CTA because replies are worth 100x more than opens. One reply that leads to a design partner is the entire point.
