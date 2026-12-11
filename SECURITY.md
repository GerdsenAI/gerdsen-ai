# Security Review — gerdsen.ai

**Last reviewed:** 2026-12-11 ~23:10 UTC  
**Scope:** Public static site (`GerdsenAI/gerdsen-ai`), live endpoints, related portal/keep-awake repos, Dependabot alerts. Full line-by-line review of `index.html` + `assets/js/main.js`.

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified 2026-11-22. No CSP/HSTS/X-Frame-Options/X-Content-Type-Options/Referrer-Policy/Permissions-Policy response headers. `Access-Control-Allow-Origin: *`. Meta CSP present. |
| https://www.gerdsen.ai/ | HTTP 301 | Redirects to apex (correct). |
| https://portal.gerdsen.ai/ | HTTP/2 401 | Cloudflare Access (`www-authenticate: Bearer realm="OAuth"`). Edge healthy and protected — expected. |
| https://status.gerdsen.ai/ | Connection failed | No DNS resolution. |
| https://keepawake.gerdsen.ai/ | Connection failed | No DNS resolution. |

## Dependabot / Security Alerts

4 open alerts, all **development scope** (local `http-server` tooling in `package-lock.json`). Production site has no server-side runtime.

1. **qs < 6.14.1** — arrayLimit bypass in bracket notation (medium, GHSA-6rw7-vpxm-498p / CVE-2025-15284). Addressed by open PR #12.
2. **qs <= 6.14.1** — arrayLimit bypass in comma parsing (low, GHSA-w7fw-mjwx-w883 / CVE-2026-2391).
3. **follow-redirects <= 1.15.11** — custom auth header leak on cross-domain redirect (medium, GHSA-r4q5-vmmm-2653 / CVE-2026-40895).
4. **qs >= 6.11.1 <= 6.15.1** — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium, GHSA-q8mj-m7cp-5q26 / CVE-2026-8723).

No open code-scanning or secret-scanning alerts.

**Risk:** Low for production. Recommend merging PR #12 and bumping qs further to a fully patched version (>= 6.15.2) to clear remaining alerts.

## Portal / Keep-Awake / Related Repos

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: Empty repository (GitHub API returns 409 on tree). Live portal endpoint is correctly protected by Cloudflare Access.
- `GerdsenAI/GerdsenAI_KeepAwake`: Contains only a LICENSE file (no application code).
- No public exposure of portal internals on gerdsen.ai.

## Grumman AI

No public surface or security alerts exposed on gerdsen.ai. Related private research/skill repositories exist but are out of scope for this public static site.

## Code Review (line-by-line)

Pure static HTML/JS/CSS site. Key observations:

- Meta Content-Security-Policy is present and reasonably tight:
  - `default-src 'self'`
  - `script-src 'self' 'sha256-...'` (covers the single inline script that adds the `js` class)
  - `style-src` / `font-src` limited to self + Google Fonts
  - `connect-src` / `form-action` limited to self + `https://formspree.io`
  - `img-src 'self' data:`
  - `base-uri 'self'`
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. JavaScript uses `fetch` with JSON body; no secrets exposed.
- No `eval`, no `innerHTML` with untrusted input, no `document.write`, no external scripts beyond CSP-allowed resources.
- Navigation, particles, reveal animations, year update, and form handling are all local and safe.
- No XSS vectors, no sensitive data leakage, no third-party trackers.

## Recommendations

1. Merge Dependabot PR #12 and consider a follow-up bump of `qs` to >= 6.15.2.
2. Configure proper response security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) on the Cloudflare zone for gerdsen.ai. Meta CSP is defense-in-depth only.
3. Optional: remove the unused `http-server` npm dependency if local preview uses Python `http.server`.
4. Keep this file updated with future reviews.

**Overall:** Low risk for a static marketing site. Portal edge is correctly protected.
