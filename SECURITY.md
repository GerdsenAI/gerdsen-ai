# Security Policy and Review Notes

## Reporting a Vulnerability

Please report security issues privately via email to info@gerdsen.ai or by opening a private security advisory on this repository. Do not open public issues for undisclosed vulnerabilities.

## Current Security Review (2026-11-29)

Security-minded review of the public gerdsen.ai static site, related GerdsenAI / Grumman AI surfaces, portal connection health, keep-awake, and live status. Full line-by-line review of current main-branch `index.html` and `assets/js/main.js`.

### Live status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages (Varnish / Fastly edge). Meta CSP present in `index.html`. No response security headers (no Strict-Transport-Security, no Content-Security-Policy header, no X-Frame-Options, no X-Content-Type-Options, no Referrer-Policy, no Permissions-Policy). `access-control-allow-origin: *` present. securityheaders.com grade remains F.
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct redirect).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution.
- **https://grumman.ai/** continues strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy.

### Portal connection health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: still empty repository (GitHub API returns 409 on tree).

### Keep-awake

- `GerdsenAI/GerdsenAI_KeepAwake`: still contains only LICENSE (no application code).

### Code review (every line of current main-branch index.html + assets/js/main.js)

Pure static site. No server-side rendering or runtime framework in production.

- Inline bootstrap script (`document.documentElement.classList.add("js");`) is hashed in the CSP meta (`script-src 'self' 'sha256-...'`).
- No `eval`, `innerHTML` with untrusted data, or dynamic script injection observed in `main.js`. Form status uses `textContent`. Smooth-scroll and particle canvas are local and bounded.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS; CSP `connect-src` and `form-action` allow it. Client-side validation + JSON payload.
- External resources limited to Google Fonts (preconnect + stylesheet) and Formspree. Videos and images are same-origin.
- No new findings of XSS, open redirects, or untrusted content sinks.

### Alerts / Dependabot

- No open code-scanning or secret-scanning alerts.
- No published repository security advisories.
- 4 open Dependabot alerts, all development-scope (`package-lock.json` / `http-server` local tooling):
  - qs < 6.14.1 (GHSA-6rw7-vpxm-498p / CVE-2025-15284) — arrayLimit bypass (medium)
  - qs >= 6.7.0 <= 6.14.1 (GHSA-w7fw-mjwx-w883 / CVE-2026-2391) — comma parsing arrayLimit bypass (low)
  - follow-redirects <= 1.15.11 (GHSA-r4q5-vmmm-2653 / CVE-2026-40895) — custom auth header leak on cross-domain redirect (medium)
  - qs >= 6.11.1 <= 6.15.1 (GHSA-q8mj-m7cp-5q26 / CVE-2026-8723) — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)
- Dependabot PR #12 (qs 6.14.0 → 6.14.1) remains open. Production risk is low (pure static site; alerts are local-dev only).

### Recommendations

1. Merge Dependabot PR #12 (or update to later patched versions covering all qs/follow-redirects alerts).
2. Configure Cloudflare response security headers for the gerdsen.ai zone (preferred over meta CSP alone):
   - Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   - Content-Security-Policy: matching the meta policy plus `frame-ancestors 'none'` (response-header-only)
   - X-Content-Type-Options: nosniff
   - X-Frame-Options: DENY (or rely on CSP frame-ancestors)
   - Referrer-Policy: strict-origin-when-cross-origin or no-referrer
   - Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
3. Restore full SECURITY.md content (this update) so policy and findings are not overwritten to PLACEHOLDER.
4. Consider removing unused `@fortawesome/fontawesome-free` and local-dev `http-server` if Python `http.server` or another method is preferred.
5. Grumman AI research skill and related private repos (e.g. GrummanAI-Orin-Camera-Lab) remain out of scope for this public static site.

Primary remaining gap: missing Cloudflare response security headers on gerdsen.ai (meta CSP is present as defense-in-depth).
