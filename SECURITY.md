# Security Review — 2026-11-30

## Summary
Security-minded review of the public gerdsen.ai static site, related portal/keep-awake assets, live endpoints, Dependabot alerts, and full line-by-line review of index.html + assets/js/main.js.

### Live Status
- **https://gerdsen.ai/**: HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. No response-level security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present as defense-in-depth.
- **https://www.gerdsen.ai/**: HTTP 301 to apex (correct).
- **https://portal.gerdsen.ai/**: HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai**: No DNS resolution / connection failed.
- **https://grumman.ai/**: Strong header set (HSTS preload, tight CSP with require-trusted-types-for 'script', Permissions-Policy, Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, COOP/CORP). Reference target for gerdsen.ai.

### Security Alerts
- **Dependabot (gerdsen-ai)**: 4 open alerts, all development-scope (http-server local dev dependency):
  - qs DoS variants (CVE-2025-15284, CVE-2026-2391, CVE-2026-8723) — medium/low.
  - follow-redirects custom auth header leak (CVE-2026-40895) — medium.
  Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Existing PR #12 bumps qs to 6.14.1 (partial; further bumps available).
- No open code scanning or secret scanning alerts.
- No public surface or alerts related to Grumman AI on gerdsen.ai.

### Portal Connection Health
- GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal: Empty repository (409 on tree / no commits).
- Edge (portal.gerdsen.ai) is reachable and protected by Cloudflare Access.

### Keep-Awake
- GerdsenAI/GerdsenAI_KeepAwake: Contains only a LICENSE file. No application code or DNS for keepawake.gerdsen.ai.

### Grumman AI
- Private repos (e.g. GerdsenAI/GrummanAI-Agent) contain only README.md stubs. No public exposure or linkage to the website. Out of scope for this static site.

### Code Review (line-by-line)
Reviewed index.html and assets/js/main.js (plus supporting files: robots.txt, sitemap.xml, package.json, vercel.json).

- Pure static site. No server-side code.
- Meta Content-Security-Policy present (default-src 'self'; script-src 'self' + specific sha256; style/font limited to Google Fonts; connect-src/form-action to Formspree; base-uri 'self').
- Contact form posts to Formspree over HTTPS via fetch + JSON. No user-controlled HTML injection.
- Vanilla JS: no eval, no innerHTML with untrusted data, no document.write, no dynamic script injection. Event handlers are standard DOM APIs.
- All assets (images, videos, CSS, JS) are local/self-hosted. External only Google Fonts (allowed in CSP) and Formspree.
- No secrets, API keys, or sensitive data in repository.
- Unused @fortawesome/fontawesome-free dependency (not referenced in production HTML).
- Local-dev http-server is the source of Dependabot alerts; not used in production (GitHub Pages / Cloudflare).

### Recommendations
1. Merge or update Dependabot PR #12 and consider further bumps / removing unused http-server if Python http.server is preferred for local preview.
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (match grumman.ai set: HSTS preload, CSP header, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP is defense-in-depth only.
3. Populate or archive empty portal repo if still intended; confirm keep-awake intent (DNS + content).
4. Optionally remove unused fontawesome dependency to reduce attack surface of lockfile.
5. Continue periodic reviews; production risk remains low for this static site.

Reviewed 2026-11-30 by automated security pass (live checks + full source review).
