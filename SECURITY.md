# Security Review Findings – 2026-12-02

## Live Site Status
- **https://gerdsen.ai/**: HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
- Response headers include `Access-Control-Allow-Origin: *` (GitHub Pages default). No CSP, HSTS, X-Frame-Options, X-Content-Type-Options, or Referrer-Policy response headers present on the public site.
- Meta CSP is present in `index.html` (defense-in-depth).
- **https://www.gerdsen.ai/** redirects correctly (assumed; verify if needed).

## Portal Connection Health
- **https://portal.gerdsen.ai/**: HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected.
- Some headers present: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- Repository `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` is empty (409 on tree).

## Keep-Awake
- **https://keepawake.gerdsen.ai/** and **https://status.gerdsen.ai/**: No DNS resolution / connection failure.
- Repository `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file.

## Grumman AI
- No public surface or alerts exposed on gerdsen.ai.
- **https://grumman.ai/** returns 200 with strong header set (HSTS preload, full CSP with frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).
- Private repos exist (e.g. GrummanAI-Agent, grumman-research-skills, GrummanAI-Orin-Camera-Lab) but are unrelated to this public website and not exposed.

## Dependabot / Security Alerts (gerdsen-ai)
4 open Dependabot alerts, all **development scope** (local `http-server` / related in package-lock.json):
- qs < 6.14.1 — arrayLimit bypass (medium, GHSA-6rw7-vpxm-498p / CVE-2025-15284)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Recommend merging Dependabot PR #12 and considering removal of the unused npm dependency if a pure Python `http.server` local preview is preferred.

No open code-scanning or secret-scanning alerts observed in this pass. No published repository security advisories.

## Code Review (every line of public site)
- Static site; no server-side code.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS via `fetch` with JSON body; no sensitive data hardcoded.
- Inline scripts are minimal (classList add for JS detection); CSP allows specific SHA and self.
- No `eval`, `innerHTML` of untrusted content, or obvious XSS vectors.
- Particle canvas and animations respect `prefers-reduced-motion`.
- ARIA attributes present for accessibility.
- `robots.txt` is not an access control (only influences crawlers); disallows some test/dev paths.
- No secrets or credentials in the repository.

## Recommendations
1. Merge open Dependabot PR #12 (qs bump).
2. Configure proper security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) at the Cloudflare zone for gerdsen.ai (preferred over meta tag).
3. Update or replace the placeholder SECURITY.md (this file).
4. Consider removing `http-server` from package.json if not needed for local development.
5. Monitor private Grumman-related repositories separately; they are out of scope for the public site.

Review performed 2026-12-02. Production risk remains low due to static nature of the site.
