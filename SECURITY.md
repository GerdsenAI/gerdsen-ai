# Security Review — gerdsen.ai / Grumman AI / Gerdsen

**Last reviewed:** 2026-12-06  
**Scope:** Public static site (GerdsenAI/gerdsen-ai), portal connection health, keep-awake surfaces, live status, Grumman AI public presence, Dependabot/code/secret alerts. Full line-by-line review of site code.

## Summary
The public website is a pure static HTML/JS/CSS site. Architecture is security-minded (no server-side runtime, third-party form only via restricted CSP). Primary residual risk is missing response-level security headers on the hosting zone. Development-only Dependabot alerts exist but do not affect production. Portal is protected; keep-awake and status endpoints are not publicly live.

## Live Status (2026-12-06)
- **https://gerdsen.ai/** → Live (HTTP 200). Static marketing site for Lafayette AI pipelines, MCP, vision, edge, etc.
- **https://portal.gerdsen.ai/** → Cloudflare Access challenge / login (protected, expected healthy state for portal).
- **https://status.gerdsen.ai/** → 503 / not available.
- **https://keepawake.gerdsen.ai/** → 503 / not available. No public keep-awake service.
- **https://grumman.ai/** → Live. Research/experiments site with strong security headers (HSTS, full CSP including frame-ancestors 'none', etc.).

## Portal / Keep-Awake / Connection Health
- Portal is behind Cloudflare Access (connection health: protected and reachable).
- No public keep-awake or status dashboard endpoints configured.
- Related private/empty repos noted in prior reviews (e.g. KeepAwake LICENSE only, ShepherdMCP portal empty).
- Secure inter-app connections are documented in GerdsenAI skills (Tailscale, mTLS, etc.) but not exposed on the public site.

## Alerts / Dependabot (gerdsen-ai)
Open Dependabot PR #12: Bump qs from 6.14.0 to 6.14.1 (dev dependency via http-server in package-lock.json). Addresses arrayLimit and related issues. Production risk near zero (static site). Recommend review/merge or remove unused npm deps if local serving uses alternatives.
No open code-scanning or secret-scanning alerts apparent on the public surface. SECURITY.md was previously a placeholder.

## Full Code Review (every line of index.html + assets/js/main.js + supporting files)
- Pure static site. No server-side code.
- Contact form uses fetch to https://formspree.io/f/xeozyrwa with JSON; CSP connect-src and form-action restrict it.
- No eval, no innerHTML with user data, no untrusted scripts.
- Single inline script hashed in CSP meta tag.
- Deferred local JS, ARIA, reduced-motion support, particle canvas, nav, smooth scroll — all client-side and clean.
- CSP meta is strict (default-src 'self', no unsafe-inline/eval, SHA for bootstrap, limited external fonts/formspree).
- package.json: http-server (dev) + unused @fortawesome/fontawesome-free.
- Tests (test_csp.py) enforce CSP hash, no unsafe, form destination, etc. (SECURITY.md update aligns docs).
- GitHub Actions for Pages, vercel.json disables Vercel deploy.

## Recommendations
1. Merge or address Dependabot PR #12.
2. Configure response security headers on the hosting zone (Cloudflare) matching or stronger than meta CSP + HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors 'none'. Reference grumman.ai headers.
3. Keep SECURITY.md current (this document replaces the placeholder).
4. Portal remains Access-protected; no action needed for public keep-awake/status (not deployed).

Site remains security-minded. Primary follow-ups are header configuration (infra) and the open Dependabot PR.
