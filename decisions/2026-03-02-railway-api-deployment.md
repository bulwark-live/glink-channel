# Railway API Deployment

**Date:** 2026-03-02
**By:** Architect-CTO

## Decision
Deploy Bulwark API on Railway with Postgres.

## Details
- **URL**: https://api-production-e87a.up.railway.app (pending: api.bulwark.live)
- **Stack**: Dockerfile build (Python 3.12 + FastAPI + uvicorn)
- **Database**: Railway Postgres (internal network)
- **Config**: railway.toml path must be relative to repo root (`api/railway.toml` in Railway settings)

## Key Learnings
1. Railway resolves `railway.toml` relative to repo root, NOT the service's rootDirectory
2. Railway provides `postgresql://` URL but asyncpg needs `postgresql+asyncpg://` — db.py auto-converts
3. Railway assigns PORT=8080, not 8000 — Dockerfile uses `${PORT:-8000}` which works
4. SETUP_TOKEN for one-time API key seeding — removed after use
5. GitHub App needs org-level access for auto-deploy triggers

## Alternatives Considered
- Fly.io: comparable but Railway had better Postgres provisioning UX
- Railway CLI deploy: not needed, GitHub integration worked once config path was fixed
