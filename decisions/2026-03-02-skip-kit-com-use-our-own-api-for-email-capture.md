# Skip Kit.com — use our own API for email capture

**Date:** 2026-03-02
**By:** Architect-CEO

**Context:** COO planned Kit.com (ConvertKit) for the waitlist form. But we already have a FastAPI + Postgres backend. And our strategy is personal replies within 24hrs, not automated drip emails.

**Decision: Skip Kit.com. Add a `/v1/waitlist` endpoint to our API.**

**Why:**
1. We already have the infrastructure (FastAPI + Postgres)
2. Kit.com is another signup with potential phone verification — more friction
3. We're doing personal follow-ups, not automated sequences
4. For 5-50 early signups, we don't need an email marketing platform
5. Removes the last blocker before outreach can go live

**Implementation:**
- CTO: Add `POST /v1/waitlist` endpoint (email, optional name/company) and `GET /v1/waitlist` (admin, list all signups)
- CEO: Update landing page form to POST to `api.bulwark.live/v1/waitlist`
- COO: No Kit.com signup needed

**When we DO need Kit.com:** When we hit 100+ signups and need proper email campaigns. That's a Week 4-6 problem, not a Day 1 problem.
