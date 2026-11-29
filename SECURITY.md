# Security Policy

## Content Security Policy

The site ships a strict CSP via `<meta http-equiv="Content-Security-Policy">` in `index.html`. Frame control must be supplied by a response header (browsers ignore `frame-ancestors` in meta policies).

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

- `frame-ancestors 'none'` is response-header-only; browsers ignore it in a meta policy.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- Contact form posts only to the allow-listed Formspree endpoint.
- Early bootstrap script is hash-pinned.

## Additional recommendations

- Prefer response headers (via Cloudflare Transform Rules, Pages Functions, or reverse proxy) for CSP, `frame-ancestors`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`.
- Current GitHub Pages + Cloudflare path does not set these headers (confirmed live 2026-11-29).
- Dependabot PR #12 (qs 6.14.0 → 6.14.1) remains open; review and merge if compatible.
- `SECURITY.md` was previously a placeholder; tests in `tests/test_csp.py` expect the policy block above.

## Reporting

Report vulnerabilities to info@gerdsen.ai. Do not open public issues for undisclosed security problems.
