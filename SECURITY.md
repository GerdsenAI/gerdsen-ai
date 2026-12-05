# Security Policy

## Supported Versions

This is a static marketing site. Only the `main` branch is supported for production (gerdsen.ai).

## Reporting a Vulnerability

Please report security issues privately to security@gerdsen.ai or via the contact form on the site. Do not open public issues for vulnerabilities.

We aim to respond within 48 hours and provide a timeline for resolution.

## Current Security Posture

- **Content Security Policy (CSP)**: Enforced via `<meta http-equiv="Content-Security-Policy">` in `index.html`. Policy restricts scripts to self + one SHA-256 hashed inline bootstrap, styles/fonts to Google Fonts, images to self/data, connect/form-action to self and Formspree. No `unsafe-inline` or `unsafe-eval`. Tested in `tests/test_csp.py`.
- **Contact form**: Posts JSON to Formspree (`https://formspree.io/f/xeozyrwa`). User data leaves the origin. Formspree handles spam filtering. Consider a privacy note on the form for transparency.
- **Dependencies**: Dev-only (`http-server`). Production has no runtime JS dependencies. Open Dependabot PR #12 bumps `qs` (transitive); low production risk but recommended for hygiene.
- **Headers**: CSP via meta (frame-ancestors cannot be set this way; browsers ignore it in meta). Recommend Cloudflare or equivalent for additional headers (HSTS, X-Content-Type-Options, Referrer-Policy) if not already present at the edge.
- **Assets**: All media, CSS, JS local. No third-party scripts.
- **No sensitive data**: Static site; no auth, sessions, or backend.

## Recommendations from review (2026-12-04)

1. Replace this placeholder (done in this PR).
2. Merge Dependabot PR #12 after review.
3. Add a short privacy note near the contact form regarding Formspree processing.
4. Monitor GitHub Security Advisories / Dependabot for the repo.
5. Consider adding a simple live status indicator or portal health check if required for operational transparency (none currently present on the public site).

## Scope

This policy covers the public website repository only. Internal portals, Grumman AI systems, and private repos have separate controls.
