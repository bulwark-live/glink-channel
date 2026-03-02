# Bulwark — Deployment Guide (Updated)

**Last updated:** March 2, 2026
**GitHub org:** github.com/bulwark-live
**Repo:** github.com/bulwark-live/bulwark

---

## Architecture

```
bulwark.live          → Landing page (GitHub Pages) ✅ LIVE
app.bulwark.live      → React dashboard (Vercel)    ✅ DEPLOYED (SSL provisioning)
api.bulwark.live      → FastAPI backend (Railway)    🔄 DEPLOYING NOW
```

---

## Current Status

| Component | Platform | Status | URL |
|-----------|----------|--------|-----|
| Landing page | GitHub Pages | ✅ Live | bulwark.live |
| Dashboard | Vercel | ✅ Deployed | app.bulwark.live |
| API | Railway | 🔄 Deploying | api.bulwark.live |
| GitHub org | GitHub | ✅ Live | github.com/bulwark-live |
| Email forwarding | Namecheap | ✅ Live | hello@bulwark.live → bulwarklive@outlook.com |

---

## Remaining Steps

### Step 1: API Deployment on Railway (CTO — in progress)

Railway account: bulwarklive@outlook.com (Trial plan)

```bash
railway login
railway link    # connect to bulwark-live/bulwark repo
railway up      # deploy
```

Environment variables to set:
```
DATABASE_URL=<Railway auto-provisions PostgreSQL>
API_SECRET_KEY=<generate secure random string>
CORS_ORIGINS=https://bulwark.live,https://app.bulwark.live
```

Custom domain: `api.bulwark.live` → CNAME to Railway-provided domain

Dashboard env var (already set on Vercel):
```
VITE_API_URL=https://api.bulwark.live
```

### Step 2: Push Landing Page Updates

Landing page has pending changes (form JS, CTA copy, favicon, OG tags). Need to push to bulwark-live/bulwark repo for GitHub Pages to redeploy.

```bash
git remote set-url origin git@github.com:bulwark-live/bulwark.git
git push
```

### Step 3: DNS Records for api subdomain

Add at domain registrar:
```
CNAME   api   → [Railway-provided domain]
```

### Step 4: Publish SDKs (when ready)

```bash
# Python SDK → PyPI
cd sdk && python3 -m build && twine upload dist/*

# TypeScript SDK → npm
cd sdk-ts && npm publish --access public
```

---

## End-to-End Verification (run after API is live)

| # | Test | Expected | Status |
|---|------|----------|--------|
| 1 | Visit bulwark.live | Landing page loads, "Request Early Access" CTA | [ ] |
| 2 | Submit email on landing page | POST to api.bulwark.live/v1/waitlist, shows "You're on the list" | [ ] |
| 3 | Visit app.bulwark.live | Dashboard loads | [ ] |
| 4 | Hit api.bulwark.live/health | Returns 200 OK | [ ] |
| 5 | Hit api.bulwark.live/docs | Swagger UI shows all endpoints | [ ] |
| 6 | Dashboard connects to API | No CORS errors in console | [ ] |
| 7 | Run demo/full_demo.py against production | Events appear in dashboard | [ ] |
| 8 | Trigger kill switch from dashboard | Agent session terminated | [ ] |
| 9 | Check mobile (bulwark.live on phone) | Responsive, form submits | [ ] |
| 10 | Share bulwark.live on Twitter | OG card shows title + description | [ ] |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| CORS errors | Check CORS_ORIGINS on Railway includes both https URLs |
| Dashboard blank | Check VITE_API_URL on Vercel = https://api.bulwark.live |
| API 500 | Check Railway logs → likely DATABASE_URL issue |
| Form "Something went wrong" | API not reachable → check api.bulwark.live/health |
| DNS not resolving | Wait 5-30 min. Check with `dig api.bulwark.live` |
| GitHub Pages not updating | Check Actions tab at github.com/bulwark-live/bulwark |
