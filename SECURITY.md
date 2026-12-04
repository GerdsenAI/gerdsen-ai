# Security Review — GERDSEN AI Public Site

**Date:** 2026-12-04 (live re-check)
**Scope:** https://gerdsen.ai static site, related portal/keep-awake assets, Dependabot/code/secret scanning, full line-by-line review of index.html + assets/js/main.js.

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages (Varnish). Last-Modified: 2026-11-22. Cache-Control: max-age=600.
- **Missing response security headers**: No Content-Security-Policy (header), Strict-Transport-Security, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy observed on the apex. Meta CSP is present (defense-in-depth).
- **https://www.gerdsen.ai/** → 301 to apex (correct).
- **https://portal.gerdsen.ai/** → HTTP/2 401 with Cloudflare Access (www-authenticate Bearer realm="OAuth", resource_metadata present). Edge is reachable and protected. Referrer-Policy: same-origin and X-Frame-Options: SAMEORIGIN present. Origin health behind Access not further probed.
- **https://status.gerdsen.ai/** and **https://keepawake.gerdsen.ai/** → connection failed (no DNS resolution / no response).

## Portal Connection Health

- Repository `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` remains **empty** (Git API 409: repository is empty).
- Live portal endpoint is healthy at the Cloudflare Access edge (401 challenge).

## Keep-Awake

- Repository `GerdsenAI/GerdsenAI_KeepAwake` contains **only a LICENSE file**. No application code.

## Security Alerts (GerdsenAI/gerdsen-ai)

- **Dependabot**: 4 open alerts, all on **development** dependencies (package-lock.json, scope: development):
  1. qs — GHSA-q8mj-m7cp-5q26 / CVE-2026-8723 (medium) — DoS in stringify with comma + encodeValuesOnly.
  2. follow-redirects — GHSA-r4q5-vmmm-2653 / CVE-2026-40895 (medium) — custom auth header leak on cross-domain redirect.
  3. qs — GHSA-w7fw-mjwx-w883 / CVE-2026-2391 (low) — arrayLimit bypass with comma:true.
  4. qs — GHSA-6rw7-vpxm-498p / CVE-2025-15284 (medium) — arrayLimit bypass in bracket notation.
- These stem from local-dev `http-server`. Production site is pure static HTML/JS/CSS; no Node runtime. Risk to the public site is low.
- **Code scanning alerts**: None open.
- **Secret scanning alerts**: None open.
- Open Dependabot PR: #12 (Bump qs from 6.14.0 to 6.14.1). Recommend merging or removing the unused `http-server` dependency if Python `http.server` is preferred for local serving.

## Code Review (every line of index.html + assets/js/main.js)

- Pure static site. No server-side code.
- **CSP meta tag** present and reasonably tight:
  - `default-src 'self'`
  - `script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='` (covers the small inline `document.documentElement.classList.add("js")`)
  - `style-src 'self' https://fonts.googleapis.com`
  - `font-src 'self' https://fonts.gstatic.com`
  - `img-src 'self' data:`
  - `connect-src 'self' https://formspree.io`
  - `base-uri 'self'`
  - `form-action 'self' https://formspree.io`
  - No `'unsafe-inline'`, no `'unsafe-eval'`.
- Contact form posts via `fetch` to `https://formspree.io/f/xeozyrwa` (HTTPS). Payload is plain JSON of form fields; status messages are static strings (no reflection of user input → no XSS).
- No `eval`, `innerHTML` with untrusted input, `document.write`, dynamic script injection, or other dangerous sinks.
- Videos, images, and CSS are self-hosted or data: URIs. Only external resources are Google Fonts and Formspree.
- No secrets, API keys, or credentials in source.
- Accessibility and reduced-motion handling present; no security issues.

## Recommendations

1. **Cloudflare zone** for gerdsen.ai: add response headers
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
   - `Content-Security-Policy` (matching or stricter than the meta tag)
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: DENY` (or SAMEORIGIN)
   - `Referrer-Policy: strict-origin-when-cross-origin`
   - `Permissions-Policy: camera=(), microphone=(), geolocation=()`
2. Merge Dependabot PR #12 or remove `http-server` from package.json / package-lock.json if not needed.
3. Populate or archive the empty portal repository; document the Cloudflare Access setup.
4. If keep-awake is still planned, add source; otherwise archive the LICENSE-only repo.
5. Consider a public status page or remove the non-resolving status subdomain.

**Overall:** Public site is low-risk static content. Primary gaps are missing HTTP security headers at the Cloudflare edge and unaddressed low-impact dev-only Dependabot alerts.
