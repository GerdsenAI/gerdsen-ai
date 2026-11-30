# Security Policy

## Reporting a Vulnerability

If you discover a security issue on gerdsen.ai or related Gerdsen AI properties, please email security@gerdsen.ai (or info@gerdsen.ai) with details. We aim to acknowledge within 48 hours and provide a timeline for remediation.

Do not open public issues for unpatched vulnerabilities.

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag (and should be mirrored as a response header on the deployment platform for full effect, including frame-ancestors).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

**Notes:**
- `frame-ancestors 'none'` is response-header-only; browsers ignore it in a meta policy. Configure it on the hosting platform (GitHub Pages / Cloudflare / Vercel) response headers.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts only to the known Formspree endpoint.
- Inline bootstrap script is hashed; no other inline scripts.

## Additional Controls

- Static site; no server-side execution of user input.
- External resources limited to Google Fonts and Formspree.
- Dependabot enabled for dependency updates (see open PRs).
- No authentication or session cookies on the public site.
- robots.txt restricts some paths; prefer not indexing internal docs.

## Portal / Connection Health / Live Status

This public marketing site does not currently expose authenticated portal connection health, keep-awake endpoints, or live operational status dashboards. Those belong on private operator surfaces (e.g., Local AI Suite dashboard or dedicated status properties). Any addition of live status here must remain non-sensitive, rate-limited, and CSP-compliant.

Last reviewed: 2026-11-30.
