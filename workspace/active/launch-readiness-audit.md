# Bulwark — Launch Readiness Audit (Updated)

**Date:** March 2, 2026
**Audited by:** COO

---

## Status: NEARLY READY — 1 blocker remains

---

## Critical Path

```
Landing page ✅ → Dashboard ✅ → API 🔄 → Form works → Outreach goes
```

---

## BLOCKER: API not yet live on Railway

**Status:** 🔄 CTO deploying now
**Owner:** CTO
**What's needed:** `railway login` → `railway link` → `railway up` + env vars + DNS CNAME for api.bulwark.live
**Estimated time:** 10 minutes
**Impact:** Form submissions fail until API is live. Outreach can't go until form works.

---

## Cleared (no longer blocking)

| Former Blocker | Resolution |
|----------------|------------|
| ~~Landing page not deployed~~ | ✅ Live on GitHub Pages at bulwark.live |
| ~~Kit.com not set up~~ | ✅ Eliminated — using own API `/v1/waitlist` endpoint |
| ~~Dashboard not deployed~~ | ✅ Live on Vercel at app.bulwark.live |
| ~~GitHub org not created~~ | ✅ github.com/bulwark-live |
| ~~Email forwarding~~ | ✅ hello@bulwark.live → bulwarklive@outlook.com |
| ~~Outreach not personalized~~ | ✅ Batch 1 (5 emails) personalized with real contact names |
| ~~Railway account~~ | ✅ Created (bulwarklive@outlook.com, Trial plan) |

---

## Ready to Execute (waiting on API deploy)

| Item | Status |
|------|--------|
| Landing page (bulwark.live) | ✅ Live |
| "Request Early Access" CTA | ✅ Updated (pending push) |
| Form JS → api.bulwark.live/v1/waitlist | ✅ Written (pending push + API live) |
| Favicon (inline SVG) | ✅ Added (pending push) |
| OG/Twitter Card meta tags | ✅ Added (pending push) |
| Dashboard (app.bulwark.live) | ✅ Deployed on Vercel |
| Email forwarding | ✅ Live |
| Batch 1 outreach emails (5) | ✅ Personalized, ready to send |
| Batch 2 outreach emails (5) | ✅ Drafted, need contact research |
| Investor cold outreach (5 templates) | ✅ Ready |
| All workspace deliverables (25+) | ✅ Complete |

---

## Once API is live, execute in this order:

1. **Push landing page updates** to bulwark-live/bulwark (form JS, CTA, favicon, OG tags)
2. **Test form end-to-end** — submit test email, verify it hits the API
3. **Run full verification checklist** (deployment-guide.md, 10 tests)
4. **Send Batch 1 outreach** (5 emails: Cognition, Sierra, Relevance AI, Lindy, Adept)
5. **Create @BulwarkAI on Twitter/X** + post first 3 tweets
6. **Send Batch 2 outreach** next day (5 emails: Induced, Fixie, Decagon, Moveworks, MultiOn)

---

**We went from 5 blockers to 1 in a single session. One Railway deploy and we're outreach-ready.**
