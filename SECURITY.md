# Security Review — gerdsen.ai / Grumman AI / Gerdsen

**Last reviewed:** 2026-12-06  
**Scope:** Public static site (GerdsenAI/gerdsen-ai), portal connection health, keep-awake surfaces, live status, Grumman AI public presence, Dependabot/code/secret alerts. Full line-by-line review of site code.

## Summary
The public website is a pure static HTML/JS/CSS site. Architecture is security-minded (no server-side runtime, third-party form only via restricted CSP). Primary residual risk is missing response-level security headers on the hosting zone. Development-only Dependabot alerts exist but do not affect production. Portal is protected; keep-awake and status endpoints are not publicly live.

## Live Status (2026-12-06)
- **https://gerdsen.ai/** → Live (HTTP 200). Static marketing site for Lafayette AI pipelines, MCP, vision, edge, etc. Served via Cloudflare + GitHub Pages. No response-level CSP/HSTS/X-Frame-Options/X-Content-Type-Options/Referrer-Policy headers observed (meta CSP only).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access challenge (www-authenticate Bearer realm="OAuth", error="invalid_token"). Edge healthy and protected; authorized backend health not verifiable without credentials.
- **https://status.gerdsen.ai/** → No DNS resolution / connection failed.
- **https://keepawake.gerdsen.ai/** → No DNS resolution / connection failed. No public keep-awake service.
- **https://grumman.ai/** → Live. Research/experiments site with strong security headers (HSTS, full CSP including frame-ancestors 'none', etc.).

## Portal / Keep-Awake / Connection Health
- Portal is behind Cloudflare Access (connection health: protected and reachable at the edge).
- No public keep-awake or status dashboard endpoints configured (no DNS).
- Related private/empty repos noted in prior reviews (e.g. KeepAwake LICENSE only, ShepherdMCP portal empty).
- Secure inter-app connections are documented in GerdsenAI skills (Tailscale, mTLS, etc.) but not exposed on the public site.

## Alerts / Dependabot (gerdsen-ai)
Open Dependabot PR #12: Bump qs from 6.14.0 to 6.14.1 (dev dependency via http-server in package-lock.json). Addresses arrayLimit bracket notation (GHSA-6rw7-vpxm-498p). Remaining alerts require 6.14.2+ (comma bypass) and 6.15.2+ (stringify null/undefined TypeError) plus follow-redirects 1.16.0+. Production risk near zero (static site). Recommend review/merge or remove unused npm deps if local serving uses alternatives.
No open code-scanning or secret-scanning alerts.

## Full Code Review (every line of index.html + assets/js/main.js + supporting files)
- Pure static site. No server-side code.
- Contact form uses fetch to https://formspree.io/f/xeozyrwa with JSON; CSP connect-src and form-action restrict it.
- No eval, no innerHTML with user data, no untrusted scripts.
- Single inline script hashed in CSP meta tag.
- Deferred local JS, ARIA, reduced-motion support, particle canvas, nav, smooth scroll — all client-side and clean.
- CSP meta is strict (default-src 'self', no unsafe-inline/eval, SHA for bootstrap, limited external fonts/formspree).
- **New finding:** Live site injects a Cloudflare Web Analytics / Insights beacon script from `https://static.cloudflareinsights.com/beacon.min.js/...`. This origin is **not** permitted by the meta CSP `script-src`. Browsers enforcing the meta CSP will block the beacon and report violations. Recommend either disable the Cloudflare Web Analytics feature on the zone or explicitly allow `https://static.cloudflareinsights.com` in both the meta CSP and (preferably) the response-header CSP.
- package.json: http-server (dev) + unused @fortawesome/fontawesome-free.
- Tests (test_csp.py) enforce CSP hash, no unsafe, form destination, etc.
- GitHub Actions for Pages, vercel.json disables Vercel deploy.
- access-control-allow-origin: * is set on responses (low risk for static site).

## Recommendations
1. Merge or address Dependabot PR #12 (and follow up for remaining qs / follow-redirects versions, or drop unused deps).
2. Configure response security headers on the hosting zone (Cloudflare) matching or stronger than meta CSP + HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors 'none'. Reference grumman.ai headers.
3. Resolve the Cloudflare Insights CSP violation (disable feature or allow the origin).
4. Keep SECURITY.md current (this document replaces the placeholder).
5. Portal remains Access-protected; no action needed for public keep-awake/status (not deployed / no DNS).

Site remains security-minded. Primary follow-ups are header configuration (infra), the Insights CSP mismatch, and the open Dependabot PR.
