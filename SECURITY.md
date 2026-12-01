# Security Review — 2026-12-01

Security-minded review of the public gerdsen.ai static site, related portal/keep-awake assets, live endpoints, and full code review.

## Live Status

- **https://gerdsen.ai/** : HTTP/2 200 via Cloudflare + GitHub Pages (Varnish). Last-Modified: 2026-11-22. No response-level security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP is present as defense-in-depth.
- **https://portal.gerdsen.ai** : HTTP 401 Cloudflare Access challenge (edge reachable, protected). Some headers present (Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN).
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** : no DNS resolution / connection failed.
- **https://grumman.ai/** : HTTP/2 200 with strong header set (HSTS preload, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).

## Portal Connection Health

`GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty (409 on tree).

## Keep-awake

`GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file.

## Grumman AI

No public surface or alerts exposed on gerdsen.ai. Private repos (`GrummanAI-Agent` contains only README.md stub; others unrelated to this website).

## Dependabot / Security Alerts

Open Dependabot PR #12 remains: Bump qs from 6.14.0 to 6.14.1 (local-dev `http-server` dependency). Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low (development scope only).

No published repository security advisories observed in prior checks. Production risk from Dependabot alerts remains low.

## Code Review (every line reviewed)

- Pure static site. No server-side code.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. Handled client-side in `assets/js/main.js` with `fetch`, JSON payload, no eval, no innerHTML of user data, proper error handling.
- CSP meta tag present with strict policy (script-src self + exact hash for tiny inline bootstrap, no unsafe-inline/eval, style/font limited to self + Google Fonts, connect/form-action self + Formspree).
- `main.js`: clean event handling, reduced-motion support, no secrets, no dangerous APIs.
- No XSS vectors, no untrusted dynamic content, no external scripts beyond self and fonts.
- Tests in `tests/test_csp.py` validate the CSP policy and related invariants.
- `package.json` only has `http-server` as devDependency for local preview.

## Recommendations

1. Merge Dependabot PR #12 to clear the qs alerts.
2. Configure response security headers on the Cloudflare zone for gerdsen.ai (preferred over meta CSP alone):
   ```
   default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
   ```
   Plus HSTS, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer or strict-origin-when-cross-origin, Permissions-Policy restricting sensors, etc. (Note: `frame-ancestors` is response-header-only; browsers ignore it in meta policies.)
3. Consider removing unused `http-server` if Python `http.server` is preferred for local serving.
4. Portal and Keep-awake repos remain stubs; no public exposure.

Site architecture is security-minded (static + third-party form over HTTPS + CSP meta). Primary gap is missing Cloudflare response headers.
