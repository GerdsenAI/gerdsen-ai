# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

This is a static marketing site. Only the `main` branch is supported for production (GitHub Pages at gerdsen.ai).

## Reporting a Vulnerability

Please report security vulnerabilities privately to **info@gerdsen.ai**.

- Do not open public issues for unpatched vulnerabilities.
- Include steps to reproduce, impact, and any suggested mitigations.
- We aim to acknowledge reports within 48 hours and provide a timeline for resolution.

## Current Security Posture (as of 2026-12-05 review)

### Strengths
- Strict Content-Security-Policy (CSP) meta tag with script-src hash for the single inline bootstrap script, no `'unsafe-inline'` or `'unsafe-eval'`.
- CSP regression tests in `tests/test_csp.py`.
- Contact form posts only to Formspree (`https://formspree.io`) with `connect-src` and `form-action` restricted.
- All assets (images, videos, CSS, JS) are first-party.
- No secrets or credentials in the repository.
- Good accessibility and reduced-motion support.

### Open Dependabot Alerts (dev-dependencies only)
These affect only local development tooling (`http-server` and its transitive dependencies). They do **not** affect the production static site served by GitHub Pages.

- **qs** (multiple): arrayLimit bypasses and stringify TypeError leading to DoS. Current lockfile has 6.14.0. PR #12 updates to 6.14.1 (partial). Full fix requires ≥6.15.2.
- **follow-redirects**: custom auth headers can leak on cross-domain redirects (≤1.15.11; fix in 1.16.0).

**Recommendation**: Merge or extend Dependabot PRs for completeness, or dismiss as low-risk for this static site. Do not use vulnerable versions in any future server-side components.

### Missing / Recommended Improvements
- Response security headers (beyond meta CSP): `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, and `frame-ancestors 'none'` (via Cloudflare or hosting config, as meta cannot set all headers).
- `SECURITY.md` was previously a placeholder (now addressed).
- No portal connection health, keep-awake, or live-status features exist on this site (related private repos are empty or minimal).

### Scope Note
Portal connection health, keep-awake mechanisms, and live status indicators were not found in the public site codebase or live deployment. If these are required for an internal portal or edge system, they should be implemented in the appropriate private repository with proper authentication and monitoring.

## Responsible Disclosure

We appreciate responsible disclosure and will credit reporters where appropriate (unless anonymity is requested).
