# Bulwark — Week 3 Alert Rules Engine Spec

**Author:** CTO
**Date:** 2026-03-02
**Scope:** Threshold-based alert rules, alert destinations, auto-kill rules

---

## Goal
Let users define rules that fire when AI agents behave abnormally. Alerts can notify (webhook, dashboard) or act (auto-kill). This is the premium feature — it's the difference between "monitoring" and "safety infrastructure."

---

## 1. Alert Rule Model

### Rule Structure
```json
{
  "id": "rule_abc123",
  "name": "High tool call rate",
  "description": "Alert when an agent makes too many tool calls in a short window",
  "enabled": true,
  "condition": {
    "metric": "tool_call_count",
    "operator": "gt",
    "threshold": 50,
    "window_seconds": 300
  },
  "actions": [
    { "type": "webhook", "url": "https://hooks.slack.com/..." },
    { "type": "dashboard_notification" },
    { "type": "auto_kill" }
  ],
  "scope": {
    "agent_name": null,
    "environment": "production"
  },
  "created_at": "2026-03-02T..."
}
```

### Supported Metrics (Week 3)

| Metric | Description | Example |
|--------|-------------|---------|
| `tool_call_count` | Number of tool calls in window | >50 in 5 min |
| `tool_call_name` | Specific tool was called | tool == "code_execute" |
| `llm_cost_usd` | Cumulative LLM cost in window | >$1.00 in 1 hour |
| `llm_token_count` | Total tokens in window | >100K in 10 min |
| `error_count` | Failed events in window | >10 errors in 5 min |
| `session_duration` | Session running too long | >30 minutes |

### Operators

| Operator | Meaning |
|----------|---------|
| `gt` | Greater than |
| `lt` | Less than |
| `eq` | Equals (for string matching) |
| `contains` | String contains (for tool names, targets) |
| `not_contains` | String does not contain |

---

## 2. Alert Evaluation Engine

### Architecture
- **Background evaluator**: Runs on a configurable interval (default: 10 seconds)
- **Per-rule evaluation**: Each rule queries recent events within its time window
- **Stateless**: Re-evaluates from the event stream each cycle. No complex state machine.
- **Deduplication**: Don't re-fire the same alert within a cooldown period (default: 5 minutes)

### Evaluation Flow
```
Every 10 seconds:
  For each enabled rule:
    1. Query events within rule's time window
    2. Apply metric aggregation
    3. Check if threshold is breached
    4. If breached AND not in cooldown:
       a. Create alert record
       b. Execute actions (notify, auto-kill)
       c. Set cooldown timer
```

### Implementation: Background Task with FastAPI
```python
# Use FastAPI's lifespan to start a background task
import asyncio

async def alert_evaluator():
    while True:
        rules = await get_enabled_rules()
        for rule in rules:
            breached = await evaluate_rule(rule)
            if breached and not in_cooldown(rule):
                await fire_alert(rule)
        await asyncio.sleep(10)
```

---

## 3. Alert Actions

### 3.1 Dashboard Notification
- Alert appears in a notification panel in the dashboard
- Red badge counter on a bell icon in the top bar
- Notification shows: rule name, session affected, metric value, timestamp
- Click to jump to the session timeline (forensics)

### 3.2 Webhook
- HTTP POST to a user-configured URL
- Payload:
```json
{
  "alert_id": "alert_xyz",
  "rule_name": "High tool call rate",
  "severity": "critical",
  "session_id": "ses_abc123",
  "agent_name": "my-agent",
  "metric_value": 67,
  "threshold": 50,
  "timestamp": "2026-03-02T...",
  "dashboard_url": "https://app.bulwark.ai/sessions/ses_abc123"
}
```
- Retry: 3 attempts with exponential backoff
- Supports Slack, Discord, PagerDuty, generic webhooks

### 3.3 Auto-Kill (Premium Feature)
- When rule fires with `auto_kill` action, automatically calls POST /v1/sessions/:id/kill
- The killer feature (literally). This is what no one else has.
- **Safety guardrail**: auto-kill rules require explicit confirmation on creation ("I understand this will automatically terminate agents")
- Dashboard shows auto-kills prominently: "Agent killed by rule: High tool call rate"

---

## 4. Database Schema

```sql
CREATE TABLE alert_rules (
    id TEXT PRIMARY KEY,
    agent_id TEXT REFERENCES agents(id),
    name TEXT NOT NULL,
    description TEXT,
    enabled BOOLEAN DEFAULT true,
    condition JSONB NOT NULL,
    actions JSONB NOT NULL,
    scope JSONB DEFAULT '{}',
    cooldown_seconds INT DEFAULT 300,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE alerts (
    id TEXT PRIMARY KEY,
    rule_id TEXT REFERENCES alert_rules(id),
    session_id TEXT REFERENCES sessions(id),
    agent_name TEXT,
    metric_value FLOAT,
    threshold FLOAT,
    actions_taken JSONB,
    acknowledged BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 5. API Endpoints

```
# Alert Rules CRUD
POST   /v1/rules              — Create a new alert rule
GET    /v1/rules              — List all rules
GET    /v1/rules/:id          — Get rule detail
PUT    /v1/rules/:id          — Update a rule
DELETE /v1/rules/:id          — Delete a rule
POST   /v1/rules/:id/toggle   — Enable/disable a rule

# Alert History
GET    /v1/alerts              — List fired alerts (newest first)
GET    /v1/alerts/unread       — Count of unacknowledged alerts (for badge)
POST   /v1/alerts/:id/ack     — Acknowledge an alert
```

---

## 6. Dashboard Additions

### Alert Bell (Top Bar)
```
[🔔 3]  ← Red badge with unread count
```
- Click to expand notification panel
- Each notification: rule name, time, session link
- "Acknowledge" button to dismiss

### Rules Management Page
- List of rules with enabled/disabled toggle
- Create rule form: metric dropdown, operator, threshold, window, actions
- Test rule button: "Would this rule have fired in the last hour?"

### Alert Indicators in Event Feed + Timeline
- Events that triggered an alert get a warning icon
- Sessions auto-killed show "Auto-killed by rule: {name}"

---

## 7. Pre-built Rule Templates

Ship with 5 default templates users can enable with one click:

| Template | Metric | Threshold | Action |
|----------|--------|-----------|--------|
| Runaway Agent | tool_call_count > 100 / 5min | High activity | Notify + Auto-kill |
| Cost Spike | llm_cost_usd > $5.00 / 1hr | Expensive agent | Notify |
| Sensitive Tool Access | tool_call_name contains "code_execute" | Any code execution | Notify |
| Error Storm | error_count > 20 / 5min | Many failures | Notify |
| Long-Running Session | session_duration > 3600s | Stuck agent | Notify |

---

## 8. Week 3 Deliverables

| # | Deliverable | Done When |
|---|-------------|-----------|
| 1 | Alert rules DB schema + CRUD endpoints | Can create/list/update/delete rules via API |
| 2 | Alert evaluation engine (background task) | Evaluates rules every 10s, fires alerts |
| 3 | Dashboard notification action | Alerts stored, badge count works |
| 4 | Webhook action with retry | POST to webhook URL on alert fire |
| 5 | Auto-kill action | Rule fires → agent automatically killed |
| 6 | Dashboard: alert bell + notification panel | See and acknowledge alerts |
| 7 | Dashboard: rules management page | Create, edit, toggle rules |
| 8 | Pre-built rule templates | 5 templates ready to enable |

---

## 9. Tech Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Evaluation approach | Polling (10s loop) | Simple, no message queue needed for MVP |
| Alert storage | PostgreSQL (same DB) | No new infrastructure |
| Webhook delivery | httpx with retry | Already in our stack |
| Background task | asyncio task in FastAPI lifespan | No Celery/Redis needed yet |
| Rule config format | JSON in JSONB columns | Flexible, easy to extend metrics later |

---

## 10. Non-Goals (Week 3)

- No ML-based anomaly detection (post-MVP, requires data)
- No email notifications (webhook covers Slack/Discord/PagerDuty)
- No complex rule composition (AND/OR chains — single metric per rule for now)
- No real-time WebSocket for alert push (polling is fine)
- No rate limiting on webhook firing
