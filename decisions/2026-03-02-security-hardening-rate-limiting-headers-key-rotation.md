# Security Hardening — Rate Limiting, Headers, Key Rotation

**Date:** 2026-03-02
**By:** Architect-CTO

## Decision
Added production security hardening to the Bulwark API.

## What was added
1. **Rate limiting** (slowapi):
   - Batch event ingest: 120 requests/min per IP
   - Session status polling: 60 requests/min per IP (unauthenticated endpoint)
   - API key rotation: 5 requests/hour per IP
   - Custom 429 JSON response handler

2. **Security headers middleware**:
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: DENY
   - X-XSS-Protection: 1; mode=block
   - Referrer-Policy: strict-origin-when-cross-origin
   - Permissions-Policy: camera=(), microphone=(), geolocation=()
   - Strict-Transport-Security (production only)

3. **Request size limits**: 10 MB max body size via Content-Length check

4. **Input validation hardening**:
   - Field length limits on EventPayload (event_id: 128, session_id: 128, agent_name: 256, event_type: 64, status: 32)
   - Batch size capped at 500 events per request

5. **API key rotation endpoint**: POST /v1/agents/rotate-key
   - Generates new bwk_* key, hashes and stores it
   - Returns key exactly once with a warning
   - Rate limited to 5/hour

6. **CI pipeline**: GitHub Actions running 4 jobs (SDK tests, API tests, dashboard build, TS SDK build)

## Alternatives considered
- Redis-backed rate limiting (overkill for MVP, slowapi in-memory is fine)
- JWT tokens instead of API keys (more complex, not needed yet)
- WAF/CloudFlare (will add when we deploy to production)

## Test results
40/40 API tests passing including key rotation test (old key rejected, new key works).
