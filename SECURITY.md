# Security Policy

## Supported Versions

This is a pure static site published via GitHub Pages. There is no server-side runtime in production.

| Version | Supported          |
| ------- | ------------------ |
| main    | :white_check_mark: |

## Reporting a Vulnerability

Please report security issues to info@gerdsen.ai. We will acknowledge within 48 hours.

## Content Security Policy

The site ships a strict CSP via `<meta http-equiv="Content-Security-Policy">` (browsers ignore `frame-ancestors` in meta policies; that directive is response-header-only and is applied at the edge).

```
default-src 'self';
script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=';
style-src 'self' https://fonts.googleapis.com;
font-src 'self' https://fonts.gstatic.com;
img-src 'self' data:;
connect-src 'self' https://formspree.io;
base-uri 'self';
form-action 'self' https://formspree.io;
frame-ancestors 'none';
```

- No `'unsafe-inline'` or `'unsafe-eval'`.
- The single early bootstrap script is hash-pinned.
- Contact form posts only to the known Formspree endpoint.
- All other resources are same-origin.

## Live Status (2026-12-09)

- https://gerdsen.ai/ — 200, healthy static site.
- https://grumman.ai/ — 200, minimal landing page, strong edge headers (HSTS, CSP with frame-ancestors 'none', COOP/CORP, Permissions-Policy).
- https://portal.gerdsen.ai/ — Cloudflare Access protected (401 / login challenge). Edge healthy.
- https://status.gerdsen.ai — DNS does not resolve.
- https://keepawake.gerdsen.ai — DNS does not resolve.

No public production attack surface beyond the static marketing site and the Access-protected portal.

Dependabot alerts exist only for the local-dev `http-server` / `qs` dependency chain. Production deployment is pure static assets; risk is negligible.
