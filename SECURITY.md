# Security Policy

## Supported Versions

The public site at [gerdsen.ai](https://gerdsen.ai) is a static GitHub Pages deployment. Security updates are applied by merging reviewed pull requests.

## Reporting a Vulnerability

Please email security@gerdsen.ai (or info@gerdsen.ai) with details. Do not open public issues for undisclosed vulnerabilities.

## Content Security Policy

The site uses a strict CSP delivered via `<meta http-equiv="Content-Security-Policy">`. Browsers ignore it in a meta policy; that directive is response-header-only and must be set at the edge (Cloudflare / GitHub Pages headers).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

The meta tag contains the same policy without `frame-ancestors`. The early bootstrap script is hash-pinned and must appear after the CSP meta. No `'unsafe-inline'` or `'unsafe-eval'` is permitted for scripts.

## Live Status (2026-12-10)

- **https://gerdsen.ai/** — HTTP/2 200 via Cloudflare + GitHub Pages. Meta CSP present. Response headers currently lack HSTS, X-Frame-Options, and a full CSP (meta only).
- **https://www.gerdsen.ai/** — redirects to apex.
- **https://grumman.ai/** — HTTP/2 200 with strong header set (HSTS preload, full CSP including `require-trusted-types-for 'script'`, COOP, CORP, Permissions-Policy, `Referrer-Policy: no-referrer`).
- **https://portal.gerdsen.ai/** — HTTP/2 401 Cloudflare Access (Bearer / OAuth). Edge protected; `Referrer-Policy: same-origin`, `X-Frame-Options: SAMEORIGIN`.
- **https://status.gerdsen.ai** and **https://keepawake.gerdsen.ai** — no DNS resolution (not provisioned).

## Related Repositories

- `GerdsenAI/GerdsenAI-ShepherdMCP-Cloudflare-Portal` — empty (no application code).
- `GerdsenAI/GerdsenAI_KeepAwake` — contains only a LICENSE file.

## Dependabot / Alerts

Open Dependabot PR #12 bumps `qs` (local-dev `http-server` transitive). Production is pure static HTML/CSS/JS; risk is low. Merge after review.

## Recommendations

1. Configure Cloudflare response headers for gerdsen.ai to match or exceed grumman.ai (HSTS, full CSP with `frame-ancestors 'none'`, COOP, CORP, Permissions-Policy, nosniff, no-referrer).
2. Provision status and keep-awake endpoints if they are intended to be public, or document that they remain internal.
3. Keep the CSP hash and tests in sync (`python3 -m unittest discover -s tests -v`).
4. Prefer local Python `http.server` over the npm `http-server` dependency for local preview if the only purpose is static serving.

This document is response-header-only for framing directives. browsers ignore it in a meta policy.
