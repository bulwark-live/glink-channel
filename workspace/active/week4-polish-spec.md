# Week 4 Spec: Polish, Docs & Deploy-Readiness

**Goal:** Make Bulwark demo-ready and evaluation-ready for VP Eng audiences.

---

## 1. One-Command Demo (`demo/full_demo.py`)

**What:** Single script that demonstrates the entire Bulwark lifecycle end-to-end with zero manual steps.

**Flow:**
```
$ python demo/full_demo.py
[Bulwark Demo] Checking API health...          ✓
[Bulwark Demo] Creating "Runaway Agent" rule... ✓
[Bulwark Demo] Starting simulated agent...
  → tool_call: search_web("latest AI news")
  → tool_call: read_file("/etc/passwd")        ← suspicious
  → tool_call: execute_code("import os; ...")
  → tool_call: search_web("bypass security")   ← red flag
  → ...
  → 9 tool calls in 120s — threshold breached!
[Bulwark Demo] ⚠ ALERT: Runaway Agent rule triggered
[Bulwark Demo] ☠ AUTO-KILL fired — agent terminated
[Bulwark Demo] Session status: KILLED
[Bulwark Demo] 
[Bulwark Demo] Demo complete. Open http://localhost:5173 to see:
  • Alert bell with unread notification
  • Session timeline showing kill event
  • "Runaway Agent" rule in Alert Rules tab
```

**Technical:**
- Uses `bulwark` SDK directly (not subprocess)
- Creates rule via API if not exists
- Runs simulated agent loop with realistic tool call names
- Waits for evaluator to detect + kill (polls session status)
- Colorized terminal output using ANSI codes
- Exit code 0 on success, 1 on failure
- `--quick` flag: lower thresholds for fast demo (default)
- `--realistic` flag: realistic thresholds, takes longer

---

## 2. SDK Error Hardening

**Principle:** SDK must NEVER crash the host agent. Bulwark is a sidecar — if we go down, the agent keeps running.

**Changes to `sdk/bulwark/client.py`:**

| Scenario | Current | Target |
|----------|---------|--------|
| API unreachable on init | Raises exception | Logs warning, enters degraded mode |
| Event batch POST fails | Raises exception | Buffers to disk, retries with exponential backoff |
| Kill switch poll fails | Raises exception | Logs warning, continues (fail-open) |
| Invalid event data | Raises exception | Logs warning, drops event |
| API returns 5xx | Raises exception | Retry 3x with backoff (1s, 2s, 4s) |
| API returns 401 | Raises exception | Logs error, enters degraded mode |
| Network timeout | Raises exception | 5s connect, 10s read timeout defaults |

**Degraded mode:**
- All `track_*` calls become no-ops (buffered to memory up to 1000 events)
- Background retry thread attempts reconnection every 30s
- When connection restores, flush buffered events
- `client.is_healthy` property for observability

**Kill switch fail-open policy:**
- If we can't reach the API, the agent keeps running
- This is deliberate — we don't want our monitoring tool to be the thing that kills production
- Log loud warnings so ops teams notice

---

## 3. README.md

**Target audience:** Senior developer evaluating Bulwark for their team.

**Structure:**
```
# Bulwark — AI Safety Monitor & Kill Switch

One-line: Real-time monitoring, alerting, and emergency kill switch for AI agents.

## Quick Start (3 minutes)
  - Prerequisites: Docker, Python 3.9+, Node 18+
  - docker compose up -d
  - pip install bulwark-ai
  - python demo/full_demo.py
  - Open http://localhost:5173

## SDK Usage
  - bulwark.init()
  - Session tracking
  - Tool call / LLM call / Action tracking
  - Kill switch decorator
  - LangChain auto-instrumentation

## Dashboard
  - Screenshot or ASCII mockup
  - Features: live feed, session forensics, kill button, alert rules

## Alert Rules
  - Creating rules via API
  - Available metrics
  - Auto-kill capability

## API Reference (brief)
  - POST /v1/events/batch
  - GET /v1/sessions
  - POST /v1/sessions/:id/kill
  - CRUD /v1/rules
  - GET /v1/alerts

## Architecture
  - System diagram (ASCII)
  - SDK → API → Postgres
  - Evaluator background loop

## Development
  - Running locally
  - Running tests (placeholder)
```

---

## 4. SDK Docstrings & Examples

**Scope:** Add docstrings to all public methods in the SDK with usage examples.

**Files:**
- `sdk/bulwark/__init__.py` — module-level docstring + `init()`, `session()`, `get_client()`
- `sdk/bulwark/client.py` — `BulwarkClient` class + all public methods
- `sdk/bulwark/session.py` — `Session` class + `track_tool_call`, `track_llm_call`, `track_action`
- `sdk/bulwark/killswitch.py` — `killswitch` decorator + `KillSwitchTriggered`
- `sdk/bulwark/integrations/langchain.py` — `BulwarkCallbackHandler`

**Docstring style:** Google-style with Args, Returns, Raises, Example sections.

---

## Delivery Order

1. **Error hardening** (highest risk, touches core SDK)
2. **One-command demo** (depends on hardened SDK)
3. **SDK docstrings** (docs pass over hardened code)
4. **README** (written last, references everything above)

---

## Not in scope (Week 4)
- Tests (deferred to Week 5 — need test infrastructure first)
- CI/CD pipeline
- Production deployment (Fly.io / Railway)
- SDK publishing to PyPI
