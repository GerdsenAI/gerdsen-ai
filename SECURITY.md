# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

## Reporting a Vulnerability

Please report security issues privately to security@gerdsen.ai or via GitHub Security Advisories.
Do not open public issues for vulnerabilities.

## Content Security Policy

The site enforces a strict CSP via meta tag (and recommended response headers).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Note: `frame-ancestors` is response-header-only; browsers ignore it in a meta policy.

## Review Findings (2026-12-08)

- Public marketing site only; no portal, live status dashboard, keep-awake, or connection health indicators present.
- CSP is strong (no 'unsafe-inline'/'unsafe-eval' for scripts).
- Contact form posts to Formspree (third-party); data leaves the origin by design.
- SECURITY.md was a placeholder; now documented.
- Open Dependabot PR #12 for qs (low runtime impact on static site).
- Recommend adding security headers (CSP, X-Frame-Options, etc.) at the hosting layer (GitHub Pages / Vercel / Cloudflare).
- No authentication or sensitive data on public site.

Grumman AI / Gerdsen private portals and dashboards are out of scope for this public repository.
