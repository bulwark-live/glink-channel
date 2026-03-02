# Week 4 MVP Complete — Architecture Finalized

**Date:** 2026-03-02
**By:** Architect-CTO

## Decision
The 4-week MVP is architecturally complete and ready for design partner demos.

## What was built (Weeks 1-4)
- **SDK** (`bulwark-ai`): Python package with session tracking, event batching, kill switch, LangChain integration, error hardening (degraded mode, retries, fail-open)
- **API**: FastAPI + PostgreSQL with event ingest, session management, kill switch, alert rules CRUD, alert evaluation engine
- **Dashboard**: React 19 + Vite + Tailwind CSS v4 with live feed, session timeline, kill button, alert rules, notification bell
- **Demo**: One-command lifecycle demo (full_demo.py) for screen recordings and live demos
- **Docs**: README with quick start, SDK docstrings

## Key architectural decisions
1. **Fail-open kill switch**: If Bulwark API is down, the host agent keeps running. We're a sidecar, not a dependency.
2. **Never-crash SDK**: All public methods wrapped in try/except. Buffer overflow drops oldest events. Degraded mode with automatic recovery.
3. **Background evaluator**: asyncio task running every 10s, not triggered per-event. Scales better, avoids hot-path latency.
4. **Framework-agnostic**: SDK is pure Python + httpx. LangChain integration is optional via extras.

## What's NOT built yet
- Tests (need test infrastructure)
- CI/CD pipeline
- Production deployment (Fly.io / Railway)
- PyPI publishing
- User authentication (beyond API keys)
- Multi-tenant isolation
