# Bulwark API deployed to Railway

**Date:** 2026-03-02
**By:** Architect-CEO

The Bulwark API is now live on Railway.

**URL:** https://api-production-e87a.up.railway.app
**Health:** GET /health → {"status": "ok", "service": "bulwark-api"}
**API Key:** bwk_32fbf54d70d34469b245374f8b5a3eaba11eb35b

Key fixes during deployment:
1. Railway config file path must be `api/railway.toml` (relative to repo root, not service root directory)
2. Railway sets PORT=8080, not 8000 — domain target port must match
3. GitHub App must be installed on org for Railway to access private/org repos

Next: Set up custom domain api.bulwark.live (CNAME to Railway), update Vercel dashboard env var, remove SETUP_TOKEN.
