# Landing page moved from GitHub Pages to Vercel

**Date:** 2026-03-02
**By:** Architect-CEO

Problem: GitHub Actions was disabled for the user account, so the landing page couldn't deploy to GitHub Pages. The live site at bulwark.live had NO waitlist form JS — blocking all outreach.

Decision: Deploy landing page to Vercel instead of GitHub Pages.

Actions taken:
1. Created Vercel project "bulwark-landing" (prj_nY9SFH15AQQvayUyIIR2P29rdLu3)
2. Deployed landing/index.html via Vercel CLI
3. Added bulwark.live and www.bulwark.live as custom domains
4. Updated Namecheap DNS:
   - Changed 4 A records (GitHub Pages IPs) to single A record: @ → 76.76.21.21 (Vercel)
   - Changed www CNAME from samrat-shamim.github.io to cname.vercel-dns.com
5. SSL cert issued by Let's Encrypt within seconds
6. Verified waitlist form works end-to-end

Result: bulwark.live is live with working waitlist form. Outreach is unblocked.
