# Security Policy

## Supported Versions

The live site at https://gerdsen.ai is a static GitHub Pages deployment. Security updates are applied via pull requests to the `main` branch.

## Reporting a Vulnerability

Please email info@gerdsen.ai with details. We aim to acknowledge within 48 hours.

## Current Content Security Policy (meta tag)

The site includes this CSP in `index.html` (defense-in-depth; prefer equivalent response headers on the hosting provider):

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

**Note**: `frame-ancestors 'none'` is recommended as a response header only (browsers ignore it in a meta policy). Additional recommended headers for Cloudflare / GitHub Pages:

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=()`

## 2026-12-08 Security Review Findings

### Dependabot Alerts (open, all devDependencies via `http-server`)
- qs medium (CVE-2026-8723 / GHSA-q8mj-m7cp-5q26): stringify crash on null in comma arrays. Patch: >=6.15.2
- follow-redirects medium (CVE-2026-40895 / GHSA-r4q5-vmmm-2653): custom auth header leak on cross-domain redirect. Patch: >=1.16.0
- qs low (CVE-2026-2391 / GHSA-w7fw-mjwx-w883): arrayLimit bypass in comma parsing. Patch: >=6.14.2
- qs medium (CVE-2025-15284 / GHSA-6rw7-vpxm-498p): arrayLimit bypass in bracket notation. Partially addressed by open PR #12 (to 6.14.1); full patch >=6.14.1 or later.

**Production risk**: Low (static site, no Node in deploy path). Still close for hygiene.

### Live Site Status
- https://gerdsen.ai returns HTTP 200.
- No CSP, HSTS, X-Frame-Options, or Referrer-Policy response headers observed (Cloudflare in front).
- Meta CSP is present in source.

### Related Repositories
- `GerdsenAI-ShepherdMCP-Cloudflare-Portal`: empty repository.
- `GerdsenAI_KeepAwake`: contains only LICENSE.
- No portal connection health, keep-awake, or live status features implemented on the site.
- GrummanAI-Orin-Camera-Lab and related Grumman AI repositories: Dependabot / code scanning / secret scanning disabled or not accessible with current token.

### Code Review Summary
- Strict CSP with hashed inline bootstrap script; no `unsafe-inline` or `unsafe-eval`.
- Contact form posts JSON to Formspree over HTTPS; no client-side secrets.
- Self-hosted assets (images, videos, CSS, JS).
- No obvious XSS vectors, eval, or dynamic untrusted content in reviewed files (`index.html`, `assets/js/main.js`, CSS).

## Recommendations
1. Merge Dependabot PR #12 and bump remaining vulnerable packages.
2. Configure the above security headers on the Cloudflare zone for gerdsen.ai.
3. Keep SECURITY.md in sync with the meta CSP and tests (`tests/test_csp.py`).
4. Consider removing the `http-server` devDependency if not required for local preview (Python `http.server` or similar can suffice).

This is a security-minded static marketing site. No critical vulnerabilities identified in the reviewed code.
