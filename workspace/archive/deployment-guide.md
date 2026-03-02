# Bulwark — Production Deployment Guide

**Purpose:** Single doc to take Bulwark from localhost to production. Follow steps in order.
**Estimated time:** 45-60 minutes
**Domain:** bulwark.live (purchased)

---

## Architecture

```
bulwark.live          → Landing page (Vercel)
app.bulwark.live      → React dashboard (Vercel)
api.bulwark.live      → FastAPI backend (Railway)
```

---

## Step 1: Push Code to GitHub (10 min)

### Create the repository:
1. Go to github.com → New Repository
2. Name: `bulwark` (or `bulwark-app`)
3. Private repo (for now)
4. Do NOT initialize with README (we already have one)

### Push from local:
```bash
cd /path/to/bulwark
git remote add origin git@github.com:[your-username]/bulwark.git
git branch -M main
git push -u origin main
```

### Verify:
- [ ] All files visible on GitHub
- [ ] CI runs automatically (GitHub Actions: 4 jobs — SDK, API, dashboard, TS SDK)
- [ ] All CI jobs pass green

---

## Step 2: Deploy Landing Page to Vercel (10 min)

### Import project:
1. Go to vercel.com → "Add New Project"
2. Import from GitHub → select `bulwark` repo
3. **Framework Preset:** Other
4. **Root Directory:** Set to the directory containing `index.html` (likely project root or `landing/`)
5. **Build Command:** leave empty (static HTML, no build needed)
6. **Output Directory:** `.` (current directory)

### Custom domain:
1. Go to Project Settings → Domains
2. Add `bulwark.live`
3. Vercel will provide DNS records — add them at your domain registrar

### Verify:
- [ ] https://bulwark.live loads the landing page
- [ ] Scroll animations work
- [ ] Mobile responsive
- [ ] No console errors

---

## Step 3: Deploy Dashboard to Vercel (10 min)

### Import as separate project:
1. Go to vercel.com → "Add New Project"
2. Import same GitHub repo
3. **Framework Preset:** Vite
4. **Root Directory:** `dashboard/` (or wherever the React app lives)
5. **Build Command:** `npm run build`
6. **Output Directory:** `dist`

### Environment variables (CRITICAL):
Add in Vercel Project Settings → Environment Variables:
```
VITE_API_URL=https://api.bulwark.live
```

### Custom domain:
1. Go to Project Settings → Domains
2. Add `app.bulwark.live`
3. Add DNS CNAME record: `app` → `cname.vercel-dns.com`

### Verify:
- [ ] https://app.bulwark.live loads the dashboard
- [ ] Login/auth works (if applicable)
- [ ] No CORS errors in console

---

## Step 4: Deploy API to Railway (15 min)

### Create account + project:
1. Go to railway.app → Sign up (use GitHub OAuth)
2. Create new project
3. Connect to GitHub repo

### Configure:
1. Railway should detect the Dockerfile in the repo
2. **Root Directory:** Set to `api/` (or wherever the FastAPI app lives)
3. Add environment variables:
```
DATABASE_URL=<Railway will auto-provision PostgreSQL — use the connection string>
API_SECRET_KEY=<generate a secure random string>
CORS_ORIGINS=https://bulwark.live,https://app.bulwark.live
```

### Add PostgreSQL:
1. In the Railway project → "New" → "Database" → PostgreSQL
2. Railway auto-creates the database and provides `DATABASE_URL`
3. Copy `DATABASE_URL` to the API service env vars

### Custom domain:
1. Go to API service → Settings → Networking → Custom Domain
2. Add `api.bulwark.live`
3. Add DNS CNAME record: `api` → the Railway-provided domain

### Verify:
- [ ] https://api.bulwark.live/health returns 200
- [ ] https://api.bulwark.live/docs shows FastAPI Swagger UI
- [ ] Dashboard at app.bulwark.live can reach the API (no CORS errors)

---

## Step 5: DNS Records Summary

Add these records at your domain registrar (wherever bulwark.live is registered):

| Type | Name | Value | Purpose |
|------|------|-------|---------|
| A/CNAME | @ | Vercel IP / cname.vercel-dns.com | Landing page |
| CNAME | app | cname.vercel-dns.com | Dashboard |
| CNAME | api | [Railway domain] | API |
| MX | @ | (if email hosting needed) | Email |

**Note:** Exact values will be provided by Vercel and Railway during setup. Copy them exactly.

---

## Step 6: Publish SDKs (10 min)

### Python SDK → PyPI:
```bash
# Create PyPI account at pypi.org first
cd sdk
python3 -m build
twine upload dist/*
# Enter PyPI username + password (or API token)
```

### TypeScript SDK → npm:
```bash
# Create npm account at npmjs.com first
# Create @bulwark-ai org on npm
cd sdk-ts
npm publish --access public
```

### Verify:
- [ ] `pip install bulwark-ai` works from any machine
- [ ] `npm install @bulwark-ai/sdk` works from any machine

---

## Step 7: End-to-End Verification

Run through this checklist after all services are deployed:

| # | Test | Expected | Status |
|---|------|----------|--------|
| 1 | Visit bulwark.live | Landing page loads, animations work | [ ] |
| 2 | Submit email on landing page | Kit.com captures the lead | [ ] |
| 3 | Visit app.bulwark.live | Dashboard loads | [ ] |
| 4 | Hit api.bulwark.live/health | Returns 200 OK | [ ] |
| 5 | Hit api.bulwark.live/docs | Swagger UI shows all endpoints | [ ] |
| 6 | `pip install bulwark-ai` | Installs successfully | [ ] |
| 7 | Run demo/full_demo.py against production API | Events appear in dashboard | [ ] |
| 8 | Trigger kill switch from dashboard | Agent session terminated | [ ] |
| 9 | Check mobile (bulwark.live on phone) | Responsive, form works | [ ] |
| 10 | Share bulwark.live on Twitter (test) | OG card shows with title + description | [ ] |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| CORS errors on dashboard | Check `CORS_ORIGINS` env var on Railway includes both https://bulwark.live and https://app.bulwark.live |
| Dashboard shows blank page | Check `VITE_API_URL` is set correctly in Vercel env vars |
| API returns 500 | Check Railway logs → likely DATABASE_URL misconfigured |
| DNS not resolving | Wait 5-30 min for propagation. Use `dig bulwark.live` to check |
| CI failing on push | Check GitHub Actions tab for error details |
| PyPI upload fails | Ensure package name `bulwark-ai` isn't already taken |

---

**Once all 7 steps are complete, we are live and launch-ready. Every content deliverable, outreach email, and playbook is pre-built and waiting to execute.**
