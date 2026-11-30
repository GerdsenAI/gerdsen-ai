# Security Review — gerdsen.ai

Last updated: 2026-11-30

This is a pure static site (GitHub Pages + Cloudflare). Production has no server-side runtime.

## Content-Security-Policy

The page includes a meta CSP (defense-in-depth). Prefer a response header for full coverage.

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

`frame-ancestors` is response-header-only; browsers ignore it in a meta policy. The meta policy omits it by design.

## Live observations (2026-11-30)

- https://gerdsen.ai/ → HTTP/2 200. Meta CSP present. No response security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy). securityheaders.com grade F.
- https://portal.gerdsen.ai/ → HTTP 401 (Cloudflare Access). Edge healthy and protected.
- status.gerdsen.ai / keepawake.gerdsen.ai → no DNS.
- https://grumman.ai/ → strong header set (HSTS, CSP, COOP, CORP, Permissions-Policy, etc.).

## Dependabot / alerts

Open PR #12 (qs 6.14.0 → 6.14.1) covers development-scope alerts in the local `http-server` dependency tree. Production risk is low. Merge recommended.

No published repository security advisories. No secrets in the repository.

## Code review notes

- Vanilla JS only; no eval, no untrusted HTML insertion.
- Contact form posts to Formspree over HTTPS via fetch.
- Inline bootstrap script is hashed; no unsafe-inline / unsafe-eval.
- Workflow uses official actions with least-privilege permissions.

## Recommendations

1. Add response headers on the Cloudflare zone (preferred over meta alone).
2. Merge Dependabot PR #12.
3. Keep this file updated with review findings.

## Reporting

Please report security issues privately to the maintainers. Do not open public issues for vulnerabilities.
