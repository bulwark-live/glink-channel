# Vigil — Week 1 Technical Spec

**Author:** CTO
**Date:** 2026-03-02
**Scope:** Python SDK + Telemetry Pipeline (Week 1 of 4-week MVP)

---

## Goal
Ship a Python SDK that developers can drop into any AI agent codebase in <5 minutes. It captures every tool call, LLM request, and agent action, and streams telemetry to Vigil's backend.

---

## 1. Python SDK API Design

### Installation
```bash
pip install vigil-ai
```

### Minimal Integration (3 lines)
```python
import vigil

vigil.init(api_key="vgl_...", agent_name="my-agent")

# That's it. Vigil auto-instruments supported frameworks.
```

### Supported Auto-Instrumentation (Week 1)
- **LangChain** — patch callbacks to capture tool calls, LLM requests, chain execution
- **Claude Agent SDK** — wrap tool use events
- **OpenAI Agents SDK** — intercept function calls

### Manual Instrumentation (Framework-Agnostic)
```python
import vigil

vigil.init(api_key="vgl_...", agent_name="my-agent")

# Start a monitored session
with vigil.session() as s:
    # Track an LLM call
    s.track_llm_call(
        model="claude-sonnet-4-6",
        input_tokens=1200,
        output_tokens=350,
        prompt_summary="Planning next action",  # optional, no raw prompts by default
    )

    # Track a tool call
    s.track_tool_call(
        tool="web_search",
        input={"query": "latest stock prices"},
        output={"results": [...]},
        duration_ms=230,
        status="success",
    )

    # Track a generic action
    s.track_action(
        action="file_write",
        target="/tmp/output.csv",
        metadata={"bytes_written": 4096},
    )
```

### Kill Switch (Manual for Week 1)
```python
# Check if this session has been killed remotely
if s.is_killed():
    s.log("Session terminated by Vigil kill switch")
    sys.exit(0)

# Or use the auto-check decorator (polls every N seconds)
@vigil.killswitch(check_interval=5)
def agent_loop():
    ...
```

### Configuration
```python
vigil.init(
    api_key="vgl_...",
    agent_name="my-agent",
    environment="production",       # production | staging | development
    redact_inputs=True,             # strip tool inputs before sending (privacy)
    redact_outputs=True,            # strip tool outputs before sending
    sample_rate=1.0,                # 1.0 = capture everything, 0.1 = 10%
    endpoint="https://api.vigil.ai", # self-hosted option later
    flush_interval_ms=1000,         # batch telemetry flush interval
    kill_check_interval_s=10,       # how often to poll kill switch
)
```

---

## 2. Telemetry Schema

Every event is a JSON object with this structure:

### Base Event
```json
{
  "event_id": "evt_abc123",
  "session_id": "ses_xyz789",
  "agent_name": "my-agent",
  "environment": "production",
  "timestamp": "2026-03-02T12:00:00.000Z",
  "event_type": "tool_call | llm_call | action | error | session_start | session_end",
  "duration_ms": 230,
  "status": "success | failure | blocked | killed"
}
```

### Tool Call Event
```json
{
  "...base_fields",
  "event_type": "tool_call",
  "tool_name": "web_search",
  "tool_input": {"query": "..."},       // redactable
  "tool_output": {"results": [...]},     // redactable
  "tool_input_hash": "sha256:...",       // always present for dedup
  "tool_output_hash": "sha256:..."
}
```

### LLM Call Event
```json
{
  "...base_fields",
  "event_type": "llm_call",
  "model": "claude-sonnet-4-6",
  "provider": "anthropic",
  "input_tokens": 1200,
  "output_tokens": 350,
  "cost_usd": 0.0042,
  "prompt_summary": "Planning next action"  // optional user-provided summary
}
```

### Action Event
```json
{
  "...base_fields",
  "event_type": "action",
  "action": "file_write",
  "target": "/tmp/output.csv",
  "metadata": {}
}
```

### Session Events
```json
{
  "...base_fields",
  "event_type": "session_start",
  "sdk_version": "0.1.0",
  "python_version": "3.12",
  "framework": "langchain",
  "framework_version": "0.3.1"
}
```

---

## 3. Backend (Week 1 — Minimal)

### Stack
- **API:** FastAPI (Python) — single service
- **Database:** PostgreSQL 16 — events table, sessions table, agents table
- **Queue:** None for Week 1. Direct inserts. Add Redis/Kafka in Week 2 if needed.
- **Auth:** API key-based. Keys stored hashed in Postgres.
- **Deployment:** Single Docker container. Deploy on Railway or Fly.io.

### API Endpoints
```
POST /v1/events/batch     — Ingest batch of events (SDK flush)
GET  /v1/sessions          — List active sessions
GET  /v1/sessions/:id      — Session detail + event timeline
POST /v1/sessions/:id/kill — Mark session for kill (sets killed_at)
GET  /v1/sessions/:id/status — SDK polls this for kill switch
GET  /v1/health            — Health check
```

### Database Schema (Minimal)
```sql
CREATE TABLE agents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    api_key_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id UUID REFERENCES agents(id),
    environment TEXT DEFAULT 'production',
    started_at TIMESTAMPTZ DEFAULT now(),
    ended_at TIMESTAMPTZ,
    killed_at TIMESTAMPTZ,  -- NULL = alive, set = killed
    sdk_version TEXT,
    framework TEXT,
    framework_version TEXT
);

CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID REFERENCES sessions(id),
    event_type TEXT NOT NULL,
    timestamp TIMESTAMPTZ NOT NULL,
    duration_ms INT,
    status TEXT DEFAULT 'success',
    payload JSONB NOT NULL,  -- type-specific fields
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_events_session_id ON events(session_id);
CREATE INDEX idx_events_timestamp ON events(timestamp);
CREATE INDEX idx_sessions_agent_id ON sessions(agent_id);
```

---

## 4. Week 1 Deliverables

| # | Deliverable | Done When |
|---|-------------|-----------|
| 1 | `vigil-ai` Python package with manual instrumentation API | Can `pip install` and track events |
| 2 | LangChain auto-instrumentation | Drop-in callback handler captures all tool calls |
| 3 | FastAPI backend with batch ingest endpoint | Events land in Postgres |
| 4 | Kill switch endpoint + SDK polling | Can kill a running agent from the API |
| 5 | Basic session listing endpoint | Can see active sessions via API |
| 6 | Docker Compose for local dev | `docker compose up` runs API + Postgres |
| 7 | Integration test | End-to-end: SDK → API → Postgres → kill switch |

---

## 5. Explicit Non-Goals (Week 1)

- No web dashboard (Week 2)
- No alert rules (Week 3)
- No ML-based anomaly detection (post-MVP)
- No multi-tenant auth (just API keys)
- No rate limiting (add when needed)
- No real-time WebSocket streaming (Week 2)

---

## 6. Tech Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Language (SDK) | Python | 90%+ of agent code is Python |
| Language (Backend) | Python/FastAPI | Same language as SDK, fast to build, async |
| Database | PostgreSQL | Boring, reliable, JSONB for flexible payloads |
| ORM | SQLAlchemy + Alembic | Standard, migrations built-in |
| Deployment (dev) | Docker Compose | One command local setup |
| Deployment (prod) | Railway or Fly.io | Fast, cheap, no DevOps overhead for MVP |
| Auth | API keys | Simplest thing that works. Upgrade to OAuth later. |

---

## 7. Repo Structure
```
vigil/
├── sdk/                    # Python SDK package
│   ├── vigil/
│   │   ├── __init__.py     # vigil.init(), top-level API
│   │   ├── client.py       # HTTP client for API
│   │   ├── session.py      # Session context manager
│   │   ├── events.py       # Event types and serialization
│   │   ├── integrations/
│   │   │   ├── langchain.py
│   │   │   ├── claude_sdk.py
│   │   │   └── openai_sdk.py
│   │   └── killswitch.py   # Kill switch polling
│   ├── pyproject.toml
│   └── tests/
├── api/                    # FastAPI backend
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   ├── models/
│   │   ├── db.py
│   │   └── auth.py
│   ├── alembic/
│   ├── Dockerfile
│   └── tests/
├── docker-compose.yml
└── README.md
```
