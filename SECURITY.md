# Security Policy

## Content Security Policy

The site enforces a strict Content-Security-Policy via meta tag (and should be mirrored as a response header where the hosting platform allows it).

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

**Notes:**
- `frame-ancestors 'none'` is a response-header-only directive. Browsers ignore it in a meta policy. Set it on the HTTP response header (e.g. via Cloudflare, Vercel, or GitHub Pages custom headers if available) to prevent clickjacking.
- No `'unsafe-inline'` or `'unsafe-eval'`.
- The single early bootstrap inline script is SHA-256 hashed and must remain the first script in `<head>`.
- Contact form posts only to the known Formspree endpoint; no other external connect-src or form-action is permitted.
- All other scripts, styles, and assets are same-origin.

## Recommended Additional Headers

Where the hosting platform supports custom response headers, also set:

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on CSP frame-ancestors)

## Reporting

Please report security issues privately to info@gerdsen.ai. Do not open public issues for vulnerabilities.

## Review Findings (2026-11-30)

- CSP meta policy is correctly implemented and tested.
- SECURITY.md was a placeholder; now documents the exact policy expected by `tests/test_csp.py`.
- No dynamic portal connection health, keep-awake, or live status indicators are present on the static site. Related repositories (`GerdsenAI_KeepAwake`, `GerdsenAI-ShepherdMCP-Cloudflare-Portal`) are empty or contain only a license.
- Open Dependabot PR #12 exists for a dependency bump; review and merge if CI passes.
- Static site has no user-generated content rendering paths that could introduce XSS.
- Formspree endpoint is the only external form/connect destination and is explicitly allow-listed.
