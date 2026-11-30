# Security Review — gerdsen.ai (updated 2026-11-30)

Reviewed the public static website repository for security posture. Live observations re-verified on 2026-11-30.

## Dependabot / Alerts (authenticated inventory; unchanged)

4 open Dependabot alerts, all development-scope from the local `http-server` dependency in `package.json` / `package-lock.json`:

1. **qs < 6.14.1** (GHSA-6rw7-vpxm-498p / CVE-2025-15284) — arrayLimit bypass in bracket notation.
2. **qs <= 6.14.1** (GHSA-w7fw-mjwx-w883 / CVE-2026-2391) — arrayLimit bypass in comma parsing.
3. **follow-redirects <= 1.15.11** (GHSA-r4q5-vmmm-2653 / CVE-2026-40895) — custom authentication headers leaked on cross-domain redirects.
4. **qs >= 6.11.1 <= 6.15.1** (GHSA-q8mj-m7cp-5q26 / CVE-2026-8723) — `stringify` TypeError DoS on null/undefined entries when `arrayFormat: 'comma'` and `encodeValuesOnly: true`.

Risk on the live site is low because the production deployment is pure static GitHub Pages + Cloudflare; `http-server` is not used in production. No open secret-scanning or code-scanning alerts.

Existing open PR #12 bumps only `qs` from 6.14.0 to 6.14.1. It does not clear the remaining alerts. Consider removing the unused npm `http-server` (and unused FontAwesome) dependency entirely, or bumping to fully patched versions.

## Live Site Status (re-verified 2026-11-30)

- https://gerdsen.ai returns HTTP/2 200. Served via Cloudflare in front of GitHub Pages (Varnish). Last-Modified 2026-11-22. Cache-Control: max-age=600.
- No Content-Security-Policy, Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, or Referrer-Policy response headers observed on the response (confirmed via HEAD request). Meta CSP is present as defense-in-depth.
- https://www.gerdsen.ai returns 301 → https://gerdsen.ai/ (correct redirect).
- Access-Control-Allow-Origin: * is present (GitHub Pages default; low risk for pure static content).

## Portal / Keep-Awake / Status (re-verified 2026-11-30)

- `GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is empty (409 on tree).
- `GerdsenAI_KeepAwake` repository contains only a LICENSE file.
- **https://portal.gerdsen.ai**: HTTP/2 401. Cloudflare Access challenge (`www-authenticate: Bearer realm="OAuth", error="invalid_token", resource_metadata present`). Edge is reachable and protected by Access. Authorized origin/connection health behind the challenge remains unverified from this review.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai**: no DNS resolution / connection failed.
- No live portal connection health, keep-awake, or status endpoints discovered in this website codebase. The site itself has only a static status-line text ("Full-stack AI · Lafayette, LA").

## Comparison: grumman.ai (security-minded reference)

https://grumman.ai returns HTTP 200 with strong security headers:
- Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
- Content-Security-Policy: default-src 'self'; img-src 'self'; style-src 'self'; font-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self'; connect-src 'self'; worker-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'
- cross-origin-opener-policy: same-origin
- cross-origin-resource-policy: same-origin
- permissions-policy: camera=(), microphone=(), geolocation=(), payment=(), usb=(), interest-cohort=(), browsing-topics=()
- referrer-policy: no-referrer
- x-content-type-options: nosniff

gerdsen.ai should adopt a similar Cloudflare configuration for consistency and defense-in-depth.

## Code Review Findings (static site — full review of index.html + assets/js/main.js)

### Positive
- Contact form uses HTTPS Formspree endpoint (`https://formspree.io/f/xeozyrwa`). Client submits via `fetch` with JSON; status messages are static strings (no user-controlled HTML injection).
- No `eval`, `innerHTML` with untrusted data, `document.write`, or dynamic script loading of untrusted sources.
- Single inline script only adds a `js` class to `<html>` (hashed in CSP). External script is local and deferred.
- Accessibility: skip link, ARIA attributes on navigation and form, prefers-reduced-motion respected for animations and particles.
- `robots.txt` discourages crawling common development paths; it is not an access-control mechanism.
- CSP meta tag present with strict policy matching the form and assets.

### Recommendations / Findings
1. **Missing security headers** (high priority for a public site)
   - Recommend enabling on Cloudflare (mirror grumman.ai where appropriate):
     - Strict-Transport-Security
     - Content-Security-Policy (response header preferred over meta; include frame-ancestors 'none')
     - X-Frame-Options: DENY
     - X-Content-Type-Options: nosniff
     - Referrer-Policy: strict-origin-when-cross-origin or no-referrer
     - Permissions-Policy: camera=(), microphone=(), geolocation=()

2. **Formspree form**
   - Form ID is public (expected).
   - Consider adding a honeypot field or Formspree’s built-in spam protection if not already enabled.

3. **Local development dependencies**
   - Remove unused `@fortawesome/fontawesome-free` and consider removing `http-server` if Python `http.server` (via serve-local.sh) is preferred. This would eliminate the open Dependabot alerts.

4. **SECURITY.md note**
   - This file had been reduced to the single word "PLACEHOLDER". Restored here with full review history and the 2026-11-30 verification. Local CSP regression tests (`tests/test_csp.py`) expect the documented header policy (including frame-ancestors) to match the meta tag plus framing note.

## Suggested CSP response header (for Cloudflare)

The `frame-ancestors` directive is response-header-only: browsers ignore it in a meta policy. The HTML meta policy provides the resource restrictions below but cannot prevent framing. Deliver `frame-ancestors` (or `X-Frame-Options`) as an HTTP response header and verify the deployed result.
```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
frame-ancestors 'none';
base-uri 'self';
form-action 'self' https://formspree.io;
```

## 2026-11-30 Re-verification
Independent live checks on 2026-11-30 confirm unchanged posture:
- https://gerdsen.ai → HTTP/2 200, Cloudflare + GitHub Pages/Varnish, no CSP/HSTS/X-Frame-Options/X-Content-Type-Options/Referrer-Policy response headers. Meta CSP present. Last-Modified 2026-11-22.
- https://www.gerdsen.ai → 301 to apex.
- https://portal.gerdsen.ai → HTTP/2 401 with Cloudflare Access (`www-authenticate: Bearer realm="OAuth", error="invalid_token", resource_metadata present`). Edge healthy and protected.
- status.gerdsen.ai and keepawake.gerdsen.ai → no DNS / connection failed.
- Repositories: ShepherdMCP-Cloudflare-Portal still empty (409); KeepAwake still LICENSE-only.
- Full line-by-line review of current main-branch `index.html` (528 lines) and `assets/js/main.js`: no XSS, no `eval`/`innerHTML` of untrusted data, form posts to Formspree over HTTPS with static status strings, minimal hashed inline script, deferred local JS, good ARIA and reduced-motion handling. Site is security-minded in source; production response headers remain the primary gap (compare to grumman.ai). No new code-level findings.
- SECURITY.md on main was PLACEHOLDER; restored in this PR.

## Next Steps
- Configure the security headers on the Cloudflare zone for gerdsen.ai (use grumman.ai as a reference for a security-minded configuration).
- Resolve remaining Dependabot alerts by removing unused local-dev dependencies or fully patching them.
- Portal edge is healthy (401 + Cloudflare Access). Status and keep-awake subdomains remain unresolved; related repositories are empty or LICENSE-only.
