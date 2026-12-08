# Security Policy

## Reporting a Vulnerability

Please report security issues privately to info@gerdsen.ai. Do not open public issues for vulnerabilities.

## Content Security Policy

The public site uses a meta-based Content Security Policy (browsers ignore `frame-ancestors` in meta policies; that directive is response-header-only):

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

The exact policy in `index.html` omits `frame-ancestors` because it is meta-only. GitHub Pages does not allow custom response headers. For stronger framing protection, consider Cloudflare or another edge that can set `Content-Security-Policy` and `X-Frame-Options: DENY` (or `SAMEORIGIN`) as response headers.

Inline bootstrap script is hashed; no `'unsafe-inline'` or `'unsafe-eval'`.

## Live Status (checked 2026-12-08 UTC)

- https://gerdsen.ai/ — HTTP/2 200, Cloudflare + GitHub Pages, Last-Modified 2026-11-22. Meta CSP present. Default GitHub Pages CORS (`Access-Control-Allow-Origin: *`).
- https://www.gerdsen.ai/ — 301 to https://gerdsen.ai/
- https://portal.gerdsen.ai/ — HTTP 401 Cloudflare Access (expected; protected). Edge healthy.
- https://grumman.ai/ — HTTP 200 with strong response headers: HSTS (preload + includeSubDomains), tight CSP (`default-src 'self'; frame-ancestors 'none'; require-trusted-types-for 'script'`), Permissions-Policy disabling camera/mic/geo/etc., COOP, CORP, Referrer-Policy: no-referrer, X-Content-Type-Options: nosniff.
- https://status.gerdsen.ai and https://keepawake.gerdsen.ai — no DNS / connection failed. If these are intended, they need records; otherwise references should be removed.

## Dependabot / Dependency Alerts

Open alerts exist for `qs` and `follow-redirects` (devDependencies used only by local `http-server`). Production site is pure static assets; risk is low. Recommend merging Dependabot PRs and bumping to the latest patched versions (qs >= 6.15.2) to clear alerts.

No open code scanning or secret scanning alerts.

## Production Notes

- Contact form posts to Formspree (allowed in CSP). Ensure Formspree endpoint is locked down and spam-protected.
- No client-side use of `innerHTML` with untrusted data in `assets/js/main.js`.
- Local preview uses `http-server`; keep it off production networks.
