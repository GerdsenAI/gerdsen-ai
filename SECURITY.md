# Security Policy

## Supported Versions

This is a static GitHub Pages + Cloudflare site. Only the `main` branch is deployed to production.

## Reporting a Vulnerability

Email info@gerdsen.ai with details. We aim to acknowledge within 48 hours.

## Security Review — 2026-12-01

Full line-by-line review of the public gerdsen.ai static site, live status checks, portal/keep-awake health, Dependabot alerts, and Grumman AI surface.

### Live Status
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: 2026-11-22.
- **https://www.gerdsen.ai/** → 301 to apex (correct).
- No production response security headers observed (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Only the meta CSP is present.
- Cloudflare Insights beacon (`static.cloudflareinsights.com`) is injected. Current meta CSP does not explicitly allow it; consider adding `https://static.cloudflareinsights.com` to `script-src` or disabling Web Analytics in the Cloudflare dashboard for a stricter policy.

### Portal Connection Health
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- Connection health behind auth not further probed (expected).

### Keep-awake / Status
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** do not resolve (no DNS / no response).
- No public status page or keep-awake surface currently configured.
- Related private repos (if any) are out of scope for this public site.

### Grumman AI
- No public surface or alerts exposed on gerdsen.ai.
- **https://grumman.ai/** returns 200 with a strong header set (HSTS preload, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer). Recommended model for gerdsen.ai Cloudflare configuration.

### Dependabot / Security Alerts (gerdsen-ai)
4 open Dependabot alerts, all **development scope** (local `http-server` / related transitive deps):
- qs < 6.14.1 — arrayLimit bypass (medium)
- qs <= 6.14.1 — comma parsing arrayLimit bypass (low)
- follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
- qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Existing Dependabot PR #12 only partially addresses qs; consider updating to latest patched versions or removing the unused `http-server` dependency (Python `http.server` or a simpler alternative is sufficient for local preview).

No open code-scanning or secret-scanning alerts.

### Code Review Findings
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. JS uses `fetch` with JSON; no `eval`, `innerHTML` with untrusted data, or dynamic script loading of user content.
- Early inline bootstrap script is hashed in CSP (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`). No `'unsafe-inline'` or `'unsafe-eval'`.
- Good ARIA, reduced-motion handling, skip link, and passive event listeners.
- All media (videos, images) served from same origin.
- `SECURITY.md` was previously a placeholder; this update restores the policy and documents current findings.
- Tests in `tests/test_csp.py` expect a documented response-header CSP that includes `frame-ancestors 'none'` (response-header-only; browsers ignore it in meta policies).

### Recommended Response Headers (Cloudflare)
Configure these on the Cloudflare zone for gerdsen.ai (prefer over meta for enforcement and additional directives):

```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=' https://static.cloudflareinsights.com;
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
frame-ancestors 'none';
object-src 'none';
```

Additional recommended headers (matching the strong posture on grumman.ai):
- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`)
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`

Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

### Actions Taken in This Review
- Documented all findings above.
- Restored proper SECURITY.md content.

### Follow-up Recommendations
1. Merge or update Dependabot PR #12 and bump remaining vulnerable transitive deps, or remove `http-server` if unused.
2. Configure the recommended security headers on the Cloudflare zone for gerdsen.ai.
3. Decide on Cloudflare Web Analytics: explicitly allow the beacon domain in CSP or disable the feature.
4. Consider a simple public status page if keep-awake / operational visibility is desired.
5. Keep the meta CSP in sync with any header policy (tests enforce the current meta policy).
