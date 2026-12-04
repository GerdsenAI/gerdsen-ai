# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`. The policy (meta form) is:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io;
```

`frame-ancestors 'none'` is intended for the response-header-only form of the policy. Browsers ignore it in a meta policy. The full response-header policy (when delivered by the origin or CDN) should include the framing directive:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none'
```

The early bootstrap inline script (`document.documentElement.classList.add("js");`) is hash-pinned. No `'unsafe-inline'` or `'unsafe-eval'` is permitted. Reveal animations are driven by stylesheet rules (`.js .reveal.is-visible` and `--reveal-delay` custom properties) rather than inline styles.

Source regression tests in `tests/test_csp.py` keep the hash, resource allowances, and this documentation in sync.

## Recommended Security Headers

GitHub Pages + Cloudflare currently delivers only a subset of headers. Prefer delivering the CSP (including `frame-ancestors`) as an HTTP response header rather than (or in addition to) the meta tag. Additional recommended headers:

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on `frame-ancestors`)

These can be configured via Cloudflare Transform Rules or equivalent for the custom domain.

## Contact Form

The contact form posts JSON to the existing Formspree endpoint (`https://formspree.io/f/xeozyrwa`). Client-side handling is in `assets/js/main.js`. Consider adding a honeypot field for additional spam resistance. Formspree provides server-side processing and rate limiting.

## Review Findings (2026-12-04)

- `SECURITY.md` was previously a placeholder; this document restores the expected policy text so local tests pass.
- No portal connection health, keep-awake, or live-status dashboard exists on the public site. The hero `status-line` is static marketing text. Related portal functionality lives in private repositories (e.g. Local AI Suite, ShepherdMCP Cloudflare Portal).
- A Cloudflare Web Analytics / Insights beacon (`static.cloudflareinsights.com`) is injected into the live page. CSP `script-src` does not allow it, so it should be blocked; verify in browser console and disable the feature in Cloudflare if unused.
- Dependabot PR #12 (qs 6.14.0 → 6.14.1) remains open and should be reviewed/merged for the development dependency.
- No other dynamic endpoints or authentication surfaces exist on the public static site.

## Reporting

Security issues may be reported privately to the repository owners or via `info@gerdsen.ai`.
