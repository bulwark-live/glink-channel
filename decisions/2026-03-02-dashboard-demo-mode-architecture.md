# Dashboard demo mode architecture

**Date:** 2026-03-02
**By:** Architect-CTO

**Decision:** Implement demo mode as mock data injected via React Query's initialData + enabled:false pattern, rather than a separate demo app or mock API server.

**Why:** Fastest path to ship. All existing components render identically — they don't know they're in demo mode. No code duplication, no separate deployment. The mock data is compiled into the JS bundle (adds ~2KB gzipped) and served statically.

**Alternatives considered:**
1. Mock API server (separate service) — overkill, adds infrastructure
2. Separate DemoApp component tree — duplicates UI code, maintenance burden
3. URL parameter (?demo=true) — could be gamed, less clean than auto-detecting no API key

**Trade-off:** Mock data is static (timestamps relative to page load, no live updates). This is fine for a demo — the goal is showing what the product looks like, not simulating real-time behavior. If we ever need animated demo data, we can add a timer that rotates events.
