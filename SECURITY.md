# Security Policy and Status

## Reporting a Vulnerability

Please report security issues privately via email to info@gerdsen.ai or by opening a private security advisory on this repository. We aim to acknowledge reports within 48 hours.

This is a pure static site (GitHub Pages + Cloudflare). There is no application backend, user data store, or dynamic server-side code.

## Current Live Status (checked 2026-11-29 ~20:11 UTC)

### Public site
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages / Varnish.
- Last-Modified: 2026-11-22.
- Headers observed: `Access-Control-Allow-Origin: *` (GitHub Pages default), Cloudflare/NEL/report-to, cache-control max-age=600.
- **No response-header CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy.**
- Meta CSP is present in `index.html` (defense-in-depth).
- **https://www.gerdsen.ai/** → HTTP 301 to apex (correct).
- securityheaders.com grade remains F (no response headers).

### Portal
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (`WWW-Authenticate: Bearer realm="OAuth"`, resource_metadata present).
- Edge is healthy and protected. Some headers present (`Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`).
- Origin connection health behind Access not further probed from this vantage.

### Other subdomains
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution / connection failed.

### Reference
- **https://grumman.ai/** continues to serve a strong security header set: HSTS (`max-age=63072000; includeSubDomains; preload`), tight CSP (`default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'`), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy.

## Repository / Connection Health
- **GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal**: empty repository (GitHub API returns 409 on tree).
- **GerdsenAI/GerdsenAI_KeepAwake**: contains only a LICENSE file (no application code).
- Grumman AI related private repositories exist (e.g. GrummanAI-Agent, grumman-research-skills, Orin-Camera-Lab, Isaac-SHim) but are out of scope for this public static site and not exposed here.

## Code Review (every line of current main-branch `index.html` + `assets/js/main.js`)
- Pure static site. No server-side rendering or dynamic backend.
- Inline script only adds a `js` class (covered by CSP `sha256-...`).
- `main.js`: DOM event listeners, IntersectionObserver, canvas particles, form submission via `fetch` to Formspree (`https://formspree.io/f/xeozyrwa`) with JSON. Uses `textContent` / controlled attributes. No `eval`, `innerHTML` with untrusted input, `document.write`, or other XSS sinks.
- Contact form posts over HTTPS; CSP `connect-src` and `form-action` allow Formspree.
- No untrusted third-party scripts.
- No new security issues identified in the reviewed code.

## Dependabot / Alerts
- **4 open Dependabot alerts** (all development scope, from local-dev `http-server` / transitive `qs` and `follow-redirects`):
  - qs DoS variants (CVE-2026-8723, CVE-2026-2391, CVE-2025-15284) — medium/low.
  - follow-redirects custom auth header leak on cross-domain redirect (CVE-2026-40895) — medium.
- Production site does not use these packages. Risk is low (dev-only). Existing open PR #12 bumps qs; recommend merging or updating further and considering removal of unused `http-server` / `@fortawesome/fontawesome-free` if not needed.
- No open code scanning or secret scanning alerts.

## Recommendations
1. Configure response security headers on the Cloudflare zone for gerdsen.ai (mirror the strong set on grumman.ai): HSTS preload, CSP (or keep meta + header), X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy, frame-ancestors none / X-Frame-Options.
2. Merge Dependabot PR #12 and keep dev dependencies minimal.
3. Populate or archive the empty Portal and KeepAwake repositories if they are no longer needed.
4. Continue monitoring live status and headers.

Last updated: 2026-11-29.
