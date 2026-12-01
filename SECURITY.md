# Security Review — gerdsen.ai

**Last reviewed:** 2026-12-01  
**Scope:** Public static site (GerdsenAI/gerdsen-ai), related portal/keep-awake surfaces, Grumman AI public presence, live status, Dependabot/code/secret alerts.

## Summary
The public website is a pure static HTML/JS/CSS site hosted on GitHub Pages behind Cloudflare. Architecture is security-minded (no server-side runtime, third-party form only). Primary residual risk is missing response-level security headers on the Cloudflare zone. Development-only Dependabot alerts exist but do not affect production.

## Live Status (2026-12-01)
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: 2026-11-22.
- Missing response headers: HSTS, CSP (header), X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy. securityheaders.com grade: F.
- Meta Content-Security-Policy is present in `index.html` (defense-in-depth).
- **https://portal.gerdsen.ai/** → HTTP 401 (Cloudflare Access challenge). Edge reachable and protected. Expected healthy state.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/** → no DNS / 503. No public status or keep-awake endpoints configured.

## Portal / Keep-Awake Repositories
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository.
- `GerdsenAI/GerdsenAI_KeepAwake`: contains only a LICENSE file.

## Alerts / Dependabot (gerdsen-ai)
4 open Dependabot alerts, all **development scope** (local `http-server` / related transitive dependencies in `package-lock.json`):
- qs < 6.14.1 — arrayLimit bypass (medium)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

No open code-scanning or secret-scanning alerts.  
No published repository security advisories.  
Open Dependabot PR #12 addresses the primary qs 6.14.0 → 6.14.1 bump. Production risk is effectively zero (pure static site).

## Grumman AI
- No public surface or alerts exposed on gerdsen.ai.
- https://grumman.ai/ returns 200 with a strong header set (HSTS preload, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).
- Private research/lab repositories (GrummanAI-Agent, grumman-research-skills, GrummanAI-Orin-Camera-Lab, etc.) are out of scope for this public static site.

## Full Code Review (index.html + assets/js/main.js)
Reviewed every line of the current main-branch source:
- Pure static site. No server-side code or runtime framework.
- Contact form posts via `fetch` to Formspree (`https://formspree.io/f/xeozyrwa`) with JSON over HTTPS. No secrets or sensitive data in the repository.
- No `eval`, no `innerHTML` with user-controlled data, no untrusted script sources.
- Single inline script (classList.add) is hashed and allowed by the CSP meta tag.
- Deferred local JS, solid ARIA, prefers-reduced-motion handling.
- `package.json` contains only the local-dev `http-server` (source of Dependabot alerts) plus an unused `@fortawesome/fontawesome-free` dependency.
- GitHub Actions workflow uses least-privilege permissions for Pages. `vercel.json` disables Vercel deployment. `robots.txt` is informational only.

## Recommendations
1. Merge Dependabot PR #12 (or remove the unused `http-server` npm dependency if local preview uses Python `http.server`).
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (prefer headers over the existing meta CSP):
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
   - `Content-Security-Policy` (matching or stronger than the meta tag)
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: DENY` (or CSP `frame-ancestors 'none'`)
   - `Referrer-Policy: strict-origin-when-cross-origin`
   - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
3. Reference the strong header set already present on grumman.ai.

Site architecture remains security-minded. Primary follow-up is Cloudflare header configuration (outside this repository).
