# Security Review — Gerdsen AI Public Site

**Date of latest review:** 2026-11-28 (UTC)

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. No response security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present. Access-Control-Allow-Origin: *. |
| https://www.gerdsen.ai/ | HTTP 301 | Correctly redirects to apex. |
| https://portal.gerdsen.ai/ | HTTP 401 | Cloudflare Access (WWW-Authenticate Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Some headers: Referrer-Policy same-origin, X-Frame-Options SAMEORIGIN. Origin health behind Access unverified. |
| https://status.gerdsen.ai | No DNS | Connection failed / Name or service not known. |
| https://keepawake.gerdsen.ai | No DNS | Connection failed / Name or service not known. |
| https://grumman.ai/ | HTTP 200 | Strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy. Target posture. |

securityheaders.com grade for gerdsen.ai remains F (prior checks). Primary gap for a security-minded public site is missing response headers on the Cloudflare zone.

## Dependabot / Alerts

- 4 open Dependabot alerts (all development scope, package-lock.json):
  - qs (multiple: GHSA-q8mj-m7cp-5q26 / CVE-2026-8723 medium; GHSA-w7fw-mjwx-w883 / CVE-2026-2391 low; GHSA-6rw7-vpxm-498p / CVE-2025-15284 medium)
  - follow-redirects (GHSA-r4q5-vmmm-2653 / CVE-2026-40895 medium)
- All originate from local-dev `http-server` dependency (and transitive). Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.
- Open PR #12 bumps qs to 6.14.1 (partial; some alerts require 6.14.2+ or 6.15.2). Recommend merging and/or further updates, or removing unused dev dependency if not needed.
- No open code scanning alerts.
- No open secret scanning alerts.

## Portal Connection Health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: private, still empty (no commits/tree; GitHub API 409 on tree).
- Related private stubs exist (`shepherdmcp-web`, etc.) but no application code reviewed here.

## Keep-awake

- `GerdsenAI/GerdsenAI_KeepAwake`: private, contains only LICENSE (no application code).

## Code Review (every line of current main-branch `index.html` + `assets/js/main.js`)

- Pure static site. No server-side code.
- Meta CSP present and appropriate for current assets (self, fonts.googleapis.com / gstatic, formspree.io, data: images, inline script SHA256 for the js class toggle).
- Inline script only adds a class; hash-allowed.
- `main.js`: DOM manipulation uses textContent / classList / safe APIs. No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script insertion. Contact form posts controlled JSON to Formspree over HTTPS via fetch. Particle canvas is local random generation. Reduced-motion and a11y handled.
- Contact form action is Formspree (https://formspree.io/f/xeozyrwa). No secrets, API keys, or sensitive data in public repo.
- Unused `@fortawesome/fontawesome-free` dependency in package.json (not referenced in HTML/CSS/JS).
- No XSS, CSRF (static + external form), or injection vectors identified.
- Branding / content: Gerdsen AI public site; Grumman AI is the product brand (org is GerdsenAI). No public Grumman website code beyond the reference grumman.ai headers.

## Recommendations

1. Configure response security headers on the Cloudflare zone for gerdsen.ai to match grumman.ai posture (HSTS preload, full CSP with frame-ancestors 'none' and require-trusted-types-for 'script', Permissions-Policy, Referrer-Policy no-referrer, X-Content-Type-Options nosniff, COOP/CORP). Meta CSP is defense-in-depth only.
2. Merge Dependabot PR #12 and consider further qs updates or removal of http-server if local Python http.server is preferred.
3. Remove unused `@fortawesome/fontawesome-free` if not needed.
4. Portal and KeepAwake repos remain stubs; no public status/keep-awake endpoints configured. Implement or document as needed behind Access.
5. Continue periodic reviews; production risk remains low given static nature.

Live checks performed 2026-11-28 ~00:15 UTC.
