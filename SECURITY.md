# Security Review — gerdsen.ai

**Last reviewed:** 2026-11-28 (UTC)

## Summary

Public static GitHub Pages site behind Cloudflare. Pure client-side HTML/CSS/JS with no server-side runtime. Contact form posts to Formspree over HTTPS. Meta CSP is present as defense-in-depth. Production risk from code is low; primary gaps are missing response security headers and open development-scope Dependabot alerts.

## Live Status (2026-11-28)

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Meta CSP present in HTML. No response security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). `access-control-allow-origin: *`. |
| https://www.gerdsen.ai/ | HTTP 301 → https://gerdsen.ai/ | Correct canonical redirect. |
| https://portal.gerdsen.ai/ | HTTP 401 | Cloudflare Access (WWW-Authenticate Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN. |
| https://status.gerdsen.ai | No DNS | Name or service not known. |
| https://keepawake.gerdsen.ai | No DNS | Name or service not known. |
| https://grumman.ai/ | HTTP/2 200 | Strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy. |

securityheaders.com grade for gerdsen.ai remains F (prior checks; response headers still absent).

## Portal / Keep-Awake Repositories

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository (GitHub API returns 409 on tree). No application code.
- `GerdsenAI/GerdsenAI_KeepAwake`: contains only LICENSE. No application code.

No live connection health surface beyond the 401 on the portal subdomain.

## Code Review (main branch, every line)

Reviewed `index.html` and `assets/js/main.js` (plus supporting assets).

- Pure static site. Deferred local JS, good ARIA, reduced-motion handling, no secrets or sensitive data in repo.
- Inline script only adds `js` class (hashed in meta CSP: `script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='`).
- Contact form posts to `https://formspree.io/f/xeozyrwa` over HTTPS with static status messages. No user-controlled HTML injection.
- No `eval`, `innerHTML` with untrusted data, `document.write`, dynamic script injection, or other obvious XSS sinks.
- Particles, smooth scroll, service toggles, and form handler are straightforward and safe.
- No new issues found.

## Alerts / Dependabot

- No open code-scanning or secret-scanning alerts observed in this pass.
- No published repository security advisories.
- Open Dependabot PR: [#12](https://github.com/GerdsenAI/gerdsen-ai/pull/12) — Bump qs from 6.14.0 to 6.14.1 (local-dev `http-server` DoS / arrayLimit bypass). Production site is pure static; risk is low.
- Prior notes indicated additional development-scope alerts (qs variants, follow-redirects). All local tooling only.

## Recommendations

1. **Configure security response headers on the Cloudflare zone for gerdsen.ai** (preferred over meta CSP alone):
   - Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   - Content-Security-Policy (matching or tighter than meta)
   - X-Frame-Options: DENY or SAMEORIGIN (or frame-ancestors in CSP)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy: strict-origin-when-cross-origin or no-referrer
   - Permissions-Policy: disable camera, microphone, geolocation, etc.
2. Merge Dependabot PR #12 or remove the unused `http-server` dependency (prefer Python `http.server` or similar for local preview).
3. Keep portal and keep-awake repos as stubs until needed; no current security surface.
4. Continue monitoring for new Dependabot / code-scanning alerts.

## Grumman AI Context

Brand is Grumman AI; GitHub organization is GerdsenAI. Selected baseline and hardware research live in private `GrummanAI-Orin-Camera-Lab`. No public website or portal code under the Grumman name requires additional review beyond the above. grumman.ai continues to demonstrate a strong header configuration that can serve as a reference.

---

*This document is maintained as a living security review. Update on each re-check.*
