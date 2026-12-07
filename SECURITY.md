# Security Policy

## Supported Versions

The current live site (main branch, deployed via GitHub Pages + Cloudflare) is supported.

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. Do not open public issues for vulnerabilities.

We aim to acknowledge within 48 hours and provide an update within 7 days.

## Content Security Policy

The site uses a strict CSP via `<meta http-equiv="Content-Security-Policy">`:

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

**Note:** `frame-ancestors 'none'` is intended as a response-header-only directive (browsers ignore it in meta policies). Recommend configuring it at the CDN/edge layer (Cloudflare) along with other headers such as:
- X-Content-Type-Options: nosniff
- Referrer-Policy: strict-origin-when-cross-origin
- Permissions-Policy: appropriate restrictions

Inline bootstrap script is hashed; no `'unsafe-inline'` or `'unsafe-eval'`.

## Other Controls

- Contact form submits to Formspree (allowed in CSP). No sensitive data stored client-side.
- Dependencies: monitor Dependabot alerts (dev dependencies primarily for local tooling).
- No user-generated content rendered unsafely in the static site.

## Last Reviewed

2026-12-07 (security-minded review of site code, alerts, and live status).
