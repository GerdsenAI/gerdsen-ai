# Security Review — gerdsen.ai

Last reviewed: 2026-12-02 (follow-up to PR #16 merged 2026-11-22)

## Live Status

- `https://gerdsen.ai/` → HTTP/2 200 via Cloudflare + GitHub Pages.
  - Last-Modified: Sun, 22 Nov 2026 21:34:57 GMT (post-#16).
  - No response headers for CSP, HSTS, X-Frame-Options, X-Content-Type-Options, or Referrer-Policy.
  - CSP is present only as a meta tag (defense-in-depth).
- `https://www.gerdsen.ai/` → HTTP 301 to apex (correct).
- `https://portal.gerdsen.ai/` → HTTP 401 Cloudflare Access.
  - `WWW-Authenticate: Bearer realm="OAuth"`, resource_metadata present.
  - Edge healthy and protected (`Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`).
- `https://status.gerdsen.ai/` and `https://keepawake.gerdsen.ai/` → no DNS resolution.
- `https://grumman.ai/` → HTTP 200 with strong header set:
  - HSTS preload
  - Full CSP with `frame-ancestors 'none'`
  - COOP, CORP, Permissions-Policy, X-Content-Type-Options, Referrer-Policy: no-referrer
  - No public surface or alerts exposed on gerdsen.ai.

## Dependabot / Security Alerts

Open alerts are development-scope only (local `http-server` / related):

- `qs` arrayLimit bypass / stringify TypeError DoS variants (medium/low)
- `follow-redirects` custom auth header leak on cross-domain redirect (medium)

Production site is pure static HTML/JS/CSS with no server-side runtime. Risk is low.

**Action:** Merge existing Dependabot PR #12 (`qs` 6.14.0 → 6.14.1) or remove the unused `http-server` devDependency if Python `http.server` is preferred for local preview.

## Code Review

- Content-Security-Policy meta tag is present and correctly scoped:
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
  Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy. Cloudflare response headers are preferred for full coverage.
- Inline bootstrap script is the only non-JSON script and is covered by the SHA-256 hash. No `'unsafe-inline'` or `'unsafe-eval'`.
- `assets/js/main.js`:
  - No `eval`, `innerHTML`, `document.write`, or dynamic script insertion.
  - Contact form posts JSON to `https://formspree.io/f/xeozyrwa` over HTTPS.
  - Reduced-motion handling, ARIA attributes, passive scroll listeners, Escape-to-close mobile nav.
- No secrets, credentials, or sensitive data in the repository.
- Contact form and all external resources are limited by the CSP.

## Related Surfaces

- **Portal connection health**: `portal.gerdsen.ai` is reachable and correctly protected by Cloudflare Access.
- **Keep-awake**: `GerdsenAI/GerdsenAI_KeepAwake` contains only a LICENSE file (private).
- **Grumman AI**: Private repositories exist; no public exposure or alerts linked from this static site.

## Recommendations

1. Restore a proper `SECURITY.md` (this file) — the previous content from PR #16 was replaced by a placeholder, causing `tests/test_csp.py` to fail.
2. Configure response security headers on the Cloudflare zone for `gerdsen.ai` (HSTS, full CSP including `frame-ancestors 'none'`, X-Frame-Options, X-Content-Type-Options, Referrer-Policy).
3. Merge Dependabot PR #12 or drop the `http-server` dependency.
4. Consider a simple public status page if desired; currently `status.gerdsen.ai` does not resolve.

## Response-header-only notes

`frame-ancestors` and some other directives are ignored when delivered only via meta tag. Prefer Cloudflare Transform Rules or a Worker for the complete policy.
