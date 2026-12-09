# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag in `index.html` (response headers preferred for production; see below).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

Notes:
- `frame-ancestors 'none'` is response-header-only; browsers ignore it in a meta policy. The meta policy matches the above except for this directive.
- Inline bootstrap script `document.documentElement.classList.add("js");` is allowed only via its SHA-256 hash. No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts to Formspree (`https://formspree.io/f/xeozyrwa`).
- Google Fonts allowed only for styles/fonts.

## Recommended Response Headers (Cloudflare / edge)

Prefer these as HTTP response headers (in addition to or replacing the meta CSP):

- `Content-Security-Policy: default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on frame-ancestors)

## Known Observations (2026-12-09 review)

- Live site (https://gerdsen.ai) has no CSP or other security response headers; only the meta tag. Cloudflare Insights beacon (`static.cloudflareinsights.com`) is injected and not listed in script-src — either disable Web Analytics injection or add the domain to script-src if analytics are required.
- SECURITY.md was previously a placeholder; tests in `tests/test_csp.py` expect the documented policy above.
- Dependabot PR #12 is open for a qs transitive update (low risk for this static site).

## Reporting

Report vulnerabilities to info@gerdsen.ai.

This is a static marketing site. No user accounts, no server-side code beyond Formspree.
