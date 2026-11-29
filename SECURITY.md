# Security Review — 2026-11-29

**Scope**: Public static site (gerdsen.ai), related portal/keep-awake repos, live status, Dependabot/code scanning.
**Reviewer**: Automated security-minded pass (every line of current production code).
**Date**: 2026-11-29 ~22:13 UTC

## Live Status

| Target | Status | Notes |
|--------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified ~2026-11-22. `Access-Control-Allow-Origin: *`. Cache max-age=600. |
| https://www.gerdsen.ai/ | HTTP 301 → https://gerdsen.ai/ | Correct canonical. |
| https://portal.gerdsen.ai/ | HTTP 401 | Cloudflare Access (WWW-Authenticate Bearer realm="OAuth", resource_metadata present). Edge healthy & protected. Origin health behind Access not probed. |
| https://status.gerdsen.ai/ | No DNS / connection failed | No public status page. |
| https://keepawake.gerdsen.ai/ | No DNS / connection failed | No public keep-awake endpoint. |
| https://grumman.ai/ | HTTP 200 | Strong security headers (HSTS preload, tight CSP with require-trusted-types-for 'script', COOP/CORP, Permissions-Policy, nosniff, no-referrer). Reference for desired posture. |

**gerdsen.ai response headers observed**: No CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy. Only Cloudflare NEL/report-to. Meta CSP is present in HTML (see below).

## Repository Status

- **GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal**: Empty (GitHub API 409 on tree). No application code.
- **GerdsenAI/GerdsenAI_KeepAwake**: Contains only LICENSE. No implementation.
- **GerdsenAI/gerdsen-ai**: Pure static GitHub Pages site. Code scanning alerts: none open. Dependabot: open PR #12 (qs bump in local-dev http-server; production risk low).

## Code Review (every line of index.html + assets/js/main.js)

Production site is 100% static HTML/CSS/JS with no server-side runtime, no database, no user-generated content rendering.

### index.html
- Meta CSP present: `default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;`
  - Defense-in-depth only. Missing `frame-ancestors`, `object-src 'none'`, `require-trusted-types-for`, etc. Response headers preferred.
- Inline `<script>document.documentElement.classList.add("js");</script>` covered by the sha256 hash.
- JSON-LD structured data is static.
- Contact form: `<form action="https://formspree.io/f/xeozyrwa" method="POST">`. JS intercepts submit and POSTs JSON to Formspree over HTTPS. No sensitive fields. Inputs are name/email/company/project/message with standard autocomplete.
- All media (videos, images, CSS, JS) are self-hosted under `/assets/`.
- No `eval`, `innerHTML` with dynamic data, `document.write`, or other dangerous sinks.
- Robots.txt and sitemap are present and non-sensitive.

### assets/js/main.js
- Pure client-side DOM manipulation, IntersectionObserver, canvas particles, smooth scroll, mobile nav.
- Contact form handler: `fetch` to form action with `Content-Type: application/json` and `Accept: application/json`. Errors are generic. No credential storage or localStorage of form data.
- No `eval`, `Function`, `innerHTML`, `outerHTML`, or dynamic script insertion.
- Respects `prefers-reduced-motion`.
- Particle canvas is decorative and does not process external data.

**No XSS, injection, open-redirect, or data-exfiltration issues identified in current production code.**

## Findings & Recommendations

1. **Missing security response headers** (High visibility / Low exploitability on static site)
   - Configure on Cloudflare zone for gerdsen.ai (match grumman.ai posture where practical):
     - `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
     - `Content-Security-Policy` (upgrade meta version; add frame-ancestors 'none', object-src 'none', etc.)
     - `X-Content-Type-Options: nosniff`
     - `X-Frame-Options: DENY` or SAMEORIGIN
     - `Referrer-Policy: no-referrer` or strict-origin-when-cross-origin
     - `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
     - `Cross-Origin-Opener-Policy: same-origin`
     - `Cross-Origin-Resource-Policy: same-origin`
   - Meta CSP remains useful for browsers that ignore response headers, but headers are authoritative.

2. **Dependabot / development dependencies** (Low risk)
   - Open PR #12 bumps `qs` (used by local `http-server`). Production has no Node runtime. Merge or close after confirming local tooling still works. Consider removing `http-server` if `serve-local.sh` / Python is preferred.

3. **Portal & Keep-Awake** (Informational)
   - Portal repo empty; Access edge returns 401 as expected. KeepAwake is LICENSE-only. No public endpoints for status/keepawake.

4. **SECURITY.md**
   - Previously PLACEHOLDER. This file now records the current review.

5. **Other**
   - `Access-Control-Allow-Origin: *` is GitHub Pages default for static assets; acceptable for public marketing site.
   - Formspree endpoint is third-party; ensure the Formspree form has appropriate spam protection and data retention settings on the Formspree side.

## Next Steps
- Apply Cloudflare security headers.
- Merge or resolve Dependabot PR #12.
- Populate or archive empty portal/keep-awake repos if no longer needed.
- Re-run this review after header changes.

---
*Generated 2026-11-29. Sources: live curl headers, GitHub API tree/contents, full source review of index.html and main.js.*
