# Security Review — 2026-11-30

Security-minded review of the public **gerdsen.ai** static site and related GerdsenAI / Grumman AI infrastructure.

## Live Status

| Endpoint | Status | Notes |
|----------|--------|-------|
| https://gerdsen.ai/ | HTTP/2 200 | Cloudflare + GitHub Pages. Last-Modified: 2026-11-22. No response-level security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). Meta CSP present (defense-in-depth). Access-Control-Allow-Origin: * (GitHub Pages default). |
| https://www.gerdsen.ai/ | HTTP 301 → gerdsen.ai | Correct redirect. |
| https://portal.gerdsen.ai/ | HTTP 401 | Cloudflare Access protected (WWW-Authenticate Bearer). Edge reachable and healthy. |
| https://grumman.ai/ | HTTP/2 200 | Strong security headers: HSTS (max-age=63072000; includeSubDomains; preload), tight CSP (default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'), Permissions-Policy, Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff, Cross-Origin-Opener/Resource-Policy. |
| https://status.gerdsen.ai | No DNS | Connection failed / no resolution. |
| https://keepawake.gerdsen.ai | No DNS | Connection failed / no resolution. |

## Portal Connection Health

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` repository is **empty** (GitHub API returns 409 on tree).
- portal.gerdsen.ai is protected by Cloudflare Access and returns 401 as expected. No further unauthenticated probing performed.

## Keep-Awake

- `GerdsenAI/GerdsenAI_KeepAwake` contains **only a LICENSE file**. No application code.

## Dependabot / Security Alerts

- Open Dependabot PR #12: Bump `qs` from 6.14.0 to 6.14.1 (DoS fix). Affects local-dev `http-server` dependency only. Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low. Recommend merging #12 and considering removal of unused `http-server` if Python `http.server` or another method is preferred for local preview.

## Code Review (every line reviewed)

### index.html
- Pure static markup. No user-controlled content reflected.
- Inline `<script>document.documentElement.classList.add("js");</script>` is covered by CSP hash `sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`.
- Meta CSP: `default-src 'self'; script-src 'self' 'sha256-...'; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;`
- Contact form posts to `https://formspree.io/f/xeozyrwa` (HTTPS). Handled via fetch in JS with JSON payload. No sensitive data beyond contact info.
- Videos, images, fonts loaded from self or Google Fonts (allowed).
- JSON-LD structured data is static.

### assets/js/main.js
- No `eval`, `innerHTML` with untrusted data, or dynamic script loading.
- Form submission uses `FormData` + `JSON.stringify` to Formspree. Errors are generic.
- DOM manipulations are class toggles, textContent for status, IntersectionObserver, canvas particles (local random).
- No external script sources.

### Other files
- `package.json`: only `http-server` (dev) and `@fortawesome/fontawesome-free` (unused in production static site?).
- CSS, images, videos: static assets.
- No secrets, API keys, or backend logic in the repo.

## Findings & Recommendations

1. **Missing response security headers on gerdsen.ai** (high priority for consistency). Configure on Cloudflare zone:
   - Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   - Content-Security-Policy (header, matching or stricter than meta)
   - X-Frame-Options: DENY or frame-ancestors 'none'
   - X-Content-Type-Options: nosniff
   - Referrer-Policy: no-referrer or strict-origin-when-cross-origin
   - Permissions-Policy: camera=(), microphone=(), geolocation=(), etc.
2. Merge Dependabot PR #12 (low risk).
3. SECURITY.md was previously set but currently PLACEHOLDER — this update restores and expands the findings.
4. Portal and Keep-Awake remain stubs; no public status/keep-awake endpoints configured.
5. grumman.ai demonstrates the desired header posture — use as reference for gerdsen.ai Cloudflare config.

## Verification

Live checks performed 2026-11-30 ~19:14 UTC via curl and repository inspection.

No changes to production code beyond documentation. Site remains static and low-risk.
