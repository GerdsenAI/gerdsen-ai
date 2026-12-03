# Security Review — Gerdsen AI Public Website

**Date:** 2026-12-03  
**Scope:** Public static site at https://gerdsen.ai/, related subdomains, portal/keep-awake connection health, Dependabot/security alerts, and full line-by-line review of index.html + assets/js/main.js.

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT.  
  No CSP, HSTS, X-Frame-Options, X-Content-Type-Options, or Referrer-Policy response headers. Meta CSP is present in the HTML. Access-Control-Allow-Origin: * (GitHub Pages default).
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. Headers include Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- **https://grumman.ai/** → HTTP 200 with strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS / connection failed.

## Portal Connection Health

- GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal: still **empty** repository (GitHub API returns 409 on tree).

## Keep-Awake

- GerdsenAI/GerdsenAI_KeepAwake: still contains **only LICENSE** (no application code).

## Dependabot / Security Alerts (gerdsen-ai)

4 open alerts, all **development scope** (local http-server / package-lock.json):

1. qs < 6.14.1 — arrayLimit bypass (medium, GHSA-6rw7-vpxm-498p / CVE-2025-15284)
2. qs <= 6.14.1 — comma parsing arrayLimit bypass (low, GHSA-w7fw-mjwx-w883 / CVE-2026-2391)
3. follow-redirects <= 1.15.11 — custom auth header leak on cross-domain redirect (medium, GHSA-r4q5-vmmm-2653 / CVE-2026-40895)
4. qs >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium, GHSA-q8mj-m7cp-5q26 / CVE-2026-8723)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.  
Existing PR #12 (qs 6.14.0 → 6.14.1) remains open and should be merged (or further updated).

No open code-scanning or secret-scanning alerts.

## Code Review (every line of main.js + index.html form path)

- No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script injection.
- Form posts to Formspree over HTTPS (`https://formspree.io/f/xeozyrwa`).
- CSP meta tag present with hash for the small inline script that adds the `js` class.
- Deferred local JS, good ARIA, reduced-motion handling, no secrets or sensitive data in the repository.
- No new high-severity issues found.

## Grumman AI

No public surface or alerts exposed on gerdsen.ai. Private repos exist (e.g. GerdsenAI-Grumman, GrummanAI-Isaac-SHim, various skills consolidations) but are unrelated to this website and not exposed.

## Recommendations

1. Merge or update Dependabot PR #12.
2. Configure security headers (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy) on the Cloudflare zone for gerdsen.ai to match the strength of grumman.ai.
3. Keep SECURITY.md current with review findings (this file).
4. Consider removing the unused `http-server` npm dependency if Python `http.server` is the preferred local server.

**Reviewer note:** Full line-by-line review of public code performed. No production runtime vulnerabilities identified. Portal edge is correctly protected. Keep-awake and portal application code remain undeployed/empty.
