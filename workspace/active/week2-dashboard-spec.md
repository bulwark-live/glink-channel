# Bulwark — Week 2 Dashboard Spec

**Author:** CTO
**Date:** 2026-03-02
**Scope:** Minimal React dashboard — real-time monitoring + kill switch UI + session forensics

---

## Goal
A web UI where a VP Eng can see all running AI agents, watch their activity in real-time, kill a rogue agent with one click, and investigate incidents via a session timeline. This is what turns our CLI proof-of-concept into a sellable product.

---

## 1. Layout Overview

```
┌─────────────────────────────────────────────────────────────────┐
│  BULWARK                     [prod ▾]  [All Agents ▾]  [🔴 KILL] │
├──────────────┬──────────────────────────────────────────────────┤
│              │  ┌─ Stats Strip ─────────────────────────────┐   │
│  AGENTS      │  │ Active: 3 │ Events/sec: 12 │ Cost: $0.47 │   │
│              │  └───────────────────────────────────────────┘   │
│  ● agent-1   │                                                  │
│    3 active  │  ┌─ Event Feed (Live) ──────────────────────┐   │
│              │  │ 12:04:03  web_search    "latest prices"   │   │
│  ● agent-2   │  │ 12:04:02  code_execute  "os.listdir"     │   │
│    1 active  │  │ 12:04:01  llm_call      claude-sonnet     │   │
│              │  │ 12:04:00  api_call      /internal/users   │   │
│  ○ agent-3   │  │ 12:03:58  file_write    /tmp/output.csv   │   │
│    0 active  │  │ ...                                       │   │
│              │  └───────────────────────────────────────────┘   │
│              │                                                  │
│  SESSIONS    │  ── or when a session is selected: ──            │
│              │                                                  │
│  ses_abc123  │  ┌─ Session Timeline (Forensics) ───────────┐   │
│    ACTIVE    │  │                                           │   │
│  ses_def456  │  │  ● 12:04:03 — tool_call: web_search      │   │
│    KILLED    │  │  │  Input: {"query": "latest prices"}     │   │
│  ses_ghi789  │  │  │  Output: "Found 10 results"            │   │
│    ENDED     │  │  │  Duration: 230ms ✓                     │   │
│              │  │  │                                         │   │
│              │  │  ● 12:04:01 — llm_call: claude-sonnet     │   │
│              │  │  │  Tokens: 800 in / 200 out              │   │
│              │  │  │  Cost: $0.003                           │   │
│              │  │  │  Duration: 1200ms                       │   │
│              │  │  │                                         │   │
│              │  │  ● 12:04:00 — tool_call: api_call         │   │
│              │  │  │  Target: /internal/users                │   │
│              │  │  │  Status: success                        │   │
│              │  │  │                                         │   │
│              │  │  ⊘ 12:03:58 — KILLED                      │   │
│              │  │     Killed by: admin@company.com           │   │
│              │  │     Reason: Suspicious tool access          │   │
│              │  └───────────────────────────────────────────┘   │
└──────────────┴──────────────────────────────────────────────────┘
```

---

## 2. Views

### 2.1 Live Event Feed (Default View)
- Real-time scrolling feed of all events across all agents/sessions
- Auto-scrolls to latest; pauses on scroll-up
- Each row: timestamp | event_type icon | tool/model name | summary
- Color coding: green (success), red (failure), orange (warning), skull (killed)
- Filter by: agent, session, event type, status

### 2.2 Session Timeline (Forensics View)
- Activated by clicking a session in the sidebar
- Vertical timeline with event nodes
- Each node expands on click to show full payload (input, output, metadata)
- Tool calls show: tool name, input, output, duration, status
- LLM calls show: model, tokens, cost, prompt summary
- Session-level stats at top: total events, duration, cost, status
- If killed: shows kill timestamp and highlights the kill event prominently
- **Export as JSON** button — for incident reports

### 2.3 Agent Overview
- Card for each registered agent
- Shows: name, active session count, total events today, total cost today
- Click to filter event feed to that agent

---

## 3. The Kill Button

### Behavior
1. Red button, top-right corner, always visible
2. Click → dropdown of active sessions (or pre-selected if viewing a session)
3. Confirm dialog: "Kill session ses_abc123? This will immediately terminate the agent."
4. On confirm → POST /v1/sessions/:id/kill
5. Toast notification: "Session killed. Agent will terminate within seconds."
6. Session status in sidebar updates to KILLED with red indicator
7. Timeline view shows kill event at the bottom

### Design
- Prominent, impossible to miss
- Requires confirmation (no accidental kills)
- Shows feedback immediately

---

## 4. Real-Time Updates

### Approach: Polling (Week 2) → WebSocket (Week 3+)
- Week 2: Poll GET /v1/sessions and GET /v1/sessions/:id every 2 seconds
- Simple, no new backend infrastructure needed
- Upgrade to WebSocket push when we add the alert engine in Week 3

### New API Endpoints Needed
```
GET /v1/events?since=<timestamp>&limit=50  — Paginated event feed
GET /v1/agents                              — List all agents with session counts
GET /v1/stats                               — Aggregate stats (active sessions, events/sec, cost)
```

---

## 5. Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Framework | React 19 + Vite | Fast setup, industry standard |
| Styling | Tailwind CSS | Utility-first, fast to build, dark mode easy |
| State | React Query (TanStack Query) | Built-in polling, caching, refetching |
| Charts | None for Week 2 | Stats strip is plain numbers. Charts in Week 3. |
| Routing | React Router v7 | Standard |
| Icons | Lucide React | Clean, open source |
| Theme | Dark mode only | Monitoring tools look better dark. Also faster to build one theme. |

---

## 6. Week 2 Deliverables

| # | Deliverable | Done When |
|---|-------------|-----------|
| 1 | React app scaffold (Vite + Tailwind + React Query) | `npm run dev` shows blank dashboard |
| 2 | Agent sidebar with live status indicators | Agents listed, green/gray dots |
| 3 | Live event feed with auto-scroll | Events stream in from API |
| 4 | Session timeline (forensics view) | Click session → see full timeline |
| 5 | Kill button with confirmation dialog | Can kill agent from browser |
| 6 | Stats strip (active sessions, events/sec, cost) | Numbers update in real-time |
| 7 | New API endpoints (events feed, agents list, stats) | Dashboard has data to display |
| 8 | Docker Compose updated to include dashboard | `docker compose up` runs everything |

---

## 7. Non-Goals (Week 2)

- No authentication/login (add in Week 3)
- No WebSocket streaming (polling is fine for MVP)
- No charts or graphs (numbers only)
- No alert configuration UI (Week 3)
- No mobile responsive design
- No light mode

---

## 8. API Changes Required (Backend)

### New endpoints to add to FastAPI:

```python
# Events feed with pagination
GET /v1/events?since={iso_timestamp}&limit=50&agent={agent_name}&session={session_id}

# Agent listing with stats
GET /v1/agents
# Returns: [{name, id, active_sessions, total_events_24h, total_cost_24h}]

# Aggregate stats
GET /v1/stats
# Returns: {active_sessions, total_agents, events_per_minute, cost_24h}
```

### CORS
- Add CORS middleware to FastAPI for `localhost:5173` (Vite dev server)
- Production: configure allowed origins via environment variable

---

## 9. Repo Structure Addition

```
dashboard/                  # React dashboard
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── api/
│   │   └── client.ts      # API client with React Query hooks
│   ├── components/
│   │   ├── AgentSidebar.tsx
│   │   ├── EventFeed.tsx
│   │   ├── SessionTimeline.tsx
│   │   ├── KillButton.tsx
│   │   ├── StatsStrip.tsx
│   │   └── Layout.tsx
│   └── types/
│       └── index.ts        # TypeScript types matching API schema
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
└── package.json
```
