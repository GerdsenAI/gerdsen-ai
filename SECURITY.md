# Security Policy

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. Do not open public issues for undisclosed vulnerabilities.

## Content Security Policy

The site ships a strict meta Content-Security-Policy. The equivalent response header (preferred when the host supports it) is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

Notes:
- `frame-ancestors` is response-header-only. Browsers ignore it in a meta policy.
- The script-src hash covers the early bootstrap inline script that adds the `js` class.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form is restricted to the Formspree endpoint via connect-src and form-action.

## Additional Recommended Headers

When configuring the host (GitHub Pages + Cloudflare or equivalent):

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on frame-ancestors)

GitHub Pages does not expose a simple custom-headers mechanism for the published site; the meta CSP provides the primary browser enforcement. Cloudflare page rules or a Worker can inject the remaining headers if desired.

## Dependencies

- Dependabot is enabled. Review and merge security bumps promptly (e.g. open PR #12 for `qs`).
- Runtime surface is minimal: static HTML/CSS/JS + Formspree.

## Local Checks

```bash
python3 -m unittest discover -s tests -v
```

These verify the meta CSP, bootstrap hash, stylesheet-based reveal, and that this document stays in sync with the policy.
