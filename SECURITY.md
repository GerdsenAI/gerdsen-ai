# Security Review — Gerdsen AI Public Website

**Review date:** 2026-12-07 (UTC)

## Live Status

- **https://gerdsen.ai/** → HTTP/2 200 via Cloudflare + GitHub Pages. Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT. Site is up.
- **https://www.gerdsen.ai/** → HTTP 301 to https://gerdsen.ai/ (correct).
- No response-level security headers observed (CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP is present as defense-in-depth.
- Access-Control-Allow-Origin: * (GitHub Pages default).

## Portal Connection Health

- **https://portal.gerdsen.ai/** → HTTP 401 Cloudflare Access (WWW-Authenticate: Bearer realm="OAuth", resource_metadata present). Edge is reachable and protected. Some headers: Referrer-Policy: same-origin, X-Frame-Options: SAMEORIGIN.
- Connection health behind Access not further probed from this review.

## Keep-Awake / Status

- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** → no DNS resolution / connection failure. No public status or keep-awake endpoints configured.
- Related private repos (GerdsenAI_KeepAwake, portal-related) remain minimal or empty as previously noted.

## Grumman AI

- **https://grumman.ai/** returns 200 with a strong header set:
  - HSTS: max-age=63072000; includeSubDomains; preload
  - Tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'; etc.)
  - Cross-Origin-Opener-Policy: same-origin
  - Cross-Origin-Resource-Policy: same-origin
  - Permissions-Policy (camera/mic/geo/etc. disabled)
  - Referrer-Policy: no-referrer
  - X-Content-Type-Options: nosniff
- No public surface or alerts exposed on gerdsen.ai related to Grumman AI.

## Security Alerts / Dependabot

- Open Dependabot PR #12 remains: bumps `qs` from 6.14.0 to 6.14.1 (DoS fix) from local-dev `http-server`. Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is limited to local development. Recommend merging #12 and considering removal of the unused npm dependency if Python `http.server` is preferred.
- No open code-scanning or secret-scanning alerts observed in prior checks. No published repository security advisories.

## Full Code Review (security-minded)

Reviewed every line of `index.html`, `assets/js/main.js`, and supporting files.

### Findings (positive)
- Pure static site. No server-side code, no dynamic rendering of user input into HTML.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`) over HTTPS. JavaScript uses `fetch` with JSON, prevents default, and does not inject response content into the DOM.
- Inline bootstrap script is a single line (`document.documentElement.classList.add("js");`) with matching SHA-256 hash in the CSP meta. No `'unsafe-inline'` or `'unsafe-eval'`.
- CSP meta restricts scripts, styles, fonts, images, connect, form-action appropriately. No untrusted external scripts.
- No `eval`, `innerHTML` with untrusted data, `document.write`, or other obvious XSS sinks.
- Good ARIA usage, reduced-motion handling, no secrets or sensitive data in the repository.
- Tests in `tests/test_csp.py` enforce CSP integrity (note: they currently expect richer content in this file; update if needed after this revision).

### Recommendations
1. **Configure response security headers on the Cloudflare zone for gerdsen.ai** (preferred over meta only):
   ```
   Content-Security-Policy: default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
   Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   X-Content-Type-Options: nosniff
   X-Frame-Options: DENY
   Referrer-Policy: no-referrer
   Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()
   ```
   Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

2. Merge Dependabot PR #12.

3. Consider removing the `http-server` / `qs` dependency if local development can use Python's `http.server` (see `serve-local.sh`).

4. Restore / maintain this SECURITY.md as the living record of reviews (previous full content appears to have been overwritten with a placeholder).

## Summary

The public site is secure for a static marketing page. Primary remaining items are Cloudflare header hardening and the low-risk local Dependabot alert. Portal edge is healthy and protected. Grumman.ai demonstrates the desired header posture.
