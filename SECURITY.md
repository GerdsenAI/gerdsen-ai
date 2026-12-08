# Security Review — gerdsen.ai

**Date:** 2026-12-08  
**Scope:** Public static site (GitHub Pages + Cloudflare), portal connection health, keep-awake, live status, Dependabot alerts. Full line-by-line review of index.html, assets/js/main.js, assets/css/main.css, and supporting files.

## Summary

The production site is a pure static HTML/JS/CSS marketing page with a strict Content-Security-Policy meta tag. No high-severity issues found in application code. Remaining gaps are infrastructure (missing response security headers) and documentation/tests.

## Live Status (2026-12-08)

| Target | Result | Notes |
|--------|--------|-------|
| https://gerdsen.ai | HTTP/2 200 | Cloudflare + GitHub Pages/Varnish. Last-Modified matches post-#16 merge. |
| https://www.gerdsen.ai | 301 → apex | Correct. |
| https://portal.gerdsen.ai | HTTP/2 401 | Cloudflare Access (Bearer realm="OAuth", resource_metadata present). Edge healthy and protected. |
| https://status.gerdsen.ai | DNS/connection failure | No public status page. |
| https://keepawake.gerdsen.ai | DNS/connection failure | No public endpoint. |
| https://grumman.ai | HTTP/2 200 | Strong response headers present (see below). |

## Portal & Keep-Awake Repositories

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository (409 on tree).
- `GerdsenAI/GerdsenAI_KeepAwake`: contains only `LICENSE`. No implementation.

## Dependabot / Security Alerts

Open Dependabot PR #12: bump `qs` 6.14.0 → 6.14.1 (dev dependency of local `http-server`). Production site has no Node runtime. Risk is low. Recommend merging #12 or removing the unused `http-server` dependency (prefer Python `http.server` for local preview).

## Code Review Findings

- No `eval`, `innerHTML` with untrusted input, `document.write`, or dynamic script injection.
- Single inline bootstrap script is hashed in CSP (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`).
- Contact form posts JSON to `https://formspree.io/f/xeozyrwa` (allowed by CSP `connect-src` / `form-action`).
- External resources limited to Google Fonts (style/font) and Formspree.
- CSP meta is present and restrictive (no `'unsafe-inline'`, no `'unsafe-eval'`).

## Recommended Response Headers (Cloudflare)

Meta CSP cannot set `frame-ancestors`. Browsers ignore it in a meta policy. The following response-header-only policy (plus other headers) should be configured on the Cloudflare zone for gerdsen.ai to match the grumman.ai posture:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Additional recommended headers (observed on grumman.ai):

- `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: no-referrer` (or `strict-origin-when-cross-origin`)
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=(), usb=()`
- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Resource-Policy: same-origin`

`access-control-allow-origin: *` is currently emitted by GitHub Pages; consider restricting if not required.

## Tests

Local CSP regressions (`tests/test_csp.py`) validate the meta policy, script hash, form destination, and that this document contains the response-header policy (including `frame-ancestors 'none'`) plus the notes that frame-ancestors is response-header-only and browsers ignore it in a meta policy.

## Recommendations

1. Configure the Cloudflare response headers listed above.
2. Merge Dependabot PR #12 (or drop the dev dependency).
3. Keep SECURITY.md current so the CSP tests remain green.
4. If portal / keep-awake / status endpoints are intended, populate the empty repositories and configure DNS + Access as appropriate. Otherwise archive them.
