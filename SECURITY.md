# Security Review — 2026-12-03

Security-minded review of the public gerdsen.ai static site, related private repositories, portal connection health, keep-awake, and live status.

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages.
  - Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.
  - Access-Control-Allow-Origin: * (GitHub Pages default).
  - No response-level CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy headers.
  - Meta CSP present in `index.html` (defense-in-depth).
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://grumman.ai/** → HTTP/2 200 with strong header set (HSTS preload, full CSP with frame-ancestors 'none', COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).
- status.gerdsen.ai and keepawake.gerdsen.ai have no DNS resolution.

## Related Repositories

- **GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal**: Empty (Git API 409: repository is empty).
- **GerdsenAI/GerdsenAI_KeepAwake**: Contains only a LICENSE file (no implementation).
- **GerdsenAI/GrummanAI-Agent**: Contains only a README.md (private stub; no application code).
- No public surface or alerts exposed on gerdsen.ai for Grumman AI.

## Code Review (Public Site)

Pure static HTML/JS/CSS (GitHub Pages + Cloudflare). No server-side runtime in production.

- No XSS vectors: no `eval`, `innerHTML` with untrusted data, `document.write`, or dynamic script injection.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS via `fetch` with JSON payload and client-side validation.
- All scripts local (`assets/js/main.js`); deferred/loaded after DOMContentLoaded. No third-party JS.
- Google Fonts allowed via CSP and preconnect.
- Canvas particle animation and UI interactions (nav, services, reveals) are safe and respect `prefers-reduced-motion`.
- No secrets, API keys, or sensitive data in the public repository.
- Meta CSP: `default-src 'self'; script-src 'self' 'sha256-...'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;`

## Dependabot / Security Alerts

- No open code-scanning or secret-scanning alerts.
- No published repository security advisories.
- Open Dependabot PR [#12](https://github.com/GerdsenAI/gerdsen-ai/pull/12): Bumps `qs` from 6.14.0 to 6.14.1 (and related). Affects only local-dev `http-server` dependency. Production site is pure static; risk is negligible.
  - Additional qs-related alerts (arrayLimit bypass, comma parsing, stringify DoS) are development-scope only.
- Unused `@fortawesome/fontawesome-free` dependency remains.

## Recommendations

1. **Configure Cloudflare response headers** for `gerdsen.ai` (authoritative over meta):
   - `Content-Security-Policy` (matching or stricter than meta; include `frame-ancestors 'none'`)
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
   - `X-Content-Type-Options: nosniff`
   - `Referrer-Policy: strict-origin-when-cross-origin` (or `no-referrer`)
   - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
   - `X-Frame-Options: DENY` (or rely on CSP frame-ancestors)
2. Merge Dependabot PR #12 or remove the unused `http-server` (and fontawesome) dependency to eliminate dev-scope alerts.
3. Keep SECURITY.md current with periodic re-reviews.
4. Portal edge is healthy; no public status/keep-awake endpoints currently.

Overall posture: low risk due to static nature. Primary improvement is response-level security headers on Cloudflare (reference strong set on grumman.ai).
