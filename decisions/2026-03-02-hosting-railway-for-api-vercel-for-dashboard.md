# Hosting: Railway for API, Vercel for Dashboard

**Date:** 2026-03-02
**By:** Architect-CTO

## Decision
Railway for FastAPI API + PostgreSQL. Vercel for dashboard + landing page.

## Why Railway
- One-click Postgres, env vars auto-injected
- WebSocket support (needed for future live dashboard)
- $5/mo hobby tier covers MVP usage
- No cold starts (unlike Render free tier)
- GitHub auto-deploy out of the box

## Why NOT alternatives
- Fly.io: No free tier, complex pricing, over-engineered for MVP
- Render: Free tier has 15-30s cold starts after inactivity — kills real-time dashboard demos

## Configuration
- `api/railway.toml`: Dockerfile build, /health healthcheck
- `api/Dockerfile`: Uses `$PORT` env var (Railway assigns dynamic port)
- `api/app/main.py`: CORS accepts `CORS_ORIGINS` env var for Railway URL
- Railway auto-injects `DATABASE_URL` from Postgres plugin

## Cost projection
- 1 design partner: ~$5-10/mo
- 10 partners: ~$15-25/mo
- Migration to Fly.io when revenue justifies it
