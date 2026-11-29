# Security Review — Gerdsen AI Public Website

**Last reviewed:** 2026-11-29 (follow-up)

## Scope
Public static site at https://gerdsen.ai/ (GitHub Pages + Cloudflare).
Out of scope: private Grumman AI / research repos, authenticated portal internals, and non-public services.

## Live Status (2026-11-29)
- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages.
  - Meta CSP present (see below).
  - `Access-Control-Allow-Origin: *` (GitHub Pages default).
  - No response headers for CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, or Permissions-Policy.
  - securityheaders.com grade remains low (headers missing at edge).
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct).
- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (`WWW-Authenticate: Bearer realm="OAuth"`, resource_metadata present). Edge healthy and protected.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution / connection failure.
- **https://grumman.ai/** (related) continues strong header set: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP, Permissions-Policy (camera/mic/geo/etc. disabled), Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy.

## Portal / Keep-Awake Repositories
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository (GitHub API returns 409 on tree).
- `GerdsenAI/GerdsenAI_KeepAwake`: contains only `LICENSE` (no application code).

## Dependabot / Security Alerts
Open Dependabot PR #12: bumps `qs` 6.14.0 → 6.14.1 (dev dependency via `http-server`).
Prior alerts (qs arrayLimit, follow-redirects, etc.) are development-scope only. Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low; merge recommended for hygiene.

## Code Review (every line of current main-branch `index.html` + `assets/js/main.js`)
Pure static site.
- No `eval`, `innerHTML` of untrusted data, `document.write`, or dynamic script insertion.
- Contact form posts to `https://formspree.io/f/xeozyrwa` (HTTPS). Client-side handler uses `FormData` + `textContent` for status (no DOM XSS vector).
- Early inline bootstrap script is exact-hash allowlisted in CSP (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`). No `'unsafe-inline'` or `'unsafe-eval'`.
- Particle canvas, navigation, reveal, and year update are self-contained and safe.
- Fonts loaded from Google Fonts (allowed in CSP); all other assets self-hosted.
- `robots.txt` is not an access control.

## Meta CSP (defense-in-depth)
```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
```
Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy. Prefer edge headers.

## Recommendations
1. Merge Dependabot PR #12.
2. Configure Cloudflare security headers on the gerdsen.ai zone (HSTS, CSP as response header, X-Frame-Options / frame-ancestors, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Match or exceed grumman.ai posture.
3. Consider removing unused `http-server` / npm tooling if local Python `http.server` is preferred (eliminates the qs alerts entirely).
4. Portal and Keep-Awake remain empty/unimplemented; no public exposure.

## Test Coverage
`tests/test_csp.py` validates the meta CSP, bootstrap hash, form destination, and related stylesheet constraints. Run with `python3 -m unittest discover -s tests -v`.
