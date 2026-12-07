# Security Policy

## Content Security Policy

The site ships a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`. The policy is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

`frame-ancestors 'none'` is **response-header-only**. Browsers ignore it in a meta policy. The production deployment (GitHub Pages / Cloudflare) should also set the full policy (including `frame-ancestors`) as an HTTP response header.

### Notes
- No `'unsafe-inline'` or `'unsafe-eval'` in script-src or style-src.
- The single early bootstrap inline script is hashed (`sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk=`).
- Contact form posts only to the known Formspree endpoint; status messages use `textContent` (no XSS).
- External resources limited to Google Fonts and Formspree.

## Reporting a Vulnerability

Please email info@gerdsen.ai with details. We aim to acknowledge within 48 hours.

## Other Controls

- Static site (no server-side code or secrets).
- Dependabot enabled for dependency updates.
- Local CSP regression tests in `tests/test_csp.py`.
