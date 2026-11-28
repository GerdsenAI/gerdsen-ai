# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

## Reporting a Vulnerability

Please report security issues privately via email to info@gerdsen.ai or by opening a private security advisory on GitHub.

Do not open public issues for undisclosed vulnerabilities.

## Current Security Posture (reviewed 2026-11-28)

### Content Security Policy
- Strict CSP meta tag is present in `index.html`.
- Inline bootstrap script uses exact SHA-256 hash (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`).
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Allowed: `'self'`, Google Fonts, Formspree (`https://formspree.io`).
- `frame-ancestors 'none'` is documented for response-header-only enforcement (ignored in meta CSP by browsers).
- Automated tests in `tests/test_csp.py` enforce the policy and hash.

### Dependencies
- Open Dependabot PR #12: bumps `qs` from 6.14.0 to 6.14.1 (minor fixes).
- No critical open alerts observed on the static site.
- Related Next.js website repo has open critical Dependabot PR for CVE-2025-66478 (RCE in RSC Flight protocol); see that PR for details.

### Features Checked
- Portal connection health: not present on public site or this repo.
- Keep-awake: not present.
- Live status: not present (only static status-line text).

### Recommendations
- Merge Dependabot updates after review.
- Prefer response headers (via hosting config) for full CSP including `frame-ancestors`.
- Keep Formspree endpoint restricted and monitored.
- Rotate any secrets if related Next.js app was ever deployed unpatched.

## Deployment
- Static site (Jekyll / GitHub Pages / optional Vercel).
- `vercel.json` has `deploymentEnabled: false`.
- No secrets or keys embedded in client code.
