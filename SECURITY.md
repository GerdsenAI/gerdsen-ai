# Security Policy

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. We will acknowledge within 48 hours and provide a timeline for resolution.

## Content Security Policy

The live site uses a strict CSP delivered via meta tag in `index.html`. An equivalent response header should also be set at the edge (e.g. Cloudflare, Vercel, or GitHub Pages custom headers) with the additional framing directive:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Notes:
- `frame-ancestors 'none'` is response-header-only; browsers ignore it in a meta policy.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts only to the allow-listed Formspree endpoint.
- Inline bootstrap script is hashed; external scripts are same-origin only.

## Dependency Hygiene

Dev dependencies used only for local preview (`http-server` and its transitive deps) are kept current. Production site is static HTML/CSS/JS with no server-side runtime dependencies.

Last reviewed: 2026-12-06.
