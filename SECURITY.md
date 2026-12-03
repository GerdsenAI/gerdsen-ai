# Security Review — Gerdsen AI Public Website

**Date:** 2026-12-03
**Scope:** https://gerdsen.ai/ (static GitHub Pages + Cloudflare), related portal/keep-awake status, Dependabot/code/secret alerts, and full source review of the public site.

## Live Site Status
- `https://gerdsen.ai/` returns **HTTP/2 200** via Cloudflare + GitHub Pages.
- `https://www.gerdsen.ai/` correctly 301-redirects to the apex.
- Response headers (observed):
  - No `Content-Security-Policy` (CSP is meta-tag only).
  - No `Strict-Transport-Security` (HSTS).
  - No `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, or `Permissions-Policy`.
  - `Access-Control-Allow-Origin: *` (low risk on pure static site).
- CSP meta tag is present and matches the policy below (defense-in-depth).
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS; no credentials or secrets in client code.
- No third-party scripts other than the hashed inline bootstrap and local `assets/js/main.js`.

### Recommended Response Headers (preferred over meta)
Configure these on the Cloudflare zone for `gerdsen.ai`:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Notes:
- `frame-ancestors 'none'` is **response-header-only**. Browsers ignore it in a meta policy.
- Also add: `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`.

## Dependabot / Security Alerts
- **4 open Dependabot alerts**, all **development scope** (local `http-server` / related transitive deps, primarily `qs`):
  - `qs` < 6.14.1 — arrayLimit bypass (medium)
  - `qs` <= 6.14.1 — comma parsing arrayLimit bypass (low)
  - `follow-redirects` <= 1.15.11 — custom auth header leak on cross-domain redirect (medium)
  - `qs` >= 6.11.1 <= 6.15.1 — stringify TypeError DoS on null/undefined in comma + encodeValuesOnly (medium)
- **No open code-scanning or secret-scanning alerts.**
- **No published repository security advisories.**
- Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.
- Existing Dependabot PR #12 (qs 6.14.0 → 6.14.1) should be merged; further update to latest patched `qs` (>= 6.15.2) and related is recommended for completeness.

## Portal Connection Health
- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is **empty** (GitHub API returns 409 on tree).
- `https://portal.gerdsen.ai/` returns **HTTP 401** with Cloudflare Access challenge (`WWW-Authenticate: Bearer realm="OAuth"`). This is the expected healthy state for a secured portal — edge is reachable and authentication is enforced. No further probing of protected content.

## Keep-Awake
- `GerdsenAI/GerdsenAI_KeepAwake` contains **only a LICENSE file** (no application code).
- `status.gerdsen.ai` and `keepawake.gerdsen.ai` do not resolve (no public DNS).

## Grumman AI
- No public surface or alerts exposed on gerdsen.ai.
- `https://grumman.ai/` returns 200 with **strong header set** (HSTS preload, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer).
- Private repos exist but are unrelated to this public website and not exposed.

## Code Review Summary (every line of public site source)
- `index.html`: Static markup, CSP meta, schema.org JSON-LD, no user-controlled HTML injection, form action is hard-coded Formspree HTTPS endpoint. Inline bootstrap script is hashed in CSP.
- `assets/js/main.js`: No `eval`, `innerHTML` with untrusted data, or dynamic script loading. Form submission uses `fetch` + `JSON.stringify` of FormData fields to Formspree. Proper ARIA, reduced-motion handling, event listeners are clean. Particles canvas is local-only.
- `assets/css/main.css`: No external loads beyond allowed fonts; no `expression` or other legacy issues. Reveal animations and mobile opacity adjustments are style-only.
- `package.json`: Only local-dev `http-server` and unused Font Awesome dependency. No production runtime.
- Tests (`tests/test_csp.py`): Validate CSP meta, hashed inline script, form destination, and no unsafe-inline/eval.
- No secrets, API keys, private endpoints, or sensitive data in the repository.
- No new high/medium issues found in source.

## Recommendations
1. Merge or further update Dependabot PR #12 (and related qs/follow-redirects).
2. Add the recommended security headers on the Cloudflare zone for gerdsen.ai (preferred over meta-only CSP).
3. Consider removing unused local-dev dependencies if Python `http.server` is preferred.
4. Keep portal and keep-awake private/empty until intentional public exposure.

## Local Regression
```bash
python -m unittest discover -s tests -v
```
Limitations: tests inspect source only; live header configuration is external to this repo.
