# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag in `index.html`:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

### Notes
- `frame-ancestors 'none'` is intended for the response header (GitHub Pages / Cloudflare) and is response-header-only. Browsers ignore it in a meta policy.
- No `'unsafe-inline'` or `'unsafe-eval'` in script-src or style-src.
- Inline bootstrap script is hashed; no other inline scripts except JSON-LD.
- Contact form posts only to Formspree (allowed in connect-src and form-action).
- All other resources are `'self'`.

## Reporting

Please report security issues to info@gerdsen.ai.

## Dependencies

Dependabot monitors npm dependencies. Current open alert is the qs bump in PR #12 (dev dependency via http-server).

## Additional Recommendations
- Prefer response headers for frame-ancestors, HSTS, X-Content-Type-Options, Referrer-Policy where possible.
- The site is static; no server-side execution.
- Branding notes emphasize no GitHub Actions, but a Jekyll workflow exists; consider local-only deployment.
