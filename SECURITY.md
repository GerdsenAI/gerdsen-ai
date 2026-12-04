# Security Policy

## Content Security Policy

The site ships a strict Content-Security-Policy via `<meta http-equiv>` in `index.html`:

```
default-src 'self'; script-src 'self' 'sha256-WZRJfWvsnNCPcxzZwvyhovnZGqhZaC+8gPGPRbx6wTk='; style-src 'self' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' https://formspree.io; base-uri 'self'; form-action 'self' https://formspree.io; frame-ancestors 'none';
```

`frame-ancestors` is response-header-only. Browsers ignore it in a meta policy. The live meta tag therefore omits it; the recommended response header (set at the edge, e.g. Cloudflare Transform Rule or equivalent) should include the full policy above.

## Recommended response headers

In addition to the CSP response header, set these at the edge (Cloudflare currently fronts `gerdsen.ai`):

- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()`
- `X-Frame-Options: DENY` (or rely on `frame-ancestors 'none'`)

## Contact form

Submissions go to Formspree (`https://formspree.io/f/xeozyrwa`). The endpoint is public by design. CSP `connect-src` and `form-action` allow only that origin. No secrets are present in client-side code.

## Reporting

Please report security issues to the repository owners via a private channel or by opening a private advisory on GitHub. Do not open public issues for undisclosed vulnerabilities.
